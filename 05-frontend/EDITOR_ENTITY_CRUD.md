# Editor: Manual Entity Add/Delete

> **Editor V2 (decided 2026-12-12; web — done 2026-12-13, `28c48f4`; Android — tasks 10–12):** the tabs, the
> floating "+" and the "−" inside tabs are gone; what is said about them below is true for Android only. Units and
> scenes are added and deleted from the "⋮" menu of the current carousel card, chapters in the "Chapter" sheet — see
> [`EDITOR_LAYOUT_V2.md`](EDITOR_LAYOUT_V2.md) §5, §9. The backend API below stays.

A unified UI pattern for manually adding and deleting **characters, locations, and voices**
on the "Editor" page — directly within existing selector tables.
The pattern is designed for reuse when adding/deleting **Units** and **Scenes**.

Platforms: **web** (`frontends/app`) + **Android** (`frontends/android`), identical UX.

---

## UX Pattern

```
Table
 └── Add (+) overlay button in the top-right corner
       ↓
     Modal/Dialog (form based on entity JSON schema)
       ↓
     Save (required field validation + ID uniqueness)
       ↓
     Table updates without page reload

Table row
 └── [−] ID   (compact "−" button, soft red accent, left of ID)
       ↓
     Confirmation Dialog ("Delete character/location/voice?")
       ↓
     Entire JSON entity object is deleted → table updates immediately
```

Key requirements:

- **"+"** — round, overlay/absolute relative to the table container: does not take
  space in layout, first table row does not shift.
- **Add dialog** — modal, not a separate screen with "Add → Back".
- **Deletion** — only via confirmation dialog; the entire entity is deleted
  (entire JSON object), no dangling/partial data.
- **ID** — valid entered ID is used as-is; free-form input
  (e.g., Cyrillic) is transliterated to snake_case via existing
  transliteration (see below).
- Other selectors/tables state is not broken; if the selected entity is deleted —
  selection is correctly cleared.

---

## Backend API

Routes registered in `backend/src/routes/book-routes.cjs`
(sub-registrar `backend/src/routes/book/entity-crud-routes.cjs`):

| Method | Path | Action |
|---|---|---|
| `POST` | `/api/v1/book/:bookId/entities/:kind` | Add entity `kind` ∈ `characters` \| `locations` \| `voices` |
| `DELETE` | `/api/v1/book/:bookId/entities/:kind/:id` | Delete entity entirely |

- Writes go through the **existing** `book.saveBookBundle` — no parallel save
  mechanism is created; book JSON structure is unchanged.
- POST: required field validation (per entity schema) + ID uniqueness check
  → `409` on duplicate.
- DELETE: entire JSON object removed; when collection is empty, file is
  deleted normally (`saveBookBundle` behavior).

### `rev` и `if_rev` (сцена, страница, локация)

С `@animastor/editor` 0.13.0 (задача 13в; правила фронта — `EDITOR_LAYOUT_V2.md` §6.3).

- `rev` — целое в самом объекте файла книги; нет в файле — 0. Формат книги не меняется: поле необязательное, старые книги
  не переписываются.
- Растёт на 1 при каждой записи, которая **изменила** содержимое: `PATCH` сцены, модуля, страницы, локации,
  `POST` / `DELETE …/units`, `full-text/rebuild`, пересборка титула, назначение облика, `PUT /book`, правка ассистента.
  Запись тех же значений `rev` не меняет и ничего не делает устаревшим. `rev` из тела запроса не учитывается.
- Название главы идёт через адрес сцены и её `rev` не трогает.
- `GET /book` отдаёт `rev` у каждой сцены, страницы и локации.

| Запрос | Чей `rev` |
|---|---|
| `PATCH /book/:id/scene/:ch/:sc` с `unit_id` и без | сцены |
| `PATCH /book/:id/pages/:pageId` | страницы |
| `PATCH /book/:id/locations/:locationId` | локации |

- Тело принимает необязательный `if_rev` (целое ≥ 0, иначе 400 `bad_request`). Нет или `null` → запись без проверки:
  старые APK работают как раньше.
- Совпал → 200, в ответе новый `rev`. Он же — в ответах `POST` / `DELETE …/units` и `full-text/rebuild`.
- Не совпал → 409, ничего не записано: `{ "error": "rev_conflict", "code": "rev_conflict", "message", "rev", "current" }`.
  `current` — сохранённые поля цели: модуль при `unit_id`, сцена без `units`, страница, локация.
- У героя `rev` другой — хэш файла, строка, не хранится (`architecture/VBOOK_FORMAT_V4.md` §8.2).

### События книги

Код — backend `dbf4c451` (задача 13г); на проде с 2026-12-13, образ `deploy-630e804`. Правила фронта — `EDITOR_LAYOUT_V2.md`
§6.3.

Каждая запись книги объявляет себя через Redis pub/sub (`animastor:book-events:<book_id>`): маршруты редактора, модули,
`full-text/rebuild`, страницы, локации, герои, ассистент, импорт, конец команды генерации. Redis здесь — только для
временного: событие не хранится, недоступный Redis запись не ломает. Повторный импорт уже существующей книги ничего не
пишет, тайминги и `layer-config` лежат в PG, а не в книге, — событий у них нет.

**`GET /book/:id/events`** — SSE.

| Сообщение | Когда |
|---|---|
| `{"type":"ready","version"}` | сразу после подключения и после восстановления подписки сервера на Redis |
| `{"type":"book_changed","book_id","version","targets":[{"kind","id","rev"}],"client_id"?}` | после каждой записи |
| комментарий `: ping` | каждые 25 с |

- `kind`: `book` (метаданные, структура, библия), `chapter`, `scene` (`id` — `глава/сцена`, модули внутри неё), `page`,
  `location`, `hero` (`rev` — строка), `generation` (`id` — команда). Удалённый элемент — `rev: null`. Изменений больше
  100 или сравнить не с чем — одна цель `book` с `rev: null`. Запись без изменений — `targets: []`.
- Сервер сам закрывает поток через час, клиент подключается снова. nginx: отдельный location, без буфера, чтение до
  3700 с (`animastor-deploy`).

**`GET /book/:id/version`** → `{"version": N}` — запасной путь. Число растёт при каждой записи и назад не идёт; само по
себе ничего не значит, сравнивать только с прежним.

Обоим нужен вход: без него 401, чужая книга — 403, негодный id — 400, Redis недоступен — 503 `events_unavailable`.

**`X-Client-Id`** — `[A-Za-z0-9_-]{8,64}`, случайный на вкладку или процесс. Клиент шлёт его во всех записях, сервер
возвращает в `client_id` события, чтобы клиент узнал свою правку. Негодный или отсутствующий не мешает записи — событие
будет без `client_id`. Без него же — конец генерации и фоновые окна импорта. Это не право доступа.

### 400 `scene_fields_in_unit`

С `@animastor/editor` 0.14.0 (задача 13б). `PATCH /book/:id/scene/:ch/:sc` с `unit_id` и полями сцены — `scene_title`,
`style`, `participants`, `location`, `env`, `voice`, `full_text`, в том числе вложенными (`location.id`), — отвергается
целиком:

```json
{ "error": "scene_fields_in_unit", "code": "scene_fields_in_unit", "fields": ["style"], "message": "…" }
```

Раньше сервер писал их в модуль: модуль портился, правка сцены терялась. Так делали APK ≤ 0.7.3 — они перестанут
сохранять правки «Сцены» и «Аудио», нужно обновление.

### ID Generation

`backend/src/utils/entity-id.js` — **reuses the existing** transliteration
function `cyrToLatin` (`backend/src/utils/string-utils.js`) + snake_case:

- Entered ID already in accepted format → used as-is.
- Free-form input (e.g., "Mikhail Aleksandrovich Berlioz") →
  transliteration + snake_case → `mikhail_aleksandrovich_berlioz`.

No new transliteration function was written — backend utility is reused.

---

## Web (`frontends/app`)

Reusable components in `frontends/app/src/lib/entityEditor.tsx`:

- `EntityAddButton` — round "+" (overlay over table).
- `EntityDeleteButton` — compact "−", soft red accent.
- `EntityEditorDialog` — modal form, built from entity field schema.
- `DeleteConfirmDialog` — confirmation dialog with dynamic entity text.

`frontends/app/src/features/editor/hooks/useEntityDialogs.ts` (requests, state) and
`features/editor/EditorDialogs.tsx` (dialogs), mounted by `pages/EditPage.tsx`:

- Field schemas for three entities (`ENTITY_SCHEMAS` in `frontends/app/src/lib/entityEditor.tsx`)
  built from **current** editor JSON models (legacy demo data keys
  like `base_appearance` / `cinematic_space` are excluded from schema):
  - character: `passport.appearance`, `passport.clothes`, `passport.video_tokens`;
  - location: `description`, `environment.time`, `environment.season`,
    `environment.lighting`, `environment.weather`, `environment.mood`,
    `environment.atmosphere`;
  - voice: `instruction`.
  ID — free-form input field (valid format used as-is, otherwise —
  server-side transliteration).
- "+" in top-right of each table; delete button in card header
  left of ID (no overlap with "+").
- After save/delete — table update from local state (no reload).
- Guard: entity deleted after last load is skipped during PATCH
  (otherwise 404 would break entire save).

Styles — `frontends/app/src/styles/base.css` (`.edit-entity-*` classes),
strings — `frontends/app/src/app/i18n.ts` (ru/en), "−" icon — `IconMinus`
in `frontends/app/src/app/icons.tsx`.

---

## Android (`frontends/android`)

- `repository/BackendApi.kt` + `repository/Repository.kt` — CRUD methods
  (`createEntity` / `deleteEntity`).
- `res/layout/fragment_edit.xml` — floating "+" (overlay over table).
- `res/drawable/bg_entity_add.xml` (round button), `res/drawable/ic_remove.xml`.
- `ui/EditFragment.kt`:
  - `EntityKind` enum + `EntityDef`/`EntityField` (field schemas) — unified mechanism for three entities;
  - add dialog — following existing pattern (TextInputLayout, Editor design);
  - confirmation dialog — "Delete …?" / Cancel / Delete;
  - delete button in card header left of ID;
  - table updates after save/delete, guard against PATCH of deleted entity.
- Strings — `res/values/strings.xml` + `res/values-ru/strings.xml`.

---

## Extension to Unit / Scene

Adding a new entity requires:

1. backend: `kind` in `entity-crud-routes.cjs` (field schema for validation);
2. web: field schema in `ENTITY_SCHEMAS`, request in `useEntityDialogs.ts` (form is built automatically);
3. Android: entry in `entityFields` + strings.

Separate dialogs/buttons per entity are not needed.
