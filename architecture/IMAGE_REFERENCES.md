# Референсы изображений героев (IMAGE_REFERENCES)

Статус: **Accepted** — решения владельца Р1–Р7 от 10.12.2026 и Р8–Р19 от 11.12.2026 (§0; Р4 и Р16 переписаны
11.12.2026 по итогам мини-прогона). Реализация: **этап 0 сделан** (§9.1–§9.3), ветки `feat/image-refs-stage0` влиты в
main 11.12.2026; выкатка gpu-hub и установка узла на image-ноды — отдельно с владельцем. **Этап 1 сделан** в ветках
`feat/image-refs-stage1` (backend, docs; §9.4), пакеты опубликованы, ветки влиты в main 11.12.2026; выкатка backend,
gpu-hub и узла — `reports/2026-12-11/image-refs-stage1-release.md`. Этапы 2–3 не начаты,
из этапа 4 сделана карточка героя (§9.5). §10 закрыт. Нормативно: **§0**. §1–§8 — проект, который раскрывает §0. Где проект расходится с §0,
действует §0. Где проект что-то уточняет сверх решений владельца, это помечено **(проект)**: такое уточнение можно
менять при реализации, записав изменение в этот документ и в CHANGELOG.

Образец механики — [`AUTO_VOICE_REFERENCE.md`](AUTO_VOICE_REFERENCE.md) (автореференс голоса). Хранение и форма
`image_refs` / `look.image_ref` — [`VBOOK_FORMAT_V4.md`](VBOOK_FORMAT_V4.md) §5.3, карточка героя —
[`../05-frontend/HERO_CARD.md`](../05-frontend/HERO_CARD.md).

Основание (отчёты, не нормативны):

- разведка `reports/2026-12-07/image-references-recon.md` (§A, §C12–C14);
- спайк 1 `reports/2026-12-10/image-refs-spike.md`: Edit-2511 работает на нашем ComfyUI. Найдены три проблемы:
  одежда с портрета переносится в кадр, третий реф-«сцена» ломает кадр, в кадр попадают паспорта чужих героев;
- спайк 2 `reports/2026-12-10/image-refs-spike-2.md`: Edit-2511 подходит как единственная модель профиля. Портрет без
  одежды решает перенос одежды. 20 шагов дают лучшее сходство;
- выкатка `reports/2026-12-10/image-unit-participants-release.md`: герои кадра берутся из `unit.state`
  (backend `3ed349b`, `@animastor/generation` 0.3.1).

Ссылки на код — `main` на 10.12.2026: backend `7111adf`, web `b186511`, android `dfea81e`, gpu-hub `4218dd1`,
worker `3e8faab`, docs `1d3bd7d`.

Содержание: 0 Решения · 1 Как сейчас · 2 Профиль книги · 3 Портрет-референс · 4 Кадр по референсам ·
5 Автосоздание и проверка · 6 Хранение и метаданные · 7 Инвалидация · 8 GPU-нода и gpu-hub · 9 План этапов ·
10 Открытые вопросы (закрыто) · 11 Отдельная задача: одежда в шаге анализа · 12 Чего нет

---

## 0. Решения владельца (10.12.2026, нормативно)

| # | Решение |
|---|---|
| Р1 | **Профиль на книгу**: `book_layer_config.config.image_profile` = `passport` \| `reference`. `passport` — текущий `qwen-image` + workflow `img-qwen-image`, **без изменений**. `reference` — **только Qwen-Image-Edit-2511** для всех image-кадров книги, ≤ 2 рефа на кадр: портреты героев кадра (герои кадра — ключи `unit.state`). Смена профиля → все image-кадры книги и видео, собранное из них, устаревают; перегенерация — по команде пользователя. |
| Р2 | **Режим шагов** — параметр профиля `reference`: `quality` (20 шагов, cfg 4, без Lightning) — **по умолчанию**; `draft` (Lightning 4 шага, cfg 1). |
| Р3 | **Портрет-референс**: промпт = `look.appearance` **без одежды** + `close-up portrait, head and shoulders, face fills the frame, neutral grey background, soft even light`. Роль в промпте кадра: `Picture N — only identity (face, hair) of <hero>; ignore its clothing, background, pose and lighting`. Референс делается на базовый облик и на каждый облик — по мере того, как герой появляется в генерируемых сценах. |
| Р4 | **Механика как у голоса**: нет референса → автосоздание (2 кандидата, ≤ 2 серии в сутки на облик) → автозакрепление лучшего по проверке → кадры. Провал → 409, **без тихого фолбэка на паспорт**. Проверка кандидата на этапе 1 — **кодом, без VLM** (Р17): ровно одно лицо, доля лица в кадре, кадр не чёрный и не пустой. Качество лица смотрит человек в карточке. VLM-судья и AuraFace — позже (Р18, §12). *(Переписано 11.12.2026; было: «только VLM-судья по чек-листу внешности».)* |
| Р5 | **Seed на кадр** — детерминированный от id кадра и попытки; записывается в метаданные кадра. |
| Р6 | **Таймаут image-задачи ≥ 5 мин**: холодный старт с rbd занимает ≈ 4 мин. Манифест gpu-hub: Edit-2511 Q4_K_M, Lightning LoRA, mmproj (энкодер общий); пересобрать `baseline_sha256`. |
| Р7 | **Эпизодические герои** — без референса, только по тексту. |

### 0.1 Решения 11.12.2026: трактовки проекта и вопросы §10

Владелец подтвердил трактовки 1–5 из `reports/2026-12-11/image-references-adr.md` и принял рекомендации §10.
Трактовка 2 («оба кандидата сразу») заменена решением по В5 — кандидаты последовательно (Р14).
Р17–Р19 и новые редакции Р4 и Р16 — решения по вопросам В7–В9 мини-прогона этапа 0 (§9.2), тоже 11.12.2026.

| # | Решение | Раздел |
|---|---|---|
| Р8 | «Попытка» в seed (Р5) = номер явной перегенерации кадра пользователем. Повтор той же задачи при сбое инфраструктуры seed не меняет. Seed не входит в `part_hash` | §4.3 |
| Р9 | «Эпизодический» (Р7) = участник кадра без файла героя с паспортом или с пустым `appearance` резолвленного облика | §3.4 |
| Р10 | Облик с тем же `appearance`, что у базового (меняет только одежду), использует референс базового облика, свой не создаётся | §3.3 |
| Р11 | Смена режима `quality` ↔ `draft` делает кадры устаревшими так же, как смена профиля (бывший В6) | §2.3 |
| Р12 | Явное поле героев кадра (`unit.heroes`) — **позже**, отдельной задачей VBook v5; до тех пор герои кадра = ключи `unit.state` (бывший В1) | §4.1 |
| Р13 | Портрет в карточке героя — **кроп лица** с референса на этапе 4. Отдельная «карточная» версия в одежде — только если кроп не устроит (бывший В2) | §9, этап 4 |
| Р14 | Кандидаты серии — **последовательно**, как у голоса: 2-й — только если 1-й не `approved`; из двух проверенных закрепляется лучший (бывший В5) | §5.1 |
| Р15 | 3+ героя в кадре — два главных с рефами, остальные текстом; в метаданных кадра `refs_truncated` (бывший В3) | §4.1 |
| Р16 | Портрет-референс рисует **Qwen-Image 2512** (txt2img, промпт портрета v2 — Р3) независимо от режима книги; кадры профиля `reference` — Edit-2511. Принцип «одна модель на книгу» (Р1) — про кадры; портрет — внутренний реф. *(Переписано 11.12.2026: мини-прогон не подтвердил Edit-2511 quality для портрета — §9.2, бывший В7.)* | §3.2 |
| Р17 | **Проверка портрета кодом** (вместо В8, В9): детектор лица с коммерчески чистой лицензией — OpenCV YuNet (`face_detection_yunet_2023mar.onnx`, MIT; `opencv-python-headless`, Apache-2.0). Ровно одно лицо; доля лица (рамка / кадр) ≥ порога; кадр не чёрный и не пустой. Вердикт `approved` \| `review` \| `retry_needed` по образцу `candidateVerdict` голоса; `review` — лицо найдено, но доля у порога. Пороги калибруются на портретах спайков и этапа 0 (крупный план ≈ 40–56 % → `approved`, полный рост спайка 1 ≈ 10–13 % → `retry_needed`) | §5.3 |
| Р18 | VLM-судья (Qwen2.5-VL, `transformers`) — **позже**, с результатами этапа 0 (§9.2, §12) | §12 |
| Р19 | Энкодер профилей `image/qwen-image` и `image/qwen-image-edit` — `Mungert/Qwen2.5-VL-7B-Instruct-GGUF` q8_0, rev `836d917` (sha256 `0e7c41be…`, 8 098 525 088 Б, apache-2.0) — файл, который реально стоит на image-нодах; mmproj тот же (`c24a7f5f…`) | §8 |

**Отдельной задачей** (§11): шаг анализа (`characters.md` / облики) — одежда с цветом и
фасоном, без формулировок примет, которые дают артефакты (`faint crease`).

---

## 1. Как сейчас (факты из кода, 10.12)

| Что | Сейчас | Где |
|---|---|---|
| Выбор профиля | глобальный на деплой: Redis-override `animastor:prompt-profiles` → `connector.profile.imageProfile`; на книгу выбрать нельзя | `backend/src/services/profile-override.js`, `routes/connector-routes.cjs` |
| Workflow картинки | имя зашито: `img-qwen-image` (2512 Q4_K_M + Turbo-LoRA, 8 шагов, cfg 2, 768×1024) | `packages/animastor-generation/src/providers/comfyui-provider.js` `WORKFLOW_NAMES.image`; `backend/src/orchestration-v2/image-ports.js` |
| Seed | один на все кадры (`458007174637134`, из шаблона); параметр `seed` коннектора не применяется | `backend/src/image/iu-workflow.js` («seed / size / steps / LoRA stay as in the template») |
| Герои кадра | ключи `unit.state`; без них — `scene.participants` | `backend/src/image/prompt-builder.js` `resolveFrameParticipants` (с `3ed349b`) |
| `look.image_ref`, `image_refs[]` | схема, валидатор и `state` (ok \| missing \| mismatch) на чтении есть; генерация их не читает; маршрутов `…/image-refs` нет (фронты показывают «недоступно») | `packages/animastor-vbook-runtime/schemas/character-1.schema.json` `$defs.imageRef`; `backend/src/backend.cjs:572`; `ANDROID_WEB_PARITY.md` п. 12 |
| Входные файлы задачи | готово и обкатано на видео: `job.input.inputs` → `input_files` при claim → `GET /internal/gen/jobs/:id/input/:name` со сверкой sha256 | `orchestration-v2/video-ports.js`; `packages/animastor-orchestration/src/gen/claim.js` |
| Выход задачи | один файл: первый `images[0]` первого `SaveImage` | `animastor-worker/packages/animastor-worker/worker/worker.cjs` `waitResult` |
| Таймаут `iu_image` | **30 мин** (`TIMEOUT_MS.iu_image`). Backend берёт `gen.defaults.timeoutFor`. Воркер ждёт `task.timeout_ms` | `packages/animastor-orchestration/src/gen/ports.js:105-112`; `backend/src/orchestration-v2/index.js:173` |
| Автореференс голоса | целиком в проде: kind `voice_reference` с ключом `auto-…`, стадия «голос» в ядре 2.1.x, `candidateVerdict`, серии в сутки, 409 | `AUTO_VOICE_REFERENCE.md` §0 |
| VLM-судья | веса есть (энкодер `Qwen2.5-VL-7B-Instruct-Q8_0.gguf` + mmproj после спайка 2), но **узла ComfyUI, который запускает VLM и отдаёт текст, нет**: в `animastor-worker/comfyui-nodes/` только `animastor-voice-ref` | `animastor-worker` `3e8faab` |

Последняя строка расходится с оценкой C13 из разведки («worker: S ≈ 0»). Для проверки кандидата нужен свой узел, см.
§5.3 и этап 0 в §9. С 11.12.2026 VLM-судьи на этапах 0–4 нет (Р4, Р18): узел проверяет портрет кодом.

---

## 2. Профиль книги

### 2.1 Хранение (Р1, Р2)

```json
// book_layer_config.config (JSONB, без DDL)
{ "image_profile": "reference", "image_reference_mode": "quality" }
```

- `image_profile`: `passport` | `reference`. Нет ключа → `passport`: все существующие книги остаются как есть.
- `image_reference_mode`: `quality` | `draft`; читается только при `reference`; нет ключа → `quality`. **(проект:** имя
  ключа)
- Глобальный Redis-override профиля (`PUT /connectors/profiles`) действует только в профиле `passport`, как сейчас.
  Профиль `reference` от него не зависит. **(проект)**
- Чтение и запись — через существующий API настроек слоёв книги. Новые значения валидируются (неизвестное → 400).
  Запись разрешена владельцу книги, а не только админу (в отличие от глобального override). **(проект)**

### 2.2 Что выбирает профиль

| | `passport` | `reference` |
|---|---|---|
| Workflow кадра | `img-qwen-image` (без изменений) | `img-qwen-edit-quality` или `img-qwen-edit-draft` **(проект:** два шаблона, а не правка шагов в одном: снимок `workflow_json` и `part_hash` остаются прозрачными) |
| Модель | Qwen-Image-2512 Q4_K_M + Turbo-LoRA | Qwen-Image-Edit-2511 Q4_K_M (+ Lightning LoRA в `draft`) |
| Шаги / cfg | 8 / 2 | `quality` 20 / 4 · `draft` 4 / 1 |
| Рефы | нет | ≤ 2 портрета героев кадра (§4) |
| Seed | шаблонный, как сейчас | детерминированный на кадр (§4.3) |
| Автосоздание референсов | нет | да (§5) |
| Портрет-референс | нет | Qwen-Image 2512 Q4_K_M, txt2img, промпт §3.1, workflow `img-qwen-image-portrait` (Р16, §3.2) |

Кадры **без героев** в профиле `reference` тоже рисует Edit-2511, без рефов: спайк 2 §3.4 показал, что так годится, а
смешивать модели в кадрах одной книги нельзя (спайк 1 §3). Портрет-референс (2512) — внутренний реф, не кадр книги (Р16).

Сборка промпта (`resolveAssembly`) в профиле `reference` берёт свой assembly-профиль `qwen-image-edit`
(`ai/profiles/image/qwen-image-edit.json` + skill). Его отличия от паспортного: блок ролей картинок (§4.2) и
строка героя без `appearance` (см. §4.2). **(проект)**

### 2.3 Смена профиля или режима

- Смена `passport` ↔ `reference` → все image-кадры книги устаревают, и вместе с ними видео (Р1). Смена режима
  `quality` ↔ `draft` — тоже (Р11): другой шаблон даёт другой `part_hash` (§7). Новый `part_hash` получает каждый кадр, так
  что отдельной записи `stale` не нужно.
- Сама смена ничего не запускает (I1, `COMMAND_ONLY_GENERATION.md`). Ответ на запись настройки и
  `GET …/image-profile/affected` отдают `affected_count` — число готовых кадров и видео-сцен. Фронт предлагает
  «Перегенерировать N кадров» обычной командой `POST /generate {mode: 'missing', layers: ['image', 'video']}`.
- Во время активной команды со слоем `image` менять профиль нельзя: 409 `image_profile_busy`. Иначе одна команда
  дорисовала бы книгу двумя моделями. **(проект)**

---

## 3. Портрет-референс (Р3)

### 3.1 Промпт портрета

```
<look.appearance облика, без clothes>, close-up portrait, head and shoulders, face fills the frame,
neutral grey background, soft even light
```

- Берётся `appearance` облика по резолверу `resolveHeroLook` (`packages/animastor-vbook-runtime/src/looks.cjs`): поля
  облика целиком заменяют базовые, пустые — наследуются. `clothes`, `state`, `video_tokens`, `look_patch` сцены в
  промпт портрета **не входят**.
- Конечная пунктуация `appearance` срезается так же, как в паспорте кадра (`3ed349b`).
- Спайк 2 §3.1: при таком промпте лицо занимает 42–51 % кадра (раньше 11–13 %), одежды нет, плечи голые.

### 3.2 Модель и разрешение портрета

Портрет — **не кадр книги**. Решение Р16: портрет рисует **Qwen-Image 2512** (txt2img, промпт §3.1, workflow портрета
этапа 2 `img-qwen-image-portrait` на UNet 2512), 768×1024, независимо от режима книги. Кадры профиля `reference`
рисует Edit-2511 по этому портрету. «Одна модель на книгу» (Р1) относится к кадрам.

Основание — мини-прогон этапа 0 (§9.2): портреты Edit-2511 `quality` вышли хуже 2512 («пластиковая» кожа, у 2 из 6
искажена геометрия лица, примета теряется), а 2512 даёт фотографичный портрет, стабильный между seed. Кадры Edit на
рефах 2512 держат лицо на всех seed. UNet 2512 на ноде уже есть: профиль `reference` строится поверх
`image/qwen-image` (§8).

### 3.3 На какие облики

- Референс нужен паре **(герой, облик)**, которая нужна кадрам команды. «Облик» — `look_id` из `resolveHeroLook`
  для этого кадра (`base` или id облика). Облики, которых нет в кадрах команды, не создаются (Р3 «по мере
  появления»).
- Если `appearance` облика совпадает с базовым (облик меняет только одежду), берётся референс базового облика и
  отдельный не создаётся. Ключ сравнения — `appearance_sha256`, sha256 нормализованного текста `appearance`
  (§6.1). Решение Р10. Так не тратится GPU на одинаковые лица: большинство обликов меняют одежду, не лицо.

### 3.4 Кто получает референс (Р7)

Референс положен участнику кадра, у которого есть файл героя с паспортом и непустой `appearance` у
резолвленного облика. Всё остальное — **эпизодические**: ключ `unit.state` без файла героя, герой без `passport`,
пустой `appearance`. Такие участники идут в кадр только текстом, как сейчас, и не блокируют кадр. Диктор (`narrator`)
в кадр не попадает. Решение Р9 (голос в `VBOOK_FORMAT_V4.md` §2 проводит границу так же — по наличию блока).

---

## 4. Кадр по референсам

### 4.1 Входы задачи

- Герои кадра — ключи `unit.state` (как сейчас для промпта, Р1; явное поле `unit.heroes` — позже, Р12). Отбрасываются эпизодические (§3.4).
- Для каждого героя — закреплённый портрет его облика (§3.3). Портреты подаются как входные файлы задачи:
  `job.input.inputs = [{name: 'iref_<sha256[:32]>.png', path: 'refs/images/<hero>/<file>', sha256, bytes}]`. Механика
  та же, что у видео: claim, раздача со сверкой sha256, 409 `input_changed`.
- **≤ 2 рефа на кадр** (Р1; спайк 1 E4 — третий реф стоит 80 с и ломает кадр). При 3+ героях (Р15): два героя
  с наибольшим числом кадров в книге (при равенстве — порядок ключей `unit.state`) идут с рефами, остальные — текстом,
  с записью в метаданных кадра `refs_truncated`.

### 4.2 Промпт кадра

```
Picture 1 — only identity (face, hair) of yura; ignore its clothing, background, pose and lighting.
Picture 2 — only identity (face, hair) of svetlana; ignore its clothing, background, pose and lighting.
<секции сцены как сейчас; у героя с рефом — его clothes, state (эмоция), без appearance>
```

- Номер `Picture N` совпадает с порядком входов `image1..image2` узла `TextEncodeQwenImageEditPlus`.
- Строка героя **с** рефом — без `appearance`: лицо приходит с картинки. Одежда (`clothes`) и эмоция — из текста,
  потому что портрет без одежды (Р3, спайк 2 §3.2). **(проект:** спайк 2 давал Edit полную строку паспорта; надо
  подтвердить на этапе 2 по тому же листу, что строка без `appearance` не хуже. Если хуже — оставить полную)
- Герой **без** рефа (эпизодический или сверх лимита) — полная строка паспорта, как сейчас.

### 4.3 Seed (Р5)

- `seed = uint53(sha256("iu-seed/1:" + book_id + ":" + unit_key + ":" + n))`, где `n` — номер попытки кадра:
  `0` при первой генерации и +1 при каждой явной перегенерации того же кадра пользователем (команда `regenerate`
  с `mode: 'all'` по кадру). Повтор той же задачи при сбое инфраструктуры (retry policy ядра) seed **не** меняет —
  кадр повторяем (Р8).
- Seed записывается в шаблон (узел `KSampler`) при планировании и пишется в метаданные кадра (§6.3).
- В `part_hash` seed **не входит**: хэш считается по `workflow_json` с обнулённым seed. Иначе каждая перерисовка
  делала бы кадр «изменённым» (Р8).
- Профиль `passport` не меняется (Р1): шаблонный seed, как сейчас.

### 4.4 Таймаут (Р6)

`iu_image` уже **30 мин** (`TIMEOUT_MS.iu_image`). Это ≥ 5 мин и покрывает холодный старт: ≈ 4 мин с rbd (спайк 2
§4) плюс 20 шагов с двумя рефами (≈ 83 с). Новому kind `image_reference` — 15 мин, как у `voice_reference`. Правило
для обоих — не меньше 5 мин: тест ядра проверяет `timeoutFor('iu_image') ≥ 300 000` и `timeoutFor('image_reference')
≥ 300 000`.

---

## 5. Автосоздание и проверка (Р4)

### 5.1 Поток (как у голоса)

Пользователь нажал генерацию картинок → в кадрах области есть пары (герой, облик) без годного референса → сначала
в этой же команде создаются их референсы → потом рисуются кадры, которые их ждут. Кадры без героев и кадры с
готовыми референсами идут сразу.

- **Единица:** kind `image_reference`, executor `gpu:image`, слой `image`, `chapter_id: '_image_refs'`,
  `scene_id: '<hero>.<look_id>'`, `unit_key: 'auto-<серия>-<n>'`. Ручной кандидат из карточки — `unit_key` = id
  кандидата.
- **Ожидание:** план картинок возвращает объектную форму `{units, waits, skipped}`. Кадры героя ждут
  `waits [{chapter_id: '_image_refs', scene_id: '<hero>.<look>'}]`. Ядро присоединяет команду к живой задаче
  (`linkSceneLive`), а после приёма или окончательного провала задачи перепланирует ждущие кадры
  (`planUnits(…, 'image', {afterRef: '<hero>.<look>'})`). Это то же, что переход «голос» ядра 2.1.x, только с
  параметром «слой ↔ kind референса» (§9, этап 3).
- **Дедуп:** детерминированный `unit_key` плюс уникальный индекс живых задач. Две команды (web + Android, «книга» +
  «глава») получают **одну** задачу на облик.
- **Серия = до 2 кандидатов, последовательно** (Р4, Р14): `auto-<серия>-1`; `auto-<серия>-2` — только если первый
  не `approved`. Переход после приёма первого кандидата планирует второй (как `auto-2` у голоса).
- **Лимит:** ≤ 2 серии в сутки на облик при том же `appearance_sha256`. Счёт идёт по `gen_jobs`
  (`input.auto.appearance_sha256`) после последнего `auto-reset`, как у голоса. Исчерпан → 409
  `image_reference_auto_exhausted {character_ids, looks, series_per_day}` при создании команды.

### 5.2 Вердикт и закрепление

| Кандидаты серии | Действие |
|---|---|
| 1-й `approved` | закрепить 1-й, второй не создаётся |
| 1-й не `approved` → 2-й `approved` | закрепить 2-й |
| нет `approved`, есть `review` | закрепить лучший `review` (больше `score`, затем меньший номер) с `auto_verdict: review` (бейдж «проверьте») |
| оба `retry_needed` | серия провалена → кадры этих героев `skipped_image_reference_failed`. Следующая команда начнёт новую серию в пределах лимита |

- Закрепление идёт в транзакции приёма, через hero store, точечной записью (как `selectCandidate({auto})` у голоса),
  с `origin: 'auto'`. Если человек успел закрепить свой референс, его выбор главный: авто-кандидат остаётся в списке.
- **Без фолбэка на паспорт** (Р4): кадр героя без референса не рисуется по тексту. Он ждёт, пропускается с
  причиной или вся команда получает 409.
- 409 при создании команды (команда не создаётся):
  - `image_reference_required {character_ids, looks, reasons}` — закреплённый референс сломан (`file_missing`,
    `sha_mismatch`, `malformed`). Порча данных должна быть видна; в карточке есть «Создать заново»;
  - `image_reference_auto_exhausted` — лимит серий;
  - `image_appearance_empty` не возникает: такой герой эпизодический (§3.4).
- «Стоп» после закрепления референс не снимает (как В7 голоса).

### 5.3 Проверка кандидата: кодом (Р4, Р17)

**Где выполняется.** В той же задаче, что генерация портрета: workflow портрета заканчивается узлом
`SaveImageAnimastorReference` (пакет `animastor-worker/comfyui-nodes/animastor-image-ref`, 0.2.0). Узел:

1. ищет лица детектором OpenCV YuNet (`cv2.FaceDetectorYN`, модель `face_detection_yunet_2023mar.onnx`, MIT) на
   картинке, уменьшенной до 320 px по длинной стороне (YuNet обучен на лицах ≈ 10–300 px; доля от масштаба не
   зависит). Работает на CPU, ≈ 10–30 мс на портрет, VRAM не занимает;
2. считает долю самого крупного лица (площадь рамки / площадь кадра) и яркость (среднее и разброс) — чёрный или
   пустой кадр;
3. пишет PNG, а замер и предложенный вердикт кладёт в чанк `tEXt` `animastor` (JSON, схема
   `animastor.image_ref.v2`);
4. отдаёт `ui.images[0]`.

Так у задачи остаётся один выходной файл, и воркер не меняется. Голос сделан так же: транскрипт лежит в метаданных
WAV, узел `animastor-voice-ref`. Сбой проверки (нет OpenCV или модели) задачу не роняет: PNG пишется с
`check.error`, вердикт — `retry_needed` (`no_check`).

**Замер** (`check` в PNG):

```json
{ "policy_version": 1,
  "detector": { "name": "yunet", "model": "face_detection_yunet_2023mar.onnx", "model_sha256": "8f2383e4…",
                "opencv": "4.11.0", "detect_side": 320 },
  "faces": [ { "box": [x, y, w, h], "score": 0.95, "share": 0.44 } ],
  "face_count": 1, "face_share": 0.44, "luma": { "mean": 120.0, "std": 60.0 },
  "error": null, "timings": { "detect_s": 0.014 } }
```

Лицо засчитывается, если уверенность YuNet ≥ 0,6 и рамка ≥ 0,5 % кадра (мелкие лица толпы не делают портрет
«групповым»).

**Вердикт** (`imageCandidateVerdict`, политика проверки 1, чистая функция backend — как `candidateVerdict` голоса;
эталон — `facecheck.candidate_verdict` узла, backend пересчитывает вердикт из `check` той же политикой):

| | Условие |
|---|---|
| `approved` | одно лицо, доля ≥ 30 %, кадр не пустой |
| `review` | одно лицо, доля 20–30 % (`face_share_review`) — человек смотрит в карточке |
| `retry_needed` | `no_check` (сбой детектора), `blank` (std яркости ≤ 3 или среднее ≤ 4), `no_face`, `multiple_faces`, `face_too_small` (< 20 %) |

`score` = 100 · доля лица (0 при `retry_needed`) — для выбора лучшего из двух кандидатов (`verdict_is_better`: ранг,
затем `score`). Калибровка на 59 картинках спайков 1–2 и этапа 0 (§9.3): крупные планы 2512 и Edit — 39–56 %, полный
рост спайка 1 — 10–11 %, кадры с людьми — ≤ 4 %. Порог 30 % оставляет запас ≈ 9 п. п. до худшего хорошего портрета
и ≈ 19 п. п. до лучшего плохого. Версия политики пишется в кандидата, пересчёт при смене политики — как
`recheckCandidate` у голоса.

**Чего проверка не делает.** Не сверяет портрет с описанием внешности и не видит искажений лица — это смотрит
человек в карточке героя (`review` / «посмотрите»; закреплённый автоматически портрет помечен «создан автоматически
— заменить»). Идентичность героя в кадрах (реф против кадра) — AuraFace, позже (Р4). VLM-судья — позже (Р18, §12).

---

## 6. Хранение и метаданные

### 6.1 Файлы

Путь задан схемой: `refs/images/<hero>/<имя>.<ext>`, один сегмент после id героя. Облик кодируется именем, схема и
`IMAGE_REF_RE` не меняются (разведка C12):

```
build_<book_id>/refs/images/<hero>/
  base.auto-1-1.png      # кандидат: <look>.<candidate_id>.png
  base.auto-1-1.json     # метаданные кандидата
  base.auto-1-2.png
  beard.auto-1-1.png
```

Закреплённым становится сам файл кандидата: ссылка пишется в героя, без копии и переименования. Удалять закреплённый
кандидат нельзя (409 `reference_locked`), как у голоса. **(проект:** разведка C12 предлагала копию
`<look>_portrait.png`. Ссылка без копии проще, и sha256 в герое тот же)

Срок жизни `refs/` — как у `voices/`: «Очистить кэш» (`DELETE /book/:id/cache`) и cleanup-service (`cleanupBuild`)
его не трогают (backend `utils/build-dir.js` `PRESERVED_ENTRIES = ['voices', 'refs']`), удаляется он только вместе с
книгой. Очистка кэша удаляет строки `gen_jobs` книги, поэтому счёт ручных серий за 24 ч (он считается по `gen_jobs`)
после неё начинается заново.

Метаданные кандидата:

```json
{ "candidate_id": "auto-1-1", "character_id": "yura", "look_id": "base", "status": "ready",
  "file": "refs/images/yura/base.auto-1-1.png", "sha256": "…", "bytes": 0, "width": 768, "height": 1024,
  "source": "generated", "origin": "auto", "model": "qwen-image-2512-Q4_K_M",
  "seed": 0, "prompt": "…", "appearance_sha256": "…",
  "check": { "face_count": 1, "face_share": 0.44, "luma": { "mean": 120.0, "std": 60.0 }, "detector": { "…": "§5.3" } },
  "verdict": "approved|review|retry_needed", "problems": [], "warnings": [], "score": 0.0, "verdict_policy": 1,
  "auto": { "series_id": "…", "index": 1, "command_id": "…", "job_id": "…" } }
```

### 6.2 Файл героя

Закрепляется в `look.image_ref` облика, а для `base` — в первый `image_refs[]` с `kind: "portrait"`:

```json
"image_ref": { "file": "refs/images/yura/beard.auto-1-1.png", "sha256": "…", "kind": "portrait",
               "source": "generated", "model": "qwen-image-edit-2511-Q4_K_M", "seed": 0, "locked": true,
               "origin": "auto", "auto_verdict": "approved", "appearance_sha256": "…" }
```

`origin`, `auto_verdict`, `appearance_sha256` — новые поля `$defs.imageRef`. Схема их пропускает
(`additionalProperties: true`), но для них нужен **`@animastor/vbook-runtime` minor**: валидатор, нормализация, `state`.
Без этого нормализация может молча выбросить поля — так было с `verification_override` голоса в 0.8.0. Ручное
закрепление снимает `origin` и `auto_verdict`.

Если облик использует референс базового облика (§3.3), его `look.image_ref` не пишется: резолвер берёт базовый.

### 6.3 Метаданные кадра

`scene_assets.metadata.gen_parts[unit_key]` дополняется полями (пишутся при приёме из `job.input`):

```json
{ "image_profile": "reference", "mode": "quality", "model": "qwen-image-edit-2511-Q4_K_M",
  "seed": 0, "seed_n": 0, "refs": [{ "hero": "yura", "look": "base", "sha256": "…" }],
  "refs_truncated": [] }
```

Кадры без `image_profile` считаются `passport`. Это закрывает пробел из разведки: сейчас по кадру нельзя понять,
каким профилем и моделью он сделан.

### 6.4 API (этап 1 — сделано, §9.4; контракт карточки — `HERO_CARD.md` §6)

| Маршрут | Что |
|---|---|
| `GET …/heroes/:heroId/image-refs/candidates?look=` | кандидаты облика с вердиктом, `origin`, `auto` |
| `POST …/image-refs/candidates` `{look}` | ручная серия (команда `kind=image_reference`) |
| `POST …/image-refs/candidates/upload` (multipart) | загрузка своего портрета: без автопроверки, `source: uploaded` |
| `POST …/image-refs/reference` `{look, candidate_id}` · `DELETE …/reference?look=` | закрепить / снять |
| `POST …/image-refs/auto-reset` `{look}` | снять сломанный референс и обнулить счёт серий |
| `GET …/image-refs/file/:name` | файл с проверкой доступа |
| `GET …/heroes/:heroId/image-refs/affected` | готовые кадры и видео с этим героем, у которых `part_hash` ≠ текущему (§7) |

Ассистенту запись `image_ref` запрещена, как запись `voice.reference`. Его путь — правка `appearance`.

Владелец команды серии — вошедший пользователь сессии: `req.user.userId`, форма `@animastor/auth`. Без
пользователя — 401, запасного варианта «владелец пространства» у серии нет. До hotfix 12.12.2026 маршрут читал
`user_id` и отдавал 401 любому вошедшему пользователю (`reports/2026-12-11/image-refs-stage1-release.md` F.1).

Сверх таблицы (этап 1) хост отвечает на маршруты списка `image_refs[]`, которые уже вызывают web и Android:
`POST …/image-refs` (multipart `file`, `kind`), `PATCH …/image-refs/:index` `{fields}`, `DELETE …/image-refs/:index`,
`GET …/image-refs/:index/file` и `GET …/looks/:lookId/image`. `/affected` — этап 2 (без профиля `reference` кадры от
портрета не зависят).

---

## 7. Инвалидация

Устаревание считается **на чтении**: `part_hash` кадра ≠ хэшу текущего плана. `stale` вне приёма не пишется (I2,
как у голоса, `AUTO_VOICE_REFERENCE.md` §7).

| Событие | Почему кадр устарел | Охват |
|---|---|---|
| Смена профиля или режима (§2.3) | другой шаблон `workflow_json` | все image-кадры книги + видео |
| Замена референса облика | другой вход `iref_<sha>` | кадры, где облик героя в `unit.state` |
| Правка `appearance` облика | автореференс устарел (`appearance_sha256` ≠): следующая команда картинок создаёт новую серию. Ручной референс не трогается, только пометка `reference_outdated` | как замена референса — после пересоздания |
| Правка `clothes`, `state`, облика сцены | промпт (как сейчас, dirty grammar `@animastor/generation`) | как сейчас |

Dirty grammar: сущностный ключ `heroes.image_refs` (`layers: ['image','video']`; сравнение `file+sha256` у
`image_refs[]` и `look.image_ref`; затронуты сцены, где герой есть в `unit.state` кадров). Сейчас реестр прямо говорит
«`image_ref` … dirty не дают» (`VBOOK_FORMAT_V4.md` §4a.5). Правило меняется только для книг с профилем `reference`: в
`passport` референсы в кадр не идут, и dirty от них был бы ложным. **(проект)**

---

## 8. GPU-нода и gpu-hub (Р6)

- **Манифест** `animastor-gpu-hub/artifacts/install-manifests/image/qwen-image-edit.json` (новый профиль установки):
  - UNet `qwen-image-edit-2511-Q4_K_M.gguf` (12,84 ГБ);
  - `Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors` (0,85 ГБ);
  - `mmproj-Qwen2.5-VL-7B-Instruct-f16.gguf` (1,35 ГБ), рядом с энкодером, под тем же базовым именем;
  - UNet 2512 (портреты, Р16), энкодер и VAE — общие с `qwen-image` (`provenance.builds_on_profile`);
  - YuNet `face_detection_yunet_2023mar.onnx` (232 589 Б, MIT) в `models/facedetection` — проверка портрета (Р17);
  - sha256 файлов — те, что совпали в спайке 2 (`logs/run.log`) и в мини-прогоне этапа 0.
- **Энкодер обоих image-профилей** — `Mungert/Qwen2.5-VL-7B-Instruct-GGUF` q8_0, rev `836d917`, 8 098 525 088 Б,
  sha256 `0e7c41be…` (Р19): именно этот файл стоит на image-нодах. Локальное имя прежнее
  (`Qwen2.5-VL-7B-Instruct-Q8_0.gguf`). Раньше манифест называл другую сборку ggml-org (8 098 523 680 Б).
- **Workflow-копии** в hub: `img-qwen-edit-quality.json`, `img-qwen-edit-draft.json`, `img-qwen-image-portrait.json`.
  `baseline_sha256` пересчитывается по каноническим файлам backend. Заодно пересобирается `baseline_sha256` у
  `image/qwen-image.json`: он отстал от канона ещё с `2226bf9` (разведка §16 п. 1).
- **mmproj** нужен и паспортному профилю на той же ноде: ComfyUI-GGUF подхватывает его по имени энкодера. В спайке 2
  2512 с mmproj работал нормально (10 кадров), но на реальных задачах это не проверено (спайк 2 §6).
- **Место:** обе модели помещаются на томе 55 ГБ (спайк 2 §2: свободно 18 ГБ). На других image-нодах, в том числе на
  эталонной L40S 46 ГБ, ни объём, ни VRAM не проверялись.
- **Узел** `animastor-image-ref` (§5.3) ставится как `animastor-voice-ref`, его коммит входит в манифест; Python-зависимость
  — `opencv-python-headless==4.11.0.86` (≈ 50 МБ, numpy ComfyUI не трогает). Если в Python ComfyUI уже стоит другая
  сборка OpenCV, два пакета `cv2` конфликтуют — это проверяется до установки на ноду.
- Модель на ноде не закреплена за профилем: claim берёт любую image-ноду (`gen/claim.js`). Нода без Edit-2511
  провалит задачу ошибкой ComfyUI «missing model». Проверка возможностей ноды при claim — вне этапа 1 (§12).

---

## 9. План этапов и оценки

Калибровка — автореференс голоса (`fbc0336` + `5481565`): ядро ≈ 150 строк кода и ≈ 360 строк тестов
(`test/gen/auto-voice.test.js`, 346 строк); backend ≈ 470 строк кода; тесты: `voice-references.test.js` +133,
`orch-v2-integration.test.js` +150; на всё ушло ≈ 2 дня с исправлением гонки. Оценки ниже — дни работы агента с
тестами на тестовом стеке, без ожидания CI и npm-публикации.

Текущая база тестов backend: 3490 passing (`image-unit-participants-release.md` §1–3). Профильные наборы:
`voice-references.test.js` — 46 `it`, `coreference-image.test.js` — 53, `orch-v2-image.test.js` — 9 (слой image
почти не покрыт интеграционными тестами — на этапе 2 его надо нарастить). В ядре — `test/gen/image.test.js`,
`auto-voice.test.js`, `voice-reference.test.js`.

| Этап | Содержание | Репо → оценка | Тесты (что добавить) |
|---|---|---|---|
| **0. Нода и узел проверки** (сделан 11.12.2026, §9.1) | манифест `qwen-image-edit` (Edit-2511, Lightning, mmproj; UNet 2512 для портретов, энкодер и VAE — общие с `qwen-image`; YuNet); энкодер обоих профилей → Mungert (Р19); узел `animastor-image-ref`: проверка лица кодом + PNG `tEXt` (без VLM, без `llama-cpp-python`/`transformers`). Мини-прогон на ноде: портрет Edit-2511 против 2512 (Р16), 2 seed на Q1–Q3, судья VLM (до решения Р4/Р18) | gpu-hub **S** (0,5 д); worker **S** (≈ 1 д: узел проверки кодом; VLM-узел до решения — ещё ≈ 2 д); прогон на ноде 0,5 д + ручной запуск владельцем | узел: `tests/test_facecheck.py` (14: 12 портретов и кадров спайков с ожиданиями approved / retry_needed, таблица вердикта, пустой кадр, нет модели, PNG `tEXt`); установщик: `installer-image-edit-profile.test.js` (8) |
| **1. Референсы облика** | kind `image_reference` (executor `gpu:image`, NON_SCENE, timeout 15 мин); хранение кандидатов (§6.1), `imageCandidateVerdict` (из `check` узла, §5.3), ручная серия, загрузка, закрепление, `auto-reset`, раздача файла (§6.4); runtime: поля `imageRef` (§6.2) | ядро **S** (1 д); runtime **S** (0,5 д); backend **M–L** (3–4 д) | ядро: `image_reference` в KINDS / claim / accept без scene asset; runtime: валидатор и нормализация новых полей; backend: `image-references.test.js` по образцу `voice-references.test.js` (≈ 40 `it`: пути, verdict-таблица, pin/unpin, locked, `auto-reset`, отказ при `..`) |
| **2. Профиль книги и кадры** | `image_profile` / `image_reference_mode` в `book_layer_config` + API; выбор workflow по профилю (сейчас константа); три канонических workflow; `inputFiles` для `iu_image` (≤ 2 портрета из `unit.state`); роли `Picture N`; seed (§4.3); метаданные кадра (§6.3); `affected` по профилю; 409 `image_profile_busy`; `heroes.image_refs` в dirty grammar | backend **L** (4–5 д); `@animastor/generation` **S–M** (1–1,5 д: workflow по профилю, seed, ключ dirty) | backend: `orch-v2-image.test.js` с 9 до ≈ 30 `it` (passport без изменений — снимок `workflow_json` побайтно; reference — workflow, inputs, seed детерминирован и не в `part_hash`, ≤ 2 рефа, эпизодический — текстом, смена профиля → `affected`); `coreference-image.test.js` — строка героя с рефом; generation — dirty-ключ |
| **3. Автосоздание в команде** | обобщить стадию «голос» ядра до «референс слоя» (`audio ↔ voice_reference`, `image ↔ image_reference`): `checkUnit`, `waits`, переход при приёме и окончательном провале, sweeper, присоединение под advisory-блокировкой; план картинок в объектной форме; серии / сутки, 409 `image_reference_required` и `image_reference_auto_exhausted`; строка прогресса «Создаётся портрет: <имя>, <облик>»; `skipped_image_reference_failed` | ядро **M** (2–3 д; minor 2.2.0, без миграции); backend **M** (2–3 д) | ядро: `auto-image-ref.test.js` по образцу `auto-voice.test.js` (ожидание, провал серии, дедуп двух команд, «Стоп», лимит серий, гонка присоединения) + регресс `auto-voice` без изменений; backend: `orch-v2-integration` — команда картинок с героем без рефа доходит до кадров |
| **4. Фронты** | селектор профиля и режима в настройках книги + «Перегенерировать N кадров»; карточка героя: портрет облика (кроп лица, Р13), кандидаты с вердиктом, «создан автоматически — заменить», «Создать заново», загрузка; панель: строка портрета, пропуск; 409-коды | web **M** (2–3 д); android **M** (2–3 д) | общие фикстуры `heroModel.ts` ↔ `HeroModel.kt`, `commandErrors.ts` ↔ `TaskStatusHelpers.kt`; паритет — `ANDROID_WEB_PARITY.md` (п. 12 закрывается) |
| **docs** | этот ADR → §0 «Реализация»; `VBOOK_FORMAT_V4.md` §4a.5 (dirty), §5.3; `HERO_CARD.md` §6; `ORCHESTRATION_V2.md` (стадия референса); `COMMAND_ONLY_GENERATION.md`; `ANDROID_WEB_PARITY.md`; CHANGELOG — по каждому этапу | **S** на этап | — |

**Итого:** ≈ 20–28 дней работы агента (было ≈ 21–30: этап 0 сократился, узел без VLM). Плюс публикация пакетов (ядро, runtime, generation — владелец), CI,
выкатка backend, web и APK скриптами, обновление image-нод.

**Порядок и ценность.** Этапы 0 → 1 → 2 → 3 → 4. После этапа 1 и карточки из этапа 4 уже есть портреты героев и
ручной выбор, кадры при этом не меняются. После этапа 2 профиль `reference` работает при закреплённых вручную
портретах, а без портрета честно отвечает 409 «нужен референс» (Р4, без фолбэка). Этап 3 убирает ручной шаг. Фронты
этапа 4 можно разрезать: карточка — вместе с этапом 1, селектор профиля — с этапом 2, панель — с этапом 3.

**Отличия от C13 разведки:** worker S → S (узел проверки кодом; с VLM-судьёй оценка была M); backend L сохраняется, но разбит на этапы 1–3 (≈ 9–12 д);
ядро M сохраняется, но к нему добавлено обобщение стадии, а не копия; generation — новая строка (выбор workflow и
seed сейчас там). Оценка gpu-hub больше не упирается в объём тома: на ноде спайка он расширен до 55 ГБ.

### 9.1 Этап 0: что сделано и что перенесено (11.12.2026)

Ветки `feat/image-refs-stage0` влиты в main 11.12.2026 (коммиты merge — в отчёте
`reports/2026-12-11/image-refs-stage0-final.md`). Выкатка gpu-hub и установка узла на image-ноды — отдельно с
владельцем.

- **worker** `c9f149e` (main `6f8f118`): узел `comfyui-nodes/animastor-image-ref` 0.2.0 (MIT). Класс `SaveImageAnimastorReference` —
  выходной узел портретного workflow; проверка кодом по §5.3 (`facecheck.py`), JSON в PNG `tEXt animastor`, схема
  `animastor.image_ref.v2`. `requirements.txt`: `opencv-python-headless==4.11.0.86`. Тесты: 14, без ComfyUI и GPU,
  на 12 портретах и кадрах спайков (фикстуры 384 px) и закреплённой модели YuNet. История ветки: 0.1.0 (`30fa9db`,
  `d3f47c6`) судил портрет VLM-ом — снято решением Р4/Р18.
- **backend** `d2e6b8d` + `dac0983` (main `665687a`): манифест `image/qwen-image-edit` r2, `status: internal` (скрыт из setup UI),
  `builds_on_profile: image/qwen-image`. Состав: UNet Edit-2511 Q4_K_M, Lightning LoRA (только режим draft), mmproj
  f16 рядом с энкодером, UNet 2512 (портреты), YuNet, узел `animastor-image-ref` на коммите и подпапке (как
  `animastor-voice-ref`); энкодер, VAE, ComfyUI-GGUF и необязательный ComfyUI-Manager — те же, что у
  `image/qwen-image`. Энкодер в обоих профилях — Mungert (Р19), `image/qwen-image` r 2026.12.11-r1.
  `baseline_sha256` у `img-qwen-image` уже совпадал с каноническим файлом, правка не понадобилась.
- **gpu-hub** `ca940b9` (main `22494d6`): `artifacts.lock.json` закреплён на merge-коммиты main: worker `6f8f118`, backend
  `665687a`; `install-manifests` 3 → 4 файла (sha256_tree `36df0d21…`). Узел в манифесте — тоже на `6f8f118`.
- **Перенесено на этап 2:** три канонических workflow Edit (`img-qwen-edit-quality|draft|portrait`) и их
  `baseline_sha256`. Загрузчик backend требует коннектор на каждый файл в `backend/ai/workflows`, иначе backend не
  стартует, а коннекторы — работа этапа 2. До этого `provenance.workflows` манифеста называет плановые файлы; тест
  backend разрешает это только для `internal`-манифеста и только пока файла нет.
- **Мини-прогон** на ноде (§9.2): портреты Edit-2511 против 2512, 2 seed на Q1–Q3, Q1–Q3 на рефах Edit, VLM-судья
  обоими бэкендами. Итог — решения Р4 (новая редакция), Р16 (новая редакция), Р17–Р19.

### 9.2 Мини-прогон этапа 0: результаты (11.12.2026)

Нода: A100 80 ГБ, CPU AMD EPYC 7543, ComfyUI 0.11.1. Запускал агент владельца по `AGENT.md`; `run.sh` не менялся, ComfyUI,
его модели и `custom_nodes` не менялись (сверка «до/после»). Результаты: `reports/2026-12-11/image-refs-stage0/results.zip`,
разбор — отчёт `reports/2026-12-11/image-refs-stage0.md`.

- **Генерация:** 17 из 17 кадров, сбойных и чёрных нет. Портрет Edit quality — 39–40 с (первый 50 с, загрузка), 2512 — 24 с
  после загрузки. Кадр с 1 рефом ≈ 50 с, с 2 рефами ≈ 64 с. Пик VRAM ComfyUI ≈ 23,6 ГиБ.
- **Р16 не подтверждено.** Портреты Edit-2511 quality по виду хуже 2512: «пластиковая» кожа, у 2 из 6 искажена геометрия
  лица (EP-yura-2, EP-svetlana-1), черты от seed к seed плавают сильнее, примета (родинка) теряется. 2512 даёт
  фотографичный портрет, стабильный между seed. Решение: портрет рисует 2512 (Р16, новая редакция).
- **Кадры на рефах 2512 (2 новых seed на Q1–Q3):** лицо героя держится на всех seed, родинка Светланы видна. Одежда
  меняется от seed к seed (свитер → синий лонгслив, кардиган → платье) — проблема данных §11, не рефов. В Q3s3 на столе
  лишние предметы. Кадры на рефах Edit (QE1–QE3) наследуют их черты.
- **Судья, `llama_cpp`:** не заработал. Закреплённое колесо `llama-cpp-python` 0.3.37 (CUDA 12.4) ставится, но первый
  реальный вызов падает с SIGILL: в CPU-части колеса есть код AVX-512, у EPYC 7543 его нет. Решение: VLM-судьи на этапе 1 нет (Р4, Р18).
- **Судья, `transformers`** (Qwen2.5-VL-7B bf16, веса HF 16,6 ГБ, transformers 4.57.6): загрузка 3,2 с, ответ — медиана
  2,2 с, максимум 7,1 с; torch 16 ГиБ; вместе с занятым Edit ComfyUI пик GPU 38,7 ГиБ — помещаются на 80 ГБ. Ответы
  детерминированы (3 повтора совпали дословно), PNG `tEXt` читается обратно без расхождений.
  - Модель не соблюдает обёртку `{"items": [...]}` (голый массив или плоский `{key: ok}`), из-за этого первый прогон дал
    21/21 `judge_unparsed`. Разбор исправлен в `d3f47c6` (промпт, схема и политика вердикта не менялись).
  - Совпало с ожиданием 17 из 21. Подмена героя поймана (2/2), кадры-сцены отбракованы (3/3). Ошибки: 4 портрета
    спайка 1 в полный рост (лицо ≈ 11–13 % кадра) получили `approved` — пункт `head_and_shoulders` модель отмечает
    «верно» на любом одиночном снимке. Пункты `sex` и `age` — всегда `null`. Искажённые портреты Edit тоже `approved`:
    чек-лист проверяет соответствие описанию, а не качество. Решение: проверка кодом (Р17), качество — глазами человека.
- **Энкодер ноды:** sha256 `0e7c41be…4afd5`, 8 098 525 088 Б — файл Mungert q8_0, не ggml-org из манифеста.
  Решение: Mungert канонический (Р19).

### 9.3 Проверка лица кодом: калибровка на VPS (11.12.2026)

`facecheck.py` узла 0.2.0 (YuNet, OpenCV 4.11.0, CPU) по всем картинкам спайков 1, 2 и этапа 0 из `reports/` — 59
файлов 768×1024, без скачивания моделей генерации. Полная таблица — `reports/2026-12-11/image-refs-stage0-final.md`.

| Группа | Картинок | Лиц | Доля лица | Вердикт |
|---|---|---|---|---|
| Крупный план 2512 (P2, спайк 2 и этап 0) | 6 | 1 | 39,1–56,4 % | `approved` 6/6 |
| Крупный план Edit-2511 quality (EP, этап 0) | 6 | 1 | 42,4–51,8 % | `approved` 6/6 |
| Полный рост (P, спайк 1) | 4 | 1 | 10,2–11,0 % | `retry_needed` 4/4 (`face_too_small`) |
| Кадры с одним лицом или без лиц | 22 | 1 или 0 | 0–4,2 % | `retry_needed` (`face_too_small` / `no_face`) |
| Кадры с двумя лицами и более | 21 | 2–3 | ≤ 1,7 % | `retry_needed` (`multiple_faces`) |

Детекция — 10–30 мс на картинку. Haar (OpenCV) на тех же портретах ошибается: на EP-svetlana-3 лица не находит, на
EP-yura-2 находит два; поэтому выбран YuNet. Искажённые портреты Edit (EP-yura-2, EP-svetlana-1) проходят как
`approved` — по Р17 качество смотрит человек.

### 9.4 Этап 1: что сделано (11.12.2026, ветки `feat/image-refs-stage1`, влиты в main 11.12.2026)

animastor-backend `8f7b413` (пакеты) + `6d7f426` (backend).

**Пакеты** (опубликованы 11.12.2026; backend берёт их из реестра — `^2.2.0` / `^0.11.0` / `^0.10.0`):

- `@animastor/orchestration` **2.2.0** — kind `image_reference` (executor `gpu:image`, слой `image`, NON_SCENE,
  таймаут 15 мин, проверка PNG), миграция `007-image-reference` (CHECK-ограничения `gen_jobs` / `gen_commands`).
  Команда `kind=image_reference` (`scope.image`, ≤ 16 КиБ) планирует только свои задачи, layer-config не
  применяется. **Переход «серия»** (проект): после приёма или окончательного провала задачи `image_reference` активная
  команда того же вида перепланируется (`planUnits(…, 'image', {afterRef: '<hero>.<look>', afterUnit})`) в SAVEPOINT;
  ошибка планировщика — лог `image_ref_stage_plan_failed`, приём не откатывается. Так второй кандидат создаёт
  переход, а не хост (инвариант I1). Этап 3 обобщит это со стадией «голос».
- `@animastor/vbook-runtime` **0.11.0** — порт `image-refs.cjs`: нормализация внешности (NFC, пробелы, без финальной
  пунктуации) и `appearance_sha256`; внешность облика (облик без своей `appearance` наследует базовую); Р10
  (`portraitLookOf`, `resolveLookImageRef`); запись (`setLookImageRef`: `base` → первый `image_refs[]` с
  `kind: portrait`, облик → `look.image_ref`); путь (`resolveImageRefFile`: без `..`, абсолютных путей, `\`, NUL и
  чужого каталога); **`state` = `ok | missing | mismatch | outdated`** — `outdated`, когда у референса есть
  `appearance_sha256`, а внешность облика теперь другая. Поля `origin` (`auto`), `auto_verdict` (`approved|review`,
  только при `origin: auto`), `appearance_sha256` — в схеме `character-1` и валидаторе.
- `@animastor/editor` **0.10.0** — `image_refs[].state` и новое `looks[].image_ref.state` считает порт runtime.

**backend:**

- Workflow `img-qwen-image-portrait` = `img-qwen-image` (2512 Q4_K_M, Turbo-LoRA Wuli 0,6, 8 шагов, cfg 2,
  euler / normal) с выходным узлом `SaveImageAnimastorReference` вместо `SaveImage`; коннектор
  `conn-image-reference.json` (тип `image`, профиль `qwen-image`; `positivePrompt`, `negativePrompt`, `seed`, `width`,
  `height`, `outputFilenamePrefix`). Исключение §9.1 не понадобилось. Промпт — §3.1 (внешность облика без одежды +
  суффикс), негатив `blurry, low quality, artifacts`, 768×1024. Манифест `image/qwen-image-edit` → r4: добавлена
  Turbo-LoRA (та же запись, что в `image/qwen-image`, с r3); `img-qwen-image-portrait` больше не «запланированный».
  Имя workflow — `img-qwen-image-portrait`, не `…-edit-…`: портрет рисует Qwen-Image 2512 (Р16), не Edit-2511. До r3
  включительно он назывался `img-qwen-edit-portrait`, r3 не выпускался.
- `src/image/image-references.js`: хранение §6.1, `imageCandidateVerdict` (политика 1, таблица §5.3, пересчёт из
  `check` узла; лица < 0,5 % кадра не считаются), канонический PNG (text-чанки срезаются, sha256 — по картинке,
  измерение — в JSON кандидата), закрепление / снятие, `auto-reset`, загрузка. Порты `orchestration-v2/image-ref-ports.js`.
- Маршруты §6.4 и маршруты списка — `orchestration-v2/image-ref-routes.js`. Запись — только вошедший пользователь
  (`requireUser`, 401 `login_required`), чтение — под стражем книги. «Очистить кэш» и cleanup-service сохраняют `refs/`, как `voices/` (§6.1).

**Решения проекта этапа 1** (можно менять, записав сюда и в CHANGELOG):

- **Ручная серия** — `POST …/image-refs/candidates {look, client_action}`, кандидаты `m-<серия>-<n>`. Номер серии
  общий с будущими `auto-<серия>-<n>`. Кандидаты идут последовательно (Р14): `m-<s>-2` создаётся, только если
  `m-<s>-1` не `approved` (или провалился). Ручная серия **не закрепляет** — выбирает человек. Лимит: ≤ 2 серии за
  24 ч на облик при том же `appearance_sha256`, после последнего `auto-reset`. Ручные и автоматические серии
  считаются вместе (`input.series` / `input.auto` задачи).
- **Отказы ручной серии (409):** `image_reference_episodic {reason: no_hero_file | no_passport | appearance_empty}`
  (Р7, Р9); `image_reference_uses_base {ref_look: "base"}` (Р10: облик меняет только одежду); `reference_locked`
  (закреплён годный портрет — сначала «Открепить»; при `missing | mismatch | outdated` серия разрешена);
  `image_reference_pending` (идёт кандидат этого облика); `image_reference_series_exhausted {series_per_day: 2}`.
  Облик на базовой внешности не получает своего портрета и при загрузке / закреплении — тоже 409
  `image_reference_uses_base` (§6.2).
  Без `client_action.action_id` — 400 `no_user_action`; повтор того же `action_id` присоединяется к команде.
- **Загрузка своего портрета — без проверки лица.** Детектор YuNet есть только в узле на GPU-ноде, а гонять ради
  загрузки GPU-задачу или ставить OpenCV в backend этап 1 не стал (§6.4 «без автопроверки»). Загруженный кандидат
  (`u<id>`) сразу `ready`, `source: uploaded`, `verdict: review`, предупреждение `uploaded_not_checked`; человек
  смотрит его в карточке. У закреплённой загрузки нет `appearance_sha256`, поэтому её `state` не бывает `outdated`.
- **Закрепление `retry_needed`** — только с `override: true` («Использовать всё равно», как у голоса); без него
  409 `candidate_not_verified {overridable: true}`. Кандидата получает отметку `verification_override`.
- **`POST …/image-refs` с `kind: portrait`** (вызов фронтов) — загрузка базового портрета, которая сразу закрепляется
  (явный выбор пользователя). Другие `kind` — картинка `ref-<id>.<ext>` в конец `image_refs[]`. `PATCH {fields: {kind:
  "portrait"}}` делает запись **тем самым** базовым портретом: переносит её в начало и переводит прежний портрет в
  `other`. `DELETE …/:index` удаляет запись; файл `ref-*` удаляется вместе с ней, а файл кандидата остаётся среди
  кандидатов.

**Тесты:** backend `tests/image-references.test.js` — 54 `it`: verdict-таблица, PNG `tEXt`, пути и `..`, серия и
лимит, закрепление / `locked` / `override`, `outdated`, загрузка, workflow и коннектор, а также HTTP + PG тестового
стека с фейковым image-воркером (серия через ядро, 409-причины, индексные маршруты, чужие id, 401). Ядро —
`test/gen/image-reference.test.js` (10), runtime — `test/image-refs.test.js` (12), editor — `hero-routes.test.js` (+1).
Полный прогон — в отчёте `reports/2026-12-11/image-refs-stage1.md`.

**Порядок публикации (владелец; выполнен 11.12.2026):** `@animastor/vbook-runtime` 0.11.0 → `@animastor/orchestration` 2.2.0 →
`@animastor/editor` 0.10.0 (после замены зависимости `file:` на `^0.11.0`) → backend возвращает
`file:../packages/…` на версии из реестра. Установщик не публикуется: манифест `qwen-image-edit` — `internal`
(как r2 на этапе 0); gpu-hub пересобирает артефакты вместе с выкаткой узла.

---

### 9.5 Этап 4, часть «карточка героя»: что сделано (12.12.2026, web и Android)

Решения **(проект)**:

- **Кроп лица (Р13)** делается на клиенте: квадрат со стороной, равной меньшей стороне кадра, по горизонтали — центр, по
  вертикали — сдвиг 45 % от свободного места. Портрет этапа 1 — 768×1024, лицо занимает почти весь кадр (у первого
  живого портрета рамка лица y = 125…920), поэтому квадрат от верхнего края срезает подбородок. Рамку лица API не
  отдаёт. Web — `object-position: center 45%`, Android — `HeroCardLogic.squareFaceCrop`.
- **Команды** («Создать портреты», «Загрузить свой», «Закрепить») скрыты, когда портрет в состоянии `ok` — ровно там,
  где сервер отвечает `reference_locked`. При `outdated`, `missing`, `mismatch` они доступны.
- **Р10:** облик на базовой внешности (по герою или по `ref_look: "base"`) показывает базовый портрет; серия, «Снять» и
  «Создать заново» ему не предлагаются.
- **Вердикт** закреплённого портрета берётся из его кандидата (`pinned: true`); там же `verification_override`. Причина
  `review` — в `warnings` (`face_share_review`), причина `retry_needed` — в `problems`.
- **Опрос** списка — каждые 3 с, только пока `pending: true`; сетевая ошибка его не прерывает, закрытие карточки и
  смена облика — прерывают. Открытие карточки ничего не запускает.

Не сделано: селектор профиля книги, «Перегенерировать N кадров», «создан автоматически — заменить», строка портрета в
панели — им нужны этапы 2–3.

## 10. Открытые вопросы владельцу — закрыто

Вопросы В1–В6 решены 11.12.2026 (§0.1): В1 → Р12, В2 → Р13, В3 → Р15, В4 → Р16 (с условием мини-прогона),
В5 → Р14, В6 → Р11. Вопросы мини-прогона этапа 0 решены тоже 11.12.2026: В7 (модель портрета) → Р16 в новой редакции
(2512); В8 (бэкенд судьи) и В9 (слабые места судьи) → Р4 в новой редакции, Р17 (проверка кодом), Р18 (VLM позже);
энкодер ноды → Р19. Новые вопросы, если появятся при реализации, записываются сюда.

---

## 11. Отдельная задача: одежда и приметы в шаге анализа

Не входит в этапы §9, отдельная задача (решение владельца). Проблема — данные, не модель (спайк 2 §3.2–3.3, §5 пп.
5–6):

- **одежда** в `clothes` облика должна называть цвет и фасон (`light grey button-up shirt`, а не
  `a plain long-sleeve cotton shirt`). Иначе Edit-2511 рисует то свитер, то лонгслив разных цветов от кадра к кадру;
- **приметы** — без формулировок, которые модели гипертрофируют: `a faint vertical crease between the brows` даёт
  красный «шрам» у 2512 и у Lightning. Нужен список запретных или смягчённых шаблонов и правило в промпте шага;
- где: промпты анализа героев (`characters.md`) и обликов, правила очистки в `@animastor/vbook-runtime` (по образцу
  очистки голосов версии 3, `VBOOK_FORMAT_V4.md`), скрипт приёмки;
- это функциональное изменение. Оформляется своей записью в CHANGELOG и правкой профильного документа анализа.
  Затрагивает обе модели и полезно и для профиля `passport`.

---

## 12. Чего нет (сознательно)

- Нет тихого фолбэка на паспорт в профиле `reference` (Р4).
- Нет смешения моделей внутри книги: профиль один на книгу (Р1).
- Нет кадра или сцены в роли рефа (спайк 1 E4), нет полноростового рефа и character sheet на этапах 0–4.
- Нет AuraFace и проверки идентичности кадров на этапах 0–4 (Р4, «позже»).
- Нет VLM-судьи портрета на этапах 0–4 (Р4, Р18, «позже»). Что известно по этапу 0 (§9.2): Qwen2.5-VL-7B под
  `transformers` работает на A100 (ответ ≈ 2,2 с, 16 ГиБ VRAM рядом с Edit, +16,6 ГБ весов HF); `llama-cpp-python`
  0.3.37 CUDA падает на CPU без AVX-512. Судья ловит подмену героя и сцены вместо портрета, но пропускает полный рост и
  искажённые лица, пол и возраст не оценивает, обёртку JSON не соблюдает. Код узла 0.1.0 — в истории animastor-worker
  (`d3f47c6`).
- Нет референсов эпизодическим героям (Р7) и диктору.
- Нет создания референсов вне команды пользователя (I1): автосоздание — ступень нажатой команды картинок. Ручная
  серия из карточки — своя команда.
- Нет записи `stale` вне приёма (I2): устаревание считается на чтении.
- Нет привязки модели к ноде при claim: нода без Edit-2511 провалит задачу. Учёт возможностей ноды — отдельная
  задача, если image-нод станет больше одной.
- Глобальный профиль `passport` и его workflow `img-qwen-image` не меняются (Р1).
