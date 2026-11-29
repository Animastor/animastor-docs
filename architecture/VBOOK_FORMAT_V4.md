# VBook v4 — «файл на героя» (ADR)

Статус: **решение принято; шаги 1 (формат, `vbook-runtime` 0.5.0), 2 (анализ пишет героев, `ai-analysis` 0.2.0),
3 (генерация читает героев, `generation` 0.3.0) и 4 (API героя, `editor` 0.5.0, `assistant` 0.3.0) сделаны в ветке
`feat/vbook-v4` `animastor-backend` (14.11, 16.11, 17.11, 18.11) и не выкачены, шаги 5–6 не начаты** (решение —
2026-11-12; порядок работ и ответы владельца уточнены 13.11 — §12, §13; что именно сделано шагом 1 и что он показал —
§12а, шагом 2 — §12б, 2б — §12в, §12г, шагом 3 — §12д, шагом 4 — §12е; решения владельца 18.11 — §13). §12 — задания кодерам по
репозиториям с критериями приёмки. Карточка героя — [`../05-frontend/HERO_CARD.md`](../05-frontend/HERO_CARD.md).

База: `main` + `feat/behaviour-p0` (поведения, [`VBOOK_BEHAVIOUR.md`](VBOOK_BEHAVIOUR.md)) + `feat/voice-references`
(референсные голоса, `architecture/VOICE_REFERENCES.md` — документ живёт в этой ветке, коммит `01ec63e`; в main на
13.11 ни одна из веток не влита). Порядок влития — §12. Ссылки на код v4 — по веткам поверх `feat/voice-references`
(`@animastor/vbook-runtime` 0.4.0, `@animastor/editor` 0.4.0).

Схема героя: [`schemas/animastor.character-1.schema.json`](schemas/animastor.character-1.schema.json), примеры —
[`yura`](schemas/examples/yura.json), [`narrator`](schemas/examples/narrator.json),
[`shop_women`](schemas/examples/shop_women.json).

---

## 1. Решения владельца (не пересматриваются)

1. Один JSON на героя: `characters/<id>.json` внутри `.vbook`. В нём всё про героя: паспорт, голос, поведение, алиасы,
   ссылки на референсы.
2. Диктор — тоже герой (`role: narrator`).
3. Бинарники (wav, png) в `.vbook` не кладутся. Референсы лежат в контенте: `build_<book_id>/voices/<id>/…`, позже
   `build_<book_id>/refs/images/<id>/…`. В файле героя — текстовая ссылка + sha256 + `locked`. Нет файла или не совпал
   хэш → референс можно перегенерировать по явной команде.
4. **Миграции 3.1 → 4 нет** (уточнение 12.11): клиентских книг нет, всё будет перегенерировано. Импорт TXT сразу
   создаёт v4. Открытие или импорт книги 3.1 — понятная ошибка.
5. **Совместимой API-проекции нет**: API, web и Android меняются вместе, одним релизом.
6. `manifest.vbook_version = 4`.
7. Поле `voice.reference` общее с задачей «референсные голоса» (§5.2).

## 2. Суть

v4 — единственный формат. Герой — один объект на всех уровнях: файл `characters/<id>.json` на диске и в архиве,
элемент `book.heroes[]` в памяти, элемент `heroes[]` в API. Карты `characters` / `voices` / `behaviors` и файл
`mentions.json` исчезают как самостоятельные данные.

---

## 3. Раскладка архива и каталога книги

```
manifest.json            vbook_version: 4
book.json                structure.chapters_order + structure.characters_order (подсказка порядка)
bible.json               необязателен
locations.json           необязателен
behaviour.json           глобальное поведение: defaults + глобальные правила (§6.3)
characters/
  narrator.json          диктор — создаётся всегда
  yura.json              один файл на героя
chapters/
  ch-XXXXXXXX.json  chapter.looks, scene.looks, scene.look_patch — назначение обликов (§4a)
source.txt               необязателен (исходный текст для продолжения анализа)
```

- **Единый корень.** Писатель кладёт файлы в корень zip — без `import_<ts>/` и любого другого префикса. Читатель
  принимает только такой архив: `manifest.json` обязан лежать в корне, иначе отказ `manifest_not_in_root`.
- **Точные пути.** Поиск «по окончанию имени» (`keys.find(k => k.endsWith(name))` в `index.js`
  `buildBookFromBundle`) удаляется: он принимает `notebook.json` за `book.json`, а в v4 принял бы
  `characters/book.json` за метаданные книги.
- **Версия.** `manifest.vbook_version` — целое `4` (ключ существующий, его читает `book-model.cjs`
  `getBookIdentity`). Читатель принимает `4`, `"4"`, `"4.x"`. Всё остальное — §9. Поле `book.json.version` не
  используется и новыми книгами не пишется.
- **Одно написание — `behaviour`**: файл, ключи, модули, API, документы. `behavior` / `behaviors` / `behavior_rules`
  из кода и API удаляются (§12).
- **Белый список.** В архив и из архива идут только перечисленные имена. Экспорт перестаёт архивировать каталог
  книги целиком (`export-routes.cjs` `addDirToZip(zip, bookDir, '')`); импорт перестаёт писать на диск произвольные
  записи архива и сохраняет книгу только объектным путём (`saveBookBundle(book)`); режим «raw files»
  (`saveBookBundle(book, files)`) удаляется.
- **Порядок героев.** Источник истины о составе — каталог `characters/`. Порядок показа —
  `book.json.structure.characters_order` (массив id), это подсказка: сначала id из списка, у которых есть файл, затем
  остальные по алфавиту; диктор всегда первый. Лишние и отсутствующие id в списке — не ошибка. Поэтому добавление
  героя — запись одного файла, а рассинхронизация списка лечится следующим сохранением книги.

---

## 4. Файл героя — `animastor.character/1`

```json
{
  "schema": "animastor.character/1",
  "id": "yura", "name": "Юра", "role": "protagonist",
  "aliases": ["Юрий"],
  "passport": { "appearance": "…", "clothes": "…", "video_tokens": ["man"],
                "provenance": { "appearance": { "origin": "text", "basis": "explicit", "quote": "…", "source_offset": 1234 },
                                "clothes": { "origin": "imagined", "basis": "inferred" },
                                "video_tokens": { "origin": "imagined", "basis": "inferred" } } },
  "voice": {
    "timbre": "…", "manner": "…",
    "reference": { "file": "voices/yura/ref_02.wav", "sha256": "…", "ref_text": "…", "source": "designed",
                   "model": "…", "seed": 0, "verification": "passed", "locked": true }
  },
  "behaviour": { "profile": { "baseline": "…", "quirks": [], "reactions": [] }, "rules": [] },
  "image_refs": [ { "file": "refs/images/yura/portrait_01.png", "sha256": "…", "kind": "portrait", "locked": true } ],
  "notes": ""
}
```

| Поле | Обяз. | Смысл | Идёт в генерацию |
|---|---|---|---|
| `schema` | да | ровно `animastor.character/1` | — |
| `id` | да | на него ссылаются `scene.participants`, метки говорящих, PG, артефакты | да |
| `name` | нет | имя для людей | нет |
| `role` | нет | свободный текст; `narrator` зарезервировано за диктором | нет |
| `aliases` | нет | как автор называет героя в тексте (бывший `mentions.json`, §7) | анализ (сопоставление героев) |
| `passport` | нет | базовая внешность: `appearance`, `clothes`, `video_tokens` (массив 1–4) | картинки, видео |
| `passport.provenance` | нет | откуда каждое поле паспорта (§4b): `{appearance\|clothes\|video_tokens: {origin, basis?, quote?, chapter_id?, scene_id?, unit_id?, source_offset?, confidence?}}` | нет |
| `looks` | нет | именованные облики — перекрытия паспорта (§4a) | картинки, видео |
| `voice` | нет | `timbre`, `manner`, `reference` (§5) | аудио |
| `behaviour.profile` | нет | характер: `baseline`, `quirks`, `reactions` | нет (ассистент) |
| `behaviour.rules` | нет | правила героя (§6.2) | видео (через `unit.behaviour`) |
| `image_refs` | нет | референс-картинки (§5.3) | пока нет |
| `notes` | нет | заметки человека | **никогда** |

Герой может иметь любую комбинацию блоков: только голос (диктор, эпизодический говорящий), только паспорт
(молчаливый персонаж), всё сразу. «Настоящий персонаж сцены» = герой с `passport`; только такие входят в реестр
персонажей анализа (`snake-guard`, слияние между окнами, сборка промптов картинок и видео).

**Id и имя файла.** Id — канонический snake_case `^[a-z0-9]+(?:_[a-z0-9]+)*$`, до 64 символов (`CANONICAL_ID_RE`,
сейчас `packages/animastor-editor/src/entity-id.js`; переезжает в `vbook-runtime`). Имя файла — ровно `<id>.json`;
несовпадение имени и внутреннего `id` — файл битый (§10.3). Зарезервированы и не могут быть id героя: `manifest`,
`book`, `bible`, `locations`, `voices`, `characters`, `behavior`, `behaviour`, `mentions`, `index`, `chapters`, `source`
(последние два добавлены 14.11, В11). Файлы и каталоги в `characters/`, начинающиеся с точки, — служебные.

**Диктор.** Id фиксирован — `narrator`; `role: "narrator"` обязателен у него и запрещён у остальных. Файл создаётся
импортом TXT и созданием пустой книги. Удалить диктора нельзя (409 `narrator_required`). Резервное чтение
`bible.narrator.voice.instruction` (`audio/segments.js`) удаляется.

**Провенанс паспорта** (`passport.provenance`, необязательный, с 29.11 — `vbook-runtime` 0.7.0). На каждое поле
паспорта — запись `{ origin, basis?, quote?, chapter_id?, scene_id?, unit_id?, source_offset?, confidence? }`:
`origin` — `text` (из текста книги) | `imagined` (придумано анализом, §4b) | `web` (веб-источник, будущее) | `user`
(правка человека, будущее); `basis` — `explicit` | `inferred` (как у `look.evidence`); `quote` ≤ 1000 символов —
дословная цитата текста; `source_offset` — целое ≥ 0, смещение цитаты в `source.txt`; `confidence` — 0..1.
`origin` обязателен, остальное — по наличию. Нет блока или нет записи поля — поле из текста (книги до 29.11 и книги
с выключенным флагом). На генерацию провенанс не влияет: резолвер облика (§4a.5) и `scene.resolved_looks` читают
только три поля. Ручной валидатор (`character-validator.cjs`) и JSON Schema (`schemas/animastor.character-1.schema.json`,
`$defs.provenanceEntry`) совпадают; лишние ключи в записи — `unknown_key`.

**Неизвестные ключи** сохраняются при чтении и записи, валидатор сообщает о них предупреждением `unknown_key`
(опечатка в ручной правке видна, новая версия формата не ломает старый сервер).

---

## 4a. Облики героя (перекрытия паспорта)

По умолчанию действует базовый паспорт. По ходу книги внешность меняется (одежда, борода, ранение) — для этого в
файле героя лежат **именованные облики**, а главы и сцены на них ссылаются.

### 4a.1 Что было (разведка)

Три места хранения:

| Место | Кто пишет | Кто читает |
|---|---|---|
| `chapter.character[id]` | **никто** (ни пайплайн, ни редактор, ни фронты) | `prompt-builder.js` `resolvePassport` |
| `scene.visual.character[id]` | **никто** | `prompt-builder.js` `resolvePassport` |
| `scene.passport[id]` (`appearance`, `clothes`, `video_tokens`) | редактор сцены на web и Android (`PATCH /scene … passport.<id>.<поле>`, `scene-patch-utils.cjs`); шаг `passport_reconciliation` — автоматически, только `video_tokens` (`pipeline-runner.js` `applySceneVideoTokens`) | все четыре резолвера ниже |

Четыре резолвера с разными правилами:

| Резолвер | Поля | Порядок |
|---|---|---|
| `backend/src/image/prompt-builder.js` `resolvePassport` | `appearance`, `clothes` | `scene.passport` → `scene.visual.character` → `chapter.character` → паспорт; пустая строка в первом источнике **останавливает** поиск (`??`), в остальных — нет |
| `backend/src/workflows/video/video-workflows.js` `buildCharLines` | `video_tokens` | `scene.passport` → паспорт; главу и `scene.visual` не видит; при совпадении набора токенов у двух участников — откат к базовым |
| `backend/src/services/agent/pipeline-steps.js` (текущие токены для промпта сверки) | `video_tokens` | `scene.passport` → `passport.video_tokens` → плоское `video_tokens` героя окна |
| `backend/src/services/agent/pipeline-runner.js` `applySceneVideoTokens` (сравнение перед записью) | `video_tokens` | то же |

У `@animastor/editor` своего резолвера нет: его тест `scene-passport-patch.test.js` вызывает `resolvePassport` из
`prompt-builder.js`. Реестр инвалидации следит только за `scene.passport` и `characters.passport` — перекрытия главы
и `scene.visual.character` не дали бы dirty, даже если бы их кто-то писал.

### 4a.2 Облик

```json
"looks": [
  { "id": "beard", "label": "С бородой",
    "fields": { "appearance": "…", "clothes": "…", "video_tokens": ["…"] },
    "image_ref": null, "notes": "" }
]
```

| Поле | Обяз. | Смысл |
|---|---|---|
| `id` | да | snake_case, уникален внутри героя; `base` зарезервирован за базовым паспортом |
| `label` | да | название для людей |
| `fields` | да, хотя бы одно поле | `appearance`, `clothes`, `video_tokens` — каждое **целиком заменяет** поле базового паспорта; отсутствующее берётся из базового |
| `image_ref` | нет | референс-картинка облика (форма `image_refs[]`); генерация — будущая задача |
| `notes` | нет | заметки человека, в промпты не идут |
| `evidence` | нет | цитата-основание (§4a.6) |

Решения:

- **Замена поля, не склейка.** Облик «в пальто» несёт полный текст `clothes`. Дописывание к базовому тексту даёт
  противоречия («кожаная куртка» + «пальто») — ровно то, от чего страдают картинки.
- **Пустых значений нет** (минимум один символ, минимум один токен). «Без одежды» пишется словами. Так уходит
  нынешняя двусмысленность пустой строки.
- **Облики — только у героя с `passport`.**
- **Облик не наследует другой облик.** Нужны «борода» и «пальто» одновременно — третий облик. Цепочки сделали бы
  итог непредсказуемым для человека и для инвалидации.

### 4a.3 Назначение

```
chapter.looks = { "<hero_id>": "<look_id>" }          глава
scene.looks   = { "<hero_id>": "<look_id>" | "base" } сцена; "base" — базовый паспорт вопреки главе
```

Сцена важнее главы; без ссылок — базовый паспорт. Назначение хранится в главе и сцене, а не в файле героя: сцена
остаётся самодостаточной для сборки промпта и для инвалидации, а карточка строит «где действует» обходом глав.

Рассмотрено и отклонено: «облик действует с этой сцены и до следующей смены». Это потребовало бы порядка сцен в
резолвере, а правка одного назначения делала бы грязными все сцены до конца книги. Назначение на диапазон глав —
действие интерфейса (несколько ссылок за одну операцию), а не свойство формата.

Ссылка на несуществующий облик не ломает книгу: резолвер идёт дальше по порядку и возвращает предупреждение
`unknown_look`. Пустое значение в `fields` облика или в `look_patch` (пустая строка, строка из пробелов, список без
годных токенов) считается **отсутствующим**: поле остаётся таким, каким его дал предыдущий слой, резолвер
возвращает предупреждение `empty_value` (решение 14.11, В13). «Без одежды» пишется словами. Удаление облика через API снимает все ссылки на него (сначала главы, потом файл героя — обрыв
между ними оставляет безвредные висячие ссылки).

### 4a.4 Разовая правка в сцене

```
scene.look_patch = { "<hero_id>": { "appearance"?, "clothes"?, "video_tokens"? } }
```

Заменяет поля поверх выбранного облика, только в этой сцене. Оставлена, потому что у неё два действующих
пользователя:

1. шаг `passport_reconciliation` разводит `video_tokens` участников **одной сцены** («у обоих галстук») — это не
   облик героя, а подгонка под состав кадра;
2. человек правит мелочь в одной сцене (снял шляпу) в редакторе сцены — блоки «паспорт в сцене» на web и Android.

Правила значений — как у `fields` облика. `scene.passport`, `chapter.character`, `scene.visual.character`
**удаляются**; совместимости нет.

### 4a.5 Один резолвер

`@animastor/vbook-runtime`, `src/looks.cjs`, чистая функция:

```
resolveHeroLook(book, chapter, scene, heroId) → {
  hero_id, look_id,                 // id облика или "base"
  source,                           // "scene" | "chapter" | "base" — откуда взят облик
  appearance, clothes, video_tokens,// итог: паспорт ← fields облика ← look_patch сцены
  base: { appearance, clothes, video_tokens },
  changed: [...],                   // поля, отличные от базового паспорта
  patched: [...],                   // поля, пришедшие из look_patch
  image_ref,                        // референс облика, иначе null
  warnings: [...]                   // unknown_look | empty_value
} | null                            // героя нет или у него нет passport
```

Порядок: `scene.looks[id]` → `chapter.looks[id]` → `base`; затем `fields` облика поверх паспорта; затем
`scene.look_patch[id]` поверх результата.

На него переходят все четыре резолвера §4a.1 и карточка (её клиентская копия — `resolveLook` в `heroModel.ts`, те же
фикстуры). Остаётся у потребителей, потому что это не разрешение облика:

- `prompt-builder.js` — отбрасывание текстов-заглушек (`helpers.isPlaceholder`) и склейка описания;
- `video-workflows.js` — защита от одинаковых наборов токенов у двух участников; запасной вариант берётся из
  `base.video_tokens` результата.

`resolveState` (`scene.state[id]` / `chapter.state[id]` в `prompt-builder.js`) — не внешность, не трогается.

**Инвалидация** (`prompt-dependency-registry.js`). Ключи `characters.passport` и `scene.passport` заменяются одним
**производным ключом сцены** `scene.resolved_looks` → слои **image и video**, аудио не затрагивается:

```
extract(scene, { book, chapter }) = участники сцены с passport →
    { [hero_id]: { appearance, clothes, video_tokens } }   // из resolveHeroLook
```

**Резолвер передаёт хост** (решение владельца 18.11, §13 В18): `extract` получает в контексте ещё и
`resolveHeroLook` — его передаёт `book-diff.cjs`, поэтому `@animastor/generation` остаётся без зависимости от
`vbook-runtime` (граница G7).

Сравнивается итог, а не источники, поэтому грязными становятся ровно те сцены, где итоговая внешность участника
изменилась: правка полей облика — сцены, где он действует; назначение на главу — сцены главы без собственной ссылки;
правка базового поля — только сцены, где его не перекрывает облик (сегодня правка паспорта помечает все сцены
героя). `label`, `notes`, `image_ref`, `evidence` и облик, который нигде не назначен, dirty не дают. Реестру для
этого нужен контекст книги и главы в `extract` (сейчас — только сцена).

### 4a.6 Будущее: облики из текста (не реализуется сейчас)

Идея из LocalText2Voice (`storyboard_character_changes.py`, разбор — `reports/2026-11-12/localtext2voice-recon.md`
§«Изменения внешности»): LLM ищет в тексте только **явные** изменения внешности (одежда, волосы, возраст,
физические) и обязан привести **точную цитату**; хост проверяет, что цитата дословно и единственным образом
находится в исходном тексте, и привязывает её к IU. Невизуальное (характер, отношения) отбрасывается.

Место в формате уже есть — `look.evidence = {quote, chapter_id, scene_id, unit_id, basis: "explicit" | "inferred",
status: "suggested" | "accepted"}`:

- предложенный облик — обычный облик со `status: "suggested"`, никуда не назначенный, поэтому на генерацию не
  влияет;
- карточка показывает его с цитатой; «Принять» ставит `accepted` и назначает на главы и сцены от места цитаты;
  «Отклонить» удаляет;
- запуск поиска — явная команда пользователя, отдельным шагом анализа, после стабилизации v4.

---

## 4b. Придуманные паспорта (этап 1, 29.11)

**Решение владельца (27.11):** лучше придуманный герой, чем отсутствующий. Значимый герой, чью внешность текст не
описывает, получает паспорт: сначала внешность ищется дальше по книге, и только если её нет — придумывается по
эпохе / стране / стилю книги, роли и признакам героя. Генерацию (GPU) ничто здесь не запускает — это анализ текста.
Разведка: `reports/2026-11-27/character-imagined-passports-recon.md`; отчёт этапа 1:
`reports/2026-11-27/imagined-passports-stage1.md`.

**Флаг книги** — `imagined_passports` в layer-config книги (PG `book_layer_config.config`, рядом с `analysis_mode`
и `chunk_size`; `DEFAULTS` + clamp в `backend/src/services/layer-config.js`), **по умолчанию `true`**; меняет только
boolean, иначе значение сохраняется. Читается в каждом окне (`layerConfig.get(bookId)`, без Redis); виден и
меняется через существующий `GET/PUT /api/v1/book/:id/layer-config` (поле аддитивное, фронты пока не показывают —
BACKEND-ONLY, `ANDROID_WEB_PARITY.md` «Решения»). `false` — поведение до 29.11: промпт персонажей побайтно прежний,
шаги поиска и придумывания не запускаются, провенанс не пишется.

**Что такое «внешность из текста»** (исправление 29.11, `reports/2026-11-29/imagined-passports-live-check.md` §4.5,
`reports/2026-11-29/imagined-passports-fix-description.md`). При `true` герой описан текстом, только если непусто
одно из полей облика — `passport.appearance` / `appearance` / `clothes` (`vbook-runtime` `hasTextAppearance`).
**`description` — не внешность:** это «кто он» (роль, профессия, положение). В паспорт оно не идёт и героя
описанным не делает, но передаётся в `imagined_passport` как контекст. Заглушки («Not described in the text.»,
«не описана», «unknown», «—»; общий список — `NO_INFORMATION_TOKENS` + слова заглушек,
`isNoInformationText`) считаются пустым полем. Причина: на живом прогоне (nemotron) модель честно отдала
`appearance: null`, но вместе с обычным `description`, и барьер принял профессию за внешность — кандидатов было 0,
а в `passport.appearance` попала профессия с `origin: "text"` без цитаты. При `false` барьер героя прежний
(`hasRealAppearance`, `description` как запасная внешность).

**Заглушки — для всех книг** (и при `false`): заглушка в `appearance` / `clothes` записывается пустым полем,
токен-заглушка выбрасывается из `video_tokens`, фрагментатор (`fragmentAppearanceForVideo`) вырезает части-заглушки
до разбора. Промпт `characters.md` при `false` по-прежнему побайтно прежний.

**Где в окне.** После извлечения персонажей и канонических id, **до** слияния реестра и до `stepCreateScenes`:
новый герой попадает в реестр и в `scene.participants` этого же окна, затем голоса, сцены и запись файла героя.

1. **Кандидаты.** При `true` промпт `characters.md` (блок между маркерами `imagined_passports`) просит модель
   перечислить ещё и именованных / устойчиво обозначенных людей окна **без** описанной внешности:
   `appearance: null`, `role`, `attributes` (`sex`, `age`, `social`, `kinship`, `character` — только из текста),
   `evidence` (дословные реплики/упоминания), и дать `appearance_quote` описанным. Запрет «NEVER invent placeholder
   descriptions» действует: на этом шаге модель ничего не придумывает. Известные герои книги кандидатами не
   становятся. Кандидат — новый герой окна **без** внешности из текста (см. выше: `description` не считается).
   Новый герой, у которого облик есть, но `appearance_quote` в тексте не найден, тоже идёт в поиск (п. 3);
   если порог или лимит его не берут, либо придумывание ничего не дало, он остаётся как дала модель — **без
   провенанса**, не выбрасывается.
2. **Порог «не массовка»** (хост, детерминированно, `vbook-runtime/imagined-passports`): `role` ∈ {protagonist,
   antagonist, supporting} **или** упоминаний ≥ 3 **или** реплик ≥ 2 в просмотренном тексте (окно + разведка, у
   короткой книги — весь текст); имя не generic/placeholder. Упоминания — имя + алиасы, слова целиком, русский
   Snowball-стеммер + падежные окончания («Иван» ≠ «Иванов»), соседние части имени — одно упоминание. Реплики —
   абзацы с тире/кавычкой, чья атрибуция (текст вне речи) называет героя, или после «Имя сказал:»; плюс реплики из
   `evidence`, найденные в тексте. Не больше `MAX_NEW_IMAGINED_PER_WINDOW` = **4** новых героев за окно (по роли,
   затем по упоминаниям + репликам); остальные — `deferred`, вернутся в следующем окне. Отсеянные — как раньше:
   естественное обозначение в сцене, голос диктора.
3. **Поиск внешности в тексте.**
   - *Короткий текст* (весь `source.txt` ≤ `SHORT_TEXT_CHARS` = **40 000**): один проход модели по всему тексту —
     список людей с описанной внешностью; один раз на книгу, кэш по sha256 источника.
   - *Большая книга*: разовая разведка на героя — от начала окна до конца текущей главы + следующая глава, не больше
     `SCOUT_MAX_CHARS` = **25 000**; модель получает только отрывки ±`EXCERPT_RADIUS` = **300** символов вокруг
     упоминаний: слитый отрывок ≤ `MAX_EXCERPT_CHARS` = 900, не больше `MAX_EXCERPTS_PER_HERO` = 6 на героя
     (сначала — вне окна, которое модель уже прочла). Один вызов на пачку героев окна; пачка больше
     `SCOUT_CALL_MAX_CHARS` = 16 000 символов отрывков делится на несколько вызовов. Ответ — найдена ли внешность
     (цитата).
     Кэш на героя по sha256 просмотренного диапазона; пока окно внутри этого диапазона и текст не менялся, модель
     не спрашивается повторно. Сбой вызова не кэшируется.
   - Найденная внешность **обязана** цитировать текст: цитата, которой нет в тексте (в отрывках, что видела модель),
     — «не найдено».
4. **Придумывание.** Для оставшихся — один вызов на пачку (`ai/rules/imagined_passport.md`): `appearance`,
   `clothes`, `video_tokens` по `epoch`, `country`, `render_rules.style`, роли и признакам, не противореча
   известному (найденное в тексте поле сохраняется, придумывается только недостающее). Без сюжетных указаний и без
   отсылок к экранизациям. Сбой — герой в этом окне не создаётся (поведение до 29.11).
5. **Провенанс** (§4): найденное — `{origin: "text", basis: "explicit", quote, source_offset}`; придуманное —
   `{origin: "imagined", basis: "inferred"}`; `video_tokens`, выведенные из текста, — `{origin: "text", basis:
   "inferred"}`. `origin: "text"` — **только с цитатой, найденной в тексте**: описанный окном герой получает
   `{origin: "text", basis: "explicit", quote, source_offset}`, если его `appearance_quote` есть в источнике;
   облик без проверяемой цитаты — не «text» (новый герой — в поиск, известный — без провенанса). Признаки (`attributes`) в файл героя не пишутся — живут в рабочем списке анализа между окнами.
6. **Барьеры записи** (`lazy-book/create.js`) пропускают героя с придуманным паспортом; при `true` (окно передаёт
   `analysis.imaginedPassports`) паспорт и барьер описанного героя берут облик только из полей облика — без
   запасного `description`; `mergeWindowIntoHero` не
   менялся (этап 2 — пофилдовое «текст важнее придуманного»).
7. **Голос.** Придуманный герой с репликами получает `voice.timbre/manner` обычным шагом голоса
   (`timbre_source: "analysis"`); запрос помечает героя `passport: imagined` и передаёт признаки (пол, возраст,
   характер) — тембр строится на них и на репликах, а не на придуманной внешности.
8. **Реестр known heroes** (6 000 символов): герои с придуманным паспортом идут после описанных своей группы
   (названные в окне / остальные), между собой — по роли; без придуманных порядок прежний.

**Кэш** — `book.json` → `analysis.imagined_passports = { version: 1, short_text: { source_sha256, heroes[] } | null,
scout: { <hero_id>: { range: {start, end}, range_sha256, found, appearance?, clothes?, video_tokens?, quote?,
source_offset? } } }`. Служебный, только для анализа; чужая версия кэша отбрасывается.

**Код.** Детерминированная часть — `@animastor/vbook-runtime/imagined-passports` (+ `./stemmer`); LLM-часть —
`@animastor/ai-analysis` `tasks/character-analyzer/imagined-passports.js` (`resolveImaginedPassports`); хост —
`pipeline-steps.stepImaginedPassports`, `pipeline-runner.applyImaginedPassports` / `imaginedPassportsContext`;
bootstrap передаёт контекст (флаг, `draft.sourceText`, карта глав, кэш, эпоха/страна/стиль) одной опцией
`imaginedPassports` в `runPipeline` и кэш — в `createFromAnalysis` / `appendToBook`. Вызовы пишутся шагом
`analyze_characters` (CHECK-список `agent_steps.step_type` не менялся).

**Этап 2 (не сделано):** пофилдовое слияние `user > text > web > imagined` в `mergeWindowIntoHero`; `origin: "user"`
при ручной правке паспорта (сейчас правка поля в карточке не меняет провенанс); бейдж «придумано» в карточке
(web + Android); «Перепридумать»; веб-источники.

---

## 5. Голос

### 5.1 `timbre` и `manner`

Сегодня одно поле `voices[id].instruction` смешивает «кто звучит» и «как говорит»
(`backend/ai/rules/voice_generation.md`). Оно целиком уходит в VoiceDesign, и голос заново «придумывается» на каждой
сцене (`audio/generation.js` `buildMergedDialogueWorkflow`).

| Поле | Смысл | Потребитель |
|---|---|---|
| `timbre` | кто звучит: пол, возраст, тембр, акцент, «Native … pronunciation» | создание референса (VoiceDesign) |
| `manner` | как говорит обычно: темп, интонация, речевые привычки | VoiceDesign, пока у героя нет референса; при синтезе с референсом — **никто** (см. ниже) |

Факт из разведки референсных голосов (`reports/2026-11-12/voice-references-recon.md` §3): на Base-клоне Qwen3-TTS
параметр `instruct` молча игнорируется (`qwen-tts` 0.1.1), клон копирует подачу референса. Поэтому:

- референс создаётся **только из `timbre`** и должен звучать нейтрально;
- после закрепления референса `manner` на звук не влияет. Поле остаётся в формате: оно нужно синтезу без референса,
  человеку в карточке и модели TTS, которая начнёт исполнять instruct. Карточка об этом говорит прямо (подсказка у
  поля «манера» при закреплённом референсе — `HERO_CARD.md` §3).

- **`instruction` в v4 нет.** Шаг анализа `voice_generation` возвращает `{timbre, manner}` на героя (правка
  `voice_generation.md` и `character-analyzer/voices.js`); диктор получает те же два поля.
- Единственное место сборки текста для TTS — `voiceInstruct(hero)` в `vbook-runtime`:
  `[timbre, manner].filter(Boolean).join(' ')`. Пока синтез идёт без референса, в VoiceDesign уходит этот текст. Три
  копии выбора голоса (`audio/segments.js`, два места в `audio/generation.js`) и их мёртвая ветка
  `characters[i].voice.instruction` заменяются одним вызовом.
- Говорящий, который не является героем или не имеет `voice`, озвучивается голосом диктора — как сегодня.
- Инвалидация (решение владельца 18.11, §13 В17): слой audio помечается **только при смене закреплённого
  референса** (`reference.sha256`, `reference.ref_text`): синтез клонирует каждый чанк с референса, а `timbre` /
  `manner` звук не меняют. Правка `timbre` / `manner` audio не помечает и ничего не перегенерирует; что референс
  создан из другого тембра, API сообщает отдельно — `voice.reference_outdated` (§5.2).

### 5.2 `voice.reference` — согласование с задачей «референсные голоса»

**Порт уже существует** (ветка `feat/voice-references`, документ — `architecture/VOICE_REFERENCES.md`, коммит
`01ec63e`): `@animastor/vbook-runtime/voice` — `getCharacterVoice(book, id) → {timbre, manner, reference}`,
`setCharacterVoiceReference(book, id, ref | null)`, `resolveReferenceFile(buildDir, ref)`, `referenceState(buildDir,
ref)`, `listVoiceIds`, `voiceDesignDescription`, `cleanVoiceDescription`. Задача сделана для формата 3.1:
хранение — `voices.json[id]`, блок референса — во вкладке «Голоса» (`features/voices`).

**v4 меняет только место хранения и место блока в UI**: `voices.json` → `characters/<id>.json` (`voice`) и вкладка
«Голоса» → карточка героя (`HERO_CARD.md` §6). Имена порта, поля, правила файла, проверки и API не меняются.
Расхождения с планом задачи — §13, В2.

- **Место в v4** — только `characters/<id>.json` → `voice.reference`; в `voices.json` поле не добавляется (в 3.1 оно
  живёт там, и переезд делает шаг 1 v4).
- **Один порт** в `vbook-runtime` — уже заведённый; v4 его не дублирует и не переименовывает, а переводит его
  чтение/запись на файл героя. Через `getCharacterVoice` читают голос все три нынешних места (`audio/segments.js`,
  два в `audio/generation.js`); `voiceInstruct` (§5.1) — часть этого порта.
- **Поля — те же, что требует порт** (решение 14.11, В8; схема и порт сведены): обязательны `file`, `sha256`,
  `ref_text` (непустой), `source` (`designed` | `uploaded`), `locked`; `verification` обязательна для `designed`
  (`passed` | `failed`), для `uploaded` необязательна и может быть `user` — транскрипт подтвердил человек; `model`,
  `seed` необязательны («нет значения» — отсутствие ключа, не `null`); неизвестные ключи сохраняются. Референс годен
  для синтеза, когда `locked`, файл на месте, sha256 совпал и проверка пройдена: `passed`, либо `user` у
  загруженного (`isReferenceVerified` порта).
- **`file`** — путь относительно `build_<book_id>/`, только вида `voices/<id героя>/<имя>.wav`; в имени — латиница,
  цифры, `_`, `-`, без точек, поэтому `..` невозможно (В10). Абсолютные пути, `..`, обратные слэши — ошибка
  валидации. Порт перед чтением проверяет, что разрешённый путь лежит внутри `build_<book_id>/voices/<id>/`
  (`resolveReferenceFile`). Загруженный образец в исходном формате (`wav|mp3|ogg|flac`) лежит рядом, в
  `voices/<id>/uploads/`, и в файл героя не попадает — в нём только канонический `.wav`.
- **Состояние** вычисляется, в файл не пишется: `ok` (файл есть, sha256 совпал) / `missing` / `mismatch`. API отдаёт
  его как `voice.reference_state`.
- **Из какого тембра сделан референс** (решение владельца 18.11, §13 В17): при закреплении в `reference` пишется
  `source_timbre_sha256` — sha256 текста `voice.timbre` (UTF-8, без пробелов по краям) в этот момент. API героя отдаёт
  вычисляемое `voice.reference_outdated = true`, если текущий `timbre` даёт другой хэш (`isReferenceOutdated`
  порта); у референса без поля — `false`. **Только для `source: designed`** (решение владельца по шагу 4, §13
  В21): загруженная запись делается не из текста тембра, поэтому `source_timbre_sha256` у неё не пишется и
  `reference_outdated` всегда `false`. **Без автозапуска**: перегенерация — только явной командой «Создать
  кандидатов».
- **Кандидаты** (`ref_01.wav`, `ref_02.wav`, …) — контент: лежат в `build_<book_id>/voices/<id>/`, в `.vbook` не
  попадают. В файле героя — только закреплённый.
- **`locked: true`** — автоматическая замена запрещена. Замена, перегенерация, снятие — только явной командой.
- **Дополнительные поля той задачи** (`timbre_source` у голоса, длительность и транскрипт у референса) проходят как
  неизвестные ключи — схема их не запрещает.
- **Сохранность файлов.** Сегодня «Очистить кэш» (`routes/book/cache-routes.cjs`) и `cleanup-service.cjs` удаляют
  `build_<book_id>` целиком — вместе с закреплёнными референсами. Требование формата: `build_<book_id>/voices/` и
  `build_<book_id>/refs/` очисткой кэша не удаляются, только удалением книги. Иначе после каждой очистки все
  герои получают состояние `missing`.
- **UI** — блок референса переезжает: в ветке `feat/voice-references` он во вкладке «Голоса» (`features/voices`),
  в v4 — в карточке героя (`HERO_CARD.md` §6). Отдельного блока во вкладке «Голоса» в v4 нет — вкладки нет.

### 5.3 `image_refs`

Те же правила: `file` относительно `build_<book_id>/`, вида `refs/images/<id героя>/<имя>.<png|jpg|jpeg|webp>`;
`sha256` обязателен; `kind` — `portrait` | `full_body` | `other`; `source` — `generated` | `uploaded`; `locked`.
Портрет карточки — первый элемент с `kind: "portrait"`, иначе первый элемент. В генерацию картинок `image_refs` пока
не идут; v4 фиксирует только место хранения.

---

## 6. Поведение

### 6.1 `behaviour.profile`

Характер героя — `baseline`, `quirks`, `reactions` (то, что в `behavior.json` v2 лежало в `characters.<id>`).
Отдельный объект, а не поля прямо в `behaviour`: запись терпит неизвестные ключи, и ни один из них не должен
столкнуться с `rules`.

### 6.2 `behaviour.rules`

Правила героя лежат в его файле. `scope` и `character_id` в файле **не пишутся** — следуют из места хранения;
присутствие любого из них — ошибка валидации. Остальные поля правила — `VBOOK_BEHAVIOUR.md` §2.1.

Уникальность `id` правила — по всей книге; дубль между героями или с глобальным правилом — предупреждение
`duplicate_rule_id`, правило из более позднего по порядку источника не применяется.

### 6.3 Глобальный `behaviour.json`

```json
{ "schema": "animastor.behaviour-globals/1", "defaults": { "max_per_scene": 2 }, "rules": [ /* только глобальные */ ] }
```

Правило в этом файле всегда глобальное; `scope` и `character_id` здесь тоже не пишутся. Файл создаётся вместе с
книгой. На уровне книги остаются: дефолты и глобальные правила поведения, `bible.json`, `locations.json`.

Эффективные правила матчера (`behaviour-rules.js`): дефолты репозитория ⊕ `behaviour.json` `rules` (как
`scope: "global"`) ⊕ правила всех героев (как `scope: "character"`, `character_id` = id героя). Слияние по `id`,
лимит `max_per_scene`, матчер, снимок в `unit.behaviour` — без изменений (`VBOOK_BEHAVIOUR.md` §2.2, §4).

---

## 7. `mentions.json`, голоса без героя, дубликаты id

**`mentions.json` в v4 нет — алиасы живут в файле героя.** Факты разведки: канонический загрузчик файл не читает,
объектное сохранение не пишет; его пишет `lazy-book/create.js` и читают только `loadDraftBook` и счётчик в
`lazy-book/status.js`; между окнами анализа упоминания идут через PG (`windowData.all_mentions`, `bootstrap.js`).

- `create.js` после своего «барьера химер» дописывает алиас герою-цели: написание сохраняется, дубли внутри героя
  снимаются по `normalizeForMatch` (`character-identity.js`), алиас, равный `name`, не пишется.
- Упоминание, чья цель не герой («естественное обозначение»), в книгу не пишется; оно остаётся в PG.
- Карта «алиас → id» для промпта `units.js` и черновых потоков строится на лету из `aliases`
  (`buildAliasIndex(heroes)`); алиас, заявленный двумя героями, в карту не попадает и даёт предупреждение
  `ambiguous_alias`.
- `character-identity.js` `allIdentityTexts` уже читает `character.aliases` — слияние героев между окнами начнёт
  учитывать алиасы. Это желаемое поведение, но оно меняет результат анализа: нужен тест (§12, критерий 2.6).
- PG-таблица `character_mentions` (с `source_start` / `source_end`) и остальные таблицы анализа не трогаются.

**Голос без героя** (сегодня: `shop_women` в `voices.json` «Мастера и Маргариты» без записи в `characters.json`)
в v4 невозможен: голос — блок героя. Эпизодический говорящий с собственным голосом — герой без `passport`.
Анализатор таких не создаёт (правило `voice_generation.md` уже запрещает); человек может создать в карточке.

**Дубликаты id** возможны только при ручной правке архива: имя файла однозначно определяет id, а несовпадение имени
и внутреннего `id` делает файл битым. Создание героя с занятым id — 409. При слиянии героев между окнами анализа
дубли снимает `mergeCharacterLists`, как сегодня.

---

## 8. Модель в памяти и API

### 8.1 Память

```
book = { manifest, book, bible, locations, behaviour, heroes[], hero_issues[], chapters[] }
```

- `heroes[]` — файлы героев как есть, в порядке показа. `behaviour` — содержимое `behaviour.json`.
  `hero_issues[]` — проблемы загрузки (§10.3), на диск не пишется.
- `book.characters`, `book.voices`, `book.behaviors`, `book.mentions` **удаляются**.
- Доступ читателей — через хелперы `vbook-runtime` (`heroes.cjs`), а не обходом массива по месту:
  `findHero(book, id)`, `resolveHeroLook(book, chapter, scene, id)` (§4a.5), `passportHeroes(book)` (герои с `passport` — замена прежнего `book.characters`),
  `voiceInstruct(hero)`, `narrator(book)`, `buildAliasIndex(heroes)`, `heroRules(book)`.

Читателей прежних карт немного, и все они — простые выборки по id (полный список — §11).

### 8.2 API

`GET /api/v1/book/:id` → `{manifest, book, bible, locations, behaviour, heroes, hero_issues, chapters, scene_list}`.
Полей `characters`, `voices`, `behaviors`, `behavior_rules` нет.

Вычисляемые поля героя в ответе (в файл не пишутся, во входящих телах игнорируются, `PUT /book` их снимает): `rev` —
первые 16 hex sha256 канонической сериализации героя (байты файла); `voice.reference_state`, `image_refs[].state` —
`ok` | `missing` | `mismatch`; `voice.reference_outdated` (§5.2).

Тело ошибки маршрутов героя — `{error: <код>, message, …подробности}` (та же форма, что у
`unsupported_vbook_version`). Доступ — `requireBookAccess` на `/api/v1/book/:bookId`; `:heroId` проверяется стражем
ввода по одной грамматике (`CANONICAL_ID_RE`, до 64, один сегмент; иначе 400 `invalid_hero_id`), `:lookId` — так же
(400 `invalid_look_id`), `:ruleId` — один сегмент. Полный список маршрутов и кодов — §12е.

| Маршрут (`@animastor/editor`) | Назначение |
|---|---|
| `GET /book/:id/heroes` · `GET /book/:id/heroes/:heroId` | список (`heroes`, `hero_issues`) · один герой (`hero`, `issues`); 404 `hero_not_found`, 409 `hero_file_broken` |
| `POST /book/:id/heroes` | создать: `{id?, name, role?, passport?, voice?}`; id из имени — существующий `resolveId`; 409 `hero_exists`, 400 `reserved_id` |
| `PATCH /book/:id/heroes/:heroId` | `{fields, if_rev?}`; пути по белому списку: `name`, `role`, `aliases`, `notes`, `passport.appearance`, `passport.clothes`, `passport.video_tokens`, `voice.timbre`, `voice.manner`, `behaviour.profile.baseline`, `behaviour.profile.quirks`, `behaviour.profile.reactions`; `passport: null` / `voice: null` снимают блок; 409 `rev_conflict` |
| `DELETE /book/:id/heroes/:heroId` | удалить файл героя; 409 `narrator_required`; `?broken=1` — удалить битый файл |
| `DELETE /book/:id/hero-files?file=<имя>` | битый файл с именем, которое не id (`Юра.json`, `notes.txt`; решение В14): только имя из текущего `hero_issues` (404 `not_in_hero_issues`), только одно простое имя (422 `invalid_file_name`); симлинк удаляется как ссылка |
| `POST /book/:id/heroes/:heroId/rules` · `PATCH …/rules/:ruleId` · `DELETE …/rules/:ruleId` | правила героя; `PATCH {enabled}` — выключатель в карточке |
| `POST /book/:id/heroes/:heroId/looks` · `PATCH …/looks/:lookId` · `DELETE …/looks/:lookId` | облики: создать `{id?, label, fields}`; править `{fields: {label, notes, "fields.appearance", "fields.clothes", "fields.video_tokens"}}` (`null` убирает поле из облика; последнее поле убрать нельзя — 400 `look_empty`); удалить — снимает все ссылки, в ответе `unassigned` |
| `POST /book/:id/looks/assign` | назначить: `{hero_id, look_id, chapters: [chapter_id], scenes: [{chapter_id, scene_id}]}`; `look_id: "base"` для сцены — базовый вопреки главе; `look_id: null` — снять ссылку. Одна операция на любой набор глав и сцен; в ответе `dirty_scenes` |
| `PATCH /book/:id/scene/:chapterId/:sceneId` (существующий) | поля `looks.<hero_id>` и `look_patch.<hero_id>.<поле>` вместо `passport.<hero_id>.<поле>` |
| `GET /book/:id/behaviour` · `PATCH /book/:id/behaviour` | глобальные дефолты и правила |
| `…/heroes/:heroId/voice/…` (хост, `orchestration-v2/voice-routes.js`) | референс голоса и кандидаты — маршруты задачи референсных голосов, перенесённые на героя (шаг 4): `GET candidates`, `POST candidates/design` и `POST candidates/upload` (только с `client_action.action_id`), `DELETE candidates/:name`, `GET file/:name`, `POST reference {name, locked: true}`, `DELETE reference`; `name` — имя файла кандидата `<id>.wav`. Старые `/voices/*` удалены. Контракт — `HERO_CARD.md` §6 |
| `POST /book/:id/heroes/:heroId/image-refs` (multipart) · `PATCH …/:index` · `DELETE …/:index` | референс-картинки |

Удаляются: `POST/PATCH/DELETE /characters`, `/voices`, `/behaviors`.

Dirty: внешность — по производному ключу `scene.resolved_looks` (§4a.5): `passport.*`, поля обликов, назначения и
`look_patch` → image + video тех сцен, где изменился итог; смена закреплённого референса (`voice.reference.sha256`,
`ref_text`) → audio (решение 18.11, §5.1); `voice.timbre`, `voice.manner`, `name`, `role`, `aliases`, `notes`,
`image_refs`, `behaviour.*` — ни один слой (сработавшие правила — снимок в IU). Ответ маршрутов героя и обликов —
`dirty_scenes: [{chapter_id, scene_id, reason, dirty_layers}]`.

`PUT /book/:id`: тело без `heroes` не меняет героев; пустой массив `heroes` при непустом каталоге — 400 (защита от
затирания устаревшим ответом, сегодня такая же стоит для `characters`).

Ассистент (`edit_book`): пути `/heroes/<id>/…` — сегмент после `/heroes/` это **id героя**, не индекс массива (страж
путей в `chat-engine.cjs` переводит в индекс перед применением); `add /heroes/<новый id>` добавляет героя. Пути
`/characters`, `/voices`, `/behaviors`, `/behavior_rules`, `/mentions` отклоняются с подсказкой; отклоняются также
замена или удаление всего `/heroes`, адресация по индексу, `id` / `schema` / `rev` героя, `voice.reference` (закрепляет
только карточка) и удаление диктора. Запись — через `assistant-ports.cjs`: `saveBookBundle`, а без глав — файлы героев
только через `characterStore`.

---

## 9. Книги 3.1

Миграции нет. Версия проверяется в одной функции `assertSupportedVbookVersion(manifest)` (`vbook-runtime`), её
вызывают загрузчик, черновой загрузчик и импорт.

| Ситуация | Поведение |
|---|---|
| Импорт `.vbook` 3.1 (или без `vbook_version`) | 422 `{error: "unsupported_vbook_version", vbook_version: "3.1", supported: 4, message}`; диск не меняется |
| Импорт `.vbook` v4, а на сервере уже лежит книга 3.1 с тем же id | 409 с тем же телом плюс `existing_book_id`, `hint: "delete_existing_book"`; `message` — «удалите старую книгу и повторите импорт» (В16). Старая книга не открывается и не заменяется |
| `GET /book/:id` книги 3.1, лежащей на сервере | 409 с тем же телом; файлы книги не меняются |
| Список книг | книга показывается с `unsupported: true` и названием из манифеста; доступно только удаление |
| Генерация, анализ, редактор, ассистент для такой книги | 409 `unsupported_vbook_version` — то же тело, что у `GET /book` (шаг 4: шлюз `middleware/vbook-version-gate.js` на `/api/v1/book/:bookId` после проверки доступа и на `/api/v1/ai` после AI-стража; пропускается только `DELETE /book/:id`) |
| Версия больше 4 | то же, `message` — «книга создана более новой версией Animastor» |

Текст `message` (ru / en по языку запроса, те же строки в i18n фронтов):

> Книга сохранена в формате VBook 3.1, который больше не поддерживается. Импортируйте исходный текст заново — книга
> будет создана в формате 4.

Фронты показывают эту ошибку отдельным состоянием экрана, а не общим «не удалось загрузить» (`HERO_CARD.md` §7).

`loadBook` сегодня при любой ошибке возвращает `null`, и маршруты отвечают 404. Для версии вводится типизированная
ошибка `BookModelError('UNSUPPORTED_VBOOK_VERSION')` (класс уже есть в `book-model.cjs`): фасад её пробрасывает,
маршруты переводят в 409. `null` остаётся только для «книги нет».

На проде сейчас две книги 3.1 (`ba_1788172242081`, `import_1786345731767_1786345734345`). После релиза v4 они
перестанут открываться; их удаление — действие владельца (§13, В4). Снимки `<book_id>.snapshot.json` формата 3.1
восстановлению не подлежат; `task-handler.cjs` при восстановлении проверяет версию той же функцией.

---

## 10. Запись, валидация, битый файл

### 10.1 Атомарная запись

Файл героя: `characters/.<id>.json.tmp-<pid>-<случайное>` → `fsync` → `rename` поверх целевого → `fsync` каталога
(best-effort). Так же пишутся `manifest.json` и `behaviour.json`. Временные файлы старше часа удаляются при
следующей записи книги.

Две операции записи:

- `characterStore.update(bookId, heroId, mutator)` — точечная: чтение файла → изменение → проверка → атомарная
  запись, синхронно, без `await` между чтением и записью. Ею пользуются маршруты героя и `create.js`. Правки
  **разных** героев (редактор и окно анализа) не затирают друг друга — сегодня оба переписывают `characters.json`
  целиком.
- `saveBookBundle(book)` — книга целиком: пишет файл героя, только если сериализация отличается от диска; удаляет
  файл героя, только если он **успешно читается**, а его id в `book.heroes` нет; перед первой записью проверяет все
  файлы (`assertBundleFilesWritable`) — ошибка любого отменяет сохранение целиком.

Предпосылка: один процесс backend на каталог книг (как в текущем compose).

### 10.2 Валидация

- Нормативная схема — в документации; копия в пакете — `schemas/character-1.schema.json` (тест сверяет байты).
- Рабочий валидатор — ручной `validateCharacterFile(doc, {filename})` в `bundle-validator.cjs` (зависимость от
  валидатора схем пакету не добавляется). Тест прогоняет общие фикстуры «валидные / невалидные» через схему (`ajv`
  — devDependency) и через ручной валидатор и требует одинакового вердикта.
- Сверх схемы: имя файла равно `<id>.json`; каталог в `voice.reference.file` и `image_refs[].file` равен id героя;
  алиасы уникальны после `normalizeForMatch`; `rules[].id` уникальны внутри файла.
- Смысловая проверка правил (словарь эмоций, clamp) остаётся в `behaviour-rules.js` и на загрузку не влияет.

### 10.3 Битый файл одного героя

Битый = не читается, не JSON, не проходит `validateCharacterFile`, имя не равно `<id>.json`.

- **Книга загружается.** Битого героя нет в `heroes`; в `hero_issues` — `{file, hero_id?, code, message,
  blocking: true}`, коды `unreadable`, `invalid_json`, `schema`, `filename_mismatch`. Предупреждения
  (`blocking: false`): `unknown_key`, `duplicate_rule_id`, `ambiguous_alias`, `narrator_missing`, а с шага 4 (решения
  18.11, §13 В19, В20) — `possible_duplicate` (`{hero_id, of, evidence}`) и `unknown_participant` (`{participant,
  scenes}`). Строка в журнале backend.
- **Файл не трогается**: не удаляется, не перезаписывается, не «чинится».
- **Запись в этот id отклоняется**: создание героя с id битого файла и `PATCH` — 409 `hero_file_broken`. Выходы:
  `DELETE /heroes/:id?broken=1`, для имени, которое не id, — `DELETE /hero-files?file=<имя>` (§8.2), или исправление
  файла вручную.
- **Сцены** сохраняют id в `participants`. Сборка промптов уже терпит неизвестный id; говорящий без голоса
  озвучивается диктором. Команды генерации возвращают предупреждение `hero_issues` в ответе, не отказ.
- **Экспорт** книги с битым героем — 409 `hero_file_broken` со списком; `?skip_broken=1` экспортирует без них.
- **Импорт** архива с битым файлом героя — отказ 422 со списком, диск не меняется: импорт — явное действие с файлом,
  который можно исправить.
- **Битый или отсутствующий `narrator.json`** — книга загружается, сохраняется и экспортируется; в `hero_issues` —
  `narrator_missing` (`blocking: false`, предупреждение — решение 14.11, В15). **Синтез без диктора — отказ** 409
  `voice_reference_required` (причина `missing_voice`): голоса диктора нет, клонировать не с чего. Создать диктора
  заново — `POST /heroes {id: "narrator", role: "narrator"}`.
- **Битый `behaviour.json`** (не JSON, не проходит `validateBehaviourGlobals`, ссылка вместо файла) — книга
  загружается **с правилами по умолчанию** (решение 14.11, В12); в `hero_issues` — `{file: "behaviour.json", code,
  message, blocking: true}` без `hero_id`. Файл не трогается. Сохранение книги без изменения поведения проходит
  мимо файла; запись поведения отклоняется — `behaviour_file_broken`; экспорт — 409 `behaviour_file_broken` (если
  битых героев нет, иначе `hero_file_broken` с общим списком), `?skip_broken=1` экспортирует с правилами по
  умолчанию. Отсутствующий `behaviour.json` — не проблема: значения по умолчанию, файл создаётся следующим
  сохранением.

Битые `manifest.json` / `book.json` — книга не загружается, как сегодня.

---

## 11. Разведка

### 11.1 Кто читает и пишет данные героя

| Репозиторий | Файл | Что делает | Шаг |
|---|---|---|---|
| backend, `vbook-runtime` | `src/index.js` | `buildBookFromBundle`, `saveBookBundle` (объектный и raw-режим), `loadBookFromDir`, `assertBundleFilesWritable` — все четыре файла кроме `mentions.json` | 1 |
| | `src/bundle-validator.cjs` | `validateVoices`, `validateBehaviors`, `validateCharacters` | 1 |
| | `src/behavior-schema.cjs` | v2-документ, проекция API, каскад удаления | 1 (удаляется) |
| | `src/character-identity.js` | слияние героев; читает `alias`, `aliases`, `description`, `appearance`, `traits`, `voice` | 2 |
| | `src/snake-guard.js` | реестр id из `characters.json` | 2 |
| | `src/lazy-book/create.js` | пишет `characters.json`, `voices.json`, `mentions.json`, `behavior.json` напрямую | 1 |
| | `src/lazy-book/create.js` (сцена) | переносит `aiScene.passport` в `scene.passport` | 1 |
| | `src/lazy-book/{draft,status,paths}.js` | черновая загрузка всех файлов, счётчик упоминаний, пути | 1 |
| | `schemas/vbook-bundle-3.1.schema.json` | `behaviors` описан как произвольная карта — отстал от v2 | 1 (заменяется) |
| backend, `editor` | `src/editor-routes.cjs` | `GET /book` (проекция поведений), `PUT /book` (слияние паспортов), `PATCH /characters`, `/voices`, `/behaviors` | 4 |
| | `src/entity-crud-routes.cjs` | `POST/DELETE /characters`, `/voices`, `/behaviors`; каскад удаления героя | 4 |
| | `src/entity-id.js`, `scene-patch-utils.cjs` | грамматика id; нормализация `video_tokens`, в т. ч. в `passport.<id>.video_tokens` сцены | 1, 4 |
| backend, `assistant` | `src/chat-engine.cjs` | промпт о `behaviors.characters`, список героев в контексте, страж путей `edit_book`, каскад | 4 |
| | `src/assistant-routes.cjs` | проверка бандла после патчей | 4 |
| backend, `ai-analysis` | `tasks/character-analyzer/{index,voices}.js` | извлечение героев и упоминаний; голоса в `characters[i].voice` | 2 |
| | `tasks/{units,scenes,locations}.js` | контекст героев и упоминаний в промптах | 2 |
| backend, `generation` | `dirty-grammar/prompt-dependency-registry.js` | ключи `characters.passport`, `characters.voice`, `book.voices` | 3 |
| | `prompt-profiles/character-utils.js` | `normalizeCharacterRefs`, `buildSafeAliasIndex` (PG) | 3 |
| backend | `services/agent/{bootstrap,pipeline-runner,pipeline-steps,parallel-analysis-orchestrator}.js` | герои и упоминания между окнами (PG `all_mentions`), голос диктора | 2 |
| | `services/agent/{behaviour-rules,behaviour-apply}.js` | эффективные правила из `behavior.json` | 3 |
| | `audio/{segments,generation}.js` | три копии выбора `voices[id].instruction` с резервом `characters[i].voice` | 3 |
| | `image/prompt-builder.js`, `workflows/video/video-workflows.js` | паспорт по id и перекрытия (§4a.1) | 3 |
| | `services/agent/pipeline-steps.js`, `pipeline-runner.js` (`applySceneVideoTokens`), `ai/rules/passport_reconciliation.md` | шаг сверки читает и пишет `scene.passport[id].video_tokens` | 2 |
| | `services/assistant-ports.cjs` | третий прямой писатель файлов книги («zero-chapter fallback»), `behavior.json` в его списке нет | 4 |
| | `services/txt-importer.js`, `ai-service.js` | удаление частичного `characters.json`; примеры `ai/examples/*` для промпта импорта | 2 |
| | `routes/book/{import,export}-routes.cjs`, `routes/generation-routes.cjs` | импорт (два дублирующих маршрута + третий), экспорт каталога целиком | 1 |
| | `services/task-handler.cjs` | снимки `<book_id>.snapshot.json` — сериализованная модель | 1 |
| | `scripts/audit-video-actions.js` | аудит `mentions.json` и `characters.json` | 3 |
| | `ai/rules/{characters,voice_generation,visuals}.md`, `ai/examples/*` | правила и примеры для LLM | 2 |
| web | `frontends/app/src/pages/EditPage.tsx` | вкладки «Персонажи», «Голоса», «Поведение»; блоки «паспорт в сцене» (`scene.passport`) во вкладке «Сцена» | 5 |
| | `api/{models,behaviors}.ts`, `packages/animastor-web-editor` | типы, фильтр служебных ключей, диалоги сущностей | 5 |
| Android | `repository/{BookModels,BehaviorEntries,BackendApi,Repository}.kt`, `ui/EditFragment.kt` | модели Gson (`Scene.passport`), те же три вкладки и блоки паспорта сцены, `PUT /book` | 6 |
| worker, gpu-hub | — | данных героя не читают | — |
| PG | `character_mentions`, `character_window_candidates`, `sentence_resolutions` | рабочие таблицы анализа | не трогаются |

### 11.2 Несогласованности формата

| № | Что | Где | Решение |
|---|---|---|---|
| Н1 | Данные героя в четырёх файлах с тремя разными ключами | `characters.json`, `voices.json`, `behavior.json`, `mentions.json` | **v4** |
| Н2 | `behavior` / `behaviour` / `behaviors`: файл, ключ памяти, поле IU `unit.behaviour`, модули `behaviour-*.js` и `behavior-schema.cjs` | backend, пакеты, фронты, docs | **v4**: везде `behaviour` |
| Н3 | Архив с папкой-префиксом формально читается, но определение формата требует `manifest.json` в корне — такой архив уходит в импорт как TXT | `import-routes.cjs` `detectFileFormat` | **v4**: только корень, иначе явная ошибка |
| Н4 | Поиск файлов бандла по окончанию имени | `index.js` `findFile` | **v4**: точные пути |
| Н5 | Экспорт архивирует каталог книги целиком | `export-routes.cjs` | **v4**: белый список |
| Н6 | Импорт пишет записи архива без белого списка; `manifest.book_id` из архива становится именем каталога без проверки грамматики | `index.js` raw-режим, `import-routes.cjs` | **до v4, срочно** — §12, шаг 0 |
| Н7 | `mentions.json` пишется, но каноническим путём не читается | `create.js`, `draft.js` | **v4**: файла нет |
| Н8 | Две «версии»: `manifest.vbook_version` и `book.json.version` | бандл | **v4**: только первая |
| Н9 | `voices.narrator` есть всегда, но диктор не герой; резерв — `bible.narrator.voice.instruction` | `create.js`, `audio/segments.js` | **v4**: диктор-герой, резерв удаляется |
| Н10 | Три копии выбора голоса с мёртвой веткой `characters[i].voice.instruction` | `audio/segments.js`, `audio/generation.js` | **v4**: `voiceInstruct` |
| Н11 | Запись файлов книги не атомарна; `characters.json` целиком переписывают и редактор, и пайплайн | `index.js`, `create.js` | **v4** для героев, манифеста, `behaviour.json`; главы — позже |
| Н12 | Три прямых писателя файлов книги: `saveBookBundle`, `create.js`, `assistant-ports.cjs` | — | **v4**: герои — только через `characterStore` |
| Н13 | `video_tokens` — строка или массив | паспорт | **v4**: только массив |
| Н14 | Плоские поля героя `description`, `appearance`, `traits`, `alias`, `voice` живут в окне анализа и читаются `character-identity.js`, в файл попадают не все | анализ | **v4**: в файл идут только поля схемы; рабочие поля анализа остаются в PG / памяти окна |
| Н15 | Два дублирующих маршрута импорта `.vbook` (`/book/import`, `/book/load-vbook`) и третий в `generation-routes.cjs` — ~70 одинаковых строк в каждом | backend | **v4**, шаг 1: одна функция |
| Н16 | `loadBook` возвращает `null` и при «книги нет», и при любой ошибке чтения | `index.js`, `book-model.cjs` | **v4** — для версии (§9); остальные ошибки — позже |
| Н17 | `book.json.defaults.narration_voice` — ещё одно место «голоса диктора», никем не читается | `book.json` | позже (проверить и удалить) |
| Н18 | Каталог книги на проде принадлежит то `root`, то `animastor` | `data/books` | эксплуатация, вне формата |
| Н20 | Перекрытия паспорта в трёх местах, из них два (`chapter.character`, `scene.visual.character`) никто не пишет | `prompt-builder.js` | **v4** (§4a) |
| Н21 | Четыре резолвера внешности с разными правилами: картинки не видят `video_tokens`, видео не видит главу, пустая строка где-то останавливает поиск, где-то нет | `prompt-builder.js`, `video-workflows.js`, `pipeline-steps.js`, `pipeline-runner.js` | **v4**: `resolveHeroLook` |
| Н22 | Реестр инвалидации не следит за перекрытиями главы и `scene.visual.character`; правка базового паспорта помечает все сцены героя, даже перекрытые | `prompt-dependency-registry.js` | **v4**: `scene.resolved_looks` |
| Н23 | `scene.passport[id].video_tokens` пишет и человек, и шаг сверки — одно поле на «облик» и на «подгонку под кадр» | `pipeline-runner.js`, редактор сцены | **v4**: облик / `look_patch` |
| Н19 | Очистка кэша удаляет `build_<book_id>` целиком — вместе с референсами | `cache-routes.cjs`, `cleanup-service.cjs` | **v4** (§5.2), задача референсных голосов |

---

## 12. План работ

Порядок жёсткий: шаг вливается и проходит тесты до начала следующего. Тесты — только `./scripts/test-backend.sh`.
Шаги 1–6 выкатываются **одним релизом** (backend + web + APK): промежуточные состояния main несовместимы с
выкаченными фронтами.

### Подготовка — до шагов 1–6

1. **Шаг 0** — проверка входных данных импорта. Отдельный релиз на текущем формате 3.1, от v4 не зависит (ниже).
2. **Влить `feat/behaviour-p0`** в main (поведения — [`VBOOK_BEHAVIOUR.md`](VBOOK_BEHAVIOUR.md)).
3. **Влить `feat/voice-references`** в main (референсные голоса — `architecture/VOICE_REFERENCES.md`): публикация
   пакетов задачи и живая проверка на GPU — кандидат → закрепление → озвучка сцены клоном с референса. До этой
   проверки шаги v4 не начинаются: v4 наследует её данные и её порт.
4. **Перебазировать ветки v4** (`animastor-backend` v4 и `animastor-web` `feat/hero-card`) на
   `feat/voice-references`; шаги 1–6 идут поверх неё.

### Шаг 0 — проверка входных данных импорта (срочно, отдельно от v4, на текущем формате)

Репозиторий: `animastor-backend` (`packages/animastor-vbook-runtime`, `routes/book/import-routes.cjs`,
`routes/generation-routes.cjs`).

- `manifest.book_id` из архива проверяется по грамматике id книги до любого обращения к диску; имена записей — по
  белому списку; запись вне каталога книги невозможна.
- Приёмка: тесты на отказ для недопустимых `book_id` и имён записей; существующие тесты зелёные; импорт `MiM.vbook`
  работает как раньше.
- Публикация: `@animastor/vbook-runtime` 0.3.1 → backend.

### Шаг 1 — `vbook-runtime` 0.5.0: формат

- `src/looks.cjs` — `resolveHeroLook` (§4a.5), проверка обликов и ссылок.
- `src/heroes.cjs` (хелперы §8.1, `CANONICAL_ID_RE`, `RESERVED_HERO_IDS`), `src/character-store.cjs` (чтение
  каталога, атомарная запись, `update`, `remove`), `src/bundle-validator.cjs` (`validateCharacterFile`,
  `validateBehaviourGlobals`), `assertSupportedVbookVersion`, `BookModelError('UNSUPPORTED_VBOOK_VERSION')`.
- `src/index.js`: загрузка и сохранение v4, точные пути, белый список, удаление raw-режима и поиска по окончанию;
  `lazy-book/*` — герои через `characterStore`, манифест `vbook_version: 4`, `narrator.json` и `behaviour.json` при
  создании книги; `behavior-schema.cjs` удаляется.
- `schemas/character-1.schema.json`, `schemas/vbook-bundle-4.schema.json`; `vbook-bundle-3.1.schema.json` удаляется.
- backend в том же шаге: одна функция импорта вместо трёх копий, экспорт по белому списку, версия в снимках.
- Приёмка:
  - 1.1 импорт TXT (тестовый стек) → на диске раскладка §3, `vbook_version: 4`, есть `narrator.json`,
    `behaviour.json`; файлов `characters.json`, `voices.json`, `behavior.json`, `mentions.json` нет;
  - 1.2 экспорт → импорт → экспорт: состав и содержимое файлов второго архива равны первому;
  - 1.3 `.vbook` 3.1 (`MiM.vbook`) и архив без версии: импорт 422 `unsupported_vbook_version`, диск не изменился;
    каталог книги 3.1 на диске: `GET /book` 409 с тем же телом, ни один файл не изменился;
  - 1.4 архив с префиксом-папкой — `manifest_not_in_root`; записи вне белого списка не попадают на диск;
  - 1.5 схема и ручной валидатор дают одинаковый вердикт на общих фикстурах; три примера из docs валидны;
  - 1.6 битый файл героя: книга открывается, `hero_issues`, запись 409, файл не изменился, экспорт 409 и
    `skip_broken`;
  - 1.8 `resolveHeroLook`: таблица случаев — база; облик главы; облик сцены важнее главы; `"base"` в сцене вопреки
    главе; `look_patch` поверх облика; неизвестный облик → следующий источник + `unknown_look`; герой без паспорта →
    `null`; вход не мутируется;
  - 1.7 одновременная точечная запись героя A и героя B — обе сохранены; обрыв записи (исключение между записью
    временного файла и `rename`) оставляет прежний файл целым.

### Шаг 2 — анализ пишет героев

`ai-analysis` → **0.2.0**, backend (`services/agent/*`, `ai/rules/*`, `ai/examples/*`, `txt-importer.js`).

- `voice_generation.md` и `character-analyzer/voices.js` — `{timbre, manner}`; диктор — те же поля.
- `create.js` получает героев окна и пишет файлы; алиасы — из упоминаний (§7).
- Шаг `passport_reconciliation` читает текущие токены через `resolveHeroLook` и пишет результат в
  `scene.look_patch[id].video_tokens` (только при отличии от итога, как сегодня).
- Примеры `ai/examples/` — в форме v4 (`characters/*.json`, `behaviour.json`).
- **Id героя от LLM приводится к каноническому виду до записи файла** (добавлено 14.11 по итогам шага 1): шаг 1
  героя с неканоническим или зарезервированным id **не пишет** — пропускает с предупреждением и возвращает в
  `skippedHeroes` (`lazy-book/create.js`), потому что id — это имя файла `characters/<id>.json`. Шаг 2 закрывает это:
  - нормализация: транслитерация кириллицы (та же таблица, что в `character-identity.js` / `entity-id.js`),
    нижний регистр, всё, кроме `[a-z0-9]`, — в `_`, схлопывание повторов, обрезка `_` по краям, длина до 64;
  - коллизии разводятся **детерминированно**: при совпадении с id другого героя — суффикс `_2`, `_3`, … в порядке
    появления героев в окне (одинаковый вход даёт одинаковые id при повторном анализе);
  - зарезервированные id (§4) не выдаются — получают суффикс так же, как коллизия;
  - пустой результат нормализации (имя из одних знаков) — герой не создаётся, как сегодня «placeholder»;
  - исходное написание не теряется: имя — в `name`, исходный id и варианты — в `aliases` (без дублей по
    `normalizeForMatch`, не равные `name`);
  - участники сцен, говорящие и `look_patch` ссылаются на итоговый id (перенумерация — в том же месте, что и
    «барьер химер»).
- Приёмка:
  - 2.0 id героев: русские имена («Юра», «Анна Сергеевна», «Ёж», «Женщина в будочке») → канонические id; два героя
    с одним результатом нормализации получают разные id, и повторный запуск даёт те же; id `book` / `index` не
    выдаётся; исходное имя сохраняется в `name` / `aliases`; сцена ссылается на итоговый id;
  - 2.1–2.5 существующие тесты анализа, переведённые на героев, зелёные;
  - 2.6 два окна «Мастера и Маргариты» на тестовом стеке: набор героев с паспортом не хуже эталона до изменения
    (алиасы не порождают ложных слияний), у говорящих героев заполнены `timbre` и `manner`.

### Шаг 3 — генерация читает героев

backend (`audio/*`, `image/prompt-builder.js`, `workflows/video/video-workflows.js`,
`services/agent/behaviour-*.js`, `scripts/audit-video-actions.js`), `generation` → **0.3.0**.

- **Один слой статусов референса** (решение 14.11, В9): `referenceStatus` backend (`audio/voice-references.js`,
  восемь статусов) строится поверх `referenceState` порта (`ok` | `missing` | `mismatch`) и его
  `isReferenceVerified`; собственное чтение файла и сверка sha256 в backend удаляются. Статусы
  `missing_voice` / `malformed` / `unlocked` / `not_verified` остаются как причины отказа синтеза.
- Читатели — через хелперы §8.1; внешность — только через `resolveHeroLook`; `resolvePassport` и выбор токенов в
  `buildCharLines` удаляются. Реестр инвалидации — ключи §8.2 и производный `scene.resolved_looks` (§4a.5;
  `extract` получает книгу и главу).
- Приёмка: для книги-фикстуры в форме v4 промпты image и video совпадают с эталоном 3.1 той же книги; текст для
  TTS равен `join(timbre, manner)`; тест реестра на каждое поле героя; облики: правка поля облика помечает image + video только сцен, где он действует,
  назначение на главу — сцены главы без своей ссылки, правка перекрытого базового поля — ничего, `label` / `notes` —
  ничего, audio не помечается ни в одном случае; `behaviour-p0.test.js` зелёный на v4.

### Шаг 4 — `editor` 0.5.0, `assistant` 0.3.0: API героя

- Маршруты §8.2 (включая облики и `looks/assign`), удаление старых; `GET`/`PUT /book`; страж путей и промпт ассистента; `assistant-ports.cjs` через
  `characterStore`.
- **Удаление битого файла с неканоническим именем** (решение 14.11, В14): `DELETE /heroes/:id?broken=1` такой файл
  адресовать не может (`Юра.json`, `notes.txt` — имя не является id). Отдельный маршрут
  `DELETE /book/:id/hero-files?file=<имя>` принимает **только имя, которое сейчас есть в `hero_issues`** этой книги
  (сверка со списком, полученным загрузкой книги в этом же запросе; никаких путей, только базовое имя из
  `characters/`); иначе 404. Симлинк удаляется как ссылка, не цель.
- **Настройки рассуждения провайдера** (решение 17.11, §12г): тест соединения провайдера (system и workspace) и
  чат-ассистент отправляют `disable_thinking` / `reasoning_effort` так же, как анализ (`ai-reasoning.js`
  `reasoningBodyFields`); сегодня их учитывает только `ai-service.callAI`.
- Приёмка: контрактные тесты каждого маршрута и кода ошибки из §8.2, §9, §10.3; `rev_conflict`; диктора нельзя
  удалить; `edit_book` по `/heroes/<id>/…`; отказ по старым путям; удаление битого файла по имени из `hero_issues`
  и отказ для имени вне списка.

### Шаг 5 — web

Ветка `feat/hero-card` (карточка на контракте §8.2), перебазированная на `feat/voice-references` — см.
`HERO_CARD.md` §9: что сделано и что остаётся. Блок референса голоса карточка получает из web-ветки референсных
голосов (`features/voices`), а не пишет заново.

### Шаг 6 — Android

`animastor-android`: модели и экран героев по `HERO_CARD.md` §8; версия APK и `version.json` — в общем релизе.
APK ≤ 0.2.9 с новым backend не работает (нет `characters` / `voices`): релиз включает обязательное обновление.

### Шаг 7 — после релиза

Облики из текста по цитате (§4a.6) — отдельная задача. Референс-картинки (маршруты `image-refs`, раздача файла с проверкой доступа); использование `image_refs` в генерации
— отдельная задача.

### 12а. Шаг 1 — что сделано и что он показал (14.11)

Ветка `animastor-backend` `feat/vbook-v4`. Отчёт с командами и результатами —
`reports/2026-11-14/vbook-v4-step1.md` на сервере.

Сделано по списку шага 1 целиком; приёмка 1.1–1.8 покрыта тестами (имена — в отчёте). Уточнения к тексту шага:

- **Один сериализатор** `bundleFilesFromBook(book)` — им пользуются и `saveBookBundle`, и новый
  `exportBookBundle(bookId, {skipBroken})`; экспорт идёт не обходом каталога, а из модели. Отсюда приёмка 1.2:
  второй архив равен первому побайтно по каждому файлу.
- **Валидатор героя** лежит в `src/character-validator.cjs` и реэкспортируется из `bundle-validator.cjs`
  (`validateCharacterFile`, `validateBehaviourGlobals`). Ошибка — `{code, path, message}`: `code: "schema"` — то,
  что отвергает и JSON-схема; остальные коды — правила сверх схемы (§10.2).
- **Версия**: `src/vbook-version.cjs` (`assertSupportedVbookVersion`, `BookModelError`, `unsupportedVersionBody`).
  Импорт отвечает 422, `GET /book` и скачивание — 409, тело одно; импорт v4-архива поверх лежащей на диске книги 3.1
  с тем же id — 409 (книга не открывается и молча не заменяется).
- **Импорт**: `backend/src/services/vbook-import.cjs` — одна функция вместо трёх копий. ZIP никогда не импортируется
  как текст: архив без `manifest.json` в корне — 400 `manifest_not_in_root`.
- **`@animastor/editor` в шаге 1 только «не падает»**: `GET /book` отдаёт модель v4 как есть и 409 для 3.1; девять
  маршрутов 3.1 (`/characters`, `/voices`, `/behaviors`) отвечают 409 `vbook_v4_pending` до шага 4. API героя не
  сделан.
- **`lazy-book/create.js`** пишет героев через `characterStore`; голос уже существующего героя (и его закреплённый
  референс) следующим окном анализа не заменяется — прежний код в этой ситуации перезаписывал запись `voices.json`
  целиком вместе с `reference`.

Расхождения, найденные шагом 1 (не решались молча). **Решения владельца получены 14.11 — §13, В8–В16; столбец
ниже описывает состояние до ответа, итог — в §13.**

| № | Что | Как сделано до ответа |
|---|---|---|
| Р1 | §5.2 называет в порте `resolveReferenceFile` и `referenceState`, в коде `feat/voice-references` их нет: путь строил `backend/src/audio/voice-references.js` (`paths.resolveLink`, `referenceStatus`) | обе функции добавлены в порт (`voice.js`), `resolveLink` идёт через порт; `referenceStatus` backend не тронут |
| Р2 | §5.2: у `reference` обязательны только `file` и `sha256`, расширения `wav|flac|mp3|ogg`; порт (`referenceProblem`) требует ещё `ref_text`, `source`, `verification` ∈ `passed|failed`, `locked` и только `.wav` | формат файла героя — по схеме (мягко), порт на записи — как был (строго). Файл с «мягким» референсом валиден, но порт сообщает `reference_problem`, и синтез считает референс отсутствующим |
| Р3 | схема: `reference.model` — строка, `seed` — целое ≥ 0; порт для загруженного образца писал `model: null`, `seed: null` — такой файл героя не проходил бы схему | порт хранит «нет значения» как отсутствие ключа; читателям по-прежнему отдаёт `null` |
| Р4 | шаблон `reference.file` в схеме пропускает `..` внутри имени файла (`voices/yura/a..b.wav`) | ручной валидатор отвергает любую последовательность `..` (код `reference_path`, сверх схемы); схему стоит ужесточить |
| Р5 | список зарезервированных id (§4) не содержит `chapters` и `source`, хотя это имена раскладки §3 | код следует списку из схемы; конфликта путей нет (герои лежат в `characters/`) |
| Р6 | поведение при битом или отсутствующем `behaviour.json` не описано (§10.3 — только про героев) | отсутствует — в памяти значения по умолчанию, файл создаётся следующим сохранением; битый — книга не загружается, как при битом `book.json` |
| Р7 | `narrator_missing` помечен `blocking: true`, при этом экспорт «с битым героем» должен отказывать | экспорт отказывает только из-за битых **файлов**; книга без диктора экспортируется |
| Р8 | `DELETE /heroes/:id?broken=1` не может адресовать битый файл, имя которого не является id (`Юра.json`, `notes.txt`) | хранилище отдаёт такие файлы в `hero_issues` без `hero_id`; удаление — только вручную, до решения в шаге 4 |

### 12б. Шаг 2 — что сделано и что уточнено (16.11)

Ветка `animastor-backend` `feat/vbook-v4`. Отчёт — `reports/2026-11-16/vbook-v4-step2.md` на сервере.

- **Голос — два поля.** `ai/rules/voice_generation.md` и `character-analyzer/voices.js` возвращают на героя
  `{timbre, manner}`; диктора шаг не генерирует — он создаётся вместе с книгой с теми же двумя полями. Ответ модели
  разбирает `voiceFromAnalysis` порта голоса: сюжетные указания («на слове …», «когда …», цитаты) убираются
  правилами из обоих полей; голос, от которого после этого не осталось `timbre`, **не пишется** (герой остаётся без
  голоса и озвучивается диктором). Старая форма ответа (строка или `{instruction}`) принимается как `timbre` с
  пометкой `cleaned`. Правила очистки — версия 2 (добавлено «на слове / on the word» без кавычек).
- **Id героя** (`src/hero-id.cjs`): транслитерация по фиксированной таблице, нижний регистр, `_`, до 64 символов.
  Тот же герой в следующем окне получает тот же id: сначала сопоставление по `name` / `aliases` (однозначное),
  затем по самому id, в том числе после транслитерации («Юра» → `yura`). **Уточнение к тексту шага 2:** совпадение
  id с уже существующим героем считается тем же героем, а не коллизией — так было и до v4 («барьер химер»); имя,
  которым модель назвала героя в этот раз, уходит в алиасы. Коллизией (суффикс `_2`, `_3` в порядке окна) считаются
  два разных персонажа **одного окна** с одинаковым id после нормализации, зарезервированный id и id, который в
  книге уже делят несколько героев (`yura` и `yura_2`) — тогда по одному id героя не узнать, и неузнанный кандидат
  становится новым героем. Неоднозначное совпадение (имя указывает на одного героя, алиас — на другого; алиас у
  двух героев) ничего не сливает. Id с суффиксом коллизии не участвует в эвристике «тот же человек»
  (`character-identity.js`).
- **Алиасы** — из упоминаний окна, в файл героя (§7); `mentions.json` не создаётся. Не пишется: алиас, равный
  имени героя; алиас, который уже называет другого героя (по имени или алиасу); алиас, заявленный двумя героями
  в одном окне; упоминание, чья цель не герой.
- **Следующее окно только добавляет недостающее** (`mergeWindowIntoHero`): новые алиасы; голос, если его не
  было; пустые `timbre` / `manner`; паспорт герою, у которого был только голос. Голос с `timbre_source: user` или
  с закреплённым референсом (`reference.locked`) не меняется вовсе; облики, заметки, имя, паспорт — никогда.
- **Реестр окна — из книги** (`registryFromBook`, `mentionsFromBook`): `bootstrap.js` берёт героев и алиасы из
  файлов героев, PG даёт только рабочие поля анализа (`description`, `traits`) и упоминания не-героев. Герой,
  удалённый человеком между окнами, из памяти анализа не возвращается.
- **Сверка паспортов** (`services/agent/hero-looks.js`): текущие токены читаются через `resolveHeroLook`,
  результат пишется в `scene.look_patch[id].video_tokens` только при отличии; при записи главы сравнение
  повторяется уже с учётом облика главы.
- **Приёмка 2.6** требует реальной LLM и выполняется владельцем; вердикт по готовой книге даёт
  `backend/scripts/check-vbook-v4-step2.cjs` (эталон — `backend/tests/fixtures/vbook-v4/mim-baseline.json`).
- В дереве backend остаётся вложенная `vbook-runtime` 0.3.1 у `@animastor/player` 0.1.4 из реестра — до патча
  player (шаг 4 в порядке публикации).

### 12в. Шаг 2б — правки по приёмке 2.6 (17.11)

Приёмка 2.6 на реальной LLM (`nvidia/nemotron-3.5-super-vl-120b-a12b`, отчёт
`reports/2026-11-17/vbook-v4-acceptance-2.6.md`) не прошла: второе окно создало двух дубликатов (Бездомный,
Воланд), 11 ответов обрезаны по `max_tokens`, в `manner` попала икота, у героя с акцентом стояло «Native Russian
pronunciation», а рассуждающая модель без выключения рассуждения не отвечала вовсе. Решения владельца 17.11 и что
сделано (ветка `feat/vbook-v4`, отчёт `reports/2026-11-17/vbook-v4-step2b.md`):

- **Шаг героев видит реестр книги** (основной способ). В user-сообщение шага извлечения героев перед текстом окна
  идёт блок «Known characters of this book»: по строке JSON на героя — только `id`, `name`, до 8 `aliases`, без
  паспортов, обликов и голосов, без диктора. Лимит — 6000 символов списка; сначала герои, чьё имя или алиас
  встречается в тексте окна (по целым словам), затем остальные в порядке реестра; если не все поместились —
  строка «(N more known characters are not shown)». `ai/rules/characters.md`, раздел «Known characters of this
  book»: известного героя вернуть с его `id`, новые написания — в `mentions` с этим `id`. Первое окно (реестр
  пуст) — сообщение как раньше. Код: `@animastor/ai-analysis` `character-analyzer` (`formatKnownHeroes`),
  `pipeline-steps.stepExtractCharacters(…, knownHeroes)`, `pipeline-runner`, параллельный оркестратор.
- **Страховка — улики из `mentions` окна** (`hero-id.cjs`, `assignHeroIds(candidates, heroes, {mentions})`).
  Кандидат, которого не узнали ни по `id`, ни по `name` / `aliases`, — это герой реестра, если ВСЕ алиасы из
  `mentions` окна, указывающие на кандидата (по его сырому `id` или имени), которые называют кого-то в книге,
  называют ровно одного героя (сравнение через `normalizeForMatch`, без учёта регистра). Не сливается: если хоть
  один такой алиас неоднозначен (у двух героев); если алиасы указывают на разных героев; если на того же героя так
  же указывает другой кандидат окна или его заявил кандидат по имени/id; с 17.11 — и если разных улик меньше двух
  (§12г). Причина — `matched_by_mentions`. Имя, под
  которым модель вернула героя, уходит в алиасы; имя героя не меняется.
- **Журнал слияний.** Каждое слияние кандидата с героем книги пишется строкой
  `[AGENT] Hero merge: "<id модели>" → <id> (<причина>: <улики>)`; причины `matched_by_name` (совпавшие написания),
  `same_id` (id), `matched_by_mentions` (алиасы из `mentions`). То же — в `normalizeWindowCharacters(...).merges`.
- **Рассуждающие модели.** У провайдера (system и workspace) — `disable_thinking` (→ `chat_template_kwargs:
  {enable_thinking:false}`) и `reasoning_effort`, по умолчанию выключены, хранятся как остальные поля провайдера
  (`architecture/EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a; в UI — позже, GAP в `ANDROID_WEB_PARITY.md`).
  `finish_reason=length` с пустым ответом — ошибка «The model exhausted its token limit on reasoning…», без
  повторов.
- **Лимиты шагов по юнитам.** `max_tokens` визуала сцены, `reconcile_passports` и `polish_storyboard` —
  `1024 + N × норма`, в коридоре 4096–16384 (норма: визуал 200, сверка и полировка 100 токенов на юнит; на прогоне
  2.6 визуал тратил 140–175, сверка и полировка ≈72 при полном выводе). Юниты в промпте — один раз (раньше — и в
  system, и в user). Сверка паспортов и полировка раскадровки возвращают **только изменённые юниты**;
  пропущенный юнит остаётся как был (`passport_reconciliation.md`, `storyboard_polish.md`).
- **Голоса — правила очистки версии 3** (`vbook-runtime` `voice.js`, `voice_generation.md`). Суффикс произношения
  `timbre` — по языку книги: «Native <язык книги> pronunciation.» (чужой язык заменяется, повтор схлопывается); не
  ставится, если в `timbre` назван акцент (акцент — законная часть тембра); без известного языка (повторный разбор
  при записи) суффикс не трогается. Это нормализация, `timbre_source` она не меняет. Эпизодические физические
  состояния — икота, опьянение, плач, болезнь, «запыхался» — вырезаются из обоих полей на уровне клаузы
  («Impulsive and irritable, with … hiccups …» → «Impulsive and irritable.»), остаток предложения сохраняется,
  `timbre_source: cleaned`.
- **Скрипт приёмки** `check-vbook-v4-step2.cjs` — правило В4 по умолчанию: пустая `manner` у диктора и говорящих —
  `WARN`, код выхода 0; пустой `timbre` — провал. Флаг `--allow-empty-manner` убран (неизвестный флаг — код 2).
- **Повтор приёмки 2.6 (17.11)** — та же модель и способ, рассуждение выключено настройкой системного провайдера
  тестового стека: **пройдена** (1 WARN — пустая `manner` у Берлиоза). Дубликатов нет: во втором текстовом окне
  модель вернула всех четырёх известных героев их id (`matched_by_name`), страховка по `mentions` не понадобилась.
  58 запросов, 0 обрезанных ответов, 0 сбоев JSON, 0 токенов рассуждения. Открыто: модель в окне 1 сама отдала
  эпитеты Коровьева («клетчатый», «прозрачный гражданин») в `mentions` Воланда — страховка по `mentions` в таком
  случае может слить Коровьева с Воландом; правило «условное предложение» (v2) убирает предложение `manner`
  целиком вместе с законной частью. Подробно — `reports/2026-11-17/vbook-v4-step2b.md`.

### 12г. Остатки шага 2б (решения владельца 17.11)

Повтор приёмки 2.6 по ним не делался — проверка на итоговом тесте по цепочке. Отчёт — раздел «Остатки» в
`reports/2026-11-17/vbook-v4-step2b.md`.

- **Страховка по `mentions` — минимум две улики.** `assignHeroIds` сливает кандидата с героем книги по `mentions`
  окна только при **≥ 2 разных** однозначных уликах (разных по `normalizeForMatch`) на одного героя; остальные
  условия §12в прежние. Одна улика — не слияние: кандидат остаётся новым героем, а в журнал идёт строка
  `[AGENT] Possible duplicate: "<id модели>" → new <id>, may be <id героя> ("<улика>")`
  (`normalizeWindowCharacters(...).possible_duplicates`). Пример — Коровьев с одним эпитетом «клетчатый», который
  в окне 1 модель отдала Воланду: не сливается. Следствие на данных первой приёмки: Бездомный окна 2 имел одну
  улику («Иван Николаевич») — страховка его теперь не сливает, это делает основной способ (реестр в шаге героев).
- **Правила очистки голоса v4** (`CLEANUP_RULES_VERSION = 4`):
  - условие (`when / whenever / if / unless / as soon as`, `когда / если / как только`, `wenn / falls / sobald`)
    вырезается **по клаузе** (разделители `,` `;` `—`), основная часть остаётся со своей пунктуацией: «Confident and
    lecturing, with an authoritative, steady pace; becomes hurried and tremulous when anxious.» → «Confident and
    lecturing, with an authoritative, steady pace.» Предложение, которое **начинается** с условия («When angry, he
    shouts.»), — условное целиком и уходит; уходят и клауза «otherwise / иначе …» и часть после тире сразу за
    условием («…, когда волнуется — сбивается»). Цитаты и «на слове …» по-прежнему убирают предложение целиком;
  - внешность в `timbre` (только в нём): пол, возраст и телосложение («tall, extremely thin», «small, plump»,
    «broad-shouldered») остаются; волосы и лысина, борода и усы, очки, одежда и прочая внешность вырезаются —
    оборотом («in a grey suit», «wearing a checked cap», «with a grey beard», «в сером костюме», «с бородой», «в
    пенсне»), прилагательным («bald», «red-haired», «bearded», «лысый», «рыжий», «седой») или клаузой, которая
    только описывает вид («she wears glasses»). «of a small, plump bald man» → «of a small, plump man».
    `voice_generation.md` уточнён тем же.
- **`video_action_polish`** — `max_tokens = 1024 + N × 60` в коридоре 4096–16384. Норма — по повтору приёмки:
  шаг возвращает все юниты, 45–55 выходных токенов на юнит (84 юнита — 3759 токенов, 92 % прежних 4096).
- **Пустая `manner` дозапрашивается.** Шаг голосов спрашивает у модели `manner` героя, у которого есть `timbre` и
  пустая `manner`, если голос не защищён (`timbre_source` ≠ `user`, нет закреплённого `reference`;
  `workingCharacterFromHero` помечает защищённую рабочую копию `protected: true`). Модели сказано не менять
  `timbre` и вернуть только `{"manner": …}`; ответ проходит правила очистки; `timbre` не меняется; барьер записи
  заполняет только пустую `manner` (`mergeWindowIntoHero`). Так правило шага 2 «следующее окно дополняет пустую
  `manner`» работает на деле.
- **В план шага 4** (ниже, «Шаг 4»): тест соединения провайдера и чат-ассистент учитывают `disable_thinking` /
  `reasoning_effort`.

### 12д. Шаг 3 — генерация читает героев (17.11)

Ветка `feat/vbook-v4` `animastor-backend`, не выкачено; отчёт `reports/2026-11-17/vbook-v4-step3.md`.

- **Картинки и видео — только через `resolveHeroLook`.** `prompt-builder.js`: `resolvePassport` / `resolveField` удалены,
  внешность участника — `resolveHeroLook(book, chapter, scene, id)`, список героев — `passportHeroes`; за
  потребителем остались отбрасывание заглушек и склейка описания, а также прежнее нечёткое сопоставление
  участника с именем героя (по 4 первым буквам слова). `video-workflows.js`: `buildCharLines(participants, book,
  scene, chapter)` берёт токены из `resolveHeroLook`, запасной вариант при совпадении наборов — `base.video_tokens`;
  книгу видео-сборщик видит только через `BookDataPort` пакета `generation` (две новые операции —
  `resolveHeroLook`, `passportHeroes`, привязаны в корне композиции). Токен-строка (формат 3.1) не читается
  (Н13). `chapter.character` и `scene.visual.character` не читаются (Н20).
- **Приёмка «промпты = эталон 3.1».** Фикстура `backend/tests/fixtures/vbook-v4-step3/book.cjs` — одна книга в двух
  формах: 3.1 (`characters`, `scene.passport`, `chapter.character`) и v4 (герои, облик главы, `look_patch`).
  `golden.json` снят кодом 3.1 до изменений; промпты v4 совпадают с ним (5 картинок, 3 видео). Эталон фиксирует
  и поведение 3.1: участник `berlioz` (неточный id) попадает в картинку через нечёткое сопоставление, но не в
  видео (там только точный id) — сохранено в шаге 3; **в шаге 4 нечёткое сопоставление убрано** (решение 18.11,
  §13 В19): картинка, как и видео, берёт участника только по точному id, эталонный тест перечисляет два
  задуманных расхождения (§12е).
- **Реестр инвалидации** (`generation` 0.3.0). `scene.passport` и `characters.passport` заменены производным
  ключом сцены `scene.resolved_looks` → image + video. `computeSceneDirtyLayers(old, new, {old:{book, chapter},
  new:{book, chapter}, resolveHeroLook})`; резолвер передаёт хост (`book-diff.cjs`) — пакет остаётся без
  зависимостей от `vbook-runtime`. Без контекста ключ отсутствует. `characters.voice` и `book.voices` заменены
  `heroes.voice`: audio — только при смене **закреплённого** референса (`sha256`, `ref_text`); голос диктора →
  все сцены, другого героя → сцены, где он участник или говорящий (`unit.audio.speaker`). Отличие от §8.2:
  `timbre` / `manner` audio не помечают — оставлено правило задачи референсных голосов (`generation` 0.2.0:
  чанк клонируется с референса, `timbre` / `manner` чанков не меняют). Вопрос владельцу — отчёт шага 3.
  `extractPassport` удалён; `orchestration` 1.4.1 — зависимость `generation` ^0.3.0.
- **Поведение.** `behaviour-rules.js`: правила книги = `behaviour.json` (`scope: "global"`) ⊕ правила файлов
  героев (`scope: "character"`, `heroRules`); `defaults.max_per_scene` — из `behaviour.json`; дубль `id` —
  первый источник + предупреждение `duplicate_rule_id`; битый `behaviour.json` — как отсутствующий (В5), правила
  героев действуют. `behaviour-p0.test.js` зелёный на v4: блок «[v4-pending step 3]» переписан на v4; блоки
  шага 4 (API 3.1 редактора и ассистента) отложены.
- **Один слой статусов референса** (В9). `referenceStatus` (`audio/voice-references.js`) — отображение
  `isReferenceVerified` и `referenceState` порта; собственное чтение файла и сверка sha256 убраны; `path` / `bytes`
  годного референса — `resolveReferenceFile` + `stat`. Ссылка в папку другого героя — `malformed`, симлинк —
  `file_missing`. Текст для TTS — `voiceInstruct(hero)` = `join(timbre, manner)`; потребителя в синтезе у него
  сейчас нет: синтез идёт только с закреплённым референсом, кандидат референса создаётся из
  `voiceDesignDescription` (герой — `timbre`, диктор — `timbre + manner`).
- **`scripts/audit-video-actions.js`** — состав из `characters/<id>.json`; `characters.json` / `mentions.json`
  не читаются; битый файл героя — FAIL, алиас у двух героев — WARN.

### 12е. Шаг 4 — API героя (18.11)

Ветка `feat/vbook-v4` `animastor-backend`, не выкачено; отчёт `reports/2026-11-18/vbook-v4-step4.md` на сервере.
`@animastor/editor` 0.5.0, `@animastor/assistant` 0.3.0, `@animastor/player` 0.1.5; в `vbook-runtime` 0.5.0
(не опубликован) — добавки шага 4; backend держит `editor`, `assistant`, `player` через `file:` до публикации.

**Маршруты героя** (`@animastor/editor`, `src/hero-routes.cjs`; префикс `/api/v1/book/:bookId`; ошибки —
`{error, message, …}`):

| Метод, путь | Успех | Коды отказа |
|---|---|---|
| `GET /heroes` | 200 `{heroes, hero_issues}` | 404 `book_not_found` |
| `GET /heroes/:heroId` | 200 `{hero, issues}` | 400 `invalid_hero_id`, 404 `hero_not_found`, 409 `hero_file_broken` |
| `POST /heroes` | 201 `{hero_id, hero, rev}` | 400 `name_required` / `invalid_hero_id` / `reserved_id` / `invalid_field` / `invalid_character`, 409 `hero_exists` / `hero_file_broken` |
| `PATCH /heroes/:heroId` `{fields, if_rev?}` | 200 `{hero, rev, dirty_scenes}` | 400 `bad_request` / `field_not_editable` / `invalid_field` / `name_required` / `alias_equals_name` / `too_many_aliases` / `too_many_video_tokens` / `narrator_voice_required` / `invalid_character`, 404, 409 `rev_conflict` (с текущим `rev`) / `hero_file_broken` |
| `DELETE /heroes/:heroId[?broken=1]` | 200 `{deleted, broken, dirty_scenes}` | 404, 409 `narrator_required` / `hero_file_broken` / `hero_not_broken` |
| `DELETE /hero-files?file=<имя>` | 200 `{deleted, file}` | 422 `invalid_file_name`, 404 `not_in_hero_issues` |
| `POST /heroes/:heroId/rules` | 201 `{rule_id, hero}` | 400 `invalid_rule`, 409 `rule_exists` |
| `PATCH /heroes/:heroId/rules/:ruleId` `{fields}` | 200 | 400 `field_not_editable` / `invalid_character`, 404 `rule_not_found` |
| `DELETE /heroes/:heroId/rules/:ruleId` | 200 | 404 `rule_not_found` |
| `POST /heroes/:heroId/looks` | 201 `{look_id, dirty_scenes}` | 400 `look_label_required` / `look_empty` / `invalid_look_id`, 409 `look_exists` / `passport_required` |
| `PATCH /heroes/:heroId/looks/:lookId` `{fields}` | 200 `{dirty_scenes}` | 400 `look_empty` / `look_label_required` / `field_not_editable`, 404 `look_not_found` |
| `DELETE /heroes/:heroId/looks/:lookId` | 200 `{unassigned, dirty_scenes}` | 404 `look_not_found` |
| `POST /looks/assign` | 200 `{dirty_scenes}` | 400 `bad_request` / `invalid_hero_id` / `invalid_look_id` / `base_for_chapter`, 404 `look_not_found` / `chapter_not_found` / `scene_not_found`, 409 `passport_required` |
| `GET /behaviour` · `PATCH /behaviour {fields}` | 200 | 400 `field_not_editable` / `invalid_behaviour`, 409 `behaviour_file_broken` |
| `PATCH /scene/:chapterId/:sceneId` | 200 | 400 `legacy_field` (`passport.*`), 400 `invalid_look_field` |

Любой маршрут книги 3.1 — 409 `unsupported_vbook_version` (§9). Удалены: `PATCH /characters/:id`, `/voices/:id`,
`/behaviors/:id`, `POST`/`DELETE` `/characters`, `/voices`, `/behaviors` (404) и временный 409 `vbook_v4_pending`.

**Референс голоса на герое** (хост, `backend/src/orchestration-v2/voice-routes.js`; префикс
`/api/v1/book/:bookId/heroes/:heroId/voice`):

| Метод, путь | Назначение | Коды |
|---|---|---|
| `GET /candidates` | `{candidates: [{name, candidate_id, status, source, file, sha256, ref_text, ref_text_source, model, seed, verification, verification_problems, duration_ms, pinned}], pending, reference_status, reference_outdated, design_description, phrase, duration_bounds_sec}` | 404 `hero_not_found` / `voice_not_found` |
| `POST /candidates/design` `{count?, client_action}` | команда генерации | 400 `no_user_action`, 409 `reference_locked` / `book_not_v2`, 503 `orch_v2_disabled` |
| `POST /candidates/upload` multipart `file`, `ref_text?`, `client_action` (JSON) | свой образец (`singleUpload`, до 20 МБ; wav, mp3, ogg, flac) | 400 `no_user_action` / `bad_request`, 413 `file_too_large`, 415 `bad_media_type`, 409 `reference_locked` / `book_not_v2` |
| `DELETE /candidates/:name` | удалить кандидата | 400 `invalid_name`, 404 `candidate_not_found`, 409 `candidate_locked` / `candidate_pending` |
| `GET /file/:name` | аудио кандидата (`audio/wav`) | 400 `invalid_name`, 404 `not_found` |
| `POST /reference` `{name, locked: true, ref_text?}` | закрепить (пишет `source_timbre_sha256`) | 400 `invalid_name` / `locked_required`, 409 `candidate_not_verified` / `candidate_not_ready` / `candidate_file_changed` / `ref_text_required` / `book_not_v2` |
| `DELETE /reference` | открепить (файл остаётся) | 404 |

`name` — имя файла кандидата `<id>.wav` (кандидат и закреплённый референс — один файл). Текст `ref_text` формы
загрузки становится `ref_text` кандидата (`ref_text_source: user`), иначе — транскрипт Whisper. Старые
`/voices/references…`, `/voices/:id/…` удалены. Запись героя — точечная, через `characterStore`
(`editorModel.heroes(bookId).update`), а не переписыванием книги.

**Решения владельца по шагу 3 в коде** (§13 В17–В20): audio — только при смене закреплённого референса,
`source_timbre_sha256` и `voice.reference_outdated` (§5.1, §5.2); резолвер от хоста (§4a.5); нечёткое сопоставление
участников убрано из картинок (в видео его не было), неизвестный id участника — `unknown_participant`; возможные
дубликаты анализа — `possible_duplicate` в `hero_issues` (`blocking: false`), хранятся в `book.json`
`analysis.possible_duplicates` (их пишет `lazy-book/create.js` по журналу 2б) и показываются, пока оба героя есть.
Эталон шага 3: картинки `ch1/s2/u3` и `ch1/s2/u4` теряют строку `mikhail_berlioz: …` — участник `berlioz`
больше не угадывается; остальные 3 картинки и 3 видео совпадают с эталоном 3.1.

**Провайдер** (§12г): тест соединения (`POST /api/v1/settings/ai/test`, `POST /api/v1/admin/system-ai/test`) и
чат-ассистент отправляют `disable_thinking` / `reasoning_effort` через один хелпер `ai-reasoning.js`
(`withReasoning`) — `architecture/EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a.

**Отличия от буквы плана.** Маршруты `image-refs` и `GET /looks/:lookId/image` (`HERO_CARD.md` §6) не сделаны — это
шаг 7 («Референс-картинки»); карточка на 404 показывает блок недоступным. `assistant` 0.3.0 не зависит от
`vbook-runtime`. `PATCH passport: null` у героя с обликами — 400 `invalid_character` (облики без паспорта запрещены
схемой; сначала удалить облики).

### Порядок публикации пакетов (владелец)

| № | Пакет | Версия | После шага | Зависит от |
|---|---|---|---|---|
| 0 | `@animastor/vbook-runtime` | 0.3.1 | 0 | — |
| 1 | `@animastor/vbook-runtime` | 0.5.0 | 1 | `@animastor/parser` |
| 2 | `@animastor/ai-analysis` | 0.2.0 | 2 | `vbook-runtime` ^0.5.0 |
| 3 | `@animastor/generation` | 0.3.0 | 3 | — |
| 4 | `@animastor/orchestration` | патч над 1.4.0 (1.4.1) | 3 | `generation` ^0.3.0 |
| 5 | `@animastor/editor` | 0.5.0 | 4 | `vbook-runtime` ^0.5.0 |
| 6 | `@animastor/assistant` | 0.3.0 | 4 | — (рантайм не импортирует: страж путей героя — своя грамматика id) |
| 7 | `@animastor/player` | 0.1.5 (патч поверх 0.1.4) | 4 | `vbook-runtime` ^0.5.0 |
| 8 | `@animastor/web-editor` | 0.3.0 | 5 | — |

**Почему версии не 0.4.0 / 0.2.0.** Минорные `vbook-runtime` 0.4.0 и `editor` 0.4.0, а также `generation` 0.2.0 и
`web-editor` 0.2.0 уже заняты задачей референсных голосов (`feat/voice-references`; её пакеты перечислены в
`CHANGELOG.md` за 2026-11-12): они публикуются до v4 и остаются в дереве. v4 публикует следующую
минорную версию поверх них. `ai-analysis` и `assistant` задачей не затронуты — их минорные (0.2.0 и 0.3.0)
принадлежат v4. `orchestration` (1.4.0 → патч) и `player` (0.1.3 → патч) меняются только зависимостью.

Сейчас у `ai-analysis` и `player` вложенная `vbook-runtime` 0.1.0 — после v4 в дереве backend должна остаться одна
версия (`npm ls @animastor/vbook-runtime` без вложенных копий). После каждой публикации backend переводится с `file:`
на версию из реестра со сверкой tarball'ов, как в `reports/2026-11-12/behaviour-p0-npm.md`.

### 12ж. Шаг 5 — web (18.11)

Ветки `feat/vbook-v4`: `animastor-web` (собрана merge-коммитами из `feat/hero-card` `fb9f5cf`,
`feat/voice-references` `183cc8e` и `main` `b437888`, без rebase) и `animastor-backend` (п.0). Не выкачено, пакеты
не опубликованы; отчёт `reports/2026-11-18/vbook-v4-step5.md` на сервере.

**Backend (решения владельца по шагу 4, §13 В21–В22):** `voice.reference_outdated` — только у `designed`
(`isReferenceOutdated`; при закреплении загруженного образца хэш тембра не пишется); гость не заводится ни на каком
маршруте — анонимный запрос к `/api/v1/book/*` (любой метод) и анонимная запись под `/api/v1` отвечают 401
`login_required` до маршрута (`requireIdentityForWrites` сразу после `authContext`), строк `users` / `workspaces` /
`guests` не прибавляется. Исключения — вход (`/auth/*`) и машинные поверхности со своими ключами (`/worker/*`,
`/ai-connector/*`). Ранее заведённые гости работают до истечения; регистрация по-прежнему их конвертирует
(`architecture/AUTH_IMPLEMENTATION.md` §2a).

**Web:**

- вкладка «Герои» — единственное место героев: старые «Персонажи» / «Голоса» / «Поведение», `api/behaviors` и
  блок «Голоса» `features/voices` удалены; блок референса голоса — в карточке героя на маршрутах
  `/heroes/:heroId/voice/…`; п.1–10 `HERO_CARD.md` §10 сделаны (там же — коммиты);
- `GET …/voice/candidates` с 409 `book_without_build` / `book_not_v2` и 503 `orch_v2_disabled` — блок референса
  «недоступен», а не ошибка (найдено живым прогоном: у книги без сборки список отвечает 409);
- вкладка «Сцена»: выбор облика участника (`POST /looks/assign`), разовая правка — `look_patch.<id>.<поле>`;
  `passport.*` сцены не отправляется; `unknown_participant` — блок «Проблемы книги» вверху вкладки со ссылкой на
  каждую сцену;
- книга 3.1 — отдельное состояние «удалите эту книгу и импортируйте исходный текст заново»;
- настройки AI-провайдера (GAP RSN-1): «Отключить рассуждение модели» (`disable_thinking`) и `reasoning_effort` в
  `/settings/ai` и в админке (system AI) с подсказкой; `reasoning_budget_exhausted` — понятный текст со ссылкой на
  настройку (строки анализа, раздел VBook «Генератора», чат);
- `@animastor/web-editor` 0.3.0: только локации (схемы `character` / `voice` / `behavior` и `BehaviorAddDialog`
  удалены); app берёт пакет через `file:../../packages/animastor-web-editor` до публикации (строка 8 таблицы
  публикации выше).

Паритет и точный список для Android (шаг 6) — `architecture/ANDROID_WEB_PARITY.md`, «VBook v4 — шаг 5 (web) →
шаг 6 (Android)».

### 12з. Шаг 6 — Android и решения владельца по шагу 5 (18.11)

Ветки `feat/vbook-v4`: `animastor-android` (от `main` `1c9b09b` + merge `feat/voice-references` `09d263d`, без
rebase), правки `animastor-backend` и `animastor-web`; `animastor-deploy` — ветка `feat/vbook-v4-infra-hosts`. Не
выкачено, APK не выложен; отчёт `reports/2026-11-18/vbook-v4-step6.md` на сервере.

**Backend (§13 В23–В25):**

- **`/api/v1/connectors` — запись только админу платформы** (`connectorWriteGuard` → `requireAdmin`; аноним 401,
  не-админ 403 `admin_required`); чтение — любой личности. Коннекторы — системные данные (файлы `ai/connectors/` и
  один глобальный профиль промптов в Redis), workspace у них нет. `GET /auth/me` отдаёт `user.is_admin` (роль или
  `ADMIN_USERNAMES`). Аудит всех маршрутов записи под `/api/v1` — `AUTH_IMPLEMENTATION.md` §2b; других пробелов нет.
- **Хосты инфраструктуры — только из env:** `REDIS_HOST`, `REDIS_PORT`, `PG_HOST` обязательны
  (`backend/src/config/infra-env.js`); без значения — одна строка `[FATAL]` и выход до любого подключения, а не
  `'redis'` / `'localhost'` по умолчанию. `docker-compose.yml` backend-репо, CI-smoke и `animastor-deploy` задают их
  явно. Причина: в `/etc/resolv.conf` VPS — `search webhostbox.com`, и у этого домена wildcard: на хосте любое
  короткое имя (`redis`, `postgres`, `gpu-hub`, `animastor-redis`, …) резолвится в чужие 64.190.63.x; контейнеры
  наследуют тот же search-домен (`ndots:0`), так что при отсутствии сервиса в docker-сети имя тоже уйдёт наружу.
  Сам резолвер не менялся.
- **`reasoning_budget_exhausted` называет провайдера:** `system` (системный или env-фолбэк) → «обратитесь к
  администратору», админу — ссылка на админку; `personal` → `/settings/ai`
  (`EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a).

**Web:** уведомление об исчерпанном бюджете рассуждения — по провайдеру; селектор профиля промптов в
`/settings/worker` — только для админа (остальным — только чтение с подсказкой); `isAdminUser` — по `is_admin`.

**Android 0.3.0 (13)** — все 17 пунктов списка шага 5 (`ANDROID_WEB_PARITY.md`, статусы там): вкладка «Герои» и
карточка (`repository/HeroModel.kt` — один в один с `heroModel.ts`, те же фикстуры; `repository/HeroApi.kt` — все
маршруты §12е, тела с `null`; `ui/heroes/*`), вкладка «Сцена» (облик участника, `look_patch`, «Проблемы книги»),
книга 3.1, настройки рассуждения в личном провайдере, без гостевой cookie. Генерация и запись — только по явному
действию: все запросы карточки идут через `HeroCardController` (тест). Живой прогон клиента без устройства невозможен —
запросы Retrofit сверены с таблицей §12е через MockWebServer (`HeroApiTest`).

---

## 13. Вопросы владельцу и ответы

Ответы получены 13.11 (все — да, с уточнениями ниже); таблица остаётся как решение, а не как список открытых
вопросов.

| № | Вопрос | Предложение | Ответ 13.11 |
|---|---|---|---|
| В1 | Синтез, когда закреплённого референса нет или его файл пропал / изменён | принять вариант задачи референсных голосов (её В4): 409 `voice_reference_required` + список `character_id` для диктора и говорящих героев с голосом; `missing` / `mismatch` приравнять к «нет референса». Молча откатываться к VoiceDesign нельзя — другой голос посреди книги | **Принято; уже реализовано** в `feat/voice-references` (`VOICE_REFERENCES.md` §6.2). Фолбэка на VoiceDesign нет |
| В2 | Задача референсных голосов спланирована под 3.1: поле в `voices.json`, блок во вкладке «Голоса», очистка `instruction` правилами в `timbre` | переставить её после шага 1 и на §5.2: место — файл героя, UI — карточка, `timbre` приходит из анализа (правка `voice_generation.md`, шаг 2), очистка правилами не нужна | **Принято с порядком:** референсы идут первыми и живут на хранении 3.1 (`voices.json`), v4 только переносит место хранения (§5.2). `timbre` пишет анализ шагом 2; очистка описания правилами (`cleanVoiceDescription`) живёт до него и после не нужна — `instruction` в v4 нет |
| В3 | `source.txt` остаётся в `.vbook` | оставить: без него нельзя продолжить анализ импортированной книги | **Принято:** остаётся |
| В4 | Две прод-книги 3.1 после релиза не откроются | удалить их штатным удалением книги перед релизом или сразу после | **Принято:** сначала бэкап, затем удалить обе книги сразу после релиза; при необходимости — переимпорт из TXT |
| В5 | Старые APK (≤ 0.2.9) после релиза не работают | обязательное обновление через `version.json` в том же релизе | **Принято:** обновление APK обязательное, в том же релизе |
| В6 | `manifest.vbook_version` — целое или строка; что пишет писатель | целое `4`; чтение терпит `"4"` и `"4.x"` (§3) | **Ответ 13.11: целое `4`** |
| В7 | Нужен ли выбор облика в редакторе главы (вкладка «Глава») | селектор облика главы рядом с текстом главы | **Ответ 13.11: не нужен.** Назначение на главы остаётся из карточки («Назначить…», `POST /looks/assign`, §4a.3); вернуться к выбору в редакторе главы при его переделке |

Вопросы шага 1 (в отчёте шага 1 — В1–В9, расхождения §12а Р1–Р8) и ответы владельца 14.11. Все внесены в код ветки
`feat/vbook-v4` и в схему в начале шага 2.

| № | Вопрос (в отчёте шага 1) | Ответ 14.11 | Где |
|---|---|---|---|
| В8 | Что нормативно для `voice.reference` — схема или порт (В1, Р2, Р3) | **Схема = порт:** только `.wav`; обязательны `file`, `sha256`, `ref_text`, `source`, `locked`; `verification` обязательна для `designed`, для `uploaded` допустимо `user` | §5.2; схема; `voice.js`; `character-validator.cjs` |
| В9 | Два слоя статусов референса (В2, Р1) | **Один слой:** `referenceStatus` backend поверх `referenceState` порта; можно шагом 3 | §12 шаг 3 |
| В10 | `..` внутри имени в `reference.file` (В3, Р4) | **Запретить в схеме** | схема: имя без точек; `image_refs[].file` — запрет `..` |
| В11 | `chapters` и `source` в зарезервированных id (В4, Р5) | **Добавить** — в код и в схему | §4; `RESERVED_HERO_IDS` |
| В12 | Битый `behaviour.json` (В5, Р6) | **Книга открывается с правилами по умолчанию**, проблема в списке; блокирует запись поведения и экспорт, как битый герой | §10.3 |
| В13 | Пустая строка в `fields` / `look_patch` (В6) | **Отсутствующее значение + предупреждение** резолвера | §4a.3, §4a.5 |
| В14 | Битый файл с неканоническим именем (В7, Р8) | **Маршрут шага 4**, принимает только имя из текущего `hero_issues` | §12 шаг 4 |
| В15 | Экспорт без диктора (В8, Р7) | **Разрешён**, `narrator_missing` — предупреждение; **синтез без диктора — 409** | §10.3 |
| В16 | Импорт v4 поверх книги 3.1 с тем же id (В9) | **409**, в теле подсказка «удалите старую книгу» (`hint: "delete_existing_book"`, `existing_book_id`) | §9; `services/vbook-import.cjs` |

Решения владельца по вопросам шага 3 (18.11). Внесены в код шагом 4 (§12е).

| № | Вопрос (отчёт шага 3) | Ответ 18.11 | Где |
|---|---|---|---|
| В17 | Голос → audio: §8.2 (`timbre`, `manner`) или правило задачи референсных голосов | **audio — только при смене закреплённого референса.** При закреплении в `reference` пишется `source_timbre_sha256`; API отдаёт `voice.reference_outdated`, если текущий `timbre` другой. Без автозапуска | §5.1, §5.2, §8.2 |
| В18 | Резолвер в реестр инвалидации передаёт хост | **Принято** | §4a.5 |
| В19 | Нечёткое сопоставление id участника в картинках | **Убрать в image и video**, только точный id; неизвестный id участника — предупреждение валидации книги; эталонные тесты шага 3 обновить с перечнем различий | §10.3, §12д, §12е |
| В20 | Возможные дубликаты (журнал 2б) | **В `GET /book` как неблокирующие предупреждения** — выбрано `hero_issues` с `blocking: false`, код `possible_duplicate` (ADR §10.3 уже держит предупреждения там) | §10.3, §12е |

Решения владельца по вопросам шага 4 (18.11). Внесены в код шагом 5 (§12ж).

| № | Вопрос (отчёт шага 4) | Ответ 18.11 | Где |
|---|---|---|---|
| В21 | `source_timbre_sha256` и для загруженного образца? | **`reference_outdated` — только для `source: designed`** (`isReferenceOutdated`); у загруженного хэш не пишется | §5.2; `voice.js`, `voice-routes.js` |
| В22 | Анонимная запись получает 403 от свежего гостя | **401 без создания гостя**: анонимный запрос к `/api/v1/book/*` и прочим маршрутам записи; гость не заводится ни на каком маршруте | `AUTH_IMPLEMENTATION.md` §2a; `auth-context.js` |

Решения владельца по вопросам шага 5 (18.11). Внесены в код шагом 6 (§12з).

| № | Вопрос (отчёт шага 5) | Ответ 18.11 | Где |
|---|---|---|---|
| В23 | Запись `/api/v1/connectors` без проверки роли | **Только админ платформы** (коннекторы — системные, workspace у них нет); аудит всех маршрутов записи — других пробелов нет | `AUTH_IMPLEMENTATION.md` §2b; `connector-routes.cjs` |
| В24 | Хост Redis `'redis'` зашит в `backend.cjs` | **`REDIS_HOST` / `REDIS_PORT` / `PG_HOST` из env, без значения — ошибка старта**; в `docker-compose` — явные значения; `/etc/resolv.conf` VPS только описан | `config/infra-env.js`; `EXPERIMENTAL_BETA_DOCKER_DEPLOYMENT.md` |
| В25 | Ссылка `reasoning_budget_exhausted` ведёт в личные настройки, а книга может быть на системном провайдере | **По провайдеру:** системный — «обратитесь к администратору» (админу — ссылка на админку), личный — `/settings/ai`; backend отдаёт, какой провайдер ответил | `EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a |

Решения владельца по вопросам шага 6 (19.11, релиз VBook v4).

| № | Вопрос (отчёт шага 6, §6) | Ответ 19.11 | Где |
|---|---|---|---|
| В26 | Search-домен хостера (`search webhostbox.com`, wildcard) — короткое имя отсутствующего сервиса уходит на чужую машину | **`dns_search: .` у всех сервисов прод-compose**; правка хоста — владелец сам, по инструкции | `animastor-deploy` `docker-compose.yml`; `EXPERIMENTAL_BETA_DOCKER_DEPLOYMENT.md` |
| В27 | gpu-hub по умолчанию берёт `animastor-redis` / `animastor-backend` | **Без значений по умолчанию:** `REDIS_URL`, `BACKEND_URL` обязательны, иначе `[FATAL]` и выход | `animastor-gpu-hub` v0.3.5 `server.js`, `gpu-hub.js` |
| В28 | Промежуточные версии пакетов задачи референсов (0.4.0 и др.) | **Только финальные версии v4**; промежуточные не публикуются. В состав добавлен `animastor-comfyui-workflow-connector` 0.2.0 (зависимость `generation` 0.3.0) | §12, таблица публикации |
| В29 | Обязательное обновление APK | **Нет:** новая версия на сайте (`version.json` 0.3.0 / 13), без принудительного обновления. APK ≤ 0.2.10 с backend v4 вкладки персонажей не покажет — проверка версии в приложении — отдельная задача | `ANDROID_WEB_PARITY.md` |
| В30 | Книги 3.1 в проде | **Бэкап, затем удаление штатным `DELETE /book/:id`** после выкатки — по отдельному подтверждению владельца | §9; отчёт релиза |
