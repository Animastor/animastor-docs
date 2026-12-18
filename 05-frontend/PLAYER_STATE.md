# Player State After Regeneration

> **VBook 5 (web `@animastor/web-player` 0.2.0, 2026-12-08; android — 0.4.0 (27), 08.12).** Ниже — раздел «VBook 5:
> очередь с сервера» — действующее поведение обоих фронтов. Разделы 3–5 и сценарии описывают прежнюю модель
> (обложка-битмап, ключ кэша `buildId`, очистка кэша при генерации) и оставлены как история
> (`architecture/ANDROID_WEB_PARITY.md`, раздел «VBook 5 — шаг 5 (web) → шаг 6 (Android)»).

## VBook 5: очередь с сервера (web 0.2.0, android 0.4.0 (27))

Контракт — `05-frontend/VBOOK_V5_API.md` §4, решения 15, 20, 21 (`architecture/VBOOK_FORMAT_V5.md`).

- **Источник очереди — только `GET /book/:id/playback-queue`.** Хост (генератор, открытие / импорт книги)
  испускает `playbackPrepared {bookId, buildId, softRefresh?}` — без списка сцен и без картинки обложки; плеер
  сам читает очередь (`playbackStore.loadQueue`). В очередь плеера попадают только элементы `playable: true`
  (`models.queueRefs`); остальные пропускаются — тишины-заглушки нет. **С web 0.3.0 / android 0.5.0** — элементы
  с `mode` `ready` или `preview` (см. «Черновой просмотр» ниже).
- **Элемент = сцена или страница.** Сцена: аудио, сторибоард, видео — по URL элемента (с `?v=`); картинки
  юнитов — `image.url` сторибоарда при `state: ready`, иначе «картинки нет». Страница: одна картинка на
  `duration_sec` (её аудио, если есть); `image: null` → шторы поверх (`pageCurtains`). `GET …/status` плеер не
  вызывает: готовность — только `state` / `playable` очереди.
- **Фон до старта** — `background.image` очереди; нет — шторы.
- **Мягкое обновление.** Событие прогресса генерации (`softRefresh: true`) → плеер перечитывает очередь и
  заменяет её, оставаясь на текущем элементе (поиск по паре); новые играемые элементы и новые версии URL
  берутся при следующем входе в элемент. Кэш при генерации **не** очищается.
- **Повторный показ «Плеера»** (web 0.3.1, android 0.8.14 (51), 19.12.2026). Экран «Плеер» открыт снова для той же
  книги → плеер перечитывает `GET /playback-queue` (web `playbackStore.refreshQueueIfChanged` из `PlayPage`,
  android `PlaybackViewModel.refreshQueueIfChanged` из `PlayFragment.onHiddenChanged(false)`). Отличается порядок
  или хоть один версионный URL / длительность / черновик → то же мягкое обновление, что после генерации; не
  отличается → ничего (позиция и фаза те же). Причина: web-генератор испускает событие только пока открыта его
  страница — аудио, перегенерированное без него, играло старую версию из кэша
  (`reports/2026-12-19/voice-pin-not-applied.md`).
- **Тайминги юнитов** (web 0.3.2, android 0.8.15 (52), `@animastor/player` 0.5.1, 19.12.2026). Сервер: `/storyboard`
  и `/timings` отдают одни границы (`05-frontend/VBOOK_V5_API.md` §4.4). Клиент: один список начал юнитов
  (web `playbackGate.unitStarts`, android `PlayerGate.unitStarts`): свой `start_ms`, если он есть и не раньше
  предыдущего, иначе начало предыдущего + `durationMs`; отсутствующий `start_ms` **не** читается как 0. Его берут
  все три потребителя: позиция аудио → юнит (`unitIndexAt`: смена модуля и субтитры), «Старт» с выбранного модуля
  (`unitStartMs`: аудио и видео ищутся в начало этого модуля, показывается он же), гейт видео (`unitEndMs`). Юнит
  нулевой ширины пропускается. Причина: Пролог «За пределами алгоритмов», sc-42f603b3 — `start_ms: null` у юнитов
  2 и 3, цикл брал `null ?? 0` и с начала сцены показывал юнит 3 (`reports/2026-12-19/player-subtitles-out-of-sync.md`).
  Тесты: web `playbackUnitTimings.test.ts`, android `PlayerUnitTimingsTest`.
  **Ручная правка в редакторе** (`@animastor/player` 0.5.2, web `frontends/app` `timingDrag.ts`, android 0.8.16 (53)
  `TimingDrag.kt`, 19.12.2026). Маркер waveform не заходит за соседа и не делает юнит короче 200 мс (`clampUnitDrag`).
  Отпускание → `PUT /timings` со **всеми** юнитами сцены; сервер проверяет то же и при неверном вводе отвечает 400 без
  записи (`VBOOK_V5_API.md` §4.4). Отказ или сбой → редактор перечитывает тайминги с сервера. После успешной правки сцена
  `measured` у редактора и плеера; URL сторибоарда в очереди меняется (`?v=…t<токен>`), поэтому при показе «Плеера» он
  перечитывается (см. «Повторный показ») и смена модуля, субтитры и «Старт» с модуля N идут по новым границам.
  **Новая озвучка** сцены заменяет ручные границы таймингами нового аудио (приёмка пишет все юниты), URL сторибоарда меняется
  и по аудио, и по токену. Тесты: player `manual-timings.test.js`, backend `orch-v2-video.test.js` «ручные тайминги → новая
  озвучка», web `timingDrag.test.ts`, `playbackQueueV5.test.ts`, android `TimingDragTest`, `PlayerQueueRefreshTest`.
- **Кэш медиа** (`mediaCache.ts`, Cache API) — ключ = полный URL с версией. Новая версия ⇒ новый URL ⇒ промах ⇒
  новый файл; запись новой версии удаляет старые версии того же пути. `evictSceneMedia` / `evictChapterMedia` —
  по сегментам пути (книга / глава / элемент), страница — пара `_pages` / `page_id`; `clearCache(book)` — по книге.
- **Позиция** — элемент очереди: сохраняется пара `chapterId` / `sceneId` (`gen_chapter_id` / `gen_scene_id`; у
  страницы `_pages` / `page_id`) и индекс; восстановление — сначала по паре, индекс — запасной.
- Тесты: `packages/animastor-web-player/test/playbackQueueV5.test.ts`, `playbackPlaceholderFallback.test.ts`
  (страница: удержание / шторы), `mediaCache.test.ts`.

### Подсказка и бейдж «Не сгенерировано» (web 0.2.1, android 0.4.1 (28), 2026-12-09)

Что показывает сцена поверх картинки и строка статуса. Решение — чистая функция web
`packages/animastor-web-player/src/playOverlay.ts` ↔ android `ui/PlayOverlay.kt`; вход — **только** число
играемых элементов очереди (`playable` из `GET /playback-queue`) и флаги движка «текущий элемент / юнит не
сгенерирован» (`missingIuPosition` — переход на элемент вне играемой очереди; `iuMissing` — у юнита нет картинки).
Своей логики готовности у клиента нет.

| Состояние | Центр сцены | Бейдж «Не сгенерировано» | Строка статуса |
|---|---|---|---|
| Книга не открыта | `play_placeholder` | нет | `empty_state` |
| Книга открыта, **играемых 0** (фаза IDLE) — в т. ч. после перехода из навигатора на несгенерированный элемент | `play_placeholder_no_generation` («Начните генерацию… «Генератор»») | **нет** | `iu_not_generated` — один раз, не текст подсказки |
| Играемые есть, текущий элемент / юнит не сгенерирован | подсказка фазы (в IDLE `play_generate_hint`, иначе нет) | **вверху сцены**, по центру по горизонтали | текст фазы (`play_ready`, `play_playing`, …) |
| Играемые есть, всё сгенерировано | как раньше | нет | текст фазы |
| Ошибка | как выше | как выше | `Error: <сообщение>` |

Разметка: web — `.play-media > .play-placeholder` (по центру) и `.play-media > .play-iu-missing.play-iu-missing--top`
(`top: 0.75rem`, `left/right: 0`, бейдж по центру строки; стиль — `frontends/app/src/styles/base.css`); статус —
`.play-meta .play-status` (мобильный) или `.play-console__meta .play-status` (десктоп), на экране один из них.
Android — `fragment_play.xml`: `placeholderText` (`layout_gravity="center"`), `iuMissingOverlay`
(`layout_gravity="top|center_horizontal"`, `layout_marginTop="12dp"`), `statusText`.
Тесты: web `test/playOverlay.test.tsx` (решение + разметка PlayPage, мобильный и десктоп), android `PlayOverlayTest`.

С 10.12 (web 0.3.0, android 0.5.0) вход — число **показываемых** элементов (`ready` + `preview`, а не `playable`):
строка «играемых 0» таблицы выше значит «нет ни ready, ни preview». Сразу после разбора книги все элементы —
черновики, подсказки «Начните генерацию…» нет — книга играется черновиком.

### Черновой просмотр (web 0.3.0, android 0.5.0 (29), 2026-12-10)

Решения 21 (поправка 10.12) и 23 — `architecture/VBOOK_FORMAT_V5.md`; поля — `VBOOK_V5_API.md` §4.1
(`mode`, `preview_duration_sec`, `preview_text`, счётчик `preview`). Паритет — `architecture/ANDROID_WEB_PARITY.md`,
решение 2026-12-10.

- **Очередь.** `queueRefs` берёт элементы с `mode` `ready` или `preview`; `none` пропускается. Ответ сервера без
  `mode` (до `@animastor/player` 0.4.0) — по `playable`. У элемента флаг `preview` (web `SceneRef.preview`,
  android `SceneRef.preview`); длительность черновика — `preview_duration_sec`. Черновик **не запрашивает** аудио и
  видео, даже если сервер прислал URL.
- **Сцена-черновик** — тихий путь (web `playbackStore.handleSilentChunk`, android `PlayFragment.handleSilentChunk`):
  юниты сторибоарда по очереди на их `duration_ms` (пропорционально тексту — та же оценка, что у сервера; сумма ≈
  `preview_duration_sec`), субтитры юнита, картинка юнита или бейдж «Не сгенерировано» на юните без картинки;
  после последнего юнита — следующий элемент. Пауза останавливает таймер.
- **Страница-черновик** — шторы и `preview_text` крупно по центру на `preview_duration_sec` (не субтитр: web
  `pageText` → `.play-page-text`, android `pageText` в `fragment_play.xml`), затем следующий элемент.
- **Метка «Черновик»** (`play_draft`) — мелко сверху слева (web `.play-draft`, android `draftLabel`), пока текущий
  элемент — черновик и фаза не IDLE (`playOverlay(...).draft`). Не закрывает субтитры (низ) и бейдж (верх по центру).
- **Позиция, перемотка.** На тихом элементе таймлайн — юниты по их `duration_ms`: внешний переход на юнит (по
  `unit_id`) начинает с него, позиционированно и на паузе (как у аудио); восстановленная позиция (мс) → юнит
  `silentUnitAt`; сохраняемая позиция тихого элемента — начало текущего юнита (`silentUnitStartMs`). Пара
  `chapterId` / `sceneId` и индекс — как раньше. У web-плеера нет полосы перемотки по времени (только полоса
  загрузки) — шаг перемотки на черновике тот же, что на готовой сцене: юнит.
- **Не меняется:** навигатор и генератор (готовность — `playable` / `state`), прогресс, экспорт, склейка книги,
  «Сохранить видео».
- Тесты: web `test/playbackPreview.test.ts` (очередь ready/preview/none, сцена — таймер, субтитры, переход;
  страница; книга сразу после разбора; пауза; позиция), `test/playOverlay.test.tsx`; android `PlayerPreviewTest`,
  `PlayOverlayTest`.


## Problem

After GPU generation completes, the book content is updated, but the player remains in the old state. If the player is simply restarted (`preparePlayback` → `SCENE_READY`), the user loses position, current phase (paused is reset), and the UI glitches.

## Solution: Soft Refresh

Concept: **"Generation does not control the player. Generation updates the content."**

After generation completes, a full player reset is not triggered. Instead:

1. `GenerateViewModel` emits `PlaybackPreparation` with flag `softRefresh = true`
2. `MainActivity` calls `PlaybackViewModel.refreshContent()` instead of `preparePlayback()`
3. Player remains in current phase (PAUSED → PAUSED, PLAYING → PLAYING)
4. Flag `needsContentRefresh = true` is set
5. On next Play press — refetch fresh content for the current scene

## Architecture

```
GenerateViewModel.onGenerationComplete()
  │
  ├─ loadCoverBitmap(coverId)         ← with retry (5 attempts, ~17s backoff)
  │
  └─ _playbackPrepared.tryEmit(
       PlaybackPreparation(
         bookId, buildId, chunkIds, positions,
         coverImage = cover,            ← cover for fallback background
         softRefresh = true             ← SOFT REFRESH FLAG
       )
     )
       │
       ▼
MainActivity.setupPlaybackCoordination()
  │
  ├─ softRefresh == true
  │   └─ playbackViewModel.refreshContent(...)
  │       ├─ clears preloadCache
  │       ├─ updates chunkQueue, buildId, positions
  │       ├─ _repository.clearCache()   ← unconditionally (buildId changes)
  │       │
  │       ├─ PAUSED / PLAYING:
  │       │   ├─ needsContentRefresh = true
  │       │   └─ return (phase unchanged)
  │       │
  │       └─ IDLE / SCENE_READY:
  │           └─ full reset (same as preparePlayback)
  │
  └─ setCoverImage(cover)              ← always, if cover != null
```

## Mechanisms

### 1. `needsContentRefresh`

Flag in `PlaybackViewModel`. Set by `refreshContent()` when the player was in PAUSED or PLAYING.

On next `resumePlayback()` (Play press):
- Flag is cleared (`needsContentRefresh = false`)
- Instead of simple `PLAYING`, a coroutine is launched:
  - `_uiState.update { phase = DOWNLOADING }`
  - `playNext()` → `fetchSceneData(id)` → refetch audio/images
  - `emitChunk()` → PLAYING with fresh content

```kotlin
fun resumePlayback() {
    if (needsContentRefresh) {
        needsContentRefresh = false
        viewModelScope.launch {
            _uiState.update { it.copy(phase = PlayerPhase.DOWNLOADING) }
            playNext()
        }
        return
    }
    _uiState.update { it.copy(phase = PlayerPhase.PLAYING) }
}
```

### 2. Player cleanup in PlayFragment

When `needsContentRefresh == true`, the fragment releases old players BEFORE refetching:

```kotlin
if (playbackViewModel.needsContentRefresh) {
    currentPlayer?.release()    // ← old MediaPlayer with placeholder
    nextPlayer?.release()
    videoPlayer?.release()
    currentPlayer = null
    isPaused = false
    playbackViewModel.resumePlayback()  // ← refetch new audio
    return
}
```

Without this, the old `MediaPlayer` would start playing immediately (`currentPlayer?.start()`), and new audio would attach as `nextPlayer` — the user would hear the old placeholder.

### 3. Cover as fallback background

> В v5 заменяется — см. `architecture/VBOOK_FORMAT_V5.md` §5.1 (обложка — страница: первый элемент порядка воспроизведения и фон до старта; нет обложки — шторы).

After generation, `onGenerationComplete()` loads the cover via `loadCoverBitmap()` with retry:

```kotlin
var cover: Bitmap? = null
if (coverId != null && imageEnabled) {
    cover = loadCoverBitmap(coverId)
    if (cover == null) {
        for (retry in 1..5) {  // ~17s total backoff
            delay((1000L shl minOf(retry, 3)).coerceAtMost(5000))
            cover = loadCoverBitmap(coverId)
            if (cover != null) break
        }
    }
}
```

`MainActivity` always calls `setCoverImage(cover)` if `cover != null`. In PlayFragment state collector:

```kotlin
if (state.coverImage != null) {
    b.curtainsImage.visibility = View.GONE
    b.coverImage.setImageBitmap(state.coverImage)
    b.coverImage.visibility = View.VISIBLE
    hasDisplayedCover = true
}
```

After the cover is set, theater curtains (`curtainsImage`) are never shown again for this book.

### 4. buildId and cache invalidation

`buildId` — backend content version identifier. Used in cache keys:

```
cacheKey = "audio_${id}_${buildId}"
diskKey  = "${buildId}_$id"
```

After regeneration, `startGeneration()` saves the new `build_id` from the `/regenerate` response:

```kotlin
if (res.build_id != null) {
    persistBuildId(res.build_id)  // ← buildId updated
}
```

Changing `buildId` invalidates old cache keys — `getChunkAudio()` gets a cache miss and loads fresh data from the backend.

Additionally, `refreshContent()` always calls `_repository.clearCache()` as a safeguard.

### 5. Cache cleanup

| Location | When | What is cleaned |
|-----|-------|-----------|
| `startGeneration()` | Generation start | `_repository.clearCache()` |
| `refreshContent()` | Generation completion | `_repository.clearCache()` (unconditionally) |
| `preparePlayback()` | New book / buildId change | `_repository.clearCache()` (conditionally, on buildId change) |

## Scenarios

### Scenario A: User paused → generation → Play

1. Player PAUSED on scene 5
2. Generation started (Audio + Image)
3. Generation completes → `onGenerationComplete()`
4. `refreshContent()`:
   - Clears cache
   - Updates `chunkQueue`, `buildId`
   - `needsContentRefresh = true`
   - Phase remains **PAUSED**
5. `setCoverImage(cover)` → UI updates cover, curtains removed
6. User presses Play
7. `resumePlayback()` → `needsContentRefresh == true`
   - Fragment releases old MediaPlayer
   - `playNext()` → DOWNLOADING → `fetchSceneData(5)` → fresh audio
   - `emitChunk()` → PLAYING → new MediaPlayer plays scene 5
8. **Result:** position preserved, cover in place, new audio playing

### Scenario B: User playing → generation → current scene ends

1. Player PLAYING on scene 5
2. Generation completes → `refreshContent()`
3. `needsContentRefresh = true`, phase remains **PLAYING**
4. Current MediaPlayer finishes playing scene 5 (old audio)
5. `onAudioCompleted()` → `playNext(6)` → `fetchSceneData(6)` → fresh audio for scene 6
6. Scene 6 plays with new content
7. **Result:** current scene finishes playing, next scenes have fresh content

### Scenario C: New book (no generation)

1. `generateFromFile()` / `loadBookFromFile()`
2. `softRefresh = false` (default)
3. `MainActivity` calls `preparePlayback()`:
   - `chunkQueue.clear()`, `currentIndex = 0`
   - `_uiState.update { phase = SCENE_READY }`
   - If buildId changed → `_repository.clearCache()`
4. `setCoverImage(cover)` → cover, curtains removed
5. **Result:** full reset, player ready for playback

## Removed/dead mechanisms

- **`coverUpdated` channel** — was declared in `GenerateViewModel` but `_coverUpdated.tryEmit()` was never called. Removed. Cover is now delivered exclusively through `PlaybackPreparation.coverImage`.
