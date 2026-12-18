# VBook v5 — API для фронтов (эталон шага 5)

Статус: **контракт ветки `feat/vbook-v5` backend** (шаги 2–4c, 2026-12-07); в `main` и на прод выходит одним релизом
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
- **Готовность одна** (шаг 4c, решение 20): состояние слоя — `ready | stale | pending | missing | none`;
  одно и то же в `/playback-queue`, `/status`, `/assets-state`, сторибоарде и прогрессе. Фронт готовность сам не
  выводит (по наличию файла, по Redis, по `gen_jobs`). Состояния `placeholder` нет (решение 23, 10.12): mp3-заглушек
  тишины больше нет; файл-заглушка старой сборки — `stale` (`legacy_placeholder`).
- **Медиа — по URL с версией** (`?v=<версия содержимого>`): новая версия ⇒ новый URL ⇒ кэш клиента (Cache API,
  диск android) ключуется URL, а не `build_id + chapter:scene:unit`. Сервер отдаёт файлы с `ETag` и
  `Cache-Control`; `If-None-Match` → `304`.

## 2. `GET /api/v1/book/:bookId`

`book.layer_config` (шаг 4c, решение 22) — значение из PostgreSQL (`book_layer_config`, иначе значения по
умолчанию); в `book.json` его нет, экспорт `.vbook` его не пишет. Менять — `PUT /api/v1/book/:bookId/layer-config`
(книга без строки `books` → `409 {"error":"book_not_registered"}`). Импорт `.vbook`, где `book.layer_config`
есть, заполняет строку PG один раз; повторный импорт её не меняет.

Новые вычисляемые поля (не хранятся, `PUT /book` их снимает):

| Поле | Где | Что |
|---|---|---|
| `playback_order[]` | корень | `{ kind: "page"\|"scene", page_id\|scene_id, page_kind?, chapter_id, gen_chapter_id, gen_scene_id, label }`; `chapter_id` страницы части — глава, открывающая часть; обложки — `null` |
| `display_label` | `chapters[]` | «Глава первая — Утро», «Пролог»; `null` у `type: "body"`. Префикс части («ЧАСТЬ ПЕРВАЯ · …») — только если номер главы повторяется в разных частях |
| `display_label` | `chapters[].scenes[]` | «Сцена N», N = 1..M внутри главы |
| `full_text_in_sync` | `chapters[].scenes[]` | `audio.full_text` совпадает со склейкой `units[].text`; `null` — диалоговая сцена. С `@animastor/editor` 0.12.0; [`EDITOR_LAYOUT_V2.md`](EDITOR_LAYOUT_V2.md) §6.6 |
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
| `PATCH /api/v1/book/:bookId/pages/:pageId` | `{ "fields": { "text"?, "style"?, "image.prompt"?, "audio.text"?, "audio.voice"?, "audio"?: null, "hold_seconds"?, "text_layer"?, "text_rendering"? } }` | `200 { saved, book_id, page_id, page, dirty_scenes }`; `400 invalid_page_field { field, message }` (`field` и для слоя: `text_layer.font`, …); `404 page_not_found` | режим `overlay` (по умолчанию): `style`, `image.prompt`, `text_layer.zone`, `text_rendering` → картинка (фон); `text` и остальные поля `text_layer` → ничего. Режим `model`: `text`, `style`, `image.prompt` → картинка. `audio.text`, `audio.voice`, `audio: null` → аудио; `hold_seconds` → ничего |
| `POST /api/v1/book/:bookId/cover` | `{ "title": "…", "author"?: "…" }` | `201 { saved, book_id, page }`; `400 title_required`; `409 cover_exists { page_id }` | новая страница: картинка и аудио |
| `DELETE /api/v1/book/:bookId/cover` | — | `200 { saved, book_id, page_id, cleanup: { complete, failed_steps } }`; `404 cover_not_found` | файлы обложки удаляются (как у удалённой сцены) |
| `POST /api/v1/book/:bookId/chapters/:chapterId/title-page/rebuild` | — | `200 { saved, chapter_id, created, page, dirty_scenes }`; `404 chapter_not_found`; `409 no_title_page` | картинка и/или аудио, если текст изменился |

- **Текст страниц — наложением** (`architecture/VBOOK_FORMAT_V5.md` §6.5, 18.12.2026). `image.prompt` — промпт фона,
  без текста. Правка `text` промпт не трогает. `style` или новая зона без своего `image.prompt` пересобирают промпт,
  только если он был авто; свой промпт остаётся.
- `text_layer` — объект полей поверх текущего слоя: `font` (`pt-serif`, `pt-sans`, `old-standard`,
  `cormorant-garamond`, `playfair`, `lora`, `alegreya`, `ruslan`), `weight` (`regular` | `bold`), `italic`, `size`
  (`"auto"` | 0.02–0.2 высоты), `zone` (`top` | `center` | `bottom`), `align` (`left` | `center` | `right`), `color`
  (`"auto"` | `#rrggbb`), `effect` (`auto` | `none` | `shadow` | `plate`). `null` — умолчания вида. В ответе `page.text_layer`
  всегда полный.
- `text_rendering`: `null` (по профилю языка книги), `"overlay"`, `"model"` (текст пишет модель картинок).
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
  `style`, `image/prompt`, `hold_seconds`, `text_layer/<font|weight|italic|zone|align|color|effect>`, `text_layer`,
  `text_rendering`).

## 4. Плеер

### 4.1 Очередь — `GET /api/v1/book/:bookId/playback-queue`

**Единственный источник очереди плеера** (решение 21). Один элемент на элемент `playback_order`, в том же порядке.
С поправкой 10.12 (`@animastor/player` 0.4.0) плеер показывает элементы с `mode` `ready` (играет медиа) и `preview`
(черновик) и **пропускает** `mode: none`; `playable` — готовность для навигатора, генератора и подписей — не
изменилась. Клиент без поддержки `mode` играет по `playable`, как раньше.

| Поле | Сцена | Страница |
|---|---|---|
| `index`, `kind`, `label`, `chapter_id`, `gen_chapter_id`, `gen_scene_id` | да | да |
| `state` `{audio, image, video}` | состояния готовности (§1) | то же; `video` всегда `none`; без озвучки `audio: none` |
| `playable` | ⇔ `state.audio = ready` | ⇔ готово аудио **или** готова картинка |
| `duration_sec` | точная длина готового аудио; иначе `null` | длина готового аудио; аудио нет / не готово, картинка готова → `hold_seconds`; не играется → `null` |
| `audio` | `{url, version}` с `?v=` — только когда аудио готово, иначе `null` | то же |
| `scene_id`, `storyboard` (URL с `?v=<аудио>.<картинки>`, с `@animastor/player` 0.5.2 — `.t<12 hex>`: версия таймингов юнитов сцены, §4.4), `video` (`{url, version}` или `null`) | да | — |
| `page_id`, `page_kind`, `has_audio`, `hold_seconds` | — | да |
| `image` | — | URL картинки с `?v=`, если готова; иначе **`null`** |
| `mode` (0.4.0) | `ready` ⇔ `playable`; иначе `preview`, если оценка длительности по тексту > 0; иначе `none` | `ready` ⇔ `playable`; иначе `preview`, если `page.text` не пуст; иначе `none` |
| `preview_duration_sec` (0.4.0) | при `preview` — оценка по тексту сцены (`readiness.estimate()`, та же, что у пропорционального сторибоарда); иначе `null` | при `preview` — max(оценка чтения `page.text`, `hold_seconds`); иначе `null` |
| `preview_text` (0.4.0) | — (текстов сцен в очереди нет — они в сторибоарде) | при `preview` — `page.text` (текст картинки, дословно); иначе `null` |

Корень: `book_id`, `build_id`, `total`, **`playable`** (сколько элементов готово), **`preview`** (0.4.0, сколько
элементов в `mode: preview`), `items`, **`background.image`** —
картинка обложки (с `?v=`) или `null` (шторы, решение 15), поля окна импорта из Redis (`total_scenes` — число элементов порядка воспроизведения, `started_scenes`,
`ready_scenes` — всегда 0, `next_idx`). Поля `windows_done` нет (до шага 6 оно ошибочно стояло в примере).
`chunk_id` удалён (шаг 4c). Пример — фикстура шага 2 с готовыми: обложкой (аудио и картинка), сценой 1 пролога,
страницей части (только аудио), эпиграфом (только картинка → держится 8 с = его `hold_seconds`); сцена 2 пролога —
`stale` (текст изменён после приёма), сцена 1 предисловия — `pending`. Версии в примере — заглушки фикстуры.
Пример ниже — до 0.4.0 (без `mode` / `preview_*`); в 0.4.0 у каждого элемента ещё `mode`, `preview_duration_sec`,
у страницы `preview_text`, в корне `preview` — см. пример черновиков после него.

```json
{
  "book_id": "{book}",
  "build_id": "build_{book}",
  "total": 22,
  "playable": 4,
  "items": [
    {
      "index": 0,
      "kind": "page",
      "label": "Обложка",
      "chapter_id": null,
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-6e8b0d9d",
      "state": {
        "audio": "ready",
        "image": "ready",
        "video": "none"
      },
      "audio": {
        "url": "/api/v1/scene/{book}/_pages/pg-6e8b0d9d/audio?v=eeeeeeeeeeeeeeee",
        "version": "eeeeeeeeeeeeeeee"
      },
      "page_id": "pg-6e8b0d9d",
      "page_kind": "cover",
      "has_audio": true,
      "image": "/api/v1/scene/{book}/_pages/pg-6e8b0d9d/image?v=dddddddddddddddd",
      "hold_seconds": 5,
      "playable": true,
      "duration_sec": 3.25
    },
    {
      "index": 1,
      "kind": "page",
      "label": "Титул: Пролог",
      "chapter_id": "ch-c5dfdad3",
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-71112b49",
      "state": {
        "audio": "pending",
        "image": "pending",
        "video": "none"
      },
      "audio": null,
      "page_id": "pg-71112b49",
      "page_kind": "chapter_title",
      "has_audio": true,
      "image": null,
      "hold_seconds": 5,
      "playable": false,
      "duration_sec": null
    },
    {
      "index": 2,
      "kind": "scene",
      "label": "Сцена 1",
      "chapter_id": "ch-c5dfdad3",
      "gen_chapter_id": "ch-c5dfdad3",
      "gen_scene_id": "sc-aa8c6366",
      "state": {
        "audio": "ready",
        "image": "ready",
        "video": "pending"
      },
      "audio": {
        "url": "/api/v1/scene/{book}/ch-c5dfdad3/sc-aa8c6366/audio?v=aaaaaaaaaaaaaaaa",
        "version": "aaaaaaaaaaaaaaaa"
      },
      "scene_id": "sc-aa8c6366",
      "playable": true,
      "duration_sec": 25.176,
      "storyboard": "/api/v1/scene/{book}/ch-c5dfdad3/sc-aa8c6366/storyboard?v=aaaaaaaaaaaaaaaa.bbbbbbbbbbbbbbbb",
      "video": null
    },
    {
      "index": 3,
      "kind": "scene",
      "label": "Сцена 2",
      "chapter_id": "ch-c5dfdad3",
      "gen_chapter_id": "ch-c5dfdad3",
      "gen_scene_id": "sc-b8abb372",
      "state": {
        "audio": "stale",
        "image": "pending",
        "video": "pending"
      },
      "audio": null,
      "scene_id": "sc-b8abb372",
      "playable": false,
      "duration_sec": null,
      "storyboard": "/api/v1/scene/{book}/ch-c5dfdad3/sc-b8abb372/storyboard?v=0.0",
      "video": null
    },
    {
      "index": 5,
      "kind": "scene",
      "label": "Сцена 1",
      "chapter_id": "ch-897b5ae8",
      "gen_chapter_id": "ch-897b5ae8",
      "gen_scene_id": "sc-2871c438",
      "state": {
        "audio": "pending",
        "image": "pending",
        "video": "pending"
      },
      "audio": null,
      "scene_id": "sc-2871c438",
      "playable": false,
      "duration_sec": null,
      "storyboard": "/api/v1/scene/{book}/ch-897b5ae8/sc-2871c438/storyboard?v=0.0",
      "video": null
    },
    {
      "index": 7,
      "kind": "page",
      "label": "Титул: ЧАСТЬ ПЕРВАЯ",
      "chapter_id": "ch-90aac719",
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-cc108c99",
      "state": {
        "audio": "ready",
        "image": "pending",
        "video": "none"
      },
      "audio": {
        "url": "/api/v1/scene/{book}/_pages/pg-cc108c99/audio?v=eeeeeeeeeeeeeeee",
        "version": "eeeeeeeeeeeeeeee"
      },
      "page_id": "pg-cc108c99",
      "page_kind": "part_title",
      "has_audio": true,
      "image": null,
      "hold_seconds": 5,
      "playable": true,
      "duration_sec": 3.25
    },
    {
      "index": 8,
      "kind": "page",
      "label": "Эпиграф: ЧАСТЬ ПЕРВАЯ",
      "chapter_id": "ch-90aac719",
      "gen_chapter_id": "_pages",
      "gen_scene_id": "pg-1de8f658",
      "state": {
        "audio": "none",
        "image": "ready",
        "video": "none"
      },
      "audio": null,
      "page_id": "pg-1de8f658",
      "page_kind": "epigraph",
      "has_audio": false,
      "image": "/api/v1/scene/{book}/_pages/pg-1de8f658/image?v=dddddddddddddddd",
      "hold_seconds": 8,
      "playable": true,
      "duration_sec": 8
    },
    {
      "…": "…"
    }
  ],
  "background": {
    "image": "/api/v1/scene/{book}/_pages/pg-6e8b0d9d/image?v=dddddddddddddddd"
  },
  "total_scenes": 22,
  "started_scenes": 22,
  "ready_scenes": 0,
  "next_idx": 22
}
```

Пример 0.4.0 — книга сразу после разбора TXT (ничего не сгенерировано; фрагмент):

```json
{
  "total": 3, "playable": 0, "preview": 3,
  "items": [
    { "index": 0, "kind": "page", "page_kind": "cover", "gen_chapter_id": "_pages", "gen_scene_id": "pg-6e8b0d9d",
      "state": {"audio": "pending", "image": "pending", "video": "none"}, "audio": null, "image": null,
      "hold_seconds": 5, "playable": false, "duration_sec": null,
      "mode": "preview", "preview_duration_sec": 5, "preview_text": "Повесть\n\nИван Петров" },
    { "index": 1, "kind": "scene", "gen_chapter_id": "ch-c5dfdad3", "gen_scene_id": "sc-aa8c6366",
      "state": {"audio": "pending", "image": "pending", "video": "pending"}, "audio": null,
      "storyboard": "/api/v1/scene/{book}/ch-c5dfdad3/sc-aa8c6366/storyboard?v=0.0", "video": null,
      "playable": false, "duration_sec": null, "mode": "preview", "preview_duration_sec": 21.4 },
    { "index": 2, "kind": "page", "page_kind": "epigraph", "gen_chapter_id": "_pages", "gen_scene_id": "pg-1de8f658",
      "state": {"audio": "none", "image": "pending", "video": "none"}, "audio": null, "image": null,
      "hold_seconds": 5, "playable": false, "duration_sec": null,
      "mode": "none", "preview_duration_sec": null, "preview_text": null }
  ]
}
```

Черновик (`mode: preview`): сцена — тишина на таймере клиента по юнитам сторибоарда (их `duration_ms`
пропорциональны тексту, сумма ≈ `preview_duration_sec`), субтитры и кадры сторибоарда, «Не сгенерировано» на юните
без картинки; страница — `preview_text` крупно поверх штор на `preview_duration_sec`. Аудио черновика не
запрашивается. Метка «Черновик», поведение — `05-frontend/PLAYER_STATE.md` «Черновой просмотр».

Страница играет **одной картинкой на всю длительность** со своим аудио; без готовой картинки — шторы. Переход к
следующему элементу — по окончании `duration_sec` (черновик — `preview_duration_sec`). Когда сгенерируется новое, очередь запрашивается
снова (после события прогресса или по таймеру); URL с новой версией — новый файл.

### 4.2 Медиа

- `GET /api/v1/scene/:bookId/:chapterId/:sceneId/audio` — mp3 элемента (для страниц `chapterId = _pages`).
- `GET /api/v1/scene/:bookId/_pages/:pageId/image` — картинка страницы по точному имени
  (`{book}__pages_{pg}_page.png`); у страницы `overlay` — итог с текстом (`{book}__pages_{pg}_page.t<h12>.png`,
  рисуется при первом запросе; не вышло — фон). Новый текст — новый файл и новый ETag. Для сцены — картинка первого
  юнита, у которого она есть.
- `GET /api/v1/iu-image/:bookId/:chapterId/:sceneId/:unitId` — картинка юнита по точному имени.
- Картинки отдаются с `ETag`, `Last-Modified`, `Cache-Control`; `If-None-Match` с тем же ETag → `304`; файла нет →
  `404`. Брать URL из очереди / сторибоарда (с `?v=`), не собирать самим.

### 4.3 `GET /api/v1/scene/:bookId/:chapterId/:sceneId/status`

`audio_ready` / `image_ready` / `video_ready` — `true` только при `ready`; новые
`state {audio, image, video}` и `version {audio, image, video}`.

### 4.4 Сторибоард — `GET /api/v1/scene/:bookId/:chapterId/:sceneId/storyboard`

Юниты, их текст и порядок — из JSON книги (правка в редакторе или ассистентом видна сразу). У юнита —
`image {url (с ?v=), state}`. Корень: `duration_sec` (точная длина готового аудио или `null`), `duration_source`,
`timing_mode`. GET ничего не пишет.

**Тайминги юнитов — одни для `/storyboard` (плеер) и `/timings` (редактор)** (`@animastor/player` 0.5.1, 19.12.2026;
одна функция `sceneTimings`, `05-frontend/PLAYER_STATE.md` «Тайминги юнитов»):

- аудио сцены готово **и** у **каждого** юнита есть строка `image_units` с `end_ms > start_ms` → эти строки (`end_ms`
  не дальше конца аудио), `timing_mode: "measured"`;
- иначе — доли длины текста от длительности сцены (готового аудио или черновой оценки), `timing_mode: "proportional"`.
  Строки частично не используются.
- `start_ms` / `end_ms` у юнита сторибоарда всегда числа (не `null`); `duration_ms` = `end_ms − start_ms`.

До 0.5.1 `/storyboard` брал строки PG частично и отдавал `start_ms: null` юнитам без строки, а `/timings` в этом случае
считал доли текста: редактор и плеер расходились (`reports/2026-12-19/player-subtitles-out-of-sync.md`).

**Ручные границы — `PUT /api/v1/scene/:bookId/:chapterId/:sceneId/timings`** (`@animastor/player` 0.5.2, 19.12.2026;
`reports/2026-12-19/apk-0.8.15-and-manual-timings.md`). Тело `{build_id, units: [{unit_id, start_ms, end_ms}]}`:

- в теле **все** юниты сцены, каждый один раз; порядок — из JSON книги (не из тела). Иначе 400 `units_mismatch`
  (`missing`, `extra`);
- без промежутков: юнит начинается там, где кончился предыдущий (только у первого может быть отступ от 0); конец дальше
  аудио обрезается по концу аудио;
- каждый юнит ≥ **200 мс**, иначе 400 `invalid_timings` (`unit_id`, `start_ms`, `end_ms`, `min_ms`);
- аудио сцены не готово → 409 `audio_not_ready` (оценку по тексту не сохраняем);
- при ошибке ничего не пишется. Успех → пишутся все юниты, сцена читается как `measured`; ответ `{units, recalculated:
  true, timing_mode: "measured"}`.

До 0.5.2 граница, дотянутая до соседа или за него, «лечилась» в юнит 50 мс, а дотянутая до конца аудио — в перекрытие.

**Версия таймингов в `?v=` сторибоарда** (0.5.2): `GET /playback-queue` дописывает к версии сторибоарда `.t<12 hex>` — md5
строк `image_units` сцены `(unit_id, start_ms, end_ms)` (хост `iu-repo.getSceneTimingTokens`, один запрос на книгу). Ручная
правка и новая приёмка аудио меняют URL. Плееры сравнивают очередь вместе с этим URL (web `queueSignature`, android
`queuePlaysDifferently`) и при показе «Плеера» перечитывают сторибоард.

**Новая озвучка после ручной правки:** приёмка `audio_merge` пишет тайминги нового аудио всем юнитам сцены
(`orchestration-v2/iu-timings.writeUnitTimings`), ручные границы заменяются: к новому аудио они не подходят. Перенос ручных
границ на новое аудио не делаем.

### 4.5 `GET /api/v1/book/:bookId/assets-state`

Счётчики — по готовности над `playback_order` (скоупы `book` / `chapter` / `scene`, страницы включены).
`audio_ready` и т. п. — число `ready`; новые `total`, `states {audio|image|video: {ready, stale,
pending, missing, none}}`, `scenes {…}`, `pages {…}`. `audio_placeholder` и `states.*.placeholder` удалены
(решение 23, `@animastor/player` 0.4.0; клиент читает отсутствие как 0). Удалены `total_chunks`, `audio_ready_real`,
`scope_audio_ready_real`, `cover_iu_total` / `cover_iu_ready`.

### 4.6 Состояния картинок — `GET /api/v1/book/:bookId/image-states`

Для карусели редактора (§8): одним запросом — состояние и версия картинки каждого модуля и страницы. Доступ — как у
остальных `GET /book/:bookId/…`, `Cache-Control: no-store`. На проде с 2026-12-17 (backend `44c228b9`, образ `deploy-44c228b`).

```json
{ "book_id": "ba_1", "build_id": "build_ba_1", "items": [
  { "gen_chapter_id": "_pages", "gen_scene_id": "pg-54dedf4e", "units": { "page": { "state": "ready", "version": "dca5337c540f0aee" } } },
  { "gen_chapter_id": "ch-1", "gen_scene_id": "sc-1", "units": {
    "iu-0a0a0a0a": { "state": "stale", "version": "dd489735717cc7d5" },
    "iu-0b0b0b0b": { "state": "pending", "version": null } } } ] }
```

- `items` — сцены и страницы в порядке генерации (`playback_order`); страница — пара `_pages` / `page_id`, модуль `page`.
  Элемент без картинок — `units: {}`.
- Источник — та же готовность (§1), только слой `image`: аудио и видео не считаются. Путей и имён файлов в ответе нет.
- Страница `overlay` (`architecture/VBOOK_FORMAT_V5.md` §6.5): `state` — состояние фона; `version` — версия итога (фон +
  текст и слой). Новый текст оставляет `ready` и меняет `version`; новая зона даёт `stale`.
- `state`: `ready`; `stale` — картинка есть, данные кадра с тех пор изменились (или генерация её не принимала); `missing` —
  принята для текущих данных, файла нет; `pending` — картинки нет. Устаревшая запись без файла — тоже `pending`.
  `no_reference` (с 2026-12-18, ветка `feat/image-refs-auto`, не выкачено) — картинка нарисована по тексту за неимением узла для
  референсов, рядом `reason: "no_reference_worker"` ([`IMAGE_REFERENCES.md`](../architecture/IMAGE_REFERENCES.md) §8.1). Это не
  `stale`: показывать как обычную картинку, можно с пометкой. Неизвестное фронту состояние — как `ready`. Web и Android
  (`feat/image-refs-auto-ui`, 2026-12-18) показывают `no_reference` без приглушения с плашкой «без референса» / «Модуль N · без
  референса» (не «Устарело»); подсказка — «Нарисован по описанию героя, без референса».
- `version` — версия файла на диске, и у `stale` тоже; файла нет → `null`. В очереди плеера и сторибоарде `version` / `?v=` прежние.
- `404` — книги нет; `503 image_states_unavailable` — состояние сейчас не прочитать (PG недоступен).

## 5. Прогресс генерации (`GET /generate/progress`, `/generate/stream`)

- `commands[].labels.chapter_label` / `scene_label` — подписи из того же хелпера (язык книги). Скоуп-страница:
  `scene_label` — подпись страницы, `chapter_label` — её глава (у обложки — `null`).
- `commands[].scenes[]` — у каждой строки `label` («Сцена 1», «Титул: Глава первая»); строки страниц — с
  `chapter_id: "_pages"`, показывать по `label`, не по id.
- `commands[].by_layer[layer].items = { scenes: { done, total }, pages: { done, total } }` — сцены и страницы
  раздельно (книга из 12 сцен и 10 страниц — «сцены 12, страницы 10», а не «22 аудио»). Прежние `ready` / `total` /
  `percent` — по заданиям, как раньше.
- `commands[].image_refs_text = [{hero_id, look, name, reason}]` — герои, нарисованные в кадрах команды по тексту
  (`reference_broken` | `auto_exhausted` | `auto_failed` | `clothes_empty`); `commands[].image_path` — `null` или
  `{image_profile: "passport", reason: "no_reference_worker"}`, если команда рисовала по тексту за неимением узла
  ([`IMAGE_REFERENCES.md`](../architecture/IMAGE_REFERENCES.md) §5.4, §8.1; 2026-12-18, не выкачено). Фронты (`feat/image-refs-auto-ui`):
  в строке «Изображения» — «По тексту: имя — причина» по каждому `image_refs_text`, в настройках слоя и Генераторе — «Картинки
  рисуются по референсам героев» / «Картинки рисуются по описанию: нет подходящего GPU-сервера» по `image_path_reason`.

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
| ответы `/bootstrap`, `/bootstrap-next-window`: `chapters[].chapter` (алиас `chapter_id`) | удалён в шаге 6; `chapters[]` — `chapter_id`, `title`, `segment_index`, `display_label`, `status`, `scene_count` (клиенты список не читают) |
| строки прогресса с `type: "cover"` на фронтах | строки по `label` |
| fallback `chapter_id ?? chapter`, обход глав в `sceneRefs()` | `playback_order[]` |
| `GET /api/v1/chunk/:id`, `/chunk/:id/audio`, `/image`, `/video`, `/storyboard` (android `BackendApi.kt:15–39`) | **удалены** (шаг 4c, записей-чанков в Redis нет): очередь — `/playback-queue`, медиа — scene-маршруты, сторибоард — scene-маршрут |
| `playback-queue.items[].chunk_id`, `audio.ready` | удалены; `state`, `playable`, `audio` = `null` пока не готово |
| готовность «файл есть» (`/status.audio_ready` по файлу, placeholder = готово) | `state.*` (§1); placeholder — не готово |
| `assets-state.total_chunks`, `audio_ready_real`, `scope_audio_ready_real` | `total`, `audio_ready` (уже без placeholder), `audio_placeholder`, `states` |
| кэш медиа по `build_id + chapter:scene:unit` | кэш по URL с `?v=` |
| `book.layer_config` из `book.json` | из PG (то же поле `GET /book`); `PUT /layer-config` → `409` для незарегистрированной книги |

## 7. Работы шага 5 по экранам (web и android одинаково)

> **Web — сделано 08.12** (ветка `animastor-web` `feat/vbook-v5`, не влита; отчёт `reports/2026-12-08/v5-step5-web.md`;
> файлы и что повторить в android — `architecture/ANDROID_WEB_PARITY.md`, раздел «VBook 5 — шаг 5 (web) → шаг 6
> (Android)»). Android — сделано 08.12 (0.4.0 (27), `b482c03`..`dfcef0a`; отчёт `reports/2026-12-08/v5-step5-android.md`).

| Экран | Что сделать |
|---|---|
| Плеер | очередь **только** из `playback-queue`; играть `playable`, пропускать остальное; страница — картинка на `duration_sec` + её аудио; `image: null` → шторы; фон до старта — `background.image`; медиа по URL из ответа (с `?v=`), кэш по URL; перезапрос очереди после прогресса; убрать обложку-главу, `cover_*`, `chunk_id`, вызовы `/chunk/*` и свою логику готовности |
| Навигатор / сторибоард | состояние элемента — `state` очереди / `/status` (не «файл есть»); картинки юнитов — `image.url` сторибоарда; список из `playback_order` с `label`; страницы — отдельные строки; подписи глав — `display_label`; убрать `scene_list`, `is_special`, `display_*`, fallback-обход глав |
| Генератор | счётчики `assets-state` — по готовности (`states`, `audio_placeholder`), без `*_real` и `total_chunks`; скоупы «книга / глава / с текущей позиции» — позиция может быть страницей (`_pages`, `page_id`); прогресс по `label`, счётчики `items.scenes` / `items.pages`; `assets-state.pages`; без `cancel-worker type:cover` |
| Редактор | панель страницы (`PATCH /pages/:pageId`: текст, текст для голоса, голос, стиль, промпт, `hold_seconds`, «без озвучки»); «Добавить обложку» / «Удалить обложку»; «Пересобрать титул» у главы; название главы — `title`; настройки слоёв — `book.layer_config` из `GET /book`, `PUT /layer-config` может ответить `409 book_not_registered` |
| Импорт | сводка глав по `display_label`; android — убрать `GET /book/:id/cover` и `lazyParse*` |

## 8. Лента редактора (карусель, 2026-12-12)

**Страница = один элемент ленты редактора.** Редактор ходит по одной плоской ленте, построенной из `playback_order[]`:

- сцена → её юниты по порядку в JSON (сцена без юнитов — один пустой элемент, чтобы стрелки её не пропускали);
- страница (обложка, титул части, эпиграф, титул главы) → **один** элемент: пара `_pages` / `page_id`, `label` с сервера.

Порядок — только серверный. `chapters[].scenes[]` читается как справочник содержимого сцен; искать по нему соседа
нельзя. Подпись страницы — `label`; у юнита серверной подписи нет, показывается «Модуль N» внутри сцены, как раньше.

| Что | Как |
|---|---|
| Код | web `features/editor/editorTape.ts`, Android `ui/EditorTape.kt` — одни и те же случаи в тестах |
| Карусель, стрелки, зум | соседние элементы ленты; переход страница ↔ сцена в обе стороны |
| Rail (десктоп web) | отрезок ленты: сцена и страницы прямо перед ней |
| Картинка страницы | `GET /scene/:book/_pages/:page_id/image` (§4.2), и карточка, и зум; `404` → «Не сгенерировано». URL при перегенерации не меняется — ревалидация по `ETag` |
| Устаревшая картинка (web, 2026-12-17) | состояния и версии — `GET /book/:id/image-states` (§4.6), один запрос на книгу; `stale` → картинка приглушена, «Устарело»; адреса картинок и превью несут `&v=<version>`, поэтому новый кадр виден сразу. Вид и моменты перечитывания — [`EDITOR_LAYOUT_V2.md`](EDITOR_LAYOUT_V2.md) §7.5. Android — GAP |
| Панель | **решение отменено 2026-12-12**, см. ниже. Web — с 2026-12-13 по редактору V2; Android до задачи 10: вместо вкладок — поля страницы (§3); на обложке ещё «Удалить обложку», на титуле главы — «Пересобрать титул» (глава — `chapter_id` элемента `playback_order`) |
| Таймлайн | `GET /scene/:book/_pages/:page_id/waveform`, озвучка целиком, без маркеров и сброса; `audio: null` или файла нет → скрыт. `/timings` для страницы не запрашивается |
| Плеер | `seekToPosition("_pages", page_id, 0)` — та же перемотка, что из Навигатора; страница вне очереди (`mode: none`) движок не трогает |
| Нет выбранной позиции | первый элемент `playback_order` |
| Несохранённая правка | web — остаётся в общем черновике книги, вопроса нет, своей «Сохранить» у панели нет ([`EDITOR_LAYOUT_V2.md`](EDITOR_LAYOUT_V2.md) §6); Android до задачи 9 — сбрасывается при переходе, как у юнита |

### Отменено: «вместо вкладок — поля страницы» (решение владельца 2026-12-12)

Строка «Панель» выше убирала со страницы и кнопки всей книги — Герои, Локации, Глобальные. В редакторе V2 вкладок нет,
кнопки книги видны на любой единице, поля страницы — в быстром блоке:
[`EDITOR_LAYOUT_V2.md`](EDITOR_LAYOUT_V2.md) §3, §4. Черновик общий и переживает переходы (там же, §6.5; на web — с
2026-12-12). Остальное в §8 — лента, карусель, картинки, плеер — действует.

**Отмена выполнена на web** 2026-12-13 (задача 7, web `28c48f4`): на странице видны «Герои», «Локации», «Книга», её поля —
в быстром блоке и под «Ещё»; тест `EditPage.pages.test.tsx` закрепляет новое поведение. На Android прежняя панель — до
задачи 10 (`EDITOR_LAYOUT_V2.md` §12).

### Вид карточки (2026-12-12)

- **Без картинки** (нет файла, `404`, ошибка загрузки) — вместо иконки `image-off` «бумажный» фон (`#F3ECD9`) и
  `page.text` по центру: шрифт с засечками, переносы строк как в тексте, длинный текст обрезан многоточием.
  Плашка «Не сгенерировано» остаётся снизу. У обложки первая строка крупнее.
- **Метка типа** — у любой карточки страницы, и у готовой тоже: сверху слева небольшая полупрозрачная плашка по
  `page_kind` — «Обложка» / «Титул главы» / «Титул части» / «Эпиграф»; неизвестный или пустой `kind` — «Страница».
  Ключи i18n `page_kind_*` (ru/en), на Android — те же ключи `strings.xml`. Плашка статуса — снизу, они не пересекаются.
- **Юнит сцены без картинки** — первые строки `unit.text` тем же «бумажным» стилем вместо иконки (не больше трёх).
- Текст для бумаги берётся из книги: `page.text` (web `findPage`, Android `BookData.findPage`) и `unit.text`;
  `page_kind` — из элемента `playback_order`. Сервер и формат не меняются.
- Десктоп web: тот же «бумажный» вид у большого холста (место карточки в десктопной раскладке).

