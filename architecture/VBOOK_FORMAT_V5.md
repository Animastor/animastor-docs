# VBook v5 — страницы, настоящие главы и сцены (ADR)

Статус: **решение принято 2026-12-06; шаг 0 сделан; шаг 1 влит в `main` backend 2026-12-07 (отдельный релиз); шаг 2 — сделан на ветке `feat/vbook-v5` (2026-12-07, не влит: шаги 2–5 — один релиз, §10.1); 3–7 не начаты.**
Основа: разведка `reports/2026-12-06/cover-typography-recon.md` (HEAD: backend 963b606, web ff16de3, android ee45f04,
docs 2f1eed1). Решения владельца — §1. Предыдущий формат — [`VBOOK_FORMAT_V4.md`](VBOOK_FORMAT_V4.md).

Пути в тексте — относительно `animastor-backend`, сверены с `main` (963b606): `create.js` =
`packages/animastor-vbook-runtime/src/lazy-book/create.js` (в `backend/src/book/lazy-book/create.js` только
реэкспорт), `segments.js` = `backend/src/audio/segments.js`, `pipeline-steps.js` =
`backend/src/services/agent/pipeline-steps.js`, `voice-references.js` = `backend/src/audio/voice-references.js`,
`video_action_reconciliation.md` = `backend/ai/rules/video_action_reconciliation.md`.

## 1. Решения владельца (6.12)

1. Главы — только настоящие разделы текста. Сцены — только сцены текста, нумерация с 1.
2. Типографика (обложка, титул главы, титул части) — отдельная сущность «страница» (page). Она не глава и не сцена.
3. Страница — статичная картинка в сторибоарде. На GPU-видео её не отправляют: клип = картинка, которая держится, пока диктор её читает (или длительность по умолчанию). Клип собирается при склейке через ffmpeg.
4. Титул главы и обложку диктор читает вслух (главный продукт — аудиоспектакль).
5. Титул части входит в v5 сразу.
6. Номер главы — как в книге («Глава III», «Глава первая»); для порядка — отдельный ключ.
7. Пролог, эпилог, предисловие и прочие служебные разделы не нумеруются никогда.
8. Текст без структуры (`body`) — глава без подписи и без титула.
9. Ассистент правит страницы по id страницы.
10. Мёртвый и переходный код (§9) удаляется в рамках v5. `has_prologue` / `has_epilogue` удаляются.
11. Удвоение короткого текста для TTS остаётся, пока нет проверенной замены (§6.3): Qwen TTS на короткой фразе дописывает звуковой мусор. Это общий механизм коротких реплик, а не особенность страниц.
12. Совместимости с v4 нет, миграций нет: все книги перегенерируются (как при v4).
13. Страница без озвучки держится **5 с** — одна глобальная настройка; в настройки книги вынести, только если появится запрос.
14. Порядок «автор / название» в озвучке обложки — как принято в аудиокнигах на языке книги (§4.4). Текст для голоса собирает код (шаблон), человек может его поправить.
15. Плеер: картинка обложки — фон до старта; нет обложки или её картинки — театральные шторы (как сейчас). Первые кадры сцен как запасной фон не используются.
16. Будущее (не в v5): анимированная страница. Развилка «статика через ffmpeg / анимация через GPU» — по явному полю `video.action` страницы (§4.1), не по сравнению промптов. В v5 поле зарезервировано, все страницы статичные.
17. **(7.12)** Эпиграф части — отдельная страница `kind: "epigraph"`: текст между строкой части (и её названием) и первой главой части, дословно. Стоит после титула части, диктор читает её целиком. В части — поле `epigraph_page` (страница или `null`). Эпиграфы глав в v5 не выделяются — остаются текстом сцены.

## 2. Понятия

| Сущность | Что это | Где живёт |
|---|---|---|
| Книга | метаданные, обложка, части, порядок глав | `book.json` |
| Часть | группа глав («Часть первая»), может иметь страницу-титул | `book.json` → `structure.parts[]` |
| Глава | раздел текста: `prologue`, `chapter`, `epilogue`, `introduction`, `preface`, `afterword`, `appendix`, `body` | `chapters/<chapter_id>.json` |
| Сцена | кусок текста главы с юнитами | `chapter.scenes[]` |
| Страница | типографская картинка + необязательная озвучка | `book.cover`, `part.title_page`, `part.epigraph_page`, `chapter.title_page` |
| Порядок воспроизведения | единый список «страница / сцена» | вычисляется сервером (§5), не хранится |

## 3. Раскладка архива

```
manifest.json            vbook_version: 5
book.json                cover (страница), structure.parts[], structure.chapters_order
bible.json, locations.json, behaviour.json, characters/ — без изменений относительно v4
chapters/ch-XXXXXXXX.json   только настоящие главы
source.txt
```

Главы обложки нет. В `chapters_order` — только настоящие главы.

## 4. Схемы

### 4.1 Страница

```json
{
  "page_id": "pg-1a2b3c4d",
  "kind": "chapter_title",
  "text": "Глава первая\nЗемля",
  "audio": { "voice": "narrator", "text": "Глава первая. Земля." },
  "style": "soviet_book_page",
  "image": { "prompt": "…" },
  "hold_seconds": null,
  "source_start": 1200, "source_end": 1219
}
```

| Поле | Обяз. | Смысл |
|---|---|---|
| `page_id` | да | `pg-` + 8 hex; без `_` (грамматика assetId, §6.1) |
| `kind` | да | `cover` \| `part_title` \| `epigraph` \| `chapter_title`. Неизвестный `kind` сохраняется при чтении и записи (будущие: `dedication`, `credits`) |
| `text` | да | текст на картинке |
| `audio` | нет | `null` — страница без озвучки. `audio.text` может отличаться от `text` (у обложки — §4.4) |
| `style` | да | типографский стиль (`soviet_book_page`, …); у сцен такие стили запрещены |
| `image.prompt` | да | собирается `buildTypographyPagePrompt` (текст дословно) |
| `video.action` | нет | **зарезервировано** (решение 16). Нет поля или пусто → статичная страница (ffmpeg). В v5 импорт и редактор его не создают; если пришло в файле — сохраняется, валидатор даёт предупреждение «анимация страниц пока не поддерживается», генерация всё равно статичная |
| `hold_seconds` | нет | длительность без аудио; `null` → глобальная настройка `page_hold_seconds` = **5** |
| `source_start/end` | нет | смещения строки заголовка в `source.txt` |

Почему явное поле, а не «совпадает ли промпт видео с промптом картинки»: сравнение хрупкое — правка промпта картинки молча переключила бы страницу на GPU (или обратно), а «совпадение» строк зависит от пробелов и пунктуации. Явное поле видно человеку и ассистенту и не тратит GPU случайно.

### 4.2 Глава

```json
{
  "chapter_id": "ch-…",
  "type": "chapter",
  "segment_index": 3,
  "number_text": "первая",
  "label": "Глава",
  "title": "Земля",
  "header_line": "Глава первая. Земля",
  "part_id": "pt-…",
  "title_page": { "...": "страница kind=chapter_title" },
  "scenes": []
}
```

- `segment_index` (бывший `chapter_index`) — индекс сегмента структуры. Нужен только bootstrap-окнам; у глав, созданных в редакторе, его нет. **Порядок глав задаёт только `chapters_order`.** Bootstrap вставляет новую главу после последней главы с меньшим `segment_index`, а не пересортировывает список.
- `number_text`, `label`, `title`, `header_line` — как в книге (из детектора). Перевода через словарь (`SEGMENT_LABELS`) нет.
- `body` остаётся `body`: без подписи, без `title_page`.
- `chapter.intro`, сцена `chapter_intro`, юнит `typography` в сценах — удаляются.

### 4.3 Часть

`book.json.structure.parts[] = { part_id: "pt-…", label, number_text, title, header_line, title_page, epigraph_page }`; глава ссылается на часть через `part_id`. Страницы части стоят перед первой главой части: сначала `title_page`, затем `epigraph_page`.

Эпиграф части (решение 17): страница `kind: "epigraph"`, `text` — дословно текст `source.txt` между концом строки части (и строки её названия) и началом первой главы части; `audio.text` = `text` (диктор читает целиком). Пустой диапазон или одни пробелы → `epigraph_page: null`. Диапазон отдаёт детектор: `parts[].epigraph = { start_offset, end_offset } | null`. Эпиграф главы (текст под заголовком главы) в v5 не выделяется — остаётся текстом первой сцены.

### 4.4 Обложка

`book.json.cover` — страница `kind: "cover"`. Создаётся импортом, только если детектор нашёл название. Без названия обложки нет; в редакторе есть действие «Добавить обложку» (человек вводит название и автора).

Тексты страниц собирает код из найденных детектором полей (LLM их не пишет), поэтому порядок задаётся шаблоном:

- `text` (картинка): название крупно, автор — как на обложках этого языка.
- `audio.text` (голос) — по языку книги:
  - `en`: «{Title}, written by {Author}.» — так требуют вступительные титры аудиокниг на Audible/ACX (название, затем автор, затем чтец).
  - `ru`: «{Автор}. «{Название}».» — так обычно начинаются русские аудиокниги.
  - прочие языки: как `en`, пока нет своего шаблона.
- Чтеца («narrated by», «Читает…») не озвучиваем: голос синтетический.
- После создания оба текста — обычные поля страницы: человек или ассистент могут их переписать.

## 5. Порядок воспроизведения и подписи (сервер, `vbook-runtime`)

`collectPlaybackOrder(book)` — один список для плеера, склейки mp3/mp4, чанков, `from_current_scene`, экспорта и фронтов:

```
cover → для каждой главы по chapters_order: [part.title_page → part.epigraph_page, если глава первая в части] → chapter.title_page → scenes
```

Элемент: `{ kind: "page"|"scene", page_id|scene_id, chapter_id, gen_chapter_id, gen_scene_id, label }`. `collectScenes` возвращает только сцены; `collectPages` — только страницы.

Подписи считает один серверный хелпер `labels` (backend, ассистент, `progress-adapter`, `GET /book`), с i18n ru/en:

- `chapter`: `«{label} {number_text}»`, плюс `« — {title}»`, если есть название. Если `number_text` повторяется в разных частях — префикс части: «Часть 2 · Глава 1».
- `prologue`, `epilogue` и прочие служебные: `label` из книги («Пролог»), без номера.
- `body`: подписи нет.
- Сцены: «Сцена N», N = 1..M по `scenes[]`.
- Страницы: «Обложка», «Титул: Глава первая», «Титул: Часть первая», «Эпиграф: Часть первая».

Фронты подписи не собирают и номера по индексу массива не подставляют. `scene_list`, `is_special`, `display_number`, `display_index` заменяются на `playback_order[]` и готовые `label`.

### 5.1 Плеер

- Обложка — первый элемент порядка воспроизведения: играется, как любая страница (картинка на длительность озвучки).
- Фон до старта: картинка обложки, если она есть; иначе театральные шторы (как сейчас). Если обложки в книге нет, порядок начинается с первого титула или первой сцены, фон — шторы.
- Страница без готовой картинки в плеере показывается шторами на свою длительность (озвучка играет).

## 6. Генерация страниц

### 6.1 Хранение — вариант 1 разведки (псевдоглава)

Страница участвует в генерации как пара `chapter_id = "_pages"`, `scene_id = <page_id>`, по образцу `_voices` у референсов голосов (`voice-references.js:57`, константа `VOICES_CHAPTER`). Таблицы (`gen_jobs`, `scene_assets`, `image_units`), имена файлов, ключи Redis и плеерные роуты `/scene/:ch/:sc/…` работают без изменений. **Пакет `@animastor/orchestration` не меняется.** Проверить в шаге 3: assetId с `_pages` разбирается `@animastor/contracts` (`packages/animastor-contracts/src/job-protocol-v2.js`) так же, как с `_voices`.

Порты (`audio-ports`, `image-ports`) добавляют страницы в план. `inScope`: скоуп «книга» — все страницы; «глава» — её `title_page` и страницы части (титул и эпиграф), если глава первая в части; «с текущей позиции» — по порядку воспроизведения. Прогресс показывает страницы по `label`, а не как `_pages/pg-…`.

### 6.2 Слои

| Слой | Страница |
|---|---|
| Картинка | `iu_image`, ветка типографики `prompt-builder.js` (без профилей, паспортов, окружения) |
| Аудио | если `audio` не `null`: голос narrator, тот же путь коротких реплик (§6.3), `audio_merge` → mp3 страницы |
| Видео | **GPU нет.** При склейке (`video-merge`, экспорт «Сохранить видео») клип = png + длительность mp3 страницы, иначе `hold_seconds` / `page_hold_seconds` (5 с); ffmpeg локально. Будущее: страница с `video.action` → GPU (`video_group` в `video-ports`, так как пара `_pages`/`page_id` уже годится для хранения); не в v5 |
| Плеер | показывает png страницы на ту же длительность (§5.1) |

Страница без картинки при склейке получает чёрный кадр той же длительности, а не выпадает. Так же — сцена без видео (баг разведки §B.4: видео сейчас уезжает от звука). Пропуск логируется.

### 6.3 Короткий текст TTS

Удвоение + обрезка (`padShortText` / `trimPaddedSceneAudio`) остаётся, но включается по длине текста, а не по типу сцены: оно нужно и страницам, и коротким репликам. Отдельная разведка после v5: можно ли обойтись без удвоения (ограничение длины генерации по тексту, обрезка хвоста по VAD/Whisper на аудио-инстансе). До проверки механизм не трогаем.

### 6.4 Инвалидация

`text`, `style`, `image.prompt` → картинка страницы dirty. `audio.text`, `audio.voice` → аудио dirty. Длительность клипа берётся при склейке, отдельной инвалидации не нужно.

## 7. Детектор структуры (шаг 1, отдельно от формата)

- Починить: глава сразу после «Часть …» теряется (детерминированный путь); имя части обрезается до «первая».
- Отдавать `number_text` (как в книге), `label`, `title`, `header_line`, позицию частей (с какой главы начинается).
- Не превращать `body` / `poem` в `chapter`.
- `ai-merge`: не перенумеровывать; порядок — по позиции в тексте.
- `ai/rules/structure.md` и пользовательский промпт — по этим полям.

## 8. Ассистент и редактор

- Ассистент адресует страницы по id: `/pages/<page_id>/<поле>`; редактируемые поля — `text`, `audio.text`, `style`, `image.prompt`, `hold_seconds`. Пути сцен (`/chapters/<i>/scenes/<j>`) после удаления обложки и титулов сдвинутся — правило в промпте переписать.
- Редактор: страница правится отдельной панелью (текст, текст для голоса, стиль, промпт). Действие «Добавить обложку» для книги без неё (§4.4). Добавление главы в редакторе пишет только `chapters_order`.

## 9. Удаляется

`createChapterIntroScene`, `createCoverChapter`/`saveCoverChapter`, миграция `chapter_intro → chapter.intro`, `chapter.intro`, сцена `chapter_intro`, юниты `typography` в сценах и ветки для них (`create.js:766`, `pipeline-steps.js:909`, `segments.js:215`, `video_action_reconciliation.md:40`), F7 в `editor-routes.cjs`, `is_special`/`display_*`, путь lazy-parse целиком (`parse.js`, `txt-importer lazyParse*`, `parse-routes.cjs`, android `lazyParse*`), фолбэки `chapter_id ?? chapter`, `GET /chunks`, `cover_iu_*`, `GET /book/:id/cover`, `cancel-worker type:'cover'`, строки прогресса `type:'cover'` на фронтах, `chapter_intro_style`, `has_prologue`/`has_epilogue`, `ai-service.refineDraft` + `ai/examples/**`, fallback-обход глав в `sceneRefs()` на фронтах.

## 10. Шаги

| # | Что | Где | Объём |
|---|---|---|---|
| 0 | Этот ADR → `animastor-docs/architecture/VBOOK_FORMAT_V5.md`; пометки в `TXT_IMPORT_STRUCTURE_V2.md`, `ORCHESTRATION_V2.md` §9, `BOOTSTRAP_IDEMPOTENCY.md`, `DONT_DO.md`, `05-frontend/PLAYER_STATE.md` | docs | S |
| 1 | Детектор структуры (§7) | `@animastor/ai-analysis`, `ai/rules/structure.md` | M, релиз отдельно |
| 2 | Ядро v5: схема, валидатор, страницы, части, `segment_index`, `collectPlaybackOrder`/`collectPages`, хелпер `labels`, шаблоны озвучки обложки, удаление (§9, часть runtime) | `@animastor/vbook-runtime` мажор | L |
| 3 | Генерация страниц (§6), склейка без выпадений, ffmpeg-клип страницы | backend, проверка `@animastor/contracts` | M |
| 4 | `GET /book` (`playback_order`, `label`), `progress-adapter`, ассистент, «Добавить обложку», удаление мёртвых роутов | backend, `@animastor/editor`, `@animastor/assistant` | M |
| 5 | Web + Android: подписи с сервера, страницы в плеере (§5.1), навигаторе, генераторе и редакторе, удаление мёртвого | web, android | M/L каждый |
| 6 | Промпты (`scenes.md`, ассистент) | backend | S |
| 7 | Перегенерация книг | — | — |
| позже | Анимированные страницы: `video.action` → GPU (решение 16) | backend, фронты | после v5 |

Шаги 2–5 — один общий релиз backend + web + APK. Шаги 1 и 6 можно выпустить раньше. Тесты: добавить проверку подписей и `playback_order` в `GET /book` (сейчас их нет, поэтому баги нумерации не ловились).

### 10.1 Шаг 2 — как сделано (ветка `feat/vbook-v5` backend, 2026-12-07)

Ветка долгая, в `main` не вливается до общего релиза шагов 2–5. Пакеты: `@animastor/vbook-runtime` **0.10.0**,
`@animastor/ai-analysis` 0.5.0, `@animastor/parser` 0.1.3 (не опубликованы; backend на ветке берёт их `file:`).

**Версия runtime — 0.10.0, не 1.0.0.** На 0.x минорная версия и есть ломающая: `^0.9.0` / `^0.5.0` её не подхватят;
1.0.0 обещала бы стабильный API, а API v5 ещё меняется в шагах 3–4. Одна копия пакета у backend — через
`overrides` (`"@animastor/vbook-runtime": "$@animastor/vbook-runtime"`), editor/player/ai-analysis получают ту же 0.10.0.

Имена и форма — как в §4–§5; ниже то, что уточнено или отличается, с причиной.

| Где | Как сделано | Почему |
|---|---|---|
| Схемы | `schemas/vbook-bundle-5.schema.json` + `schemas/vbook-page-5.schema.json` (`$id …/vbook-page-5.schema.json`); `vbook-bundle-4` удалена | страница — общий `$ref` для обложки, частей и глав |
| Валидатор | `validateBundleObject` / `validateBundleFile` возвращают новое поле `warnings` (неизвестный `kind`, непустой `video.action`); уникальность `part_id` — только валидатор (как уникальность героев); `validateBundleFile('book.json')` проверяет обложку и части | §4.1: «сохраняется, валидатор даёт предупреждение» — ошибкой это быть не может |
| Отказ v4-полей | валидатор и схема отвергают `chapter.chapter_index`, `chapter.intro`, тип главы `cover`, сцены `chapter_intro`/`cover`, юниты `typography` | книга v4 с ними не должна молча пройти как v5 |
| Часть | `structure.parts[]` = поля §4.3 **+ `first_segment_index`, `start_offset`** (из детектора) | bootstrap по ним находит часть сегмента (`chapter.part_id`) и не пересчитывает границы |
| Глава | `type`: `poem` → `body`, неизвестный → `chapter`; поле `chapter_title` **не пишется** (только `title`) | один источник названия; editor пока пишет `chapter_title` у новой главы — шаг 4 |
| Окна bootstrap | опция `segmentIndex` (была `chapterIndex`), `window_data.segment_index`; `DuplicateSegmentIndexError` (`duplicate_segment_index`), `findChapterBySegmentIndex`, `assertUniqueSegmentIndex`, `insertIntoChaptersOrder` | §4.2 |
| Обложка | `pages.coverAudioText(title, author, lang)`: ru «Автор. «Название».», остальные «Title, written by Author.»; без автора — только название (ru в «»); `text` = «Название\n\nАвтор» | §4.4 |
| Промпты страниц | `pages.buildTypographyPagePrompt` + основа по `kind`: титул главы — прежняя «title page typography» (картинка как в v4), обложка «book cover typography», часть «part title page typography», эпиграф «epigraph page typography, short quotation set in italics» | титулы глав не меняются визуально |
| Титул главы | нет второй строки, если название = голый номер («Глава 1\n1», import_1786345731767); без `label` с номером — только номер («III») | прежняя защита v4 перенесена; §5 |
| `collectPages` | `[{ page, owner: { kind: 'book'\|'part'\|'chapter', id } }]` | редактору и генерации нужен владелец страницы |
| `collectPlaybackOrder(book, { lang })` | элемент страницы несёт ещё `page_kind`; у обложки `chapter_id: null` (страница книги, не главы); `gen_chapter_id: '_pages'`, `gen_scene_id` = `page_id` | плееру/навигатору не нужно искать страницу ради её вида |
| `labels` | `chapterLabels(book, lang)` → Map `chapter_id` → подпись (`body` → null); `sceneLabel(n)`; `pageLabel(page, owner, lang)`. Глава без слов из книги → имя типа («Глава», «Эпилог»); префикс части — только когда одинаковая подпись главы встречается в разных частях | §5 |
| Экспорт пакета | `./pages`, `./labels`; удалён `./lazy-book/parse` | §9 |
| Детектор (шаг 2 в ai-analysis) | `parts[].epigraph = {start_offset,end_offset}\|null` в детерминированном пути и `ai-merge`; отдельная строка названия части («ЧАСТЬ ПЕРВАЯ» + «ДОРОГА») не попадает в эпиграф; новая группа ключевых слов `preface` (предисловие/preface/préface/vorwort/przedmowa — убраны из introduction/prologue); типы `preface`/`introduction`/`afterword`/`appendix` не отбрасываются | решение 17; §2 |
| backend | удалены `POST /book/:id/lazy-parse`, `/lazy-parse-to`, `routes/book/parse-routes.cjs`, `txt-importer.lazyParse*`, `text-utils.stripStructureFromText`; `GET /source` и `POST /snapshot` — в `routes/book/source-routes.cjs`; bootstrap не пишет `has_prologue`/`has_epilogue`/сырые `parts`; сводка глав импорта/bootstrap отдаёт `title`/`segment_index` (окончательная форма — шаг 4) | §9 |
| editor (не опубликован) | `POST /book/blank` пишет `vbook_version` = `SUPPORTED_VBOOK_VERSION` установленного runtime, не литерал 4 | иначе пустая книга рождается нечитаемой |

Не сделано в шаге 2 (места помечены `// v5 step 3|4`): генерация страниц, аудио/картинки/склейка без
`chapter_intro`/`typography` (шаг 3); `GET /book` (`scene_list` = `[]`, пока нет `playback_order`), `GET /book/:id/cover`,
`progress-adapter`, ассистент, player, `ai/examples` + `refineDraft` (шаг 4). Список и таблица падений тестов —
`reports/2026-12-07/v5-step2.md` §5, §7.

## 11. Открыто

- Короткий текст TTS — отдельная разведка после v5 (§6.3).
