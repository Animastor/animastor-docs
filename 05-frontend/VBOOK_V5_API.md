# VBook v5 — API для фронтов (эталон шага 5)

Статус: **контракт ветки `feat/vbook-v5` backend** (шаги 2–4b, 2026-12-07); в `main` и на прод выходит одним релизом
с web и android (шаг 5). Формат и решения — [`architecture/VBOOK_FORMAT_V5.md`](../architecture/VBOOK_FORMAT_V5.md);
паритет фронтов — по правилам [`architecture/ANDROID_WEB_PARITY.md`](../architecture/ANDROID_WEB_PARITY.md).
Примеры ниже сняты с настоящих маршрутов на тестовой книге шага 2 (`backend/tests/helpers/vbook-v5-fixture.js`:
обложка, пролог, предисловие, две части — у первой название на отдельной строке и эпиграф, главы с повторяющимися
номерами, эпилог; 12 сцен, 10 страниц). Длинные строки (`image.prompt`) и повторы сокращены «…».

## 1. Главное

- В книге два вида элементов: **сцены** (как раньше) и **страницы** (`kind`: `cover`, `part_title`, `epigraph`,
  `chapter_title`). Страницы — это обложка `book.cover`, страницы частей `book.structure.parts[].title_page` /
  `epigraph_page` и титул главы `chapters[].title_page`. Глав-обложек, сцен `cover` / `chapter_intro` и юнитов
  `typography` больше нет.
- Порядок проигрывания, навигации и генерации один — **`playback_order[]`** из `GET /book`: обложка → (страницы части,
  если глава первая в части) → титул главы → сцены главы → …
- Подписи («Глава первая — Утро», «Сцена 2», «Титул: Глава первая», «Обложка») **готовые, с сервера**. Фронт их не
  собирает и номера по индексам массивов не подставляет.
- **Язык подписей — язык книги** (`book.language`: `ru` → русские, всё остальное → английские), а не язык интерфейса.
  Слова из самой книги («ЧАСТЬ ПЕРВАЯ», «Пролог») остаются как в книге (решение 19).
- Страница в генерации и медиа — пара `chapter_id = "_pages"`, `scene_id = page_id` (`pg-xxxxxxxx`). Все
  scene-маршруты медиа работают для страниц с этой парой.

## 2. `GET /api/v1/book/:bookId`

Новые вычисляемые поля (не хранятся, `PUT /book` их снимает):

| Поле | Где | Что |
|---|---|---|
| `playback_order[]` | корень | `{ kind: "page"\|"scene", page_id\|scene_id, page_kind?, chapter_id, gen_chapter_id, gen_scene_id, label }`; `chapter_id` страницы части — глава, открывающая часть; обложки — `null` |
| `display_label` | `chapters[]` | «Глава первая — Утро», «Пролог»; `null` у `type: "body"`. Префикс части («ЧАСТЬ ПЕРВАЯ · …») — только если номер главы повторяется в разных частях |
| `display_label` | `chapters[].scenes[]` | «Сцена N», N = 1..M внутри главы |
| `display_label` | страницы | «Обложка», «Титул: Глава первая», «Титул: ЧАСТЬ ПЕРВАЯ», «Эпиграф: ЧАСТЬ ПЕРВАЯ» |

Поле `label` у главы — **хранимое** слово из книги («Глава»), подпись для показа — `display_label`. В элементах
`playback_order` подпись называется `label`.

Глава: `chapter_id`, `type` (`chapter` / `prologue` / `epilogue` / `preface` / `introduction` / `afterword` /
`appendix` / `body`), `label`, `number_text`, `title`, `header_line`, `part_id`, `segment_index`, `title_page`, `scenes`.

```json
{
  "book": {
    "title": "Повесть о дальней дороге",
    "author": "Иван Петров",
    "language": "ru",
    "cover": {
      "page_id": "pg-5db6f80d",
      "kind": "cover",
      "text": "Повесть о дальней дороге\n\nИван Петров",
      "audio": {
        "voice": "narrator",
        "text": "Иван Петров. «Повесть о дальней дороге»."
      },
      "style": "soviet_book_page",
      "image": {
        "prompt": "book cover typography, soviet book style, vertical full-page…"
      },
      "hold_seconds": null,
      "display_label": "Обложка"
    },
    "structure": {
      "chapters_order": [
        "…"
      ],
      "parts": [
        {
          "part_id": "pt-46e90fb3",
          "label": "ЧАСТЬ",
          "number_text": "ПЕРВАЯ",
          "title": "ДОРОГА",
          "header_line": "ЧАСТЬ ПЕРВАЯ",
          "first_segment_index": 2,
          "start_offset": 190,
          "title_page": {
            "page_id": "pg-deb29603",
            "kind": "part_title",
            "text": "ЧАСТЬ ПЕРВАЯ\nДОРОГА",
            "audio": {
              "voice": "narrator",
              "text": "Часть первая. Дорога."
            },
            "style": "soviet_book_page",
            "image": {
              "prompt": "part title page typography, soviet book style, vertical full…"
            },
            "hold_seconds": null,
            "source_start": 190,
            "source_end": 209,
            "display_label": "Титул: ЧАСТЬ ПЕРВАЯ"
          },
          "epigraph_page": {
            "page_id": "pg-70c87496",
            "kind": "epigraph",
            "text": "Не всё то золото, что блестит.\n            Пословица",
            "audio": {
              "voice": "narrator",
              "text": "Не всё то золото, что блестит. Пословица."
            },
            "style": "soviet_book_page",
            "image": {
              "prompt": "epigraph page typography, short quotation set in italics, so…"
            },
            "hold_seconds": null,
            "source_start": 211,
            "source_end": 263,
            "display_label": "Эпиграф: ЧАСТЬ ПЕРВАЯ"
          }
        }
      ]
    }
  },
  "chapters": [
    {
      "chapter_id": "ch-bdeb850f",
      "type": "chapter",
      "label": "Глава",
      "number_text": "первая",
      "title": "Утро",
      "header_line": "Глава первая. Утро",
      "part_id": "pt-46e90fb3",
      "segment_index": 2,
      "display_label": "ЧАСТЬ ПЕРВАЯ · Глава первая — Утро",
      "title_page": {
        "page_id": "pg-58213720",
        "kind": "chapter_title",
        "text": "Глава первая\nУтро",
        "audio": {
          "voice": "narrator",
          "text": "Глава первая. Утро."
        },
        "style": "soviet_book_page",
        "image": {
          "prompt": "title page typography, soviet book style, vertical full-page…"
        },
        "hold_seconds": null,
        "source_start": 265,
        "source_end": 283,
        "display_label": "Титул: Глава первая"
      },
      "scenes": [
        {
          "scene_id": "sc-c964ef23",
          "scene_title": "Окно 2 А",
          "display_label": "Сцена 1",
          "…": "…"
        }
      ]
    }
  ],
  "playback_order": [
    {
      "kind": "page",
      "page_id": "pg-5db6f80d",
      "page_kind": "cover",
      "chapter_id": null,
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-5db6f80d",
      "label": "Обложка"
    },
    {
      "kind": "page",
      "page_id": "pg-10a1b72c",
      "page_kind": "chapter_title",
      "chapter_id": "ch-357cd65e",
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-10a1b72c",
      "label": "Титул: Пролог"
    },
    {
      "kind": "scene",
      "scene_id": "sc-68b7ac4e",
      "chapter_id": "ch-357cd65e",
      "gen_chapter_id": "ch-357cd65e",
      "gen_scene_id": "sc-68b7ac4e",
      "label": "Сцена 1"
    },
    {
      "…": "ещё 19 элементов"
    }
  ]
}
```

## 3. Правка страниц и обложки (редактор)

| Метод, путь | Тело | Ответ | Что устаревает |
|---|---|---|---|
| `PATCH /api/v1/book/:bookId/pages/:pageId` | `{ "fields": { "text"?, "style"?, "image.prompt"?, "audio.text"?, "audio.voice"?, "audio"?: null, "hold_seconds"? } }` | `200 { saved, book_id, page_id, page, dirty_scenes }`; `400 invalid_page_field { field, message }`; `404 page_not_found` | `text`, `style`, `image.prompt` → картинка; `audio.text`, `audio.voice`, `audio: null` → аудио; `hold_seconds` → ничего |
| `POST /api/v1/book/:bookId/cover` | `{ "title": "…", "author"?: "…" }` | `201 { saved, book_id, page }`; `400 title_required`; `409 cover_exists { page_id }` | новая страница: картинка и аудио |
| `DELETE /api/v1/book/:bookId/cover` | — | `200 { saved, book_id, page_id, cleanup: { complete, failed_steps } }`; `404 cover_not_found` | файлы обложки удаляются (как у удалённой сцены) |
| `POST /api/v1/book/:bookId/chapters/:chapterId/title-page/rebuild` | — | `200 { saved, chapter_id, created, page, dirty_scenes }`; `404 chapter_not_found`; `409 no_title_page` | картинка и/или аудио, если текст изменился |

- Правка `text` или `style` без своего `image.prompt` пересобирает промпт по шаблону.
- `audio.text` сохраняется как введён. `audio: null` — страница без озвучки; `audio.text` её возвращает (голос
  `narrator`).
- `hold_seconds`: `null` или число секунд (0, 600]; длительность страницы без аудио, по умолчанию 5 с.
- Обложка собирается по языку книги: `ru` — «{Автор}. «{Название}».», иначе «{Title}, written by {Author}.»
- **Пересборка титула главы — только явным действием.** Смена названия главы (`PATCH …/scene/:ch/:sc` с `title`)
  титул не трогает: ручная правка титула не пропадает. Кнопка «Пересобрать титул» в редакторе главы вызывает
  `title-page/rebuild`; у страницы сохраняются id, стиль, голос, `hold_seconds`.
- Название главы — поле **`title`** (в `PATCH …/scene/:ch/:sc` — `title`; старое `chapter_title` пока принимается и
  пишется в `title`).
- Ассистент правит страницы путями `/pages/<page_id>/<поле>` (`text`, `audio/text`, `audio/voice`, `audio`,
  `style`, `image/prompt`, `hold_seconds`).

## 4. Плеер

### 4.1 Очередь — `GET /api/v1/book/:bookId/playback-queue`

Один элемент на элемент `playback_order`, в том же порядке.

| Поле | Сцена | Страница |
|---|---|---|
| `index`, `kind`, `label`, `chapter_id`, `gen_chapter_id`, `gen_scene_id`, `chunk_id` | да | да |
| `audio` | `{ url, ready }` | `{ url, ready }` |
| `scene_id`, `storyboard` | да (сторибоард и тайминги — как раньше) | — |
| `page_id`, `page_kind`, `has_audio`, `hold_seconds` | — | да |
| `image` | — | URL картинки или **`null`** (картинки ещё нет → шторы, решение 15) |
| `duration_sec` | `null` (длина — из сторибоарда) | длина аудио страницы, иначе `hold_seconds`, иначе 5 с |

Корень: `book_id`, `build_id`, `total`, `items`, **`background.image`** — картинка обложки для фона до старта (или
`null`), поля окна импорта (`total_scenes`, …), как отдавал `GET /chunks`.

```json
{
  "book_id": "{book}",
  "build_id": "build_{book}",
  "total": 22,
  "items": [
    {
      "index": 0,
      "kind": "page",
      "label": "Обложка",
      "chapter_id": null,
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-5db6f80d",
      "chunk_id": "{book}__pages_pg-5db6f80d_0001",
      "audio": {
        "url": "/api/v1/scene/{book}/_pages/pg-5db6f80d/audio",
        "ready": true
      },
      "page_id": "pg-5db6f80d",
      "page_kind": "cover",
      "has_audio": true,
      "image": "/api/v1/scene/{book}/_pages/pg-5db6f80d/image",
      "hold_seconds": 5,
      "duration_sec": 4.8
    },
    {
      "index": 1,
      "kind": "page",
      "label": "Титул: Пролог",
      "chapter_id": "ch-357cd65e",
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-10a1b72c",
      "chunk_id": "{book}__pages_pg-10a1b72c_0001",
      "audio": {
        "url": "/api/v1/scene/{book}/_pages/pg-10a1b72c/audio",
        "ready": false
      },
      "page_id": "pg-10a1b72c",
      "page_kind": "chapter_title",
      "has_audio": true,
      "image": null,
      "hold_seconds": 5,
      "duration_sec": 5
    },
    {
      "index": 2,
      "kind": "scene",
      "label": "Сцена 1",
      "chapter_id": "ch-357cd65e",
      "gen_chapter_id": "ch-357cd65e",
      "gen_scene_id": "sc-68b7ac4e",
      "chunk_id": "{book}_ch-357cd65e_sc-68b7ac4e_0001",
      "audio": {
        "url": "/api/v1/scene/{book}/ch-357cd65e/sc-68b7ac4e/audio",
        "ready": false
      },
      "scene_id": "sc-68b7ac4e",
      "storyboard": "/api/v1/scene/{book}/ch-357cd65e/sc-68b7ac4e/storyboard",
      "duration_sec": null
    },
    {
      "…": "…"
    }
  ],
  "background": {
    "image": "/api/v1/scene/{book}/_pages/pg-5db6f80d/image"
  },
  "total_scenes": 22
}
```

Страница играет **одной картинкой на всю длительность** со своим аудио (без аудио — тишина `duration_sec`).
Переход к следующему элементу — по окончании `duration_sec`.

### 4.2 Медиа страниц

`GET /api/v1/scene/:bookId/_pages/:pageId/audio` — mp3 страницы (`{book}__pages_{pg}.mp3`);
`GET /api/v1/scene/:bookId/_pages/:pageId/image` — картинка (`{book}__pages_{pg}_page.png`); нет файла → 404.
Проверено HTTP-тестом на файлах с диска (`backend/tests/vbook-v5-player-queue.test.js`).

### 4.3 `GET /api/v1/book/:bookId/assets-state`

Прежние поля остаются; `cover_iu_total` / `cover_iu_ready` удалены. Новые:
`scenes: { total, audio_ready, image_ready, video_ready }` и
`pages: { total, audio_total, audio_ready, image_ready }` (страницы считаются по файлам; `audio_total` — страницы
с озвучкой). Скоуп `chapter` включает страницы главы (и страницы части, если глава первая в части).

## 5. Прогресс генерации (`GET /generate/progress`, `/generate/stream`)

- `commands[].labels.chapter_label` / `scene_label` — подписи из того же хелпера (язык книги). Скоуп-страница:
  `scene_label` — подпись страницы, `chapter_label` — её глава (у обложки — `null`).
- `commands[].scenes[]` — у каждой строки `label` («Сцена 1», «Титул: Глава первая»); строки страниц — с
  `chapter_id: "_pages"`, показывать по `label`, не по id.
- `commands[].by_layer[layer].items = { scenes: { done, total }, pages: { done, total } }` — сцены и страницы
  раздельно (книга из 12 сцен и 10 страниц — «сцены 12, страницы 10», а не «22 аудио»). Прежние `ready` / `total` /
  `percent` — по заданиям, как раньше.

## 6. Ломающие изменения для текущих web и android

| Было | Стало |
|---|---|
| `GET /book` → `scene_list[]` | `playback_order[]` (страницы и сцены, с `label`) |
| `chapters[].is_special`, `chapters[].display_number` | `chapters[].display_label` (готовая подпись), `chapters[].type` |
| `scenes[].display_index` | `scenes[].display_label` |
| `chapters[].chapter_title`, `chapters[].intro`, сцены `cover` / `chapter_intro` | `chapters[].title`, `chapters[].title_page` (страница) |
| `GET /api/v1/book/:bookId/cover` (android `BackendApi.kt:113`) | `book.cover` из `GET /book`; картинка — `GET /scene/:book/_pages/:pg/image` |
| глава-обложка в списке глав | обложки в главах нет; первая в `playback_order` |
| `GET /api/v1/book/:bookId/chunks` (`chunk_ids`, `cover_chunk_id`, `chunk_positions`) | `GET /api/v1/book/:bookId/playback-queue`. Ни web, ни android `/chunks` не читали (сверка `src` web `63a10c9`, android `6a1782f`) |
| `assets-state.cover_iu_total` / `cover_iu_ready` (android `LayerConfig.kt:92–93`) | `assets-state.pages` (`image_ready` обложки — элемент очереди `image`) |
| `cancel-worker` `type: "cover"` | нет (обложка генерируется слоями audio / image); `400` |
| прогресс: «Chapter N / Scene N», страницы как `_pages / pg-…` | `labels.*`, `scenes[].label`, `by_layer.*.items` |
| `PATCH …/scene/:ch/:sc` `chapter_title` | `title` (`chapter_title` пока принимается) |
| сводки импорта `chapters_summary[].chapter_title` / `chapter_index` | `chapter_id`, `title`, `segment_index`, `display_label` |
| строки прогресса с `type: "cover"` на фронтах | строки по `label` |
| fallback `chapter_id ?? chapter`, обход глав в `sceneRefs()` | `playback_order[]` |

## 7. Работы шага 5 по экранам (web и android одинаково)

| Экран | Что сделать |
|---|---|
| Плеер | очередь из `playback-queue`; страница — картинка на `duration_sec` + её аудио; `image: null` → шторы; фон до старта — `background.image`; убрать обложку-главу и `cover_*` |
| Навигатор / сторибоард | список из `playback_order` с `label`; страницы — отдельные строки; подписи глав — `display_label`; убрать `scene_list`, `is_special`, `display_*`, fallback-обход глав |
| Генератор | скоупы «книга / глава / с текущей позиции» — позиция может быть страницей (`_pages`, `page_id`); прогресс по `label`, счётчики `items.scenes` / `items.pages`; `assets-state.pages`; без `cancel-worker type:cover` |
| Редактор | панель страницы (`PATCH /pages/:pageId`: текст, текст для голоса, голос, стиль, промпт, `hold_seconds`, «без озвучки»); «Добавить обложку» / «Удалить обложку»; «Пересобрать титул» у главы; название главы — `title` |
| Импорт | сводка глав по `display_label`; android — убрать `GET /book/:id/cover` и `lazyParse*` |
