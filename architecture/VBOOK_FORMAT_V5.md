# VBook v5 — страницы, настоящие главы и сцены (ADR)

Статус: **решение принято 2026-12-06; шаг 0 сделан; шаг 1 влит в `main` backend 2026-12-07 (отдельный релиз); шаг 2 — сделан на ветке `feat/vbook-v5` (2026-12-07, не влит: шаги 2–5 — один релиз, §10.1); шаг 3 — сделан на ветке `feat/vbook-v5` (2026-12-07, §10.2); шаг 4 — сделан на ветке `feat/vbook-v5` (2026-12-07, §10.3, доделан в 4b — §10.4, 4c — §10.5); шаг 5 — web и android на ветках `feat/vbook-v5` (2026-12-08); шаг 6 — промпты и примеры (2026-12-09, §10.6); релиз шагов 2–6 — общий (backend + web + APK 0.4.0); шаг 7 — перегенерация книг после релиза. Контракт для фронтов — [`05-frontend/VBOOK_V5_API.md`](../05-frontend/VBOOK_V5_API.md).**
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
18. **(7.12)** `audio.text` страницы — текст для голоса, не копия картинки: отступы, переводы строк и повторные пробелы сворачиваются; строки соединяются пробелом, а если у строки нет конечного знака препинания — точкой (эпиграф «Не всё то золото, что блестит.\n      Пословица» → «Не всё то золото, что блестит. Пословица.»). `text` (картинка) остаётся дословным.
19. **(7.12)** Строка целиком заглавными в `audio.text` переводится в обычный регистр (начало предложения — с заглавной): «ЧАСТЬ ПЕРВАЯ\nДОРОГА» → «Часть первая. Дорога.». Картинка (`text`) и подпись (`label`) — как в книге. Строки со смешанным регистром не трогаются. Римские цифры сохраняются: «ГЛАВА III» → «Глава III». Имя автора на обложке — каждое слово с заглавной («ЛЕВ ТОЛСТОЙ» → «Лев Толстой»).
20. **(7.12, шаг 4c)** **Готовность одна на всю систему.** Элемент (сцена или страница `_pages`/`page_id`) готов на
    слое ⇔ оркестрация v2 приняла результат (`scene_assets` текущего build, `status=ready`) **и** хэш строки равен хэшу
    текущего содержимого (тот же, что считает планировщик v2) **и** файл есть на диске. Состояния: `ready`, `stale`
    (принят для старого содержимого или файл без приёма), `pending`, `missing` (принят, файла нет), `none` (слоя у
    элемента нет: страница без озвучки, видео страницы). Состояние `placeholder` (тишина-заглушка) удалено решением 23
    (10.12): оставшийся от старых сборок файл-заглушка или строка `status='placeholder'` читаются как `stale` /
    `pending` с причиной `legacy_placeholder` — **никогда** не готово.
    Одна функция (`backend/src/services/readiness.js`) отвечает плееру (`/status`, `/playback-queue`,
    `/assets-state`, сторибоард), прогрессу (сверка с `gen_jobs`) и экспорту (таймлайн, сборка аудио/видео книги).
    Хэш не вычисляется (например, голос без референса) → не готово (`stale`, `hash_unavailable`; подтверждено
    владельцем 8.12); PG недоступен → не готово ничего (никогда не ложное «готово»).
21. **(7.12, шаг 4c)** **Плеер пропускает несгенерированное.** Сцена играется ⇔ готово её аудио. Страница: готово аудио —
    играет на его длину; аудио нет (или не готово), но готова картинка — держится `hold_seconds` (5 с по умолчанию,
    решение 13); не готово ничего — пропускается. Очередь плеера строится **только** из `GET /playback-queue`:
    `state`, `playable`, точная `duration_sec`, URL медиа с версией содержимого `?v=`; файлы отдаются по точному
    имени с `ETag` / `Cache-Control`.
    **Поправка (10.12): «готово» и «можно показать» — разные вещи.** Готовность (решение 20) для прогресса, экспорта,
    склейки аудио/видео книги, «Сохранить видео», навигатора и генератора — без изменений; `playable` и счётчик
    `playable` очереди — те же. Плеер **показывает** несгенерированное в режиме черновика: у элемента очереди
    `mode` = `ready` (как раньше) | `preview` | `none` и `preview_duration_sec`:
    - сцена: `ready` ⇔ готово аудио; иначе `preview`, если оценка длительности по тексту (`readiness.estimate()`, та же,
      что у пропорционального сторибоарда) > 0; иначе `none`. Черновик сцены — тишина на таймере клиента (сумма
      `duration_ms` юнитов сторибоарда ≈ `preview_duration_sec`), субтитры и кадры из сторибоарда, «Не сгенерировано»
      на юните без картинки, затем следующий элемент; аудио не запрашивается;
    - страница: `ready` — как раньше (готово аудио или картинка); иначе `preview` с `preview_text` = `page.text` и
      длительностью max(оценка чтения текста, `hold_seconds`); пустой текст → `none`. Черновик страницы — её текст
      крупно по центру поверх штор;
    - метка «Черновик» сверху, не закрывает субтитры; подсказка «Начните генерацию…» — только если в очереди нет ни
      `ready`, ни `preview`. Текстов сцен в очереди нет (сторибоард отдаёт их сам).
22. **(7.12, шаг 4c)** **Кто хранит что.** JSON книги — единственный источник текста, юнитов, порядка и страниц.
    PG `image_units` — только тайминги юнита (по `unit_id`; строка неизвестного юнита игнорируется), сторибоард и
    `/timings` на GET ничего не пишут. Готовность — PG `scene_assets` (пишет только приём v2) + файл. Redis — только
    временное (окно импорта, сигналы отмены, блокировки сборки); записи-чанки `animastor:chunk:*` /
    `animastor:chunks:<book>` и маршруты `/chunk/:id*` удалены. `layer_config` — только в PG (`book_layer_config`):
    `GET /book` отдаёт значение из PG, `book.json` его не хранит и экспорт не пишет; импорт `.vbook` с
    `book.layer_config` заполняет строку PG один раз (повторный импорт её не трогает). Любое сохранение книги
    (редактор, ассистент) идёт одним путём `book-persist`: запись → diff → reconcile → версии сцен → dirty-юниты →
    очистка удалённых сцен/страниц (файлы, PG, Redis). Импорт новой книги и окна bootstrap TXT идут тем же путём.
23. **(10.12)** **Mp3-заглушек тишины больше нет.** Импорт, bootstrap TXT и окна генерации не создают файлов тишины,
    маркеров `.placeholder.json` и строк `scene_assets` со `status='placeholder'`; модуль `placeholder-audio` и
    `audio/silence.js` удалены (тишину для склейки книги делает `audio/generation.js` сам). Оценка длительности по
    тексту — `services/text-duration.js` (сцена без текста → 0, а не 5 с). Состояние готовности `placeholder` и
    счётчик `assets-state.audio_placeholder` удалены. Синтетические строки `stale` с `build_id IS NULL` больше не
    создаются, если у элемента нет строк своего build. Маркер остаётся только как **читатель** старых файлов (такой
    файл — `stale`, не готово); старые заглушки прода чистит `backend/scripts/purge-legacy-placeholders.cjs`
    (dry-run → `--yes`, запускает владелец).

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
  "text_layer": { "font": "pt-serif", "weight": "bold", "italic": false, "size": "auto",
                  "zone": "center", "align": "center", "color": "auto", "effect": "auto" },
  "text_rendering": null,
  "hold_seconds": null,
  "source_start": 1200, "source_end": 1219
}
```

| Поле | Обяз. | Смысл |
|---|---|---|
| `page_id` | да | `pg-` + 8 hex; без `_` (грамматика assetId, §6.1) |
| `kind` | да | `cover` \| `part_title` \| `epigraph` \| `chapter_title`. Неизвестный `kind` сохраняется при чтении и записи (будущие: `dedication`, `credits`) |
| `text` | да | текст на картинке |
| `audio` | нет | `null` — страница без озвучки. `audio.text` может отличаться от `text` (у обложки — §4.4). Правило текста для голоса (решения 18–19): строки соединяются пробелом или точкой, строка капсом — в обычном регистре, римские цифры как есть; `text` — дословно |
| `style` | да | типографский стиль (`soviet_book_page`, …); у сцен такие стили запрещены |
| `image.prompt` | да | промпт **фона** страницы (§6.5): `pageBackgroundPrompt(kind, style, zone)`, без текста страницы. До 18.12.2026 — типографский промпт с текстом (`buildTypographyPagePrompt`); такие промпты читаются как авто |
| `text_layer` | нет | как текст накладывается на фон (§6.5); нет поля или `null` → умолчания вида страницы |
| `text_rendering` | нет | `null` — как велит профиль картинок для языка книги; `"overlay"` / `"model"` — выбор для этой страницы (§6.5) |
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
- Название и автор в `audio.text` проходят правило решений 18–19 (строка капсом → обычный регистр, автор — каждое слово с заглавной); в `text` они как в книге.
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

`GET /book` (шаг 4): `playback_order[]` — элементы выше, у каждого `label`. Подпись внутри модели — поле
**`display_label`** у глав, сцен и страниц (`book.cover`, страницы частей, `chapter.title_page`): у главы `label` —
хранимое поле (слово из книги, «Глава»), и вычисляемая подпись его не затирает. `display_label` и `playback_order`
не хранятся: `PUT /book` их снимает, ассистент их не пишет. Сводки импорта и окна (`chapters_summary`, `chapters[]`)
отдают тот же набор полей главы: `chapter_id`, `title`, `segment_index`, `display_label`. Подписи в прогрессе
генерации (`labels.chapter_label` / `scene_label`, `scenes[].label`) — из того же хелпера, на языке книги.

### 5.1 Плеер

- Обложка — первый элемент порядка воспроизведения: играется, как любая страница (картинка на длительность озвучки).
- Фон до старта: картинка обложки, если она есть; иначе театральные шторы (как сейчас). Если обложки в книге нет, порядок начинается с первого титула или первой сцены, фон — шторы.
- Страница без готовой картинки в плеере показывается шторами на свою длительность (озвучка играет).

Шаг 4c (решение 21): страница без готовой картинки и без готового аудио **пропускается**; без аудио, но с
картинкой — держится `hold_seconds`. **Поправка 10.12:** такая страница не пропускается, а показывается черновиком —
её текст поверх штор на max(оценка чтения, `hold_seconds`); пропускается только страница без текста (`mode: none`).
Несгенерированная сцена с текстом — черновик (тишина, субтитры, кадры сторибоарда). Очередь — только из `GET /playback-queue` (поля — `VBOOK_V5_API.md` §4).

Сделано (шаг 4b): очередь плеера — `GET /api/v1/book/:bookId/playback-queue` (элемент на элемент `playback_order`;
страница — `image` или `null`, `duration_sec` = длина аудио, иначе `hold_seconds`, иначе `PAGE_HOLD_SECONDS`;
`background.image` — картинка обложки). Поля — в [`05-frontend/VBOOK_V5_API.md`](../05-frontend/VBOOK_V5_API.md) §4.

## 6. Генерация страниц

### 6.1 Хранение — вариант 1 разведки (псевдоглава)

Страница участвует в генерации как пара `chapter_id = "_pages"`, `scene_id = <page_id>`, по образцу `_voices` у референсов голосов (`voice-references.js:57`, константа `VOICES_CHAPTER`). Таблицы (`gen_jobs`, `scene_assets`, `image_units`), имена файлов, ключи Redis и плеерные роуты `/scene/:ch/:sc/…` работают без изменений. **Пакет `@animastor/orchestration` не меняется.** Проверка `@animastor/contracts` (шаг 3): `parseJobId` разбирает assetId страницы `{book}__pages_{pg}_NNNN` неверно (книга «`{book}_`», глава «`pages`»), но на пути v2 он не используется — задания `gen_jobs` несут `chapter_id`/`scene_id`/`unit_key` явно, id заданий — UUID, имена файлов собирает `artifactNaming` из пары (`_pages`, `page_id`); `buildJobId` есть только у устаревшего `video-service` (страницам видео не планируется). `contracts` не меняется; поведение закреплено тестом `backend/tests/vbook-v5-contracts-asset-id.test.js`.

Порты (`audio-ports`, `image-ports`) добавляют страницы в план через `backend/src/orchestration-v2/gen-targets.js` (`genEntries`: сцены и страницы по `collectPlaybackOrder`; у страницы `runtime_type: 'page'`, `owner_chapter_id` — глава-владелец по порядку воспроизведения). `inScope`: скоуп «книга» — все страницы; «глава» — её `title_page` и страницы части (титул и эпиграф), если глава первая в части; обложка — только в скоупе «книга»; `scenes` находит страницу по `page_id` (id страниц `pg-…` и сцен `sc-…` не пересекаются); «с текущей позиции» — по порядку воспроизведения, текущей позицией может быть и страница (`chapter_id: "_pages"`). `video-ports` страниц не планируют. Прогресс показывает страницы по `label`, а не как `_pages/pg-…` (шаг 4).

Имена (шаг 3):

| Что | Имя |
|---|---|
| аудио страницы | чанки `{book}__pages_{page_id}_NNNN.mp3` → `audio_merge` → `{book}__pages_{page_id}.mp3` |
| картинка страницы | одна `iu_image`, `unit_key = "page"` → `{book}__pages_{page_id}_page.png` |
| запись чанка Redis | `animastor:chunk:{book}__pages_{page_id}_0001`, `runtime_type: "page"`, `scene_type: "page"` |
| длительность без аудио | `hold_seconds` страницы, иначе конфиг backend `PAGE_HOLD_SECONDS` (env; по умолчанию `PAGE_HOLD_SECONDS_DEFAULT` = 5 из runtime; не в UI) |

### 6.2 Слои

| Слой | Страница |
|---|---|
| Картинка | одна `iu_image` (`unit_key: "page"`), ветка страницы `prompt-builder.js` `buildPagePrompt(page, mode)` (без профилей, паспортов, окружения). Режим `overlay` (§6.5): модель рисует фон — runtime `pagePromptFor(page, 'overlay')` + quality; негатив `pages.background_negative` профиля. Режим `model`: как до 18.12.2026 — промпт + quality, если нет «image quality:», + «text on the page», если промпт не содержит текста страницы |
| Аудио | если `audio` не `null`: голос `audio.voice` (обычно narrator, референс голоса — как у сцен), текст `audio.text`, тот же путь коротких реплик (§6.3), `audio_merge` → mp3 страницы. IU-тайминги для страниц не пишутся (их читает только плеер сцен) |
| Видео | **GPU нет.** При склейке (`video-merge`, экспорт «Сохранить видео») клип = png + длительность mp3 страницы, иначе `hold_seconds` / `page_hold_seconds` (5 с); ffmpeg локально. Будущее: страница с `video.action` → GPU (`video_group` в `video-ports`, так как пара `_pages`/`page_id` уже годится для хранения); не в v5 |
| Плеер | показывает png страницы на ту же длительность (§5.1); страница `overlay` — итог с текстом (§6.5) |

Страница без картинки при склейке получает чёрный кадр той же длительности, а не выпадает. Так же — сцена без видео (баг разведки §B.4: видео сейчас уезжает от звука). Пропуск логируется.

**Склейка (шаг 3, `backend/src/services/book-timeline.js`).** Одна раскладка для mp3 (`mergeBookAudio`, `GET /audio`) и mp4 (`mergeBookVideosFromSources`, `GET /export`, «Сохранить видео»), порядок — `collectPlaybackOrder`. D — длительность элемента на обеих дорожках: есть аудио — длина его mp3; страница без аудио — `hold_seconds`, иначе `PAGE_HOLD_SECONDS`; **сцена без аудио пропускается в обеих дорожках** (предупреждение в лог).

| Элемент | mp3 | mp4 |
|---|---|---|
| страница с аудио | её mp3 | png страницы на D (нет png — чёрный кадр) |
| страница без аудио | тишина D (формат первого mp3 книги) | png на D (нет png — чёрный кадр) |
| сцена с видео | её mp3 | видео сцены, как до v5 (исходные `_gN.mp4` или плеерный файл) |
| сцена с аудио без видео | её mp3 | чёрный кадр D (в лог) |
| сцена без аудио | — | — |

Клип страницы и чёрный кадр — ровно `round(D × fps)` кадров в профиле кадра первого видео сцены книги (размер, fps), битрейт `SOURCE_VIDEO_BITRATE_KBPS`. Нет ни одного видео сцены — экспорта mp4 нет (как раньше). Допуск равенства дорожек: |mp4 − mp3| ≤ N × (1/fps + 48 мс), N — число элементов (кадр округления на элемент и mp3-кадр 1152 сэмпла на файл); проверено с настоящим ffmpeg (`backend/tests/vbook-v5-book-merge.test.js`). `GET /storyboard` кладёт картинки в архив по порядку воспроизведения (имена файлов прежние); `GET /download` (.vbook) не меняется — порядок там `chapters_order`.

**Чанки (шаг 3).** Порядок `getAllChunks` и `total_scenes` (`getBookWindowStatus`, `BOOK_SCENE_TOTAL/NEXT` импорта) — по порядку воспроизведения, страницы считаются элементами. Импорт `.vbook`, окно 0 и следующие окна пишут записи страниц своей главы (обложка — в окне 0). Плеерные маршруты (`/chunks`, `assets-state`, `playback-queue`) — шаг 4.

### 6.3 Короткий текст TTS

Удвоение + обрезка (`padShortText` / `trimPaddedSceneAudio`) остаётся, но включается по длине текста, а не по типу сцены: оно нужно и страницам, и коротким репликам. Отдельная разведка после v5: можно ли обойтись без удвоения (ограничение длины генерации по тексту, обрезка хвоста по VAD/Whisper на аудио-инстансе). До проверки механизм не трогаем.

### 6.4 Инвалидация

`text`, `style`, `image.prompt` → картинка страницы dirty (режим `model`). Режим `overlay` (§6.5): `style`, `image.prompt`, `text_layer.zone`, смена `text_rendering` → картинка; `text` и остальные поля `text_layer` — ничего (текст накладывается при чтении). `audio.text`, `audio.voice` → аудио dirty. Длительность клипа берётся при склейке, отдельной инвалидации не нужно.

Сделано в шаге 3: таблица полей страницы — `backend/src/services/page-dirty.cjs` (рядом с реестром сцен `@animastor/generation` dirtyGrammar, который страниц не знает; так не нужен выпуск пакета); `book-diff` добавляет грязные записи `_pages` / `page_id`, `book-sync` находит страницу для хэша. Оркестрация v2 решает «готово для текущего содержимого» по хэшу при планировании, и хэши с этим правилом согласованы: хэш аудио страницы — от workflow озвучки (`audio.text` + голос), хэш картинки — от промпта плюс `text` и `style` (картинка устаревает и при правке стиля, оставившей промпт прежним). `hold_seconds` слоёв не трогает. PATCH-маршруты страниц — шаг 4.

### 6.5 Текст страниц (наложение, 18.12.2026)

Решение владельца 18.12.2026 (разведка `reports/2026-12-18/typography-overlay-recon.md`, ответы на §11). Модель картинок
плохо пишет русский текст. Поэтому модель рисует только **фон** страницы с пустым местом под надпись, а backend
накладывает текст сам: sharp + Pango, шрифты из набора OFL в образе backend.

**Режим** (`page.text_rendering` → профиль): у страницы `"overlay"` или `"model"` — так и будет; `null` — по
профилю картинок, который рисует книгу (`ai/profiles/image/<profile>.json`, блок `pages`):

```json
"pages": {
  "text_rendering": { "ru": "overlay", "en": "model_strict", "default": "overlay" },
  "background_negative": "text, letters, words, typography, caption, title, watermark, signature, logo"
}
```

Нет языка и нет `default` → `overlay`. `model_strict` (модель пишет, OCR проверяет) в этом выпуске читается как
`overlay`: проверки OCR ещё нет. Профиль — путь книги: по референсам — профиль Edit-workflow режима книги
(`qwen-image-edit`), по описанию — профиль коннектора картинок (`qwen-image`). Переключателя на книгу нет, только на
страницу.

**Слой текста** `text_layer`:

| Поле | Значения | Умолчание |
|---|---|---|
| `font` | `pt-serif`, `pt-sans`, `old-standard`, `cormorant-garamond`, `playfair`, `lora`, `alegreya`, `ruslan` | по стилю: `soviet_book_page`, `book_style` → `pt-serif`; `typography_only` → `pt-sans`; эпиграф — `cormorant-garamond` |
| `weight` | `regular`, `bold` | `bold`; эпиграф — `regular` |
| `italic` | `true`, `false` | `false`; эпиграф — `true` |
| `size` | `"auto"` или доля высоты страницы [0.02, 0.2] | `"auto"`: наибольший кегль, при котором текст входит в зону (не больше потолка вида) |
| `zone` | `top`, `center`, `bottom` | `center`; обложка — `top` |
| `align` | `left`, `center`, `right` | `center`; эпиграф — `right` |
| `color` | `"auto"` или `#rrggbb` | `"auto"`: тёмный на светлой зоне, светлый на тёмной |
| `effect` | `auto`, `none`, `shadow`, `plate` | `auto`: пёстрая зона или цвет без контраста → плашка, иначе тень |

Неизвестный шрифт или поле — предупреждение валидатора, рисуется умолчание. Неверное значение остальных полей —
ошибка. Текст делится на блоки по пустой строке: первый — главный (у обложки — название), остальные мельче (автор,
подпись эпиграфа).

**Фон.** Авто-промпт: `pageBackgroundPrompt(kind, style, zone)` — основа вида без слова «typography»
(`book cover background illustration`, …), стиль, `vertical full-page composition`, `empty area for title in <zone>, no
text, no letters`. Запрет текста стоит и в позитиве, потому что на cfg 1.0 (черновой режим) негатив не действует.
Свой промпт человека: без блока `text on the page: "…"` и с той же фразой о пустом месте, если в нём нет «no text».
Негатив — `pages.background_negative` профиля, на обоих путях (по описанию и по референсам).

**Хэш картинки** (orchestration v2, `image-ports`): `overlay` — workflow фона + `{style, text_rendering: overlay,
zone}`, без `text` и `text_layer`; `model` — как раньше (workflow + `{text, style}`). Старые страницы в `overlay`
получают новый хэш: их фоны покажутся устаревшими. Сами книги не перегенерируются.

**Итог** (`backend/src/image/page-composite.js`, `page-text-render.js`): файл `{book}__pages_{pg}_page.t<h12>.png`, где
h12 = sha256(версия фона + `renderKey`: версия отрисовщика, набор шрифтов, вид, текст, слой). Строки в `scene_assets`
у итога нет. Он рисуется при первом чтении (≈0,1–0,3 с), пишется через `.part` → rename, старые итоги страницы
удаляются. Его отдают readiness (`overlay`: файл и версия итога), плеер (`/image`), экспорт видео (`book-timeline`) и
сторибоард (под именем фона; сами `*.t*.png` в архив не идут). Удаление страницы или книги удаляет и итоги (тот же
префикс имени).

**Правка.** Текст не пересобирает промпт: новая надпись видна сразу, фон не перерисовывается. Стиль или новая зона
пересобирают промпт, только если он был авто (`rebuiltPagePrompt`); свой промпт человека остаётся. Устаревание
`scene_assets` в `book-sync` — только типов слоёв из `dirty_layers` (картинка: `image`, `video`, `storyboard`,
`preview`, `manifest`; аудио: `audio`, `video`, `subtitle`, `manifest`). Поэтому правка `audio.text` не делает картинку
устаревшей. Черновик без фона — как был (`preview_text`).

Шрифты — неизменённые TTF из google/fonts с `OFL.txt` (`backend/assets/fonts/`, `THIRD_PARTY_NOTICES.md`). Переменные
шрифты (Cormorant, Playfair, Lora, Alegreya) выбирают Bold через `fontfile` (проверено в образе backend).

## 7. Детектор структуры (шаг 1, отдельно от формата)

- Починить: глава сразу после «Часть …» теряется (детерминированный путь); имя части обрезается до «первая».
- Отдавать `number_text` (как в книге), `label`, `title`, `header_line`, позицию частей (с какой главы начинается).
- Не превращать `body` / `poem` в `chapter`.
- `ai-merge`: не перенумеровывать; порядок — по позиции в тексте.
- `ai/rules/structure.md` и пользовательский промпт — по этим полям.

## 8. Ассистент и редактор

- Ассистент адресует страницы по id: `/pages/<page_id>/<поле>`; редактируемые поля — `text`, `audio.text`, `style`, `image.prompt`, `hold_seconds`. Пути сцен (`/chapters/<i>/scenes/<j>`) после удаления обложки и титулов сдвинутся — правило в промпте переписать.
- Редактор: страница правится отдельной панелью (текст, текст для голоса, стиль, промпт; надпись — `text_layer` и `text_rendering`, §6.5: панель «Надпись» в быстром блоке страницы, web и Android, ветки `feat/page-text-panel`). Действие «Добавить обложку» для книги без неё (§4.4). Добавление главы в редакторе пишет только `chapters_order`.

Сделано в шаге 4 (backend): `PATCH /api/v1/book/:bookId/pages/:pageId` `{ fields: { text, style, image.prompt,
audio.text, audio.voice, audio: null, hold_seconds } }` и `POST /api/v1/book/:bookId/cover` `{ title, author? }`
(409 `cover_exists`, если обложка есть). Правка `text` или `style` без своего промпта пересобирает `image.prompt` по
шаблону (`pages.pagePrompt`); `audio.text` сохраняется как введён (решение 14). Инвалидация — правило §6.4 через
`book-diff`. Ассистент: пути `/pages/<page_id>/<поле>` (поля `text`, `audio/text`, `audio/voice`, `audio` = null,
`style`, `image/prompt`, `hold_seconds`; страница не добавляется и не удаляется патчем) — с той же пересборкой
промпта. Правило про пути в промпте ассистента — шаг 6 (§10.6): промпт v5 и карта книги (подпись → путь).

С 18.12.2026 (§6.5): PATCH принимает ещё `text_layer` (объект полей поверх текущего слоя; `null` — умолчания) и
`text_rendering`. Правка `text` промпт больше не пересобирает; `style` и новая зона пересобирают только авто-промпт.
Ассистент (0.8.0): пути `text_layer/<font|weight|italic|zone|align|color|effect>`, `text_layer` = null,
`text_rendering` — с той же проверкой (runtime `patchTextLayer`).

## 9. Удаляется

Шаг 4 удалил: F7 и `is_special`/`display_*` в `editor-routes.cjs`, `scene_list`, `GET /book/:id/cover`,
`cancel-worker type:'cover'`, `ai-service.refineDraft` (с `validateAnalysis`). Шаг 4b удалил `GET /chunks`
(`cover_chunk_id`, `chunk_positions`; ни web, ни android его не читали — замена `GET /playback-queue`) и
`cover_iu_*` в `assets-state` (android `LayerConfig.kt:92–93` — убрать в шаге 5). Путь lazy-parse удалён в шаге 2.
`ai/examples/**` переведены на v5 в шаге 6 (§10.6); на фронтах — по списку [`VBOOK_V5_API.md`](../05-frontend/VBOOK_V5_API.md) §6
(шаг 5).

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

### 10.2 Шаг 3 — как сделано (ветка `feat/vbook-v5` backend, 2026-12-07)

В `main` не вливается до общего релиза шагов 2–5. Пакет: `@animastor/vbook-runtime` **0.10.1** (патч: решения
18–19, не опубликован — backend на ветке снова берёт его `file:`). `@animastor/orchestration` и `@animastor/contracts`
не менялись. Отчёт с примером плана и таблицей тестов — `reports/2026-12-07/v5-step3.md`.

| Где | Как сделано | Почему |
|---|---|---|
| runtime 0.10.1 | `pages.speechText` / `speechCase` / `nameCase`; `audio.text` страниц собирается через них | решения 18–19 |
| Цели генерации | `orchestration-v2/gen-targets.js`: `genEntries` (сцены + страницы по порядку воспроизведения), `pageEntries`, `findEntry`, `PAGE_IMAGE_UNIT = "page"`; сцены, которых нет в порядке (поддельные книги тестов), добавляются в конец | один источник порядка для портов, склейки, чанков и `from_current_scene` |
| `inScope` | страница в скоупе «глава» — по `owner_chapter_id`; обложка — только «книга» | §6.1 |
| Аудио | `segments.buildPageSegments` (`audio.text`, добивка < 40 символов); ветки `chapter_intro`/`cover`/`typography` удалены; голос — `narratorVoiceId(page)` = `audio.voice` | §6.2–6.3 |
| Картинка | `prompt-builder.buildPagePrompt`/`isPagePayload` (юнит — сама страница, `type: "page"`); ветка `typography` и `isTypographyStyle` удалены, `resolveVisualStyle` без фильтра типографских стилей | у сцен v5 типографских стилей нет |
| Склейка | `services/book-timeline.js` + `mergeBookAudio` (тишина) + `mergeBookVideosFromSources` (`makeStillClip`, `probeVideoFormat`) | §6.2 |
| Конфиг | `PAGE_HOLD_SECONDS` в `runtime-config` (env, по умолчанию из runtime) | решение 13 |
| Экспорт | `/audio`, `/export`, `/storyboard` по порядку воспроизведения; `/download` без изменений | §6.2 |
| Чанки | `chunk-store`: порядок и `total_scenes` по порядку воспроизведения, `pageChunkStubs`; импорт пишет записи страниц | §5 |
| Инвалидация | `services/page-dirty.cjs`, `book-diff`, `book-sync` | §6.4 |
| Метки `// v5 step 3` | `source-coverage-audit` (диапазоны страниц — не пробелы), `book-text` (страница — материал картинки и аудио), `pipeline-steps` (мёртвая ветка `chapter_intro`) — сняты | §9 |

Известное: у страницы части в источнике размечена только строка `header_line`; название части на отдельной строке
(«ДОРОГА») аудит покрытия показывает пробелом. Поправить в runtime при следующей правке страниц.

### 10.3 Шаг 4 — как сделано (ветка `feat/vbook-v5` backend, 2026-12-07)

В `main` не вливается до общего релиза шагов 2–5. Пакеты: `@animastor/editor` **0.7.0**, `@animastor/assistant`
**0.4.0** (не опубликованы — backend на ветке берёт их `file:`); runtime не менялся (0.10.1). Отчёт —
`reports/2026-12-07/v5-step4.md`.

| Где | Как сделано | Почему |
|---|---|---|
| `GET /book` | `editor/book-view.cjs`: `playback_order` (`collectPlaybackOrder`), `display_label` у глав, сцен, страниц; `PUT /book` снимает вычисляемые поля | §5 |
| Страницы | `editor/page-routes.cjs`: `PATCH /pages/:pageId`, `POST /cover` | §4.4, §8 |
| Глава | поле `title` (новая глава, пустая книга, `PATCH scene` — `title`, старое имя `chapter_title` принимается и пишется в `title`) | §4.2 |
| Прогресс | `progress-adapter`: подписи из `labels` / `collectPlaybackOrder`, `scenes[].label`; скоуп-страница — глава-владелец | §5, §6.1 |
| Ассистент | позиция в промпте по подписям v5 (в т. ч. страница); пути `/pages/<page_id>/…`; `playback_order` и `display_label` запрещены в патчах | §8 |
| Импорт | сводки глав — набор полей `GET /book` с `display_label` | §5 |
| Удалено | см. §9 | §9 |
| editor | зависимость runtime `^0.10.1`, тестовые книги — v5 | одна копия runtime |

Тесты: `vbook-v5-book-view` (15), `vbook-v5-progress-labels` (3), `vbook-v5-assistant-position` (7); зафиксированные
списки маршрутов editor — 33 (−`GET /cover`, +`PATCH /pages/:pageId`, +`POST /cover`).

### 10.4 Шаг 4b — недоделанное шага 4 (ветка `feat/vbook-v5` backend, 2026-12-07)

Сверка отчёта шага 4 с заданием показала пропуски (плеер, удаление обложки, пересборка титула, счётчики прогресса,
карта детектора, проверка ассистента, контракт для фронтов, хвост шага 3). Пакеты: `@animastor/player` **0.2.0**,
`@animastor/editor` **0.8.0**, `@animastor/vbook-runtime` **0.10.2** (не опубликованы — backend на ветке берёт их
`file:`); assistant 0.4.0 не менялся. Отчёт — `reports/2026-12-07/v5-step4b.md`.

| Где | Как сделано | Почему |
|---|---|---|
| Плеер | `GET /playback-queue` по `playback_order`; `GET /chunks`, `cover_chunk_id`, `cover_iu_*` удалены; `assets-state.scenes` / `.pages` | §5.1, §9 |
| Длительность страницы | `placeholder-audio.estimateDurationFromSceneText` / `getSceneEstimatedDurationSec` и через них `getSceneDuration` для `_pages`: `hold_seconds`, иначе 5 с | §6.2 |
| Редактор | `DELETE /cover` (файлы — `purgeScene` пары `_pages`/`page_id`, как у сцены); `POST /chapters/:id/title-page/rebuild` (код импорта `buildChapterTitlePage`; id, стиль, голос, `hold_seconds`, смещения сохраняются; `PATCH title` титул не пересобирает) | §8 |
| Прогресс | `by_layer[layer].items = { scenes, pages }` | §5 |
| Карта детектора | `book.json.analysis.structure_map` (`chapters`, `parts`, `segments`, `detected_at`) вместо `structure.chapters`; окна берут карту из `window_data`, иначе из книги (`readStructureMap`) | карта — кэш анализа, не главы |
| Страница части | `source_start/end` по строке части и строке названия (`pages.headingSourceEnd`) — аудит покрытия не считает название пробелом | хвост шага 3 |
| Ассистент | гарантия «сделано только после применения» была (тест `assistant-edit-honesty`); добавлены случаи страниц | ноябрьский баг |
| Контракт | `05-frontend/VBOOK_V5_API.md` | эталон шага 5 |

### 10.5 Шаг 4c — единый источник истины: готовность, плеер, сохранение книги (ветка `feat/vbook-v5` backend, 2026-12-07)

Разведка `reports/2026-12-07/player-source-of-truth-recon.md` (готовность считалась четырьмя способами, placeholder
играл как готовое аудио, ассистент сохранял книгу без синхронизации PG и без очистки). Решения 20–22. Пакеты:
`@animastor/player` **0.3.0**, `@animastor/vbook-runtime` **0.10.3**, `@animastor/editor` **0.9.0**,
`@animastor/assistant` **0.5.0** (не опубликованы — backend на ветке берёт их `file:`, одна копия runtime).
`@animastor/orchestration` и `@animastor/contracts` не менялись. Отчёт — `reports/2026-12-07/v5-step4c.md`.

| Где | Как сделано |
|---|---|
| Готовность | `services/readiness.js` (`forBook` → `get` / `item` / `duration`); хост — `services/readiness-host.js`. Пользователи: плеер, прогресс (`done` = задание done **и** ready; расхождение — в лог), таймлайн книги / экспорт |
| Плеер | `/playback-queue`: `state`, `playable`, `duration_sec`, `?v=`; `chunk_id` удалён; `/scene/.../image`, `/iu-image` — точное имя, `ETag`, 304; `/assets-state` — по готовности, `states`, `audio_placeholder` |
| Сторибоард / `/timings` | юниты, текст, порядок — JSON; PG — тайминги по `unit_id`; GET ничего не пишет; `syncImageUnitTexts` удалён |
| Приём аудио | `durationSec` = точный ffprobe (`exactAudioDuration`), без округления |
| Длительность элемента | `getSceneDuration` удалён; длительность — `view.duration()` готовности: готовое аудио → его точная длина, страница → `hold_seconds`, иначе 0; placeholder и `image_units` — больше не источник длительности |
| Сборка аудио книги | только готовые элементы; файл переиспользуется, только если совпал манифест входов (`{book}.mp3.inputs`); видео книги всегда собирается заново (переиспользования нет) |
| Сохранение книги | `services/book-persist.cjs`; редактор (`after-commit.cjs`, порт `editorPorts.persist`), ассистент (`persistBook`), импорт `.vbook` новой книги (`syncNew`: всё «добавлено»), окна bootstrap TXT (`sync` до/после; недоделанные сцены прошлой попытки — `removed` и очищаются). Повторный импорт книгу не меняет — синхронизировать нечего |
| Redis | чанки, `chunk-store`, `/chunk/:id*` удалены; окно импорта = число элементов `playback_order`; `helpers/book-redis.cjs` |
| `layer_config` | только PG; `PUT /layer-config` книги без строки `books` → `409 book_not_registered` |
| Очистка кэша | `DELETE /book/:id/cache`: ещё `gen_*` (`purgeGenV2`) и `animastor:video-book-merge-lock:<book>`; после очистки не готово ничего. Наследные `audio-/video-merge-lock:*` чистит `scripts/purge-legacy-redis.cjs` (архитектурный тест запрещает их имена в коде) |

### 10.6 Шаг 6 — промпты, примеры, остатки v4 (ветка `feat/vbook-v5` backend, 2026-12-09)

Пакет: `@animastor/assistant` **0.6.0** (публикует владелец; до публикации backend берёт его `file:`). Отчёт —
`reports/2026-12-09/v5-step6.md`.

| Где | Как сделано | Почему |
|---|---|---|
| `backend/ai/examples/**` | книга VBook 5: обложка — `book.cover`, титулы — `chapters[].title_page` (собраны `pages.buildCoverPage` / `buildChapterTitlePage`); главы-обложки, сцен `chapter_intro`, юнитов `typography`, `has_prologue`, `chapter_intro_style` нет; `behaviour-rules.json` без изменений. Тест: пример проходит `validateBundleObject` без ошибок и предупреждений | §9 |
| `ai/rules/scenes.md` | «You return scenes of the text only»: обложку, титулы частей и глав, эпиграфы частей строит система; модель не делает сцен-титулов, сцен-обложек и юнитов типографики | решения 1–2 |
| `ai/rules/video_action_reconciliation.md` | правило для «typography / title card» удалено | §9 |
| Ассистент (промпт режима Edit) | `chapters` — только настоящие главы, сцена 0 — первая сцена текста (сдвига нет); страницы — только `/pages/<page_id>/<поле>`, страница не создаётся и не удаляется патчем; подписи — серверные (`label` / `display_label`), сам не нумерует; `display_label` / `playback_order` не патчатся | §5, §8 |
| Ассистент (контекст) | **карта книги** `buildBookMap`: порядок воспроизведения, подпись сервера и путь каждого элемента (страница — по id, сцена — по настоящему индексу); после JSON книги и вместо списка «Chapter N / Scene N» в компактном контексте | модель видит сырой JSON без подписей; номера по индексу массива неверны рядом с прологом |
| Ассистент (защита) | путь страницы по месту хранения (`/book/cover/…`, `/book/structure/parts/<i>/title_page/…` и `…/epigraph_page/…`, `/chapters/<i>/title_page/…`) читается как путь по id `/pages/<id>/<поле>` — тот же список полей и пересборка промпта; вся страница или несуществующая страница по такому пути — отказ с подсказкой пути по id | настоящая модель в самопроверке написала `/chapters/1/title_page/audio/text`; отказ был честным, но правка пользователя не делалась |
| Очередь `/playback-queue` | в контракте (§4 `VBOOK_V5_API.md`) поле `windows_done` заменено фактическими `started_scenes`, `ready_scenes`, `next_idx` | пример был снят с теста, мок которого возвращал выдуманное поле; клиенты его не читают |
| Ответы bootstrap | алиас `chapters[].chapter` удалён; набор полей главы `GET /book` | §5; клиенты список не читают |
| `backend/scripts/delete-book.cjs` | каскад удаления книги из командной строки (`--dry-run` по умолчанию, `--yes`): тот же `book-deletion.deleteBook`, что у `DELETE /book/:id`, для названных id | книги VBook 4 v5 не открывает (409), а маршрут требует сессии владельца |

Оставшиеся вхождения терминов v4 (`chapter_title` как `kind` страницы, отказы валидатора, `has_prologue` в выходе
детектора `ai-analysis`, приём старого имени `chapter_title` в `PATCH …/scene`, очистка старых ключей
`animastor:chunk*`, аудио-чанки TTS и `chunk_size` окна) — законные или наследные, разбор — отчёт шага 6 §2.

### 10.7 Черновой просмотр без mp3-заглушек (ветка `feat/player-preview`, 2026-12-10)

Решения 21 (поправка) и 23. Задание и разведка — `reports/2026-12-10/player-preview-recon.md`, отчёт —
`reports/2026-12-10/player-preview.md`.

| Что | Как |
|---|---|
| Очередь | `@animastor/player` 0.4.0 `playback-queue.cjs`: `mode`, `preview_duration_sec`, `preview_text` (страница), счётчик `preview`; `playable` / `total` — без изменений |
| Оценка | `backend/src/services/text-duration.js` (вынесена из `placeholder-audio.js`); сцена — по `audio.full_text`, без текста → 0; страница — max(чтение `page.text`, hold) |
| Заглушки | удалено создание (`import-routes`, `window-generator`, bootstrap), `placeholder-audio.js`, `audio/silence.js`, `writePlaceholderMarker`; состояние `placeholder` и `audio_placeholder`; маркер — только чтение (`legacy_placeholder` → `stale`) |
| Синтетические строки | `scene-assets-repo.ensureSyntheticStaleAsset` — без вставки строки `stale` с `build_id NULL`, если у элемента нет строк своего build |
| Удаление книги | `animastor:vbook-scene-idx:<book_id>` — в `book-redis.bookKeyPatterns` и проверке `scripts/delete-book.cjs` |
| Чистка прода | `backend/scripts/purge-legacy-placeholders.cjs <book_id>… [--synthetic-stale] --dry-run\|--yes` — mp3 + `.placeholder.json` с валидным маркером, строки `status='placeholder'` (и синтетические `stale`), в одной транзакции с проверкой числа строк |
| Плееры | web `@animastor/web-player` 0.3.0, android 0.5.0 (29) — одинаково (`ANDROID_WEB_PARITY.md`, решение 2026-12-10; `05-frontend/PLAYER_STATE.md` «Черновой просмотр») |

## 11. Открыто

- Короткий текст TTS — отдельная разведка после v5 (§6.3).
