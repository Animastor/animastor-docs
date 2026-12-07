# Реестр полезных идей из open-source (OSS_IDEAS)

Статус: живой документ, **v3.1 от 2026-12-07** (добавлен §0 «Под наблюдением»). Целевое место в репо: `animastor-docs/strategy/OSS_IDEAS.md`.
Связан с `strategy/STRATEGY.md` (§13 «Модели и лицензии», §14 «Open source как источник идей»).

Основания:
- **R1** — отчёт кодера `reports/2026-12-07/open-source-ecosystem-research.md`.
- **R2** — отчёт кодера `reports/research/2026-12-oss-research-r2.md`.

Ключевые утверждения проверены по коду:
- Jellyfish: `models/task.py`, `directing/storyboard_assembly.py`, `contracts/*`;
- Alexandria: `default_prompts.txt`;
- StoryGen: `videoService.js`;
- ComfyUI: `comfy_extras/nodes_qwen.py`;
- Draft to Take: `script_assistant_service.py`;
- MiniMaxDirector: состав `src/`, лицензия;
- ACE-Step 1.5: карточка HF.

Всё сверено с ADR оркестрации v2.

Условные обозначения:
- **Статус у нас:** ✅ уже есть · 🟡 частично · ❌ нет · ⏸ пока не нужно · ❓ проверить.
- **Приоритет:** P0 — ближайшие задачи, P1 — при работе над подсистемой, P2 — на будущее.
- **Код / веса:** можно ли копировать код и использовать веса. NC — некоммерческая лицензия.

## 0. Под наблюдением (watchlist)

### LocalText2Voice (Esteban) — ближайший к Animastor проект

- **Ссылка:** https://github.com/estebanstifli/LocalText2Voice. Лицензия кода **MIT** (код брать можно, с указанием copyright). Автор — Esteban Garcia Perez / AndromedaNova.
- **Состояние на 2026-12-07:** версия 3.0.2, последний коммит 2026-11-28. Подписанный Windows-установщик; Linux — из исходников. Python + PySide6, desktop, однопользовательский.
- **Что это:** текст / книга (есть импорт EPUB) → озвучка многими TTS-движками → ревью и правка сегментов → аудиомикс → Video Storyboard (beta): сцены, персонажи, локации, эпохи → картинки → клипы (ComfyUI, Runpod, видео-API) → длинный MP4. По сути тот же путь «текст → аудио → длинное видео», что у нас.
- **Чем мы отличаемся:** облако и многопользовательский режим; свои GPU-ноды через хаб; переносимый `.vbook`-рецепт; аудиоспектакль с героями и паспортами как главный продукт.
- **Что смотреть (пути в репо):**
  - `docs/STORYBOARD_CONTINUITY.md` — continuity ledger v3. Эпохи, персонажи с начальной внешностью и её изменениями (≈ наши переопределения паспорта), сцены с дословными начальными предложениями как якорями в источнике, пауза на ревью перед генерацией, отдельные JSON-контракты, сцены режутся по смене внешности и эпохи (по умолчанию максимум 15 с).
  - `docs/HISTORICAL_PERIODS.md` — эпохи: вручную / автоматически одна / несколько, визуальный контекст одежды, архитектуры, техники. Прямо про нашу цель «увидеть эпоху».
  - `docs/IMPORTANT_OBJECTS_ANALYSIS.md` — важные предметы как сущности.
  - `docs/LTV_MARKUP.md` — разметка прямо в тексте: `{{voice}}`, `{{emotion …}}`, `{{vocal laugh}}`, паузы, скорость, громкость, PLAY / STOP аудио (музыка), **алиасы произношения** (для русских ударений), главы. Сравнить с IR `speaker / text / instruct` и SFX-маркерами из §1.
  - `docs/MCP_STORYBOARD.md`, `mcp_stdio_bridge.py` — 57 storyboard- и 19 audio-инструментов MCP; **анализ текста делает подключённый агент пользователя**. Это та же идея, что наш вход через чат (STRATEGY §12).
  - Resume по отпечатку сценария (≈ наш режим `missing`); настраиваемое число повторов при пустом аудио (≈ наш `invalid_result`); `docs/AUDIOCPP.md` — GGUF-TTS через audio.cpp; `docs/OMNIVOICE_VOICE_DESIGN.md`, `docs/VOICE_GALLERY.md` — дизайн голоса по описанию и галерея голосов.
  - Лицензии моделей у автора: NC-движки (F5-TTS Russian, IndexTTS) — **опциональные, с пометкой**. Тот же подход, что наш §8.2.
- **Как следим:** ежемесячная плановая задача Claude (1-го числа) сверяет `CHANGELOG.md` и `docs/releases/` с прошлой проверкой, пишет сводку «что нового и что из этого полезно нам» в журнал проекта Claude «Animastor» и шлёт уведомление владельцу. При крупном релизе — обновить эту карточку.
- **Отношения:** возможное сотрудничество с автором обсуждается (владелец, ноябрь 2026). Идеи и код (MIT) брать с указанием авторства; о заимствованиях крупнее идей — по-хорошему сообщать автору.

## 1. Аудиоспектакль (главный продукт)

| Идея | Где смотреть | Код / веса | У нас | Приоритет |
|---|---|---|---|---|
| IR реплик `{speaker, text, instruct}` до TTS. NARRATOR — весь не-диалог. `instruct` 8–15 слов, эмоция повторяется в каждой строке: TTS видит строку изолированно | `Finrandojin/alexandria-audiobook`: `default_prompts.txt`, `app/app.py` | MIT | ❓ есть ли подача на уровне реплики | **P0** |
| Паузы между говорящими 500 мс, внутри одного говорящего 250 мс | alexandria `app/app.py` | MIT | ❓ | P0 |
| Русская атрибуция реплик — готового нет, только свой конвейер: кавычки и тире → кандидаты (Natasha NER + `characters/`) → coref (Stanza udcoref) → LLM-арбитр с обязательной `excerpt` и `reason`. Без цитаты — `undecided`. Проверка: реплика является подстрокой исходника | `natasha/natasha`, `stanfordnlp/stanza`; запасной вариант `posavinova/coreferee-ru` (LGPL) | MIT / Apache | ❓ как сейчас LLM размечает говорящих | P1 |
| LLM-ревью сценария до синтеза | alexandria `review_script.py` | MIT | ❌ | P1 |
| SFX / ambience / music как маркеры в тексте сцены: `[[SFX: … \| 1.5s]]`, `[[AMBIENCE: …]]`, `[[MUSIC: …]]` + JSON `cues[{line_index, kind, prompt, duration, reason}]`. Ambience тянется до конца сцены. Лимиты: SFX ≤ 12 с, ambience ≤ 300 с. Без «голосовых» SFX (хор, смех, существа) | `JaySpiffy/draft-to-take`: `backend/api/services/script_assistant_service.py` (~стр. 4007–4030), `backend/api/core/timeline_export.py` | Apache-2.0 | ❌ | P1 — к редизайну редактора (дорожки музыки и звуков) |
| Фон и музыка: **ACE-Step 1.5** — до 10 мин, <4 ГБ VRAM, нативно в ComfyUI | `ACE-Music/Ace-Step1.5`, `Comfy-Org/ACE-Step-1.5` | код Apache / **веса MIT** | ❌ | P1 |
| Короткие SFX: Stable Audio 3 small-sfx (до 2 мин, идёт на CPU) | `stabilityai/stable-audio-3-small-sfx` | MIT / Stability Community (условно бесплатно, порог выручки) | ❌ | P2 |
| Дакинг фона под речь: ffmpeg `sidechaincompress` + `amix normalize=0` + `loudnorm` в два прохода. Ambience держать на −18…−24 dB без дакинга | R2 §4.3 (готовая команда) | ffmpeg | ❌ | P1, вместе с музыкой |
| Реестр TTS-движков с единым `convert(n, sentence)` | `DrewThomasson/ebook2audiobook`: `lib/classes/tts_registry.py` | Apache-2.0 | ❌ | P1 (при втором движке или платном API) |
| Музыкальные интерлюдии между главами | ebook2audiobook `lib/conf_interlude.py` | Apache-2.0 | ❌ | P2 |
| Проверка таймингов и текста после TTS: ASR + VAD | GigaAM-v3 (MIT, русский ASR), Silero VAD (MIT), whisperX | MIT / BSD | 🟡 Whisper для голосовых референсов | P2 |

**Русский TTS (чужие замеры, `meshoklv/ru-speech-bench`, источник слабый):**
- **Qwen3-TTS** — единственный зрелый Apache-вариант. В бенчмарке RTF 2.8–3.3 на 3090 Ti и «протекание» тембра референса. **Сверить с нашими логами**.
- **ESpeech-TTS-1** — заявлен Apache; лицензию базы проверить; кандидат для бенчмарка.
- **NC (только частные ноды, см. §8):** F5-TTS russian (лучшее качество), XTTS-v2, OmniVoice, Silero TTS.
- **MOSS-TTSD:** нет русского.

## 2. Герои, паспорта, раскадровка

| Идея | Где смотреть | Код / веса | У нас | Приоритет |
|---|---|---|---|---|
| Состояние поля из 6 значений: `empty` / `undecided` / `proposal` (текст, цитата необязательна) / `fact` (`text` обязан входить в `excerpt`) / `absent` и `not_applicable` (обязательны `reason` и `excerpt`) | `Forget-C/Jellyfish`: `core/contracts/generation_canvas.py:150`, `contracts/directing/scene_storyboard.py:74`, `services/directing/storyboard_assembly.py:35–39` | Apache-2.0 | ❌ | **P0** — ложится на воображённые паспорта: воображённое = `proposal`, из текста = `fact` с цитатой |
| **Референс героя: Qwen-Image-Edit-2511.** Тот же TE (`qwen_2.5_vl_7b_fp8_scaled`) и VAE (`qwen_image_vae`), что у qwen-image: докачать только DiT + LoRA Lightning. Для V100 (без аппаратного fp8) и диска 30 ГБ сначала пробовать GGUF Q4_K_M (~12–13 ГБ) | `Qwen/Qwen-Image-Edit-2511`; `unsloth/Qwen-Image-Edit-2511-GGUF`; `Comfy-Org/workflow_templates/templates/image_qwen_image_edit_2511.json` | **Apache / Apache** | ❌ | **P0** (новый image-профиль) |
| Узел `TextEncodeQwenImageEditPlus`: **максимум 3 референса** (`image1..3`), каждый идёт в VL как 384² и в VAE ~1 МП | ComfyUI `comfy_extras/nodes_qwen.py:54` | GPL (используем как сервис) | — | учитывать в контракте |
| Рецепт: 3 референса → Lightning 4 шага, CFG 1 (на true CFG с 3 референсами бывают артефакты). True CFG — для 1–2 референсов. Официальный шаблон (Lightning при 40 шагах и CFG 3) **проверить на своём воркере** | HF `Qwen-Image-Edit-2511/discussions/30` | — | — | P0 |
| Мультиракурс героя (turnaround) | LoRA `fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA`; `templates/template_qwen_multiangle.app.json` | Apache / Apache | ❌ | P1 |
| Приёмы листа персонажа: каждая панель отдельно и в координаты шаблона; правый профиль зеркалится программно; жёсткий negative (identity drift, extra limbs, cropped head/feet, duplicate face) | `JGRFW/ComfyUI-CharacterCardStudio`: `templates.py`, `simple_nodes.py:308`, `nodes.py` | MIT; модель по умолчанию Qwen 2.1 = NC, заменить на 2511 | ❌ | P1 |
| Лист из портрета: портрет → тело с тем же описанием → вклейка пикселей лица с растушёвкой 16 px. Манифест задачи: оба промпта, оба seed, граф, хэши моделей. Неоднозначный ответ воркера не повторяется вслепую | `akatz-labs/opencast-studio`: `docs/character-sheet-api.md`, `workflows/character-sheet.json`, `resources/models.json` | MIT; модели отдельно | ❌ | P1 |
| Карточка «WHO & WHAT»: лицо + голос + движение; шот ссылается `<Subject n>`, а не пересказывает описание | `imbutus/ComfyUI-MiniMaxDirector`: `cast.py`, `references.py` | MIT | 🟡 карточка героя в плане | P1 |
| Continuity-срез для IU: персонажи сцены + образ + локация + соседние шоты | Jellyfish `directing/continuity.py`; Toonflow `knowledge/continuity.md` | Apache / MIT | 🟡 | P1 |
| Роли writer → reviewer → director с JSON-контрактами | `HBAI-Ltd/Toonflow-app`: `packages/teams/storyboardTeam/team.json` | MIT | ❌ | P1 |
| Ревью и ремонт раскадровки как отдельные операции | Jellyfish `storyboard_review.py`, `storyboard_repair.py` | Apache-2.0 | ❌ | P1 |
| Метрики сходства референс ↔ кадр: DINOv2, CLIP. **ArcFace/InsightFace — веса research-only, в облаке нельзя** | `facebookresearch/dinov2`, `openai/CLIP` | Apache / MIT | ❌ | P2 (сначала ручной отбор) |

**Альтернативы 2511:**
- **FLUX.2 [klein] 4B** (Apache, ~13 ГБ, multi-ref) — запасной быстрый вариант.
- **NC — только частные ноды:** klein 9B, FLUX.2 dev, Qwen-Image-2.1, InfiniteYou.
- **PuLID, InstantID** — только лицо.

## 3. Видео

| Идея | Где смотреть | Код | У нас | Приоритет |
|---|---|---|---|---|
| Линтер раскадровки до генерации: ссылки на героев, покрытие шотов, длина, число референсов, форма картинки, континуити. Ошибки видны, но не блокируют | `imbutus/ComfyUI-MiniMaxDirector`: `lint.py` | MIT | ❌ | P1 — экономит GPU |
| Детерминированный компилятор «шот → промпт» без LLM | MiniMaxDirector `compile.py` | MIT | 🟡 | P2 |
| Длина шота по речи — у нас видео строится по реальному аудио, полезно только для предпросмотра | `WhatDreamsCost-ComfyUI`: `speech_length_calculator.py` | **GPL — только идея** | ✅ | ⏸ |
| Ключевые кадры first / middle / last для LTX | LTX Director (`WhatDreamsCost-ComfyUI`, `CGlide/LTX-2.5-Director`) | **GPL — только идея** | ❓ | P2 |
| Переход A→B отдельным клипом (`first_frame` = A, `last_frame` = B), только для проблемных стыков | `0xsline/StoryGen-Atelier`: `backend/src/services/videoService.js` | Apache-2.0 | ❌ | P2 |
| Экспорт `VBook → OTIO` (не замена VBook) | `AcademySoftwareFoundation/OpenTimelineIO` | Apache-2.0 | ❌ | P2 |

## 4. Оркестрация (сверено с ADR v2)

**Уже есть в v2, не брать:**
- singleton: `UNIQUE` на одну живую работу на юнит;
- backoff: `not_before` + классы ошибок;
- dead letter: статус `failed` в таблице;
- единый дедлайн;
- снимок входа: `gen_jobs.input`;
- sha результата;
- отказ устаревшей попытке: `409 stale_attempt`;
- пропуск готового по хэшу контента: режим `missing`.

Cron противоречит I1. `retry_of_job_id` не подходит: повтор — та же строка, растёт `attempt`.

| Идея | Где смотреть | Код | У нас | Приоритет |
|---|---|---|---|---|
| История попыток `gen_job_attempts` (attempt, worker, время, error_class, error, comfy_status). Сейчас `error` перезаписывается | Jellyfish `models/task.py` (lineage как идея) | Apache-2.0 | ❌ | **P0**, маленькая задача |
| В манифест работы — хэши моделей (DiT, LoRA), seed и `license_class` профиля (см. §8) | OpenCast `resources/models.json` | MIT | 🟡 | P1 (с профилем 2511) |
| Внешние провайдеры: `provider_task_id`, `remote_status`, `next_poll_at`, `last_polled_at` | Jellyfish `models/task.py:36–56` | Apache-2.0 | ⏸ | P1 при платных API |
| `cancel_reason` | Jellyfish | Apache-2.0 | 🟡 | P2 |
| Снимок задачи export/import для воспроизведения бага | `neopen/story-shot-agent`: `task/*` | Apache-2.0 | ❌ | P2 |
| Кэш по отпечатку юнита | InvokeAI `services/invocation_cache` | Apache-2.0 | 🟡 по сцене | P2 |
| Возобновление по шагам, глоссарий имён и терминов | `Huanshere/VideoLingo` | Apache-2.0 | 🟡 | P2 (глоссарий → `characters/` и ударения TTS) |

## 5. GPU Hub и воркеры

| Идея | Где смотреть | Код | У нас | Приоритет |
|---|---|---|---|---|
| Capability manifest воркера: модели, версии ComfyUI и node packs, режимы, VRAM, **свободный диск**; claim не выдаёт неподдерживаемое | InvokeAI `services/model_records`; SwarmUI `src/Backends/*` | Apache / MIT | 🟡 beacon шлёт gpu, vram, version | P1 |
| Манифест моделей установщика с sha256 и ревизиями | OpenCast `resources/models.json` | MIT | 🟡 (дизайн манифестов установщика) | P1 |
| Выгрузка одной модели перед загрузкой другой при нехватке VRAM | Draft to Take | Apache-2.0 | ❌ | P2 |
| Сертификация профиля тестовым прогоном | Nomi (только идея, AGPL) | — | ❌ | P1 |
| Лимиты и whitelist моделей на роль | SwarmUI `src/Accounts/Role.cs` | MIT | 🟡 `shared_limit` | P2 |

## 6. Формат VBook

| Идея | Где смотреть | Код | У нас | Приоритет |
|---|---|---|---|---|
| Явная `schema_version` + миграции | InvokeAI `.invk` | Apache-2.0 | 🟡 | P1 |
| URL производные, авторитетны имена и ID | InvokeAI `project_records` | Apache-2.0 | ❓ проверить в v5 | P1 |
| Звуковые cue в сцене (см. §1) как часть рецепта `.vbook`, файлы — в build | Draft to Take | Apache-2.0 | ❌ | P1 вместе с редактором |
| Стабильные ID со scope, контекст сцены, метаданные отдельно от essence | `MovieLabs/OMC` | Apache-2.0 | 🟡 | P2 |

## 7. Не брать

- Electron / local-first как основу.
- Состояние в JSON-файлах вместо PG.
- Агентные команды без JSON-контрактов.
- Remotion для серверного рендера.
- Переход для каждой пары шотов.
- Замену PG-очереди на Temporal / Conductor.
- OpenUSD как формат VBook.
- «Звёздные» проекты с 2–6 контрибьюторами как зависимости.
- Больше 3 референсов в Qwen-Edit-2511.

## 8. Лицензии

### 8.1 Код

Копировать только MIT / Apache / BSD.

| Лицензия | Проекты | Статус |
|---|---|---|
| Elastic-2.0 | waoowaoo | стоп |
| Remotion License | Remotion | стоп |
| AGPL | Nomi, zou, kitsu | стоп |
| GPL | calibre, pandoc, LTX Director | только идея или внешний процесс |
| LGPL | coreferee-ru | только как библиотека, с анализом |
| custom / EULA / без лицензии | IndexTTS, Storyboarder, H3-Character-Sheet, muse-klein | стоп |

Открытый вопрос: лицензия самого Animastor. От неё зависит допустимость GPL / AGPL-кода.

### 8.2 Веса: класс лицензии профиля (направление, владелец 2026-12-07)

Поддерживаем и некоммерческие («условно бесплатные») модели — для энтузиастов open source на их собственных нодах. Граница проходит по тому, **где** модель работает и **что** делают с результатом.

| `license_class` | Примеры | System / policy-полоса (наши и общие GPU) | Private-полоса / локальная установка |
|---|---|---|---|
| `permissive` | Qwen-Image-Edit-2511 + LoRA, qwen-image, FLUX.2 klein 4B, Qwen3-TTS, ACE-Step 1.5 | да | да |
| `conditional` | Stable Audio 3 / Open (Stability Community, порог выручки) | да, пока ниже порога | да |
| `non_commercial` | OmniVoice, F5-TTS russian, XTTS-v2, Silero TTS, Qwen-Image-2.1, FLUX.2 klein 9B и dev, InfiniteYou, MusicGen, MMAudio, AudioX, TangoFlux, AudioLDM2, InsightFace | **нет** | да, после явного подтверждения лицензии владельцем ноды |

Правила:
1. У профиля модели (манифест установщика / workflow) есть поле `license_class` и ссылка на лицензию.
2. Claim на system- и policy-полосах не выдаёт работу профилям `non_commercial`.
3. Установщик не раздаёт NC-веса сам: качает с первоисточника (Hugging Face), предварительно показав лицензию и получив подтверждение.
4. Манифест build фиксирует, какие модели и лицензии участвовали. Экспорт и «Сохранить видео» помечают результат, если в нём есть NC-модели.
5. Показательные книги проекта (YouTube, сайт) делаются только на `permissive` / `conditional`.

Это направление, а не юридическое заключение; перед монетизацией — проверка юристом.

## 9. Проверки перед использованием

1. **Диск image-ноды E2E** (базовый бесплатный — 30 ГБ; хранится только /home): сколько свободно, где лежат модели qwen-image, переживают ли они рестарт. Варианты по стоимости:
   - GGUF Q4 (~14 ГБ вместе с LoRA);
   - отдельная нода под референсы, включаемая по требованию;
   - докупить диск (платно);
   - менять модели местами.
2. **Профиль 2511 на V100:** GGUF Q4 против Q5/Q8 по VRAM и времени; 1 и 3 референса; Lightning 4 шага против 40 шагов / CFG 3–4; рисованный стиль и костюмы эпохи; два героя в кадре.
3. **Qwen3-TTS:** сверить реальный RTF и «протекание» тембра по нашим логам.
4. **ESpeech-TTS-1:** лицензия базы, затем короткий бенчмарк.
5. **ACE-Step 1.5:** русские промпты не подтверждены (для музыки без вокала некритично).
6. **Stability Community License:** точные пороги (модель gated).

## 10. Замечания к отчётам кодера

- В отчётах встречаются китайские иероглифы (R1 стр. 231, R2 стр. 276). В документах проекта — только русский / английский.
- `wizdroid/comfyui-workflows` — репозиторий на Hugging Face, не на GitHub.
- R2 §7.3: «`undecided` требует только `reason`» в коде Jellyfish не подтверждается. `reason` и `excerpt` требуются только для `absent` / `not_applicable`.
