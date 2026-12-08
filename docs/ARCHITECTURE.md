# Lumen — архитектура и инструкция для разработки

Этот документ написан так, чтобы по нему мог работать любой разработчик (или модель), который не видел проект раньше.
Сначала общая картина, затем карта файлов, потом пошаговые рецепты типовых задач.

---

## 1. Что это за приложение

**Lumen** — Android-плеер (Kotlin, Jetpack Compose). Три источника музыки:

1. **Локальная библиотека** — файлы на телефоне (FLAC, MP3, Opus и др.), сканируются `MediaScanner`.
2. **Онлайн** — треки с YouTube, SoundCloud и Bandcamp. Извлекаются встроенным движком NewPipe либо через свой сервер (настройка «Свой сервер»).
3. **Рекомендации** — подборки из открытого API Deezer (без ключа), на вкладке «Для тебя».

Дополнительно: тексты песен (LRC, LRCLIB), эквалайзер и AutoEq, таймер сна, будильник, виджет, плитка быстрых настроек, экран блокировки-сервис, передача файлов по Nearby (поделиться рядом), статистика и «Твой месяц» (Wrapped), синхронизация аккаунта через Supabase, OTA-обновления.

**Версия**: `versionName` и `versionCode` в `app/build.gradle.kts`. Текущая — см. там же.

---

## 2. Стек и ключевые параметры

| Что | Где / версия |
|---|---|
| applicationId | `app.lumen.player` |
| minSdk / targetSdk / compileSdk | 26 / 35 / 35 |
| Язык, UI | Kotlin, Jetpack Compose (BOM 2024.12.01), Material3 |
| Плеер | Media3 1.5.1: exoplayer, session, exoplayer-hls, datasource-okhttp |
| БД | Room 2.6.1, файл `lumen.db`, **версия схемы 7** |
| Сеть | OkHttp 4.12.0 (общий клиент в `data/Net.kt`) |
| Извлечение YouTube/SoundCloud | NewPipeExtractor v0.26.5 (JitPack) |
| Виджет | Glance 1.1.1 (`widget/LumenWidget.kt`) |
| Поделиться рядом | play-services-nearby 19.3.0 |
| Размытие фона | Haze 1.6.10 |
| Корутины | kotlinx-coroutines 1.9.0 |

Сборка: `./gradlew assembleRelease`. Java 17 (как в CI).

---

## 3. Большая схема

```
            ┌─────────────────────── UI (Compose) ───────────────────────┐
            │  MainActivity → Root (навигация, оверлеи, мини-плеер)      │
            │  ui/screens/*  ui/components/*  ui/theme/*                 │
            │            ▲ state (StateFlow)          │ вызовы            │
            │            │                            ▼                   │
            │       MainViewModel  ◄── единая точка для экранов ──────┐  │
            └────────────┬────────────────────────────────────────────┼──┘
                         │                                            │
       ┌─────────────────┼──────────────────┐                         │
       ▼                 ▼                  ▼                         ▼
 PlayerConnection   data/* (репозитории)   AppGraph (ручной DI)   Prefs (SharedPreferences)
 (клиент плеера)    Db / Online / Recs /    LumenApp.graph
       │            Lyrics / Sync / ...
       │ MediaController
       ▼
 PlaybackService (MediaLibraryService, живёт отдельно от UI)
   ├─ ExoPlayer + LumenMedia (источники) + LoadControl (буфер)
   ├─ DefaultRenderersFactory → CrossfadeSink → AudioSink телефона
   ├─ Crossfader (когда начать переход), Mixer (громкость), EqController
   └─ очередь, продолжение очереди (Similar / Online related)
```

Главное правило: **UI не играет музыку сам**. Он говорит `PlayerConnection`, тот говорит `PlaybackService`, а сервис держит ExoPlayer. Поэтому музыка продолжает играть, когда экран закрыт.

---

## 4. Карта файлов

Все пути — от `app/src/main/java/app/lumen/player/`.

### 4.1 Корень
- `LumenApp.kt` — класс `Application`. Ставит `CrashGuard`, `ThemeStore`, создаёт `AppGraph`.
  - `AppGraph` — ручной DI: все синглтоны (`db`, `dao`, `prefs`, `scanner`, `lyrics`, `player`, `sleepTimer`, `eq`, `autoEq`, `lastFm`, `sync`, `beats`, `recs`, `updates`, `share`). Доступ: `(context.applicationContext as LumenApp).graph`.
  - Миграции БД: `MIGRATION_1_2` … `MIGRATION_6_7`. Внимание: стоит `fallbackToDestructiveMigration()` — если забыть миграцию, данные пользователя **сотрутся**.
  - `appScope` — общая корутин-область приложения с обработчиком ошибок (фоновые падения логируются, а не валят приложение).

### 4.2 `data/` — данные и репозитории
| Файл | Что делает |
|---|---|
| `Db.kt` | Room: все `@Entity` (треки, избранное, плейлисты, прослушивания `listens`, тексты, позиции, громкость, дизлайки, триммер, исключённые папки, умные плейлисты), `LibraryDao` (все запросы), `LumenDb`. |
| `Prefs.kt` | Обёртка над SharedPreferences. Все настройки и флаги (например `hiddenRecs`, `hiddenArtists`, `crossfadeSoft`, `smartQueue`). Добавить настройку — добавить свойство здесь. |
| `MediaScanner.kt` | Сканирует медиатеку телефона и свои папки, пишет треки в БД. |
| `MetaLookup.kt` | Досканивает метаданные (кэш + набор «ничего не нашли», чтобы не запрашивать повторно). |
| `Artwork.kt` | Обложки: из файла, из альбома, палитра цветов для фона. |
| `Lyrics.kt` | Тексты: `.lrc` рядом с файлом, LRCLIB, массовая загрузка. |
| `Online.kt` | **Онлайн-слой**. Формат URI онлайн-трека: `lumen-online://<источник>/<id>`. Функции: `uriOf`, `parse`, `toEntity`, `search`, `related` (похожее под треком), `download`, `saveToMusic`, проверка «builtin» или свой сервер. |
| `NewPipeEngine.kt` | Движок NewPipe: достаёт прямые ссылки на аудио (YouTube, SoundCloud), кэширует их в памяти и на диске (`lumen_streams`), умеет фолбэк YouTube для треков SoundCloud, которые не отдают звук. `related(uri, limit)` — похожие треки сервиса. |
| `Net.kt` | Общий `OkHttpClient` с пулом соединений и таймаутами. Всё сетевое идёт через него. |
| `Recommendations.kt` | Рекомендации (Deezer). `build()` строит 5 разделов параллельно (не больше 4 запросов сразу), `cached()` читает `recs.json`. Правила: не больше 2–3 вещей одного исполнителя, скрытое фильтруется. |
| `Mixes.kt`, `Similar.kt` | Миксы и «похожее» из локальной библиотеки (используется умной очередью для локальных треков). |
| `SmartRules.kt` | Умные плейлисты (правила по жанру, году, числу прослушиваний и т.д.). |
| `Artists.kt` | Группировка по исполнителям, статистика. |
| `LastFm.kt` | Скробблинг в Last.fm (нужен аккаунт пользователя). |
| `Sync.kt` | Аккаунт Supabase: регистрация, вход, подтверждение почты по коду, восстановление пароля, синхронизация `lumen_sync` (слияние `merge-duplicates`). Базовый URL — Supabase-проект. |
| `Updates.kt` | OTA: читает таблицу `lumen_releases`, сравнивает `version_code`, поле `mandatory` даёт срочное обновление. |
| `CrashGuard.kt` | Ловит необработанные исключения, пишет отчёт в prefs (`lumen_crash`), при частых падениях включает безопасный режим на 30 минут. |
| `NearShare.kt` | «Поделиться рядом»: Nearby Connections, протокол manifest → need → done по BYTES-пакетам. Состояния `ShareUi`: Preparing, Searching, Incoming, Connecting, Transfer, Done, Failed. |

### 4.3 `playback/` — плеер
| Файл | Что делает |
|---|---|
| `PlaybackService.kt` | **Сердце плеера** (999 строк). `MediaLibraryService`: ExoPlayer, MediaSession, буфер (`DefaultLoadControl`, ~10 мин вперёд), предзагрузка следующего трека (`prefetchAhead`), продолжение очереди (локальное через `Similar`, онлайн через `Online.related`), обработка Android Auto и поиска. |
| `PlayerConnection.kt` | Клиент сервиса в UI. Отдаёт `StateFlow<PlayerState>` (`currentId`, `isPlaying`, позиция и т.д.). Команды: `play`, `pause`, `toggle`, `want(playing)`, `enqueue`. Запуск трека из поиска — в `MainViewModel.playFromSearch`. Внутри — удержание состояния паузы на 1,2 с, чтобы кнопка не мигала. Также `SleepTimer`. |
| `LumenMedia.kt` | Фабрика источников. Локальный файл — как есть. Онлайн — `ResolvingDataSource` подставляет прямую ссылку через `NewPipeEngine`; для HLS собирает `data:` m3u8 с реальной длительностью. |
| `CrossfadeSink.kt` | Переход между песнями: `ForwardingAudioSink` поверх реального вывода. **Текущая схема (0.27.10+)**: последние N секунд старой песни затухают, первые N секунд новой нарастают. Без захвата и наложения. Сэмплы уходят в реальном времени — поэтому часы плеера не расходятся. |
| `Crossfader.kt` | Решает, когда начать переход: за `ms+1.5…20` секунд до конца вызывает `sink.arm(stream, cutUs, fadeUs)`. |
| `Mixer.kt` | `VolumeMix`: итоговая громкость = пользовательская × выравнивание громкости × «плавная пауза» × кроссфейд. Каждая часть меняется отдельно. |
| `EqController.kt`, `AutoEq.kt` | Эквалайзер и бас (системные `Equalizer` и `BassBoost`), профили AutoEq для наушников. |
| `BeatAnalyzer.kt` | Анализ трека: громкость (`loudness`, кэшируется в файл) и бит для вспышек (`ui/components/Beat.kt`). |
| `Alarm.kt` | Будильник. |
| `AutoLibrary.kt` | Библиотека для Android Auto: дерево разделов, которое видит автомобиль. |
| `ScreenLockService.kt` | AccessibilityService для блокировки экрана двойным тапом (`performGlobalAction(GLOBAL_ACTION_LOCK_SCREEN)`). Настройка `res/xml/lumen_screen_lock.xml`. |

### 4.4 `ui/` — интерфейс
| Файл | Что делает |
|---|---|
| `MainActivity.kt` | Единственная Activity. Обрабатывает открытие аудиофайлов и ссылок (`lumen://auth`). |
| `Root.kt` | **Корень интерфейса** (1297 строк). Навигация: `stack: List<Dest>` (стек экранов), вкладки `TAB_ORDER` (Главная, Библиотека, Для тебя, Избранное, Настройки). Оверлеи: мини-плеер, полноэкранный плеер, очередь, таймер, ShareSheet, CrashSheet, WhatsNew, AuthGate. Нижние панели скрываются на `Dest.Wrapped`. |
| `Dest` (в `Root.kt`) | `sealed interface` со всеми экранами: `Home`, `Library`, `Album(key)`, `Artist(name)`, `Folder(path)`, `Playlist(id)`, `Recs`, `Wrapped`, `ThemeEditor(baseId)`, `SmartPlaylist(id)` и т.д. Чтобы открыть новый экран — добавить сюда и в `when` в `Root.kt`. |
| `MainViewModel.kt` | **Вся логика экранов** (2666 строк). Держит `StateFlow` для всего: очередь, рекомендации (`recs`), обновления, аккаунт (`authSt`), поиск, онлайн. Экраны только читают состояние и вызывают методы VM. |
| `LockActivity.kt` | Экран блокировки с обложкой, текстом и двойным тапом. |
| `LumenTileService.kt` | Плитка быстрых настроек. |
| `screens/PlayerScreens.kt` | Полноэкранный плеер, текст песни, кнопки. |
| `screens/RecsScreen.kt` | Вкладка «Для тебя»: разделы, плитки (`TrackTile`, `BigTile`, `ArtistTile`), меню «Не показывать». |
| `screens/OnlineUi.kt` | Результаты онлайн-поиска. |
| `screens/LibraryScreens.kt`, `LibraryTools.kt` | Библиотека, поиск, дубликаты, чистка. |
| `screens/Playlists.kt`, `screens/LibraryTools.kt` | Плейлисты (`Playlists.kt`) и умные плейлисты, чистка, дубликаты (`LibraryTools.kt`). |
| `screens/SettingsScreen.kt`, `SettingsCategories.kt` | Настройки: список из 9 разделов (`SETTINGS_CATS`) и поиск по настройкам. **Если добавляете настройку — добавьте её название в список `items` нужного раздела, иначе поиск её не найдёт.** |
| `screens/Modes.kt` | Будильник, режим в машине, ночные часы, фоновая работа. |
| `screens/Accounts.kt` | Вход, регистрация, код из письма, восстановление пароля. |
| `screens/UpdateSheet.kt` | Шторка обновления и шторка отчёта о падении. |
| `screens/ShareSheet.kt` | Интерфейс «Поделиться рядом». |
| `screens/Wrapped.kt`, `StatsScreen.kt` | «Твой месяц» и статистика (берут данные из `listens`). |
| `screens/Themes.kt`, `ui/theme/*` | Темы: `ThemeSpec`, светлая тема (`LC.Light`), режим Material You (`AccentMode.SYSTEM`). Цвета — через `LC` и `LocalAccent`, не хардкодить. |
| `components/*` | Переиспользуемое: стеклянные карточки (`glass()`), иконки (`LIcons`), шторки треков, быстрое меню в плейлист. |
| `widget/LumenWidget.kt` | Виджет на Glance. |

### 4.5 Ресурсы и манифест
- `app/src/main/AndroidManifest.xml` — разрешения (Bluetooth и Nearby, геолокация для Nearby, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`), сервисы, intent-filter `lumen://auth`.
- `res/xml/` — `shortcuts.xml`, `lumen_widget_info.xml`, `lumen_screen_lock.xml`, `automotive_app_desc.xml`, `file_paths.xml`.
- `.github/workflows/build.yml` — CI (см. раздел 7).

---

## 5. Ключевые потоки данных

### 5.1 Воспроизведение трека
1. Экран вызывает `vm.playX(...)` → `PlayerConnection.play(...)`.
2. `PlayerConnection` отправляет команду в `PlaybackService` через `MediaController`.
3. Сервис собирает `MediaItem` (URI: путь к файлу или `lumen-online://…`).
4. `LumenMedia` для онлайн-URI вызывает `NewPipeEngine.resolve` → получает прямую ссылку → ExoPlayer качает.
5. Аудио идёт через `CrossfadeSink` → `Mixer` (громкость) → `EqController` → вывод телефона.
6. `PlayerConnection` получает обновления через `Player.Listener` и публикует `PlayerState` в `StateFlow`.

### 5.2 Переход между песнями (кроссфейд)
- `Crossfader.step()` раз в 250 мс смотрит, сколько осталось играть.
- Когда осталось `ms+1.5…20 с`, вызывает `CrossfadeSink.arm(stream, cutUs, fadeUs)`.
- `CrossfadeSink` в `handleBuffer` умножает сэмплы на кривую: старая песня затухает от `cutUs` до конца, новая нарастает первые `fadeUs`.
- Кривая: `curve(x) = sharp + (smooth − sharp) · softness`, где `softness` — настройка «Кроссфейд» (мягкость).
- Если переход отключён в настройках — `arm` не вызывается и звук идёт как обычно.

### 5.3 Онлайн-поиск → поток
1. Пользователь нажимает трек в результатах → `vm.playNet(list, index)`.
2. Трек сразу ставится в очередь и играет (`vm.playFromSearch`).
3. В фоне `Online.related(track, 30)` тянет похожее (у YouTube/SoundCloud — блок «похожее» сервиса, иначе поиск по исполнителю и названию).
4. Найденное добавляется в очередь через `conn.enqueue`, **только если** пользователь всё ещё играет этот же трек.
5. Когда очередь подходит к концу, `PlaybackService` продолжает её тем же способом (онлайн — `Online.related`; локально — `Similar`, если включена умная очередь).

### 5.4 Рекомендации
1. `MainViewModel.refreshRecs()` вызывает `RecommendationsRepository.build()`, если кэш старше 24 часов.
2. `build()`:
   - опорные исполнители — из топа прослушиваний и самых больших в библиотеке;
   - по каждому ищется `artistId` в Deezer;
   - параллельно загружаются: похожие исполнители (раздел 1 и 2), альбомы (3), топ-треки (4), чарт (5);
   - каждый трек проходит `fresh()`: не в библиотеке, не скрыт, не дубль, исполнитель не скрыт;
   - `room()` ограничивает число вещей одного исполнителя.
3. Результат сохраняется в `filesDir/recs.json`. При каждом частичном результате вызывается `onProgress`, и экран обновляется по мере загрузки.
4. «Скрыть» — `vm.hideRec` (трек) или `vm.hideArtist` (исполнитель). Оба пишут в `Prefs` и фильтруют кэш при старте.

### 5.5 Аккаунт и синхронизация
- `Sync.kt` работает с Supabase Auth (`/auth/v1/...`) и таблицей `lumen_sync` (`/rest/v1/...`).
- Вход обязательный для сохранения плейлистов и треков (ветка `wip/auth`, в `main` пока не выпущено полностью).
- Ссылка подтверждения: `lumen://auth`, перехватывается в `MainActivity`.

### 5.6 Обновления
- `Updates.kt` читает `lumen_releases`: последняя версия и есть ли `mandatory = true` выше текущего кода.
- `MainViewModel.checkUpdates(manual, onlyMandatory)` → `updateMandatory` (StateFlow). Срочный патч скачивается сам и не закрывается.
- `UpdateSheet` показывает «Срочное исправление», если `updateMandatory`.

---

## 6. Базы данных

Схема в `Db.kt`, версия **7**. Основные таблицы:

| Таблица | Назначение |
|---|---|
| `tracks` (`TrackEntity`) | все треки: локальные и онлайн (`uri`, `title`, `artist`, `album`, `durationMs`, `folder`…) |
| `favorites` | любимое |
| `plays` | счётчик прослушиваний по треку |
| `listens` | журнал прослушиваний с временем (для статистики и Wrapped) |
| `playlists`, `playlist_tracks` | плейлисты и их порядок |
| `smart_playlists` | умные плейлисты (правила в JSON) |
| `lyrics` | кэш текстов |
| `positions` | место остановки в длинных треках |
| `loudness` | громкость для нормализации |
| `dislikes` | «Не нравится» |
| `trims` | обрезка трека (A-B / начало-конец) |
| `excluded` | исключённые папки |
| `track_overrides` | ручные правки тегов |

**Как менять схему:**
1. Изменить `@Entity` или добавить новую.
2. Поднять `version` в `LumenDb` (`Db.kt`, сейчас 7).
3. Написать `MIGRATION_7_8` в `LumenApp.kt` и добавить в `addMigrations(...)`.
4. Без миграции `fallbackToDestructiveMigration()` **удалит данные**. Никогда не пропускайте этот шаг.

Файловые данные (не в Room):
- `SharedPreferences` (`Prefs.kt`) — настройки и мелкие списки;
- `filesDir/recs.json` — кэш рекомендаций;
- `filesDir/sync_base.json` — база синхронизации;
- `SharedPreferences lumen_streams` — кэш прямых ссылок NewPipe.

---

## 7. Сборка, релиз, OTA

**Важно: каждый пуш в `main` запускает CI, который публикует OTA всем пользователям.** Не пушить в `main` недоделанный код. Работать в отдельной ветке, сливать, когда готово.

Что делает `.github/workflows/build.yml` при пуше в `main`:
1. `./gradlew assembleRelease` → APK.
2. Логи и APK публикуются в ветку `ci-out`.
3. APK архивируется в GitHub Releases как `v<versionName>`.
4. OTA: APK загружается в Supabase Storage (`lumen-releases/lumen-<код>.apk`), строка добавляется в `lumen_releases` через Edge Function `lumen-publish`. Старые версии автоматически удаляются с хранилища (кроме последних).
5. Поле `mandatory` при публикации всегда `false`. Чтобы сделать версию обязательной:
   ```sql
   update lumen_releases set mandatory = true where version_code = <код>;
   ```
   (через MCP Supabase или SQL-редактор проекта). Делать только по явному решению владельца.

**Порядок выпуска версии:**
1. Ветка → коммиты.
2. В `app/build.gradle.kts` поднять `versionCode` (+1) и `versionName`.
3. Слить в `main`, запушить → CI.
4. Проверить в логе шага «Publish OTA…», что вернулось `"ok":true`.
5. Если нужно — выставить `mandatory`.
6. Тестировать на телефоне **до** выпуска. Многие ошибки (кроссфейд, мигание паузы) видны только на устройстве.

---

## 8. Типовые задачи (рецепты)

### 8.1 Добавить настройку
1. `data/Prefs.kt` — свойство с `sp.getBoolean/putBoolean` (по образцу соседних).
2. `ui/screens/SettingsScreen.kt` — строка-переключатель (`ToggleRow` или аналог).
3. `ui/screens/SettingsCategories.kt` — добавить название в `items` нужного раздела (для поиска).
4. Если настройка влияет на плеер — читать её в `PlaybackService` или `PlayerConnection` при старте и при изменении.

### 8.2 Добавить экран
1. `ui/Root.kt` → в `sealed interface Dest` добавить `data object X : Dest` (или `data class`).
2. В `Root.kt` найти `when (dest)` и добавить ветку с вызовом `XScreen(vm, ...)`.
3. Создать `ui/screens/XScreen.kt` с `@Composable fun XScreen(...)`.
4. Нужные данные: сначала функция в `MainViewModel` (читает из `g.dao` или репозитория, пишет в `StateFlow`), потом экран её читает через `collectAsState()`.
5. Фон и цвета — через `LC` и `LocalAccent`. Отступы под мини-плеер — как в других экранах.

### 8.3 Добавить таблицу или поле
См. раздел 6 («Как менять схему»).

### 8.4 Добавить источник онлайн-музыки
1. `data/NewPipeEngine.kt` — `service(src)` и `urlOf(src, id)`.
2. `data/Online.kt` — константа источника, `parse`, `uriOf`, поиск (`search`), `related`.
3. `playback/LumenMedia.kt` — `resolve` для нового URI.
4. Тексты и иконки — в `ui/components/LIcons.kt` и `ui/screens/OnlineUi.kt`.

### 8.5 Поменять поведение перехода (кроссфейда)
Всё в `playback/CrossfadeSink.kt` (звук) и `playback/Crossfader.kt` (момент начала). Не добавлять захват хвоста и наложение без проверки на устройстве: эта схема уже ломала часы плеера (заикание, моргание паузы).

### 8.6 Поменять рекомендации
- Источник данных и разделы: `data/Recommendations.kt`, `build()`.
- Правила разнообразия: `room()` и `fresh()` в том же файле.
- Вид: `ui/screens/RecsScreen.kt` (`TileShell`, `TrackTile`, `BigTile`, `ArtistTile`, `ReasonChip`).
- После изменения структуры `RecItem` или `RecSection` — проверить `cached()` и `save()`: кэш сохраняется вручную полями (`k`, `t`, `a`, `c`, `r`).

---

## 9. Соглашения

- Язык интерфейса и комментариев — русский. Имена в коде — английские.
- Сетевые вызовы — через `Net.client`, в `Dispatchers.IO`.
- Фоновые задачи — `runCatching` или `CoroutineExceptionHandler` (падение одной задачи не должно валить приложение).
- Стиль: стеклянные карточки (`glass()`), скруглённые углы 16–24 dp, акцентный цвет `LocalAccent.current`.
- Не коммитить: `.env`, ключи, `service_role` Supabase, `local.properties`.
- Ветка для работы → push → PR/слияние. Прямые пуши в `main` — только для выпуска.

---

## 10. Известные проблемы и открытые вопросы (на момент написания)

- **Кроссфейд**: схема «затухание/нарастание» (0.27.10+) ещё не проверена на телефоне. Ожидается проверка: нет ли заикания, провала громкости и моргания кнопки паузы.
- **Мигание кнопки паузы** — частично уменьшено (`PlayerConnection.want`), полностью не решено.
- **Онлайн-загрузка** — ускорена в 0.27.8, не проверена.
- **SoundCloud** — часть треков защищена (DRM или Go+). Фолбэк на YouTube (0.27.9) не проверен.
- **Аккаунт** — ветка `wip/auth`. На сервере не развёрнута функция `lumen-signup` и не создана `lumen_config`; обязательный вход не включён.
- **Админ-панель** — не начата, ждёт решения владельца (где и что показывать).
- **Тесты** — автоматических тестов в проекте нет. Проверка — вручную на устройстве.
- **NewPipeExtractor** — версия 0.26.5, более новой с исправлением SoundCloud нет.

---

## 11. Глоссарий

- **Dest** — экран в навигационном стеке (`Root.kt`).
- **PlayerConnection** — клиентская часть плеера в UI.
- **PlaybackService** — сервис плеера, живёт отдельно от UI.
- **Arm** — подготовка кроссфейда: сообщить звуковому выводу, когда и как переходить.
- **Stream index** — номер песни на выходе аудио; растёт при смене песни.
- **URI онлайн-трека** — `lumen-online://<источник>/<id>`.
- **OTA** — обновление без Google Play: APK с Supabase.
- **mandatory** — флаг в `lumen_releases`, делает обновление срочным.
- **Рекомендации (recs)** — подборки из Deezer на вкладке «Для тебя».
- **Related** — «похожее» от сервиса (YouTube, SoundCloud) или поиск по исполнителю.
