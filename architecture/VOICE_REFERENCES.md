# Референсные голоса героев (VOICE_REFERENCES)

Статус: **нормативный**. Принят 2026-11-12 (решения владельца — §2). Разведка:
`reports/2026-11-12/voice-references-recon.md`. Отчёт реализации: `reports/2026-11-12/voice-references.md`.

Содержание: 1 Проблема · 2 Решения · 3 Данные · 4 Поток · 5 Проверка · 6 Озвучка · 7 Контракты воркера ·
8 API · 9 Фронты · 10 Модели и установка · 11 Чего нет

## 1. Проблема

Раньше `Qwen3TTSVoiceDesign` заново «придумывал» тембр на каждый текст чанка (нарратор), а диалог
каждый раз синтезировал образец голоса заново (VoiceDesign → VoiceClonePrompt). Фиксированный seed
при разном тексте не спасает: диктор и герои звучали в каждом чанке немного разным голосом.

## 2. Решения владельца (не пересматривать)

1. Голос героя создаётся **один раз, по явной команде** пользователя, проверяется, сохраняется как WAV
   и дальше **каждый чанк клонируется с этого файла**. Автозапуска нет (`COMMAND_ONLY_GENERATION.md`).
2. Аудио-референсы лежат **только в папке контента** `OUTPUT_DIR/build_<book_id>/voices/<character_id>/`.
   В `.vbook` — только текстовая ссылка и метаданные (vbook — текстовый рецепт).
3. Диктор — такой же герой, id `narrator`.
4. Референс **закрепляется** (`locked`). Если файла нет или sha256 не совпал — референс можно
   перегенерировать, только по явной команде.
5. Проверка Whisper'ом — на облачном аудио-инстансе рядом с ComfyUI; модели в `/home`.
6. **Без совместимости со старыми данными**: нет фолбэка «VoiceDesign на каждый чанк», нет миграций,
   голоса формата «только `instruction`» не читаются. Legacy-оркестрация аудио не делает (§6.3).
7. Сверка транскрипта — после нормализации, **по CER ≤ 0.05** (решение владельца 05.12, policy 2, §5.2; до этого —
   строгое равенство, policy 1). Кандидатов 3, отбраковка допустима; кандидата, отбракованного только по тексту,
   человек может закрепить явно — «Использовать всё равно» (§5.4).
8. Нарратору референс делается по **полному описанию** (тембр + подача рассказчика, фраза
   повествовательная); героям — нейтрально, по тембру, фраза разговорная нейтральная.
9. Копию 48 кГц не делаем — Qwen работает в 24 кГц.

## 3. Данные

### 3.1 Голос героя — порт `@animastor/vbook-runtime/voice`

Единственная точка доступа к голосу: `getCharacterVoice`, `listVoiceIds`, `setCharacterVoiceReference`,
`setCharacterVoiceDescription`, `narratorVoiceId`, `voiceDesignDescription`, `cleanVoiceDescription`.
Хранение сейчас (формат 3.1) — `voices.json[character_id]`; при переходе на v4
(`VBOOK_FORMAT_V4.md`, файл на героя) меняется только место хранения внутри порта.

```json
"anna": {
  "timbre": "Warm, low female voice, unhurried. Native Russian pronunciation.",
  "manner": "",
  "timbre_source": "cleaned | user | analysis",
  "reference": {
    "file": "voices/anna/c1mh3x9a2b4c1.wav",
    "ref_text": "Здравствуйте, рад вас видеть. …",
    "source": "designed | uploaded",
    "model": "Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign",
    "seed": 184467440737,
    "sha256": "<64 hex файла как он хранится>",
    "verification": "passed",
    "locked": true,
    "candidate_id": "c1mh3x9a2b4c1",
    "language": "Russian"
  }
}
```

- `timbre` — постоянный тембр; `manner` — постоянная подача (для нарратора — подача рассказчика).
- Текст для VoiceDesign (`voiceDesignDescription`): нарратор — `timbre + manner`, герой — только `timbre`.
- Валидатор бандла и JSON-схема `vbook-bundle-3.1.schema.json` проверяют поля и ссылку
  (`voices/<id>/<cand>.wav`, sha256, source, verification, locked). Аудиофайл в бандл не входит.

### 3.2 Описание из анализа — очистка правилами (без LLM)

Анализ пишет одну строку описания. При создании книги (`lazy-book/create.js`) она проходит
`cleanVoiceDescription` → `timbre`, `timbre_source: "cleaned"`. Удаляются предложения:
- с цитатами («…», “…”, "…", '…' вокруг слова);
- условные: `when / whenever / if / unless / as soon as`, `когда / если / как только`, `wenn / falls / sobald`.

Пользователь видит пометку «очищено автоматически» и правит тембр; правка → `timbre_source: "user"`.
Версия правил — `CLEANUP_RULES_VERSION` (1). Правило анализа (`backend/ai/rules/voice_generation.md`)
просит описывать только постоянный тембр.

### 3.3 Файлы в папке контента

```
build_<book_id>/voices/<character_id>/<candidate_id>.wav    канонический WAV (fmt + data)
build_<book_id>/voices/<character_id>/<candidate_id>.json   метаданные кандидата
build_<book_id>/voices/<character_id>/uploads/<cand>.<ext>  загруженный пользователем образец (исходник)
```

Метаданные кандидата: `candidate_id, character_id, source, status (pending|ready|failed), created_at,
description, description_kind, model, seed, language, phrase_id, phrase_version, ref_text,
comparison_policy_version, file, sha256, bytes, duration_sec, format, asr_transcript, asr_language,
words (word-timestamps Whisper), verification_model, whisper_device, whisper_compute_type,
whisper_device_source, faster_whisper_version, transcript_match, transcript_cer, transcript_cer_max,
verification (passed|failed), verification_problems, job_id, finished_at` (+ `upload`, `ref_text_source` у
загруженных; у `failed` — `error`, `error_class`; после пересчёта — `rechecked_from_policy_version`,
`rechecked_at` (§5.5); после закрепления в обход проверки — `verification_override: true`,
`verification_override_at`, `verification_override_problems` (§5.4)).

**Сохранность.** «Очистить кэш» (`routes/book/cache-routes.cjs`) и `cleanup-service` удаляют всё в
`build_<id>/` **кроме `voices/`** (`utils/build-dir.js`). `voices/` удаляется только вместе с книгой
(`book-deletion.cjs`). Загруженные пользователем образцы — тем более. Каталог сборки книги v2 —
`OUTPUT_DIR/<manifest.build_id>/`: с 2026-11-22 очистка и удаление книги находят его по манифесту, `voices/` в нём
сохраняется так же («Удалить сгенерированный контент» в «Мои книги», `05-frontend/MY_BOOKS.md` §4; тест
`backend/tests/my-books.test.js`).

## 4. Поток

```
[клик «Создать референсы голосов»]
  → POST /voices/references/candidates (client_action.action_id обязателен)
  → gen_commands kind=voice_reference, scope {level:'book', voice:{mode:'design', character_ids, count}}
  → N задач gen_jobs kind=voice_reference (gpu:audio), по одной на кандидата, разные seed
  → воркер: VoiceDesign(описание, фраза-шаблон языка книги, seed) → SaveAudioAnimastorReference
            (ffmpeg → WAV s16le mono 24 кГц; faster-whisper; JSON в RIFF LIST/INFO/ICMT)
  → приём: WAV-валидатор → onArtifactPlaced: JSON из RIFF, LIST вырезается, sha256 хранимого файла,
           сверка транскрипта (CER, §5.2), метаданные кандидата
[пользователь слушает, «Выбрать и закрепить»]
  → POST /voices/:id/reference {candidate_id} → voices.json[id].reference (locked)
[генерация аудио сцены]
  → планировщик audio: все голоса области должны иметь закреплённый референс (иначе 409, §6.2)
  → чанк: LoadAudio(vref_<sha256[:32]>.wav) → VoiceClonePrompt(ref_text) → клон; файл — input_files задачи
```

- Фразы-шаблоны — `backend/ai/voice-reference-phrases.json` (ru, en, de; `narrative` для нарратора,
  `conversational` для героев; 8–15 с речи; **без цифр** — числа нормализация не раскрывает). Изменение текста → новая `version`.
- Число кандидатов по умолчанию 3 (максимум 5). Seed каждого — случайный, сохраняется в метаданных и в `reference.seed`.
- Загрузка своего образца: `POST /voices/:id/references/upload` (сырое тело `audio/wav|mpeg|ogg|flac`, ≤ 20 МБ)
  → файл в `uploads/`, задача `voice_reference` в режиме `upload`: `LoadAudio(образец)` →
  `SaveAudioAnimastorReference` (та же нормализация + Whisper). `ref_text` = транскрипт Whisper; пользователь
  может поправить его перед закреплением (`ref_text_source: user`).

### 4.1 Сбой кандидата (2026-12-05)

Статус кандидата сверяется с его задачей `gen_jobs` при `GET …/voice/candidates` (`voice-routes.js`
`reconcilePending`):

- задача `failed` / `cancelled` → кандидат `failed` с `error` и `error_class` задачи: UI показывает ошибку
  вместо «создаётся…»; повтор — «Удалить» + «Создать кандидатов» (новая явная команда);
- задача снова `queued` после неудачной попытки (retriable-ошибка: `transient`, `timeout`, `worker_offline`, …)
  → кандидат остаётся `pending`, в ответе — `retry {attempt, max_attempts, error_class, error, not_before}`;
  повтор идёт сам по retry policy оркестрации (`transient`: 2 повтора через 30 с и 120 с), без действий
  пользователя; исчерпаны попытки → `failed`;
- `pending` без строки `gen_jobs` дольше 10 мин → `failed`, `error_class: job_missing`.

Падение ComfyUI во время задачи (05.12.2026, задача `28db6389`: нативный краш faster-whisper на CUDA, V100):
воркер ≥ 3.0.1 замечает пропавший промпт и сразу отдаёт retriable `comfyui_restarted_prompt_lost` (§7.1);
воркер 3.0.0 ждал `timeout_ms` (15 мин). Если воркер сам пропал, задачу возвращает в очередь sweeper
(`worker_offline`), и она ждёт следующего воркера — кандидат при этом `pending` с `retry`.

## 5. Проверка кандидата

### 5.1 Нормализация и длительность

WAV PCM s16le, mono, 24 кГц, bit-exact (без тегов кодировщика). Длительность 4…20 с
(`MIN_DURATION_SEC`/`MAX_DURATION_SEC`); вне границ → `too_short` / `too_long`.

### 5.2 Сверка транскрипта (policy 2, 2026-12-05)

Обе строки: NFC → casefold (нижний регистр, ß→ss) → ё→е → пунктуация и символы → пробел → схлопнутые
пробелы. **CER** = расстояние Левенштейна по символам (code points, пробелы считаются) / длина ожидаемой
строки. Совпадение — **CER ≤ 0.05** (`TRANSCRIPT_CER_MAX`); пустая ожидаемая или распознанная строка — не
совпадение. Иначе `transcript_mismatch` → `verification: failed`. В метаданные кандидата пишутся
`transcript_cer` (4 знака), `transcript_cer_max`, `comparison_policy_version: 2`. Изменение правил → новый
`comparison_policy_version`. Whisper запускается **без** подсказки (prompt) — ASR не должен знать фразу, с
которой его сверяют.

**Одно ядро.** `compareTranscript(expected, actual, {maxCer})` (`backend/src/audio/voice-references.js`) —
единственное место, где решается совпадение: приём кандидата, пересчёт (§5.5) и будущий автореференс
вызывают его; порог — параметр (по умолчанию 0.05; `maxCer: 0` — равенство policy 1). Для UI —
`transcriptDiff`: пословный diff (`equal` / `insert` — услышано, но нет во фразе / `delete` — есть во фразе, не
услышано); слова сравниваются после той же нормализации, текст — в исходном написании.

**Почему 0.05 (разбор 05.12, книга `ba_1796217350210`, диктор, Whisper small CPU int8).** Policy 1 отбраковала
оба кандидата, владелец прослушал — текст точный:

| Кандидат | Распознано (отличия) | CER |
|---|---|---|
| `cmxad53h68818c01` (15,5 с) | «не громкая» вместо «негромкая» (p = 0,55); запятые, «тёплый» | 0.0070 |
| `cmxad53h70c08a02` (14,6 с) | лишнее «В» в начале (0–0,26 с, p = 0,97); «не громкая»; «теплый» | 0.0211 |

Ошибки — орфография/сегментация распознавания, не нормализация (ё, дефисы, пунктуация уже снимаются; чисел во
фразах нет). Порог 0.05 — запас ×2,4 над худшим замером и при этом ловит выпавшее слово «негромкая» (0.070),
«спокойно» в разговорной фразе (0.072), выпавшее придаточное (0.28). Цена: замена одного короткого слова
(«город» → «дом», 0.028; «окна» → «двери», 0.038) проходит — VoiceDesign слов не подменяет, а грубые сбои
(пропуск, повтор, обрыв) дают CER выше порога. При 0.1 проходило бы выпавшее целое слово. Остаток ложных
отбраковок закрывает §5.4.

**Модель Whisper.** Small систематически не ошибается в звучании: расхождения — слитно/раздельно «не» и
одно лишнее короткое слово на атаке. Поэтому medium не замерялся и модель не менялась (условие задачи 05.12:
без замера модель не менять). Пересмотреть при новых ложных отбраковках с CER > 0.05 — сначала замер medium
CPU int8 на тех же файлах (время, CER).

### 5.3 sha256

Считает **backend** по файлу ровно в том виде, в котором он хранится и уходит в `LoadAudio`.
Чанк `LIST/INFO` вырезается при сохранении (канонический файл = `RIFF/WAVE` + `fmt ` + `data`): так
`LoadAudio` читает простой PCM, а sha256 зависит только от звука.

### 5.4 «Использовать всё равно» — закрепление в обход проверки (решение владельца 05.12)

Кандидат, не прошедший **только сверку текста** (`verification_problems` ⊆ {`transcript_mismatch`,
`no_transcript`}, `source: designed`, `status: ready`), человек может закрепить явно, прослушав его:

- `POST …/voice/reference {name, locked: true, override: true}`. Без флага — как прежде **409
  `candidate_not_verified`** (в теле `overridable: true|false`, `verification_problems`). С флагом, но с
  проблемами формата/длительности (`format`, `too_short`, `too_long`) — **409 `candidate_not_overridable`**: такой
  файл портит клон, его не закрепляют. `override` не boolean — 400. У прошедшего кандидата флаг ничего не меняет.
- Метаданные кандидата: `verification_override: true`, `verification_override_at`, `verification_override_problems`
  (что именно не прошло); `verification` кандидата остаётся `failed`.
- Референс в файле героя: `verification: passed` (порт допускает для designed только `passed | failed`, а `failed`
  непригоден для синтеза) + **`verification_override: true`** — «проверка не пройдена, человек принял голос».
  Поле знает `@animastor/vbook-runtime` **0.8.1** (порт, валидатор, схема `animastor.character/1`); backend
  передаёт его порту всегда, 0.8.0 (сейчас в lock backend) его молча отбрасывает — в файле героя оно появится после
  публикации 0.8.1 и обновления lock (ветка `feat/vbook-runtime-081-verification-override`). До этого признак —
  в метаданных кандидата и в `GET …/voice/candidates` (`reference_verification_override`).
- Ответ пина — `verification_override: true|false`; лог `[VOICE-REF] … VERIFICATION OVERRIDE (person)`.
- UI (оба фронта): у непрошедшего кандидата — «Распознано: …» с подсветкой расхождений (`transcript_diff`),
  «расхождение N % при пороге M %», кнопка «Использовать всё равно» (только при `overridable: true`) →
  подтверждение → пин с `override: true`. Закреплённый так референс помечен «подтверждён вручную»
  (`05-frontend/HERO_CARD.md` §6).

### 5.5 Пересчёт по новой политике (без синтеза)

Готовый designed-кандидат с `comparison_policy_version` меньше текущей сверяется заново из сохранённых `ref_text`
и `asr_transcript` — при чтении списка (`GET …/voice/candidates`) и перед закреплением. Переписываются
`transcript_*`, `comparison_policy_version`, `verification`, `verification_problems` (прочие проблемы — `format`,
`too_short`, `too_long`, `no_transcript` — сохраняются); добавляются `rechecked_from_policy_version`, `rechecked_at`.
Пишется один раз; GPU и Whisper не нужны. Так кандидаты 05.12 (`cmxad53h68818c01`, `cmxad53h70c08a02`) станут
`passed` при первом открытии карточки после выкатки backend.

## 6. Озвучка

### 6.1 Workflow

| Workflow | Граф | Модель |
|---|---|---|
| `tts-qwen-narrator` | `LoadAudio(ref)` → `VoiceClonePrompt(ref_text)` → `Qwen3TTSVoiceClone(target_text, target_language)` → `SaveAudioMP3` | Base |
| `tts-qwen-dialogue` | слот = `LoadAudio(ref)` → `VoiceClonePrompt`; `RoleBank` → `AdvancedDialogue`; неиспользуемые слоты удаляются из графа | Base |
| `tts-qwen-voice-reference` | `VoiceDesign(описание, фраза, язык, seed)` → `SaveAudioAnimastorReference` | VoiceDesign |
| `tts-qwen-voice-transcribe` | `LoadAudio(образец)` → `SaveAudioAnimastorReference` | — |

Язык книги (`book.language`) → `target_language` нарратора, язык VoiceDesign и ASR, выбор фразы.
`instruct` на Base-клоне `qwen-tts` 0.1.1 игнорирует (kwargs проглатываются) — подачу несёт референс.

### 6.2 Голос говорящего; нет референса — 409

- Нарратив и эпизодические говорящие (метка не является голосом книги) → голос нарратора сцены
  (`narratorVoiceId`: `scene.audio.voice`, иначе `book.defaults.narration_voice`, иначе `narrator`).
- Реплика героя, у которого есть запись голоса → его голос.
- Планировщик собирает **все** голоса области команды; если хоть у одного нет годного закреплённого
  референса — команда **не создаётся**: `409 {code:'voice_reference_required', character_ids, reasons}`
  (`missing | unlocked | not_verified | file_missing | sha_mismatch | malformed`). Фолбэка нет.
- Смена закреплённого референса меняет имя входа `vref_<sha>` → снимок workflow → `scene_hash`:
  сцены считаются неготовыми и перегенерируются следующей командой. Dirty-grammar `book.voices`
  реагирует только на закреплённый референс (sha256 / ref_text), не на правку `timbre`/`manner`.

### 6.3 Legacy-оркестрация

Аудио делает только orchestration v2 (референсы приходят воркеру как `input_files` protocol 3).
`generateSceneAudio` legacy-пути возвращает `{generated:false, reason:'voice_references_require_v2'}` и ничего
не отправляет. API референсов для legacy-книги → `409 book_not_v2`. Перевод книги — `books.orchestration='v2'`
(ADR `ORCHESTRATION_V2.md` §12) или переимпорт текста.

### 6.4 Оркестрация: kind `voice_reference` (`@animastor/orchestration` 1.4.0)

- `gen_jobs.kind = 'voice_reference'`, executor `gpu:audio`, слой `audio` (тип воркера); `chapter_id = '_voices'`,
  `scene_id = character_id`, `unit_key = candidate_id`. Не сценовый ассет: приём не пишет `scene_assets`, переходов нет.
- `gen_commands.kind = 'voice_reference'`, `layers = ['audio']`, `scope = {level:'book', voice:{…}}`;
  layer-config книги не применяется. Планировщик хоста получает `planCtx.kind`.
- Миграция `005-voice-reference` (новые определения CHECK). Таймаут 15 мин. WAV-валидатор: RIFF/WAVE, PCM s16, не тишина.
- Стоп слоя `audio` (cancel-worker / layer-config) снимает и задачи `voice_reference`.

## 7. Контракты воркера

### 7.1 Контракт результата воркера

Задача возвращает **один файл**: первый вывод (`ui.audio[0].filename`) первого узла, чей `class_type`
начинается с `SaveAudio` (`worker.cjs` `findOutputNodes`/`waitResult`, комментарий там же). Своя нода
включается в этот контракт именем класса — `SaveAudioAnimastorReference`. Менять выбор результата — только
вместе с этим документом.

Пропавший промпт (бандл 3.0.1): ComfyUI перестал отвечать во время задачи → воркер ждёт до
`COMFY_RESTART_GRACE_MS` (120 с); ответил снова → проверка `/queue` + `/history` по `prompt_id`; промпта нет
(или ComfyUI не вернулся за 120 с) → `error_class: transient`, `reason: "comfyui_restarted_prompt_lost: …"`,
без ожидания `timeout_ms`. Пока у промпта нет записи в `/history`, очередь проверяется и раз в
`COMFY_QUEUE_CHECK_MS` (5 с) — рестарт между двумя опросами тоже ловится. Неисправная `/queue` (не 2xx,
не JSON) промпт «потерянным» не делает.

### 7.2 Нода `SaveAudioAnimastorReference`

`animastor-worker/comfyui-nodes/animastor-voice-ref` (MIT). Входы: `audio`, `filename_prefix`, `language`,
`whisper_model` (`small`|`medium`), `device` (`auto`|`cpu`|`cuda`), `compute_type` (`auto`|`float16`|`int8_float16`|`int8`).

**Устройство Whisper (нода 1.1.0, 2026-12-05): по умолчанию CPU, `int8`.** На V100 (sm_70, torch 2.10+cu128,
ctranslate2 4.6.0) путь CUDA ронял весь процесс ComfyUI нативно — без исключения Python, поэтому CPU-фолбэк
внутри ноды не срабатывал. CPU int8 на той же ноде: 11 с аудио за ≈2,1 с. Порядок выбора:
переменная окружения процесса ComfyUI `ANIMASTOR_WHISPER_DEVICE=cpu|cuda|auto` → явный вход `device`
`cpu`|`cuda` → `cpu`. Вход `device=auto` (его шлют боевые workflow) = значение по умолчанию, т. е. CPU;
workflow не менялись. `ANIMASTOR_WHISPER_DEVICE=auto` = CUDA float16, затем CPU int8 — фолбэк ловит только
ошибки Python, нативный краш по-прежнему роняет ComfyUI. GPU — только явно. Модель загружается один раз на
процесс ComfyUI (кэш по размер/устройство/тип) и переиспользуется следующими задачами.
JSON (UTF-8, в `LIST/INFO/ICMT` после `data`): `schema`, `node_version`, `duration_sec`, `sample_rate`, `channels`,
`language`, `verification_model`, `faster_whisper_version`, `ctranslate2_version`, `asr_transcript`, `asr_language`,
`asr_language_probability`, `words [{w,start,end,p}]`, `whisper_device`, `compute_type` (что реально работало),
`whisper_device_requested`, `whisper_device_source` (`env`|`node_input`|`default`), `fallback_errors`.
Идея нормализации — LocalText2Voice (MIT), код не заимствован.

### 7.3 Входные файлы

Референсы чанка и загруженный образец — `task.input_files` (protocol 3, worker ≥ 2.5.0): ссылка + токен
задачи, проверка sha256 и размера, файл в `COMFY_INPUT_DIR` под именем `vref_<sha256[:32]>.wav` /
`vupl_<sha256[:32]>.<ext>`, удаляется после задачи. Кэша на воркере нет (файл ~0,5–1 МБ).

## 8. API

Все пути — `/api/v1/book/:bookId/…` (охрана владения книгой как у остальных book-маршрутов):

| Метод | Путь | Что |
|---|---|---|
| GET | `/voices/references` | голоса: `timbre`, `manner`, `timbre_source`, `design_description`, `reference`, `reference_status`, `phrase`, `candidates` |
| POST | `/voices/references/candidates` | `{character_ids?, count?, client_action:{action_id}}`; без ids — все голоса без годного референса; закреплённый → 409 `reference_locked` |
| POST | `/voices/:id/references/upload?action_id=` | сырое аудио → кандидат `uploaded` |
| GET | `/voices/:id/references/candidates/:cand/audio` | прослушать (`audio/wav`) |
| DELETE | `/voices/:id/references/candidates/:cand` | удалить (не закреплённый, не в работе) |
| POST | `/voices/:id/reference` | `{candidate_id, ref_text?}` — выбрать и закрепить |
| DELETE | `/voices/:id/reference` | открепить (файлы кандидатов остаются) |

Без `action_id` → `400 no_user_action`. `PATCH /voices/:id` (редактор) меняет только `timbre`/`manner`.

## 9. Фронты

- **Web** (`features/voices`): блок во вкладке «Голоса» — статус, «Создать референсы голосов», кандидаты с плеером,
  транскрипт, «Выбрать и закрепить», «Загрузить свой файл» (с правкой ref_text), «Открепить», «Удалить»;
  опрос раз в 5 с, пока есть кандидаты в работе. Генератор показывает 409 `voice_reference_required`.
- **Android**: редактирует `timbre`/`manner`; блок референсов — **GAP** (`ANDROID_WEB_PARITY.md`).
- **Карточка героя (оба фронта, 2026-12-05)**: «Сделать референсом» (было «Закрепить»), подсказка в блоке без
  референса, распознанный текст с подсветкой и «Использовать всё равно» (§5.4) — `05-frontend/HERO_CARD.md` §6.
- Полная «карточка героя» — отдельная задача.

## 10. Модели и установка (`audio/qwen-tts`, ревизия 2026.12.05-r1)

- Нода `animastor-voice-ref` — из **подкаталога** репозитория (`install.source.subdirectory`, commit-пин;
  с 2026-12-05 — animastor-worker `3e8faab`, нода 1.1.0); установщик 0.2.11 пишет `.animastor-source.json`,
  проба читает его. Установщик ≥ 0.2.15 обновляет такую ноду на старом commit до пина сам, в том числе в
  mode `existing` (`INSTALLER_ARCHITECTURE.md` §7.13).
- `faster-whisper==1.2.1`, `ctranslate2==4.6.0` (ветка CUDA 12 / cuDNN 9, как torch cu128 образа).
  Путь CUDA на V100 (sm_70) роняет ComfyUI (2026-12-05) — Whisper на CPU int8 по умолчанию (§7.2).
- **Открыто:** Qwen3-TTS грузится в bf16, у V100 (sm_70) нет нативной bf16 — оценить fp16 отдельной задачей.
- **V100 (sm_70): torch не выше 2.10 для сборок CUDA 12.8.** Начиная с PyTorch 2.11 бинарники cu128/cu129 больше не
  содержат Volta (compute capability 7.0) — ради cuDNN 9.15.1; V100 остаётся только на cu126. Значит в образе
  `audio/qwen-tts` либо `torch<=2.10` + cu128, либо cu126-сборка (она публикуется до 2.14 включительно — с 2.15
  cu126 больше не выходит). Обновление образа поднимает torch только по этому правилу; проверка вживую —
  `torch.version.cuda` и `torch.cuda.get_device_capability()` на самой ноде. Источник: release notes PyTorch 2.11.0
  (2026-03-23, «Volta (SM 7.0) GPU support removed from CUDA 12.8 and 12.9 binary builds») и анонс 2026-01-15;
  проверено 2026-11-13. Симптом нарушения — `no kernel image is available for execution on the device` на V100.
- Модель `Systran/faster-whisper-small` (4 файла, ревизия и sha256 закреплены) → `ComfyUI/models/whisper/faster-whisper-small`
  (на E2E это `/home` — переживает перезапуск).
- VRAM: каждый workflow грузит одну 1.7B-модель → `gpu_min_vram_gb` 12 → 8 (оценка, не замер).
- `SaveAudioMP3` и `LoadAudio` — ноды ядра ComfyUI.

## 11. Чего нет (сознательно)

- Нет VoiceDesign на каждый чанк и нет фолбэка на него; нет LLM-переписывания описаний.
- Нет копии 48 кГц; нет кэша референсов на воркере.
- Нет аудио на legacy-оркестрации.
- Нет автоматического создания кандидатов (только явная команда).
- Нет смены модели Whisper без замера (small остаётся, §5.2); нет переписывания `ref_text` designed-кандидата
  распознанным текстом — клон получает фразу-шаблон.
