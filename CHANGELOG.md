# Changelog

All notable changes to Animastor are documented here.

---

## 2026-12-12

### Ассистент пишет поля для моделей только по-английски (`07-agents-and-generators/LANGUAGE_ARCHITECTURE.md` §8)

- Под правило «поля для моделей — на английском» явно подпадают ассистент и ручной ввод, а не только импорт.
  `behaviour.profile`, `name`, `aliases`, `notes`, заголовки и тексты — на языке книги (решение владельца).
- **`@animastor/vbook-runtime` 0.11.1** (не опубликован): `./prompt-lang-lint` и предупреждение `hero_issues`
  `prompt_field_not_english` при чтении книги (`VBOOK_FORMAT_V4.md` §10.3). Исключение — надпись в кавычках в промпте страницы.
- **`@animastor/assistant` 0.7.0** (не опубликован, `architecture/ai-assistant-extraction.md` §14): список полей в
  промпте и в `edit_book`; не английский → один повтор модели → отказ без сохранения, причина на языке интерфейса; при
  успехе сервер сообщает, какие поля записаны по-английски. «Changes applied» локализовано. Тембр, заданный ассистентом,
  получает `timbre_source: 'user'`.
- Фронты: предупреждение в карточке героя показывают оба без правок кода, добавлены тесты (`ANDROID_WEB_PARITY.md`).
- Ветки `feat/assistant-prompt-lang`.

### Редактор: вид карточки страницы в карусели (`05-frontend/VBOOK_V5_API.md` §8)

- Карточка страницы без картинки — «бумажный» фон и `page.text` по центру вместо иконки `image-off`: шрифт с
  засечками, переносы строк как в тексте, длинный текст обрезан многоточием; у обложки первая строка крупнее.
  Плашка «Не сгенерировано» остаётся.
- Метка типа сверху слева у любой карточки страницы по `page_kind`: «Обложка» / «Титул главы» / «Титул части» /
  «Эпиграф», неизвестный `kind` — «Страница»; ключи i18n `page_kind_*` ru/en. Плашку статуса не перекрывает.
- Юнит сцены без картинки — первые строки `unit.text` тем же стилем.
- Android 0.7.1 (32), версия поднята, APK не публиковался. Backend и формат не менялись. Ветки
  `feat/editor-page-cards`.

### Редактор: типографские страницы в карусели (`05-frontend/VBOOK_V5_API.md` §8)

- Страница = один элемент ленты редактора. Лента строится только из `playback_order` (web `editorTape.ts`, Android
  `EditorTape.kt`); ручной обход глав и сцен в карусели и стрелках убран на обоих фронтах.
- Карточка страницы — картинка по пути плеера, «Не сгенерировано», зум. Вместо вкладок — панель страницы; отдельный
  экран web и диалог Android убраны. Таймлайн — озвучка страницы целиком.
- Web без выбранной позиции открывает редактор на первом элементе `playback_order` (обычно обложка), как Android.
- Backend, формат `.vbook` и пакеты `@animastor/*` не менялись. Android 0.7.0 (31) — версия поднята, готово к
  публикации. Ветки `feat/editor-pages-carousel`. Паритет — `ANDROID_WEB_PARITY.md`, GAP — проверка на устройстве.

### Карточка героя: портреты обликов и кандидаты на фронтах (`architecture/IMAGE_REFERENCES.md` §9.5, `05-frontend/HERO_CARD.md` §6)

- Часть «карточка героя» этапа 4 сделана в web и Android на маршрутах этапа 1 (backend deploy-f91f64d): полоса портретов
  обликов, вердикт кандидатов словами, закрепление, override с подтверждением, ручная серия, загрузка, «Создать заново».
- Уточнено поведение: кроп лица — квадрат со сдвигом 45 % (не от верха); команды скрыты только при `state: ok`;
  облику на базовой внешности серия и «Снять» не предлагаются; опрос 3 с — только пока `pending` и блок открыт.
- Остаток этапа 4 (селектор профиля книги, «Перегенерировать N кадров», строка портрета в панели) — после этапов 2–3.
- animastor-web `9217ee0`, `f4e0799` (merge `7b42d1b`); animastor-android `083cdaa`, `d1e6b8d` (merge `4f3ab4f`),
  0.6.0 (30). Паритет — `ANDROID_WEB_PARITY.md`, решение 2026-12-12, п. 12 закрыт.

### Hotfix: ручная серия портрета от вошедшего пользователя (`architecture/IMAGE_REFERENCES.md` §6.4)

- `POST …/heroes/:heroId/image-refs/candidates` в проде (deploy-3e8ffb1) отдавал вошедшему пользователю 401
  «no user for the command». Причина: маршрут читал `req.user.user_id`, а сессия `@animastor/auth` даёт `userId`.
- Исправлено в `image-ref-routes`, `voice-routes` и `routes` (generate / cancel / stop). Последние два работали через
  запасной вариант — владельца пространства, теперь команда записывается на вошедшего участника.
- Тест использует настоящую форму сессии.

### Установщик: правило пина ComfyUI (D1) и задача «не обновлять ComfyUI платформы» (`04-planning/INSTALLER_ARCHITECTURE.md` §7.15, §13, §25)

- Решение: пин ComfyUI (`pin` / `min_version` / `max_tested_version`) в install-манифест — **только вместе** с двумя
  изменениями установщика. До этого `runtime_requirements.comfyui` остаётся `pin: null` с одним
  `known_working_reference`. Изменения:
  - (в) `--yes` и записанные решения не обновляют и не даунгрейдят ComfyUI;
  - (г) движок не обновляет ComfyUI, если владелец `foreign` (платформа).
- Задача (в)+(г) оформлена в §7.15, статус planned, код не менялся. Повод: на image-ноде 12.12 в `install-state.json`
  записано `decisions.comfyui_update: "yes"`, хотя ComfyUI не обновлялся. Пока пина нет, эта запись безвредна.
  Разбор — `reports/2026-12-11/image-refs-stage1-release.md` E.6.

## 2026-12-11

### Референсы изображений, этап 1: портреты обликов (`architecture/IMAGE_REFERENCES.md` §0, §6.4, §9.4; ветки `feat/image-refs-stage1`, влиты в main 11.12.2026)

- **Ядро `@animastor/orchestration` 2.2.0** (опубликован 11.12.2026): kind `image_reference` (`gpu:image`, NON_SCENE, 15 мин),
  миграция `007-image-reference`, переход «серия» (второй кандидат — только если первый не `approved`) —
  `ORCHESTRATION_V2.md`, дополнение 2026-12-11.
- **`@animastor/vbook-runtime` 0.11.0** (опубликован 11.12.2026): порт `image-refs.cjs`; поля `imageRef` `origin`,
  `auto_verdict`, `appearance_sha256`; `state` портрета `ok | missing | mismatch | outdated` — `VBOOK_FORMAT_V4.md`
  §5.3, §8.2. **`@animastor/editor` 0.10.0**: `looks[].image_ref.state`.
- **backend:** workflow `img-qwen-image-portrait` + коннектор `conn-image-reference`, кандидаты в
  `refs/images/<hero>/`, вердикт по `check` узла (политика 1), ручная серия `m-<s>-<n>` (≤ 2 серии в сутки на облик),
  закрепление, `auto-reset`, загрузка **без проверки лица** (`review`), маршруты §6.4 и списка `image_refs[]`
  (`HERO_CARD.md` §6); 409 с причиной для эпизодических героев (`image_reference_episodic`) и облика на базовой
  внешности (`image_reference_uses_base`). Манифест `image/qwen-image-edit` r4 (+ Turbo-LoRA).
- Workflow портрета назван `img-qwen-image-portrait` (Qwen-Image 2512, не Edit), прежнее имя `img-qwen-edit-portrait`
  осталось только в манифесте r2 этапа 0. `refs/` живёт как `voices/`: «Очистить кэш» и cleanup-service его не
  трогают, удаляется только с книгой (§6.1); счёт ручных серий после очистки кэша начинается заново.
- Решения проекта этапа 1 — `IMAGE_REFERENCES.md` §9.4. Паритет: `ANDROID_WEB_PARITY.md` п. 12 — маршруты есть,
  Android вызывает только загрузку (GAP до этапа 4).
- animastor-backend `8f7b413` (пакеты), `6d7f426` (backend), `e5825786` (имя workflow, r4, тесты `refs/`), `fa1cf28b`
  (editor → runtime из реестра), `7dddd6ef` (backend → пакеты из реестра). Пакеты runtime 0.11.0, ядро 2.2.0,
  editor 0.10.0 опубликованы 11.12.2026 (`npm pack` из реестра совпадает с веткой байт в байт). Выкатка backend —
  `reports/2026-12-11/image-refs-stage1-release.md`.

### Референсы изображений: решения по итогам этапа 0, этап 0 закрыт (`architecture/IMAGE_REFERENCES.md` §0, §3.2, §5.3, §8, §9, §10, §12)

- Решения владельца 11.12.2026 по вопросам В7–В9 мини-прогона (§10 закрыт):
  - **Р16 (новая редакция):** портрет-референс рисует Qwen-Image 2512 (txt2img, промпт портрета v2), кадры профиля
    `reference` — Edit-2511; «одна модель на книгу» — про кадры, портрет — внутренний реф;
  - **Р4 (новая редакция), Р17:** VLM-судьи на этапе 1 нет. Кандидат портрета проверяется кодом: ровно одно лицо
    (детектор OpenCV YuNet, MIT), доля лица в кадре, кадр не чёрный и не пустой. Вердикт `approved` (доля ≥ 30 %) |
    `review` (20–30 %) | `retry_needed`, по образцу `candidateVerdict` голоса; качество лица смотрит человек в
    карточке героя;
  - **Р18:** VLM-судья (Qwen2.5-VL, `transformers`) — позже, результаты этапа 0 записаны в §12;
  - **Р19:** энкодер профилей `image/qwen-image` и `image/qwen-image-edit` — `Mungert/Qwen2.5-VL-7B-Instruct-GGUF`
    q8_0 rev `836d917` (sha256 `0e7c41be…`, 8 098 525 088 Б, apache-2.0), mmproj тот же.
- Калибровка проверки на VPS по 59 картинкам спайков и этапа 0 (§9.3): крупные планы 39–56 % → `approved` 12/12,
  полный рост 10–11 % → `retry_needed` 4/4, кадры 0–4 % → `retry_needed` 43/43.
- Этап 0 (§9.1), ветки `feat/image-refs-stage0` влиты в main:
  - animastor-worker `c9f149e` (main `6f8f118`) — узел `animastor-image-ref` 0.2.0: проверка лица кодом, PNG `tEXt` схемы
    `animastor.image_ref.v2`, `opencv-python-headless==4.11.0.86`; VLM-код и колесо `llama-cpp-python` убраны;
  - animastor-backend `d2e6b8d` + `dac0983` (main `665687a`) — манифест `image/qwen-image-edit` r2 (UNet 2512 для портретов, YuNet, энкодер
    Mungert, узел на `c9f149e`), `image/qwen-image` r 2026.12.11-r1 (энкодер Mungert);
  - animastor-gpu-hub `ca940b9` (main `22494d6`) — закрепление артефактов.
- Не выкатывалось: gpu-hub и установка узла на image-ноды — отдельно с владельцем.
- План (§9): этап 0 сокращён до узла проверки кодом; итог ≈ 20–28 дней работы агента (было ≈ 21–30).

### Референсы изображений: итоги мини-прогона этапа 0 (`architecture/IMAGE_REFERENCES.md` §9.2, §10)

- Прогон на image-ноде (A100) прошёл: 17 из 17 кадров. ComfyUI, его модели и узлы не менялись.
- Р16 не подтверждено: портреты Edit-2511 quality хуже портретов 2512 (искажения лица, «пластиковая» кожа). Вопрос
  возвращён владельцу — В7, рекомендация: портрет рисует 2512.
- Судья: бэкенд `llama_cpp` падает на CPU ноды (SIGILL, колесо собрано с AVX-512), `transformers` работает
  (ответ ≈ 2 с, помещается в VRAM рядом с Edit) — В8. Судья пропускает портреты в полный рост и искажённые лица,
  пол и возраст не оценивает — В9.
- animastor-worker `d3f47c6` (ветка `feat/image-refs-stage0`): разбор ответа судьи принимает формы JSON, которые
  Qwen2.5-VL выдаёт под `transformers`.
- Энкодер на ноде — файл Mungert q8_0 (sha256 `0e7c41be…`), не ggml-org из манифеста.
- Ветки этапа 0 не вливаются в main до решений по В7–В9.

### Референсы изображений: этап 0 подготовлен (`architecture/IMAGE_REFERENCES.md` §9.1)

- Ветки `feat/image-refs-stage0` (в main не влиты, ждут мини-прогона на ноде):
  - animastor-worker `30fa9db` — узел `animastor-image-ref` 0.1.0 (VLM-судья, PNG `tEXt`);
  - animastor-backend `547f105` — манифест установки `image/qwen-image-edit`, `status: internal`;
  - animastor-gpu-hub `b66cc74` — перезакрепление артефактов на эти ветки.
- Канонические workflow Edit и их `baseline_sha256` перенесены на этап 2. Загрузчик требует коннектор на каждый
  workflow, без него backend не стартует.
- Энкодер на image-ноде по размеру совпадает с файлом Mungert q8_0, а не ggml-org из манифеста. sha256 проверяет
  мини-прогон.
- Архив мини-прогона: `reports/2026-12-11/image-refs-stage0/image-refs-stage0.zip`. Состав: портрет Edit quality
  против 2512, 2 seed на Q1–Q3, судья обоими бэкендами.

### Одежда с цветом и фасоном, приметы без гипертрофии (`architecture/IMAGE_REFERENCES.md` §11; backend deploy-0321985)

- Промпты анализа героев — `ai/rules/characters.md` и `ai/rules/imagined_passport.md`: поле `clothes` требует
  цвет и фасон каждой вещи (`light grey button-up shirt, dark navy trousers, brown leather shoes`); общие слова
  (`plain shirt`, `simple clothes`, `dark clothes`, `modest dress`) запрещены — иначе Edit-2511 меняет цвет и
  форму вещи от кадра к кадру. Общий блок «Distinctive marks — softly, and only when they matter»: примета
  называется мягко и только когда она важна, интенсивность (`deep`, `prominent`, `angry`, `jagged`) запрещена,
  `video_tokens` предпочитают нейтральные якоря. `appearance_search.md` не менялся.
- `@animastor/vbook-runtime` 0.10.4 (опубликован): детерминированная очистка примет на write barrier
  (`cleanAppearanceMarks`, версия правил 2). Складка/борозда/линия между (над) бровями → `slight frown lines`;
  у шрама снимается только усилитель, длина и форма сохраняются; у родинки размер → `small`, цвет остаётся;
  морщины и линии не трогаются — возраст героя сохраняется. Очищаются только поля анализа
  (`passport.appearance`, `scene.look_patch[hero].appearance`) с origin `text | imagined | web`; origin `user`
  не переписывается. Версия правил хранится в `appearance_rules_version`.
- Профильный документ анализа героев — `07-agents-and-generators/GENERATORS.md` (правило одежды и примет).
  `cleanLook` — для обликов, которые пишет анализ (`look_patch` сейчас; предложенные облики — этап 2 придуманных
  паспортов), в редактор не подключается: облик из редактора — ввод пользователя.
- Backend на `@animastor/vbook-runtime@^0.10.4`; `scripts/test-backend.sh --install-packages` — 3499 passing,
  0 failing, 10/10 пакетных сьютов.

### Референсы изображений: решения владельца по вопросам ADR (`architecture/IMAGE_REFERENCES.md` §0.1, Р8–Р16)

- Подтверждены трактовки проекта: seed — от id кадра и номера явной перегенерации, повтор при сбое seed не меняет,
  seed не входит в `part_hash` (Р8); «эпизодический» — без файла героя с паспортом или с пустым `appearance` (Р9);
  облик с внешностью базового использует базовый референс (Р10); смена режима `quality` ↔ `draft` устаревает кадры,
  как смена профиля (Р11).
- Вопросы §10 закрыты: `unit.heroes` — позже, VBook v5 (Р12); в карточке героя — кроп лица с референса, версия в
  одежде — только если кроп не устроит (Р13); кандидаты серии — последовательно, как у голоса (Р14); 3+ героя —
  два главных с рефами, остальные текстом, `refs_truncated` (Р15); портрет — Edit-2511 `quality` при подтверждении
  мини-прогоном этапа 0 (Р16).
- Код не менялся. Этап 0 (манифест gpu-hub, узел судьи, мини-прогон) — ветки `feat/image-refs-stage0`.

## 2026-12-10

### Референсы изображений героев — ADR `IMAGE_REFERENCES.md` (**Accepted**, реализация не начата; ветка docs `docs/image-references`)

- Решения владельца Р1–Р7 от 10.12 (`architecture/IMAGE_REFERENCES.md` §0, нормативно):
  - **профиль картинок на книгу** — `book_layer_config.config.image_profile`: `passport` (текущий `qwen-image` +
    `img-qwen-image`, без изменений) | `reference` (только Qwen-Image-Edit-2511 для всех кадров книги, ≤ 2
    портрета героев кадра из `unit.state`). Смена профиля → все image- и video-кадры книги устаревают,
    перегенерация по команде;
  - режим `reference`: `quality` (20 шагов, cfg 4, по умолчанию) | `draft` (Lightning, 4 шага, cfg 1);
  - портрет-референс — `appearance` облика без одежды + close-up-суффикс; в кадре референс отвечает только за
    лицо и волосы. Референс создаётся на базовый облик и на каждый облик, по мере появления героя в генерируемых
    сценах;
  - механика как у автореференса голоса: 2 кандидата, ≤ 2 серии в сутки на облик, автозакрепление лучшего по
    VLM-судье (Qwen2.5-VL). Провал → 409, фолбэка на паспорт нет. AuraFace — позже;
  - seed на кадр детерминирован и пишется в метаданные. Таймаут image-задачи ≥ 5 мин. Манифест gpu-hub:
    Edit-2511 Q4_K_M + Lightning LoRA + mmproj;
  - эпизодические герои — без референса.
- План этапов 0–4 с оценками по репо и тестам — §9, ≈ 21–30 дней работы агента. Отличие от оценки разведки: worker
  не S ≈ 0, а M — нужен свой ComfyUI-узел VLM-судьи (`animastor-image-ref`), такого узла нет.
- Открытые вопросы — §10: явное поле героев кадра вместо `unit.state`; портрет без одежды в карточке; 3+ героя в
  кадре; модель портрета; кандидаты параллельно или последовательно; устаревание при смене режима.
- Отдельная задача (§11): шаг анализа — одежда облика с цветом и фасоном, приметы без формулировок, которые дают
  артефакты (`faint crease`).
- Код, API и форматы пока не менялись. `VBOOK_FORMAT_V4.md` §5.3 — ссылка на ADR.
- Основание: `reports/2026-12-07/image-references-recon.md` §C12–C14, `reports/2026-12-10/image-refs-spike.md`,
  `image-refs-spike-2.md`, `image-unit-participants-release.md`.

### Промпт картинки: герои кадра, а не сцены; `unit.state` в промпте (backend `3ed349b`, выкачено 2026-12-10: `deploy-3ed349b`, `sha256:cedfd45a…8e01`)

- Прод-дефект из спайка `reports/2026-12-10/image-refs-spike.md` §3, §5 п.4. `buildCharacters` брал паспорта всех
  `scene.participants`: в кадр «Юра один» попадал паспорт Светланы, отсюда химеры и лишние люди.
- Решение: герои кадра = ключи `unit.state` (визуальный шаг пишет их для героев, присутствующих в IU). Без них —
  `scene.participants`, как раньше. По тексту промпта не угадываем. Эмоция героя: `unit.state` → `scene.state` →
  `chapter.state`.
- Инвалидация: промпт меняется → `part_hash` кадра новый → кадр и видео сцены устаревают (v2). Dirty grammar
  `@animastor/generation` **0.3.1** (опубликован 2026-12-10, backend `^0.3.1`): `unit.state` → image + video,
  без audio; `scene.resolved_looks` включает героев из `unit.state`.
- Мелочь: у строки паспорта убирается конечная пунктуация — `…leather shoes., thoughtful` → `…leather shoes, thoughtful`
  (и перед следующим героем).
- Фронты не меняются: паритет не затронут. Отчёты: `reports/2026-12-10/image-unit-participants.md`, `…-release.md`.
- Документы: `architecture/VBOOK_BEHAVIOUR.md` §3, §5, §6; `07-agents-and-generators/IMAGINATION_UNIT.md`.

### Плеер: черновой просмотр несгенерированного, без mp3-заглушек (VBook 5, решения 21 (поправка) и 23; ветки `feat/player-preview` backend, web, android)

- **Решение 21, поправка:** «готово» и «можно показать» — разные вещи. Готовность для прогресса, экспорта, склейки,
  «Сохранить видео», навигатора и генератора — без изменений. Плеер показывает несгенерированное черновиком: сцена —
  тишина на таймере, субтитры и кадры сторибоарда, «Не сгенерировано» на юните без картинки; страница — её текст
  поверх штор. Метка «Черновик»; подсказка «Начните генерацию…» — только когда нет ни готового, ни черновика.
- **Решение 23:** mp3-заглушек тишины больше нет — импорт, bootstrap TXT и окна генерации их не создают; удалены
  `placeholder-audio.js`, `audio/silence.js`, запись маркера, состояние готовности `placeholder`,
  `assets-state.audio_placeholder`. Оценка длительности по тексту — `services/text-duration.js` (сцена без текста →
  0, раньше 5 с). Синтетические строки `stale` с `build_id NULL` не создаются без строк своего build. Старые
  заглушки читаются как `stale` (`legacy_placeholder`); чистка прода — `scripts/purge-legacy-placeholders.cjs`
  (dry-run / `--yes`, запускает владелец).
- `GET /playback-queue` (`@animastor/player` **0.4.0**): у элемента `mode` (`ready | preview | none`),
  `preview_duration_sec`, у страницы `preview_text`; в корне счётчик `preview`. `playable`, `total` — без изменений.
- Удаление книги: `animastor:vbook-scene-idx:<book_id>` в каскаде Redis (`book-redis.bookKeyPatterns`,
  проверка `scripts/delete-book.cjs`).
- Web `@animastor/web-player` **0.3.0**, android **0.5.0 (29)** — одинаково (`ANDROID_WEB_PARITY.md`, решение
  2026-12-10).
- Документы: `architecture/VBOOK_FORMAT_V5.md` §1 (решения 20, 21, 23), §5.1, §10.7; `05-frontend/VBOOK_V5_API.md`
  §1, §4.1, §4.3, §4.5; `05-frontend/PLAYER_STATE.md` «Черновой просмотр»; `architecture/ANDROID_WEB_PARITY.md`.

## 2026-12-09

### Плеер: «Не сгенерировано» не перекрывает подсказку «Генератор» (web `@animastor/web-player` 0.2.1 `a37451e`, android 0.4.1 (28) `b0a658b`; `05-frontend/PLAYER_STATE.md` «Подсказка и бейдж «Не сгенерировано»», `architecture/ANDROID_WEB_PARITY.md`)

- Баг после VBook 5 (скриншот владельца 09.12, книга без сгенерированного): в центре сцены одновременно бейдж
  «НЕ СГЕНЕРИРОВАНО» и подсказка «Начните генерацию… «Генератор»» (бейдж перекрывал подсказку), под кнопками ещё раз
  «Не сгенерировано».
- В очереди `GET /playback-queue` нет ни одного `playable` → в центре только подсказка, без бейджа; строка статуса
  одна — «Не сгенерировано» (не повторяет подсказку).
- Есть играемые, а текущий элемент не сгенерирован → бейдж вверху сцены (не по центру — не закрывает картинку и
  подсказки); статус — фаза плеера, без второго «Не сгенерировано».
- Готовность на клиенте не вычисляется: вход решения — число играемых элементов очереди и флаги движка (сами из
  `state` очереди / сторибоарда). Чистые функции web `playOverlay.ts` ↔ android `PlayOverlay.kt`, одинаковые случаи
  в тестах (`playOverlay.test.tsx`, `PlayOverlayTest`).

### VBook v5, шаг 6 — промпты, примеры, остатки v4 (ветка `animastor-backend` `feat/vbook-v5`; `architecture/VBOOK_FORMAT_V5.md` §10.6, `05-frontend/VBOOK_V5_API.md` §6, `architecture/BOOTSTRAP_IDEMPOTENCY.md`)

- Модель больше не учат формату v4. `ai/rules/scenes.md`: обложку, титулы частей и глав, эпиграфы частей строит
  система, модель возвращает только сцены текста (без сцен-титулов, сцен-обложек, юнитов типографики);
  `video_action_reconciliation.md` — без «typography / title card». `ai/examples/**` — книга VBook 5 (обложка и
  титулы — страницы), смысл `behaviour-rules.json` сохранён.
- Ассистент (`@animastor/assistant` 0.6.0): промпт режима Edit по v5 — главы только настоящие, путь сцены без
  сдвига на обложку/титул, страницы только `/pages/<page_id>/<поле>`, подписи серверные, `display_label` /
  `playback_order` не патчатся. В контекст добавлена **карта книги** (подпись → путь каждого элемента порядка
  воспроизведения). Путь страницы по месту хранения (`/book/cover/…`, `/chapters/<i>/title_page/…`) читается как
  `/pages/<page_id>/<поле>` (те же поля, пересборка промпта) — так писала настоящая модель в самопроверке; вся
  страница или несуществующая по такому пути — отказ с подсказкой пути по id.
- Контракт очереди (`VBOOK_V5_API.md` §4): в корне нет `windows_done` (пример был снят с мока теста); фактические
  поля окна — `total_scenes`, `started_scenes`, `ready_scenes`, `next_idx`.
- Ответы `/bootstrap` и `/bootstrap-next-window`: алиас `chapters[].chapter` удалён, главы — в наборе полей
  `GET /book` (клиенты список не читают).
- Служебный скрипт `backend/scripts/delete-book.cjs` (`--dry-run` / `--yes`): тот же каскад удаления, что у
  `DELETE /book/:id`, для названных книг — для книг VBook 4, которые v5 не открывает.

## 2026-12-08

### VBook v5, шаг 5 — web на контракте v5 (ветка `animastor-web` `feat/vbook-v5`, не влита; `05-frontend/VBOOK_V5_API.md` §7, `architecture/ANDROID_WEB_PARITY.md` «VBook 5 — шаг 5 (web) → шаг 6 (Android)», `05-frontend/PLAYER_STATE.md` «VBook 5: очередь с сервера»)

- Тонкий клиент: порядок, подписи, готовность, длительности и версии медиа web берёт только с сервера; модели
  старого формата (`scene_list`, `is_special`, `display_number`, `display_index`, `chapter_title`, `*_real`,
  `total_chunks`, `chunk_id`, `sceneRefs()`) удалены.
- Плеер (`@animastor/web-player` 0.2.0): очередь только `GET /playback-queue`, неиграемое пропускается; страница —
  картинка на `duration_sec`, без картинки — шторы; фон — `background.image`; кэш по полному URL с `?v=`; позиция —
  пара элемента (страница тоже); `/status` и обложка-глава не используются.
- Навигатор (`@animastor/web-navigator` 0.2.0): строки из `playback_order` (страницы — свои строки), главы по
  `display_label`, состояние строки — `state` очереди, миниатюры — `image.url` сторибоарда.
- Генератор (`@animastor/web-generator` 0.5.0, `@animastor/web-generator-config` 0.2.0): «сцены N/M · страницы N/M»
  из `items`, подписи по `label`, строка «что готово» из `assets-state`, скоуп от позиции-страницы, без строк и
  отмены `cover`; `layer_config` — из `GET /book`, `409 book_not_registered` — понятный текст.
- Редактор: панель страницы (`PATCH /pages/:pageId`), «Добавить / Удалить обложку» (с подтверждением, неполная
  очистка показывается), название главы — `title`, «Пересобрать титул» — только явным действием с подтверждением.
- Android — шаг 5b закрыл паритет в той же задаче (ниже). Пакеты web — публикация владельцем.

### VBook v5, шаг 5b — Android на контракте v5 (ветка `animastor-android` `feat/vbook-v5`; `05-frontend/VBOOK_V5_API.md` §1–§7, `architecture/ANDROID_WEB_PARITY.md` «VBook 5 — шаг 5 (web) → шаг 6 (Android)»)

- Тонкий клиент, как web: порядок `playback_order`, подписи `label` / `display_label`, готовность `state` / `playable`,
  `duration_sec` и версии медиа — только с сервера; клиент не нумерует, не собирает URL и не выводит готовность сам.
- Удалены `ChunkResponse.kt` и `/chunk/*`, `GET /book/{id}/cover` и обложка-битмап, lazy-parse, `cover_iu_*`,
  `total_chunks`, `*_real`, `scene_list`, `is_special`, `display_number`, `display_index`, `chapter_title`,
  `chapter_index`, `chunk_id`, обход `sceneRefs`, глава-обложка, строки и `cancel-worker type:"cover"`.
- Плеер: очередь только из `GET /playback-queue`; страница — одна картинка на `duration_sec` и её аудио, без
  картинки — шторы; фон — `background.image`; кэш по полному URL `?v=`; позиция — пара `gen_chapter_id` /
  `gen_scene_id` (страница — `_pages` / `page_id`), мягкое перечитывание очереди.
- Навигатор: строки из `playback_order`, главы по `display_label`, страницы отдельными строками, состояние — `state`
  очереди, миниатюры — `image.url` сторибоарда; генератор: «сцены N/M · страницы N/M», подписи `label`, v5
  `assets-state`, скоуп от страницы, `layer_config_not_registered`; редактор: панель страницы, обложка add/delete
  с `cleanup`, «Пересобрать титул», глава — `title`; ассистент и карточка героя — подписи с сервера.
- Android 0.4.0 (27), `b482c03`..`dfcef0a`; `testDebugUnitTest` 435/0, `./apk-build.sh release` OK; смоук на тестовом
  стеке совпал с web (22 элемента `playback_order`, playable 0, шторы, те же подписи). Отчёт —
  `reports/2026-12-08/v5-step5-android.md`.

## 2026-12-07

### VBook v5, шаг 4c — единый источник истины: готовность, плеер, сохранение книги (ветка `feat/vbook-v5`, не влита; `architecture/VBOOK_FORMAT_V5.md` решения 20–22, §10.5; `05-frontend/VBOOK_V5_API.md` §1, §2, §4, §6, §7)

- Готовность одна на всю систему (решение 20): готово ⇔ результат принят оркестрацией v2 **и** хэш совпадает с
  текущим содержимым **и** файл на диске; placeholder-аудио никогда не готово. Плеер (`/status`, `/playback-queue`,
  `/assets-state`, сторибоард), прогресс генерации и экспорт отвечают одной функцией (`services/readiness.js`).
- Плеер (решение 21): очередь только из `GET /playback-queue` — `state`, `playable`, точная `duration_sec`, URL медиа
  с версией `?v=`; несгенерированное пропускается, страница без аудио с готовой картинкой держится `hold_seconds`
  (5 с). Картинки отдаются по точному имени с `ETag` / `Cache-Control` / `304`. Элемент, хэш которого нельзя
  вычислить (голос без референса), не готов (`stale`, подтверждено владельцем 8.12).
- Хранение (решение 22): текст, юниты, порядок и страницы — только JSON книги; PG `image_units` — только тайминги;
  сторибоард и `/timings` ничего не пишут. Redis — только временное: записи-чанки `animastor:chunk:*` и маршруты
  `GET /chunk/:id*` удалены (**ломающее** для android, `BackendApi.kt:15–39`). `layer_config` — только PG; импорт
  `.vbook` заполняет его один раз; `PUT /layer-config` для незарегистрированной книги — `409`.
- Сохранение книги одним путём `book-persist` (редактор, ассистент, импорт `.vbook` новой книги, окна bootstrap
  TXT — 8.12): правка ассистента теперь видна в сторибоарде,
  помечает сцену грязной, удаление сцены ассистентом чистит её файлы, строки PG и ключи Redis.
- Аудио: приём пишет точную длительность ffprobe; сборка аудио книги берёт только готовое и переиспользует файл
  только при совпадении манифеста входов.
- «Очистить кэш» удаляет и строки оркестрации `gen_*`, и блокировку сборки видео книги; после очистки не готово
  ничего.
- Пакеты `@animastor/player` **0.3.0**, `@animastor/vbook-runtime` **0.10.3**, `@animastor/editor` **0.9.0**,
  `@animastor/assistant` **0.5.0** — публикация владельцем.

### VBook v5, шаг 4b — плеер, обложка, титулы, контракт для фронтов (ветка `feat/vbook-v5`, не влита; `architecture/VBOOK_FORMAT_V5.md` §10.4, `05-frontend/VBOOK_V5_API.md`)

- Плеер: очередь `GET /api/v1/book/:bookId/playback-queue` по порядку воспроизведения. Страница — одна картинка на
  всю длительность со своим аудио; длительность — длина аудио, иначе `hold_seconds`, иначе 5 с; нет картинки —
  `image: null` (шторы); фон до старта — картинка обложки. `GET /book/:id/chunks` и `cover_iu_*` удалены;
  `assets-state` считает сцены и страницы раздельно.
- Редактор: «Удалить обложку» (`DELETE /book/:id/cover`, файлы обложки удаляются) и «Пересобрать титул» главы
  (`POST /book/:id/chapters/:chapterId/title-page/rebuild`); смена названия главы титул сама не меняет.
- Прогресс: сцены и страницы считаются раздельно (`by_layer.*.items`).
- Карта детектора хранится как кэш анализа `book.json.analysis.structure_map`, а не в `structure.chapters`.
- Название части на отдельной строке входит в диапазон страницы части — аудит покрытия больше не считает его пробелом.
- Контракт для web и android — `05-frontend/VBOOK_V5_API.md` (примеры ответов, ломающие изменения и замены,
  работы шага 5 по экранам). Язык подписей — язык книги.
- Пакеты `@animastor/player` **0.2.0**, `@animastor/editor` **0.8.0**, `@animastor/vbook-runtime` **0.10.2** —
  публикация владельцем.

### VBook v5, шаг 4 — `GET /book`, страницы в редакторе и ассистенте, подписи прогресса (ветка `feat/vbook-v5`, не влита; `architecture/VBOOK_FORMAT_V5.md` §5, §8, §9, §10.3)

- `GET /book`: `playback_order[]` (обложка → страницы части → титул главы → сцены, у каждого элемента `label`) и
  `display_label` у глав, сцен и страниц. Убраны `scene_list`, `is_special`, `display_number`, `display_index`,
  заполнение `chapter_title` из `chapter.intro`. `PUT /book` вычисляемые поля не сохраняет.
- Страницы: `PATCH /api/v1/book/:bookId/pages/:pageId` (текст, текст для голоса, голос, стиль, промпт,
  `hold_seconds`, `audio: null`) и «Добавить обложку» `POST /api/v1/book/:bookId/cover` `{ title, author }`.
  Правка текста или стиля пересобирает промпт картинки; устаревает только нужный слой.
- Поле главы — `title` (`chapter_title` от старых клиентов принимается). `GET /book/:id/cover` и
  `cancel-worker type:'cover'` удалены.
- Прогресс генерации: подписи глав, сцен и страниц на языке книги («Титул: Глава первая», «Обложка»), у каждой строки
  `scenes[]` — `label`; «Chapter N» по индексу больше не строится.
- Ассистент: позиция называется подписями v5, страница правится путями `/pages/<page_id>/<поле>`.
- Сводки импорта отдают `display_label` главы. Мёртвый `ai-service.refineDraft` удалён.
- Пакеты `@animastor/editor` **0.7.0** и `@animastor/assistant` **0.4.0** — публикация владельцем.

### VBook v5, шаг 3 — генерация страниц и склейка по порядку воспроизведения (ветка `feat/vbook-v5`, не влита; `architecture/VBOOK_FORMAT_V5.md` §6, §10.2)

- Решения владельца 18–19 (`@animastor/vbook-runtime` **0.10.1**): текст для голоса страницы — строки соединяются
  пробелом или точкой, капс → обычный регистр (римские цифры как есть, автор обложки — слова с заглавной); картинка и
  подпись — как в книге.
- Страницы генерируются как пара `_pages` / `page_id`: аудио (`{book}__pages_{pg}.mp3`, голос `audio.voice`) и одна
  картинка (`unit_key "page"`, `{book}__pages_{pg}_page.png`); видео страниц не планируется. Скоуп «глава» берёт
  титул главы и страницы части, если глава первая в части; «с текущей позиции» — по порядку воспроизведения.
- Склейка mp3 и mp4 (`GET /audio`, `GET /export`, «Сохранить видео») и `GET /storyboard` — по порядку воспроизведения.
  Страница без аудио держится `hold_seconds` или `PAGE_HOLD_SECONDS` (env backend, 5 с): в mp3 тишина, в mp4 её
  картинка; нет картинки — чёрный кадр. Сцена с аудио без видео — чёрный кадр вместо выпадения (видео больше не
  уезжает от звука); сцена без аудио пропускается в обеих дорожках.
- Чанки Redis и счётчики окна — по порядку воспроизведения; записи страниц `animastor:chunk:{book}__pages_{pg}_0001`.
- Инвалидация страниц: `text`/`style`/`image.prompt` → картинка, `audio.text`/`audio.voice` → аудио.
- `@animastor/contracts` проверен, не меняется: разбор assetId страницы неверный, но путь v2 его не использует.
- Публикация runtime 0.10.1 — владельцем.

### VBook v5, шаг 2 — ядро формата (ветка `feat/vbook-v5`, не влита; `architecture/VBOOK_FORMAT_V5.md` §10.1)

- `@animastor/vbook-runtime` **0.10.0** (ломающая): книги пишутся и читаются только как `vbook_version = 5`; книга v4
  → `unsupported_vbook_version` (`supported: 5`). Схемы `vbook-bundle-5` + `vbook-page-5`. Страницы (`book.json.cover`,
  `structure.parts[].title_page` / `epigraph_page`, `chapter.title_page`), настоящие главы с `segment_index` и типом
  как в книге, `collectScenes` (только сцены) / `collectPages` / `collectPlaybackOrder`, хелпер подписей `labels`.
  Удалены сцены-интро, глава-обложка, юниты `typography`, lazy-parse, `has_prologue`/`has_epilogue`,
  `collectSceneList`.
- `@animastor/ai-analysis` 0.5.0: эпиграф части (`parts[].epigraph`), тип `preface`, отдельная строка названия
  части. `@animastor/parser` 0.1.3: `preface` в типах сегментов.
- backend (ветка): удалены маршруты `lazy-parse`, `lazy-parse-to`; bootstrap идёт по `segment_index`.
- Шаги 2–5 выходят одним релизом (backend + web + APK); до него прод остаётся на VBook 4. Публикация пакетов —
  владельцем.

### VBook v5, шаг 1 — детектор структуры влит в `main` backend (отдельный релиз, `architecture/VBOOK_FORMAT_V5.md` §7)

- `feat/v5-structure-detector` влита в `main` `animastor-backend` (`--no-ff`); пакеты `@animastor/ai-analysis` 0.4.0 и
  `@animastor/parser` 0.1.2 опубликованы в npm, backend берёт их из реестра (`^0.4.0` / `^0.1.2`, lock без `file:`).
  Формат книги не меняется — это по-прежнему VBook 4; меняется то, что детектор отдаёт импорту.
- **Что заметно в v4 после выкатки** (новые импорты; уже созданные книги не меняются):
  - глава сразу после строки «Часть …» больше не теряется — раньше её текст выпадал из книги целиком (детерминированный
    путь и `ai-merge`, в том числе «ЧАСТЬ ПЕРВАЯ» капсом);
  - текст без структуры (`body`/`poem`) больше не получает титул «Глава» (раньше — титул «Глава» без номера);
  - у частей полное имя: `structure.parts[].name` = строка из книги («Часть первая»), а не «первая»; плюс `label`,
    `number_text`, `title`, `header_line`, `start_offset`, `first_segment_index`; строка части вырезается из текста
    окна по `header_line`;
  - названия глав после римского или словесного номера чистые: «Глава III. Земля» → название «Земля» (раньше
    «III. Земля»).
- Номер в титуле v4 по-прежнему порядковый (`number`); номер как в книге (`number_text`) детектор уже отдаёт, а
  показывать его начнёт v5 (шаг 2).

## 2026-12-06

### VBook v5 — ADR: страницы, настоящие главы и сцены (`architecture/VBOOK_FORMAT_V5.md`, решение принято)

- **Решение владельца 06.12** (основа — разведка `reports/2026-12-06/cover-typography-recon.md`): обложка, титул главы
  и титул части — отдельная сущность «страница» (`book.cover`, `part.title_page`, `chapter.title_page`), не глава и не
  сцена. Главы — только настоящие разделы текста, сцены нумеруются с 1. Номер главы — как в книге (`number_text`),
  порядок — `chapters_order`, у bootstrap — `segment_index` вместо `chapter_index`. Пролог/эпилог/служебные разделы
  не нумеруются, `body` — без подписи и титула. Страница — статичная картинка + озвучка диктором, клип собирается
  ffmpeg при склейке (без GPU), без озвучки держится 5 с. Порядок воспроизведения и подписи считает сервер
  (`collectPlaybackOrder`, хелпер `labels`). Совместимости с v4 нет, книги перегенерируются. Список удаляемого — §9,
  шаги 0–7 — §10.
- **Пометки «в v5 заменяется»** (старый текст не переписан): `04-planning/TXT_IMPORT_STRUCTURE_V2.md` (шапка, §4, §7),
  `architecture/ORCHESTRATION_V2.md` §9 и п. «Обложка» этапа 2, `architecture/BOOTSTRAP_IDEMPOTENCY.md` (глава по
  `chapter_index`), `DONT_DO.md` №13, `05-frontend/PLAYER_STATE.md` §3, `frontend-backend-audit.md` F5/F7/N3,
  шапка `architecture/VBOOK_FORMAT_V4.md`; v5 и v4 добавлены в `DOCUMENTATION_STATUS.md` §11.
- **Шаг 1 (детектор структуры, §7) — в работе**, ветка `feat/v5-structure-detector` `animastor-backend`, в `main` не
  влита: `@animastor/ai-analysis` 0.4.0 и `@animastor/parser` 0.1.2 (не опубликованы). Глава сразу после «Часть …»
  больше не теряется (раньше её текст выпадал из сегментов целиком); `number_text` как в книге у глав и частей;
  `body`/`poem` остаются `body`/`poem` в `structure.chapters` (в v4 такой текст больше не получает титул «Глава»);
  `parts[]` — полная строка части (`name`, `header_line`), `label`, `number_text`, `title`, `start_offset`,
  `first_segment_index`; `number` по-прежнему счётчик (v4 рисует его в титуле). Шаги 2–7 не начаты.

### Автореференс голоса, этап 1: диктор и герои (ADR `AUTO_VOICE_REFERENCE.md` → **Accepted**, ветки `feat/auto-voice-reference`)

- **Решения владельца 06.12 (§10 ADR):** нажатая генерация аудио сама создаёт недостающие референсы — сначала голоса,
  потом нажатое задание. Этап 1 — **диктор и герои** с записью `voice` (В3 изменён); 409 `voice_reference_required`
  за отсутствующий референс убран; эпизодические — голосом диктора; массовка — не здесь. Серия — до 2 кандидатов
  последовательно (В4), проверка только `candidateVerdict` (policy 3), выбор — `verdictIsBetter`; нет `approved` —
  закрепляется лучший `review` с бейджем «прослушайте» (В5). Серия исчерпана → сцены голоса пропускаются
  (`skipped_voice_auto_failed`, В2). ≤ 2 серии в сутки на голос → 409 `auto_exhausted` до ручного действия (В8).
  Правка тембра → автореференс устарел → пересоздаётся следующей командой аудио, ручной не трогается (В1). Сломанный
  закреплённый → 409 `voice_reference_required` + «Создать заново» (В6). «Стоп» — референс остаётся (В7).
  «Перегенерировать N сцен» — аудио, плюс видео, если было готово (В9). Точка автоголоса в сетке героев (В10).
- **Проще проекта ADR (§0.2):** без миграции и без таблицы `gen_command_waits` — ожидание держит сама auto-задача,
  привязанная к команде; сцены голоса планирует новый переход ядра `voice` после приёма или окончательного провала
  auto-задачи. Дедуп — присоединение к живой auto-задаче (`waits` → `linkSceneLive`), повтор принятого кандидата
  невозможен. Серия считается по `gen_jobs` (хэш описания VoiceDesign, сброс — `voices/<id>/auto-reset.json`).
  Устаревшее аудио — на чтении (`GET …/voice/affected`), ничего не пишется.
- **Версии:** `@animastor/orchestration` 2.1.0, `@animastor/vbook-runtime` 0.9.0 (`voice.reference.origin`,
  `voice.reference.verdict`; схема `animastor.character/1` синхронно) — опубликованы в npm (06.12), backend — `^2.1.0` /
  `^0.9.0` из реестра (backend `b06474c`). API: `voices_preparing` в прогрессе команды; `reference_origin`,
  `reference_verdict`, `reference_broken`, `origin`/`auto` кандидата в `GET …/voice/candidates`;
  `POST …/voice/auto-reset`; `GET …/voice/affected`.
- **Фронты (паритет):** «Готовим голоса: диктор, Иван…» и пропуски сцен по голосу в панели; свои тексты 409
  (`voice_reference_required`, `auto_exhausted`) — исправлены английский тост Android и web-ссылка на несуществующую
  вкладку «Голоса»; карточка — «создан автоматически» + «Заменить», «прослушайте», «Создать заново»,
  «Перегенерировать N сцен»; точка в сетке. Web `b430a9c`, Android `2355443` (0.3.13 (26)); backend `fbc0336`.
- **Нормативно:** `architecture/AUTO_VOICE_REFERENCE.md` §0, `architecture/VOICE_REFERENCES.md` §6.2,
  `architecture/ORCHESTRATION_V2.md` (дополнение 2026-12-06), `05-frontend/HERO_CARD.md` §2, §6,
  `architecture/ANDROID_WEB_PARITY.md` («Решения»).
- **2.1.1 — гонка присоединения закрыта** (backend `5481565`): команда, планировавшая сцены по живой auto-задаче,
  больше не может завершиться без них, если задачу приняли / провалили до присоединения. Advisory-блокировка голоса
  (порядок «голос → команды → задача»), перечитывание статуса после неё и переход `voice` для этой команды на месте;
  страховка `skipped_voice_wait_lost` в `finishCommands` (порт `scopeScenes`). `@animastor/orchestration` 2.1.1 —
  опубликован (06.12), backend — `^2.1.1` из реестра, lock без `file:`. Тесты гонки (ядро и backend на настоящем
  хосте); полный прогон — 3351 passing, 0 failing, пакеты 10/10.
- **Тесты:** `./scripts/test-backend.sh --install-packages` — backend 3348 passing / 0 failing / 29 pending, пакеты
  (в т.ч. orchestration 103, vbook-runtime 732) — 0 failing; web vitest 521/0, tsc OK; Android `testDebugUnitTest` 414/0.

### Референсы голоса: вердикт approved / review / retry_needed, проверка начала и хвоста (policy 3, ветки `feat/voice-ref-verdict-tail`)

- **Решение владельца 05.12:** итог проверки кандидата — трёхуровневый, по образцу LocalText2Voice (MIT:
  `transcript_similarity.py`, `audio_tail_review.py`; перенесена идея, код свой). Метрика остаётся CER после
  нормализации (policy 2); взвешенный WER не берём — для русского он вдвойне штрафует слитно/раздельно.
- **Backend:** `candidateVerdict(input, policy)` — одно ядро без привязки к источнику кандидата (приём, пересчёт,
  автореференс): CER ≤ 0.05 `approved`, ≤ 0.08 `review`, выше `transcript_mismatch`; звук до первого и после
  последнего слова фразы по word-timestamps ноды (запас 0.4 с; превышение > 0.5 с — `review`, > 1.0 с —
  `head_excess` / `tail_excess`, без override); `format` / `too_short` / `too_long` → `retry_needed`. Пороги —
  параметры, пишутся в метаданные. `review` = `verification: passed`. `comparison_policy_version` 3, пересчёт
  сохранённых кандидатов без синтеза (2 → 3). API: `verdict`, `verdict_warnings`, `head_check`, `tail_check`,
  `transcript_cer_review_max`. Порог 0.08 — по чувствительности на всех шаблонных фразах; три реальных кандидата
  диктора книги `ba_1796217350210` — `approved`. Нормативно — `architecture/VOICE_REFERENCES.md` §5.6 (и §2 п. 7,
  §5.2, §5.4, §5.5, §11).
- **Нода voice-ref:** не менялась — `words [{w, start, end, p}]` уже сохраняются в метаданных кандидата (1.1.0);
  установщик и манифест не менялись.
- **Фронты (паритет):** `review` — «Сделать референсом» и жёлтая «Проверьте: <причины>»; `retry_needed` по
  началу/хвосту — секунды, без «Использовать всё равно» (`05-frontend/HERO_CARD.md` §6,
  `architecture/ANDROID_WEB_PARITY.md` 2026-12-06). Android 0.3.12 (25).
- **Выпуск (06.12):** выкачено — web `ff16de3`, Android 0.3.12 (25), docs `2f1eed1`, backend `deploy-2f32d2f`
  (approve `448a7dd`, merge `963b606`), миграций нет. Отчёт: `reports/2026-12-06/release-voice-ref-verdict.md`.

## 2026-12-05

### Плеер: сцена без готового аудио играет заглушку (ветки `fix/player-placeholder-fallback`)

- **Причина:** книга `ba_1796217350210` (web, 05.12) — после озвученной главы плеер переходил в неозвученную и
  останавливался: «Error: Scene ch-476d0704:sc-c52e7399: Audio not ready for …». Ошибку бросали оба фронта
  (web `playbackStore.fetchSceneAssets`, Android `PlaybackViewModel.fetchSceneData`) при
  `audio_ready:false`. Раньше такие сцены имели mp3-заглушку: её создавал read-repair в `GET /book`, убранный
  в backend `37fd376` (28.11, editor 0.6.0); у `ch-476d0704` нет ни аудио, ни заглушки.
- **Решение владельца 05.12:** неозвученная сцена (pending / failed / нет файла) играется как заглушка —
  тишина, юниты по `duration_ms` раскадровки с субтитрами, картинка или плейсхолдер — и плеер идёт дальше;
  ошибка — только когда нет ни аудио, ни юнита с текстом/картинкой, и тоже без остановки книги (сообщение 2 с,
  следующая сцена). Нормативно — `05-frontend/PLAYER_STATE_MACHINE_DESIGN.md` §«Сцена без готового аудио»;
  паритет — `architecture/ANDROID_WEB_PARITY.md` «Решения» 2026-12-05 (PARITY).
- **Backend:** без аудио и заглушки `getSceneDuration` оценивает длительность по тексту (как длину заглушки) —
  раньше раскадровка давала каждому юниту 1 с.
- **Попутно:** web — тихий цикл юнитов останавливался на втором юните; оба фронта — тихий цикл без картинок
  не идёт дальше (опрос раз в 5 с); web — Play/Pause на беззвучной сцене перезапускал её.
- Отчёт: `reports/2026-12-05/player-placeholder-fallback.md`.
- **Выпуск (05.12):** npm `@animastor/web-player` **0.1.1** (владелец; shasum `e13d69f2…`; `src/` совпадает с
  `animastor-web` `20f5faf`, `dist` из архива байт-в-байт равен сборке этой ветки); lock `frontends/app`
  `^0.1.1` (`d93bb9e`), web выкачен (`deploy-web.sh`, бандл `index-DRWlv8Go.js`); Android **0.3.11 (24)** —
  APK выложен (sha256 `70518cb6…`), `version.json` 0.3.11 (`a402bec`); backend — approve `beeb2db`
  (`APPROVED_COMMIT = b0f5bfa`), образ `deploy-b0f5bfa` `sha256:c3ddb2a3…`, deploy `e076158`, миграций нет.
  Отчёт: `reports/2026-12-05/release-player-placeholder.md`.
### Установщик 0.2.17 — hotfix: `doctor` и `boot` падали «fatal: nodeBin is not defined» (ветка `fix/installer-0217-nodebin`)

- **Причина:** нода V100, установщик 0.2.16 — curl-установка прошла, затем `animastor doctor` →
  `fatal: nodeBin is not defined`. `preflightSelfUpdateFromHub` передавал в `hubSelfUpdate` необъявленный
  `nodeBin` (ReferenceError) — на КАЖДОМ `doctor` и `boot`; `boot` стоит в стартовом скрипте ноды, после
  рестарта воркер бы не поднялся. Тесты 0.2.16 проверяли подключение по тексту исходника, настоящий
  preflight из `cmdDoctor`/`cmdBoot` не вызывался.
- **Исправлено:** `nodeBin` — параметр `preflightSelfUpdateFromHub` (по умолчанию `process.execPath`);
  `doctor` передаёт тот же node, что и остальному прогону (`pickNodeBinary`), `boot` — свой `execPath`.
- **Самообновление не роняет прогон:** любая ошибка внутри него, включая исключения, — статус `failed` и
  предупреждение (`hub self-update failed: … — continuing with the local installer …`); `doctor`
  продолжает локальной версией, `boot` отцепляет локальный `doctor --yes` и выходит с 0.
- Нормативно — `04-planning/INSTALLER_ARCHITECTURE.md` §7.14 (п. 7–9). Тесты:
  `packages/animastor-installer/tests/installer-0217-nodebin.test.js` (N1–N4: `cmdDoctor`/`cmdBoot`
  через настоящий preflight с фейковым хабом — current / updated / offline / исключение).
- Отчёт: `reports/2026-12-05/installer-0.2.17-hotfix-nodebin.md`.
- **Выпуск:** npm **0.2.17** (владелец, shasum `2710532f…`), lock в backend `^0.2.17` (`b0f5bfa`); хаб **v0.4.6**
  (`4218dd1`, installer-src 0.2.17, worker 3.0.1) — `ghcr.io/animastor/animastor-gpu-hub@sha256:df06613a…`,
  deploy `019018a`, выкачен 05.12 16:19Z; `GET /gpu/installer/sha256` → 0.2.17,
  `GET /gpu/worker-bundle/sha256` → 3.0.1. Отчёт: `reports/2026-12-05/gpu-hub-v046-release.md`.

### Установщик 0.2.16 — `doctor` и `boot` обновляют установщик с хаба (ветка `fix/installer-0216-doctor-self-update`)

- **Причина:** после выкатки хаба v0.4.4 (установщик 0.2.15, бандл 3.0.1) `animastor doctor --yes
  --restart-platform-comfy` на ноде voice-ref запустил локальный 0.2.14 с манифестом `2026.11.12-r1` —
  нода не обновилась; обновил только повторный curl-установщик. `preflightSelfUpdate` (0.2.5) доводил
  инструменты и бандл до версии ЗАПУЩЕННОГО установщика и ни разу не спросил хаб об этом установщике,
  хотя все отчёты называли `doctor` способом обновления.
- **Сверка с хабом** — первым шагом `doctor` и `boot`: `GET /installer/sha256` и
  `GET /worker-bundle/sha256` против локального установщика, установленного бандла воркера и ревизий
  загруженных манифестов. Новее на хабе → скачивается `/installer/bundle`, сверяется с опубликованным
  sha256, распаковывается и заменяет постоянную копию `~/animastor/installer`; `doctor` перезапускает
  ту же команду уже этой версией, `boot` отцепляет `doctor --yes` уже её. Манифесты едут внутри бандла —
  их ревизия сравнивается там же; sha256 усвоенного бандла пишется в `install-state.json` (`self_update`),
  поэтому пересборка бандла на ТОЙ ЖЕ версии (другие манифесты) подхватывается на следующем прогоне.
- **Без сети** — прогон идёт локальной версией, а в лог пишется предупреждение (`the hub … is not
  reachable — continuing with the local installer 0.2.14 …; nothing was updated`). Локальный установщик
  новее хаба не откатывается; неудачная загрузка/распаковка/замена не оставляет полу-обновления.
  `--no-self-update` — отключить проверку (у `boot` таймаут сверки 8 с, чтобы не задерживать
  стартовый скрипт платформы).
- Нормативно — `04-planning/INSTALLER_ARCHITECTURE.md` §7.14. Тесты:
  `packages/animastor-installer/tests/installer-0216-doctor-self-update.test.js` (H1–H7).
- **Не сделано:** хаб не публикует ревизию манифестов отдельно — при смене манифеста без смены версии
  установщика сверка идёт по sha256 бандла (нужна запись прошлого прогона).
### Референсы голоса: сверка по CER, «Использовать всё равно», пересчёт (ветки `feat/voice-ref-cer-override`)

- **Причина:** 2 кандидата диктора (книга `ba_1796217350210`, нода V100, voice-ref 1.1.0, Whisper small CPU int8)
  отбракованы `transcript_mismatch`; владелец прослушал — текст точный. Разбор: «не громкая» вместо «негромкая»
  (оба), лишнее «В» в начале (один) — ошибки распознавания, не нормализации; CER 0.007 и 0.021. Отчёт:
  `reports/2026-12-05/voice-ref-mismatch-override.md`.
- **Решение владельца 05.12 (меняет решение 7 `VOICE_REFERENCES.md` §2):** сверка — CER после нормализации
  ≤ **0.05**, `comparison_policy_version` **2**; порог и CER — в метаданных кандидата. Одно ядро
  `compareTranscript` для ручных кандидатов и будущего автореференса (§5.2).
- **Пересчёт без синтеза** (§5.5): кандидаты policy 1 сверяются заново при чтении списка и перед закреплением.
- **«Использовать всё равно»** (§5.4): `POST …/voice/reference {override: true}` закрепляет кандидата, не прошедшего
  только сверку текста; без флага — 409 `candidate_not_verified` как прежде; формат/длительность — 409
  `candidate_not_overridable`. Признак `verification_override` — в метаданных кандидата; в файле героя — с
  vbook-runtime 0.8.1 (опубликован 05.12).
- **Фронты (паритет, `ANDROID_WEB_PARITY.md`):** распознанный текст с подсветкой, «Использовать всё равно» с
  подтверждением, «Сделать референсом», подсказка в блоке без референса, бейдж «подтверждён вручную»
  (`05-frontend/HERO_CARD.md` §6). Android 0.3.10 (23).
- **Whisper medium** не замерялся и модель не менялась: систематических ошибок small не найдено (§5.2).
- **Нормативная схема:** `architecture/schemas/animastor.character-1.schema.json` синхронизирована с пакетом
  vbook-runtime 0.8.1 (`verification_override` — boolean, пишется только true); тест
  `character-validator` требует байтового равенства копии в docs — без этой правки пакетный сьют падает.
- Выкатки нет.

### Референсы голоса: faster-whisper на CPU, воркер 3.0.1, установщик 0.2.15 (ветки `fix/voice-ref-whisper-cpu`, `fix/installer-0215-voice-ref`)

- **Причина:** на V100 (sm_70, torch 2.10+cu128) CUDA-путь faster-whisper в ноде `SaveAudioAnimastorReference`
  ронял весь ComfyUI (задача `28db6389`, kind `voice_reference`); воркер 3.0.0 ждал `timeout_ms` (15 мин),
  кандидаты висели «создаётся…». Отчёт: `reports/2026-12-05/voice-ref-whisper-cpu.md`.
- **Нода `animastor-voice-ref` 1.1.0** (animastor-worker `3e8faab`): Whisper по умолчанию на CPU `int8`
  (замер на той же ноде: 11 с аудио → 2,1 с); `ANIMASTOR_WHISPER_DEVICE=cpu|cuda|auto` — GPU только явно;
  в метаданных кандидата — фактические `whisper_device`, `compute_type` и `whisper_device_source`;
  модель кэшируется между задачами. Workflow не менялись (`device=auto` = значение по умолчанию).
- **Воркер 3.0.1:** пропавший после рестарта ComfyUI промпт (нет в `/queue` и `/history`, или ComfyUI не
  вернулся за 120 с) → сразу retriable `comfyui_restarted_prompt_lost` (`error_class: transient`).
- **Установщик 0.2.15** (не опубликован): манифест `audio/qwen-tts` ревизии `2026.12.05-r1` пинит ноду 1.1.0;
  нода, скопированная установщиком, на старом commit обновляется автоматически и в mode `existing`
  (+ рестарт ComfyUI). Нормативно — `04-planning/INSTALLER_ARCHITECTURE.md` §7.13.
- **Backend:** сбой кандидата — `failed` с `error`/`error_class`; повтор по retry policy виден как `retry` у
  `pending`; `pending` без задачи > 10 мин → `failed` `job_missing` (`architecture/VOICE_REFERENCES.md` §4.1,
  `05-frontend/HERO_CARD.md` §API). Паритет: BACKEND-ONLY, UI не меняется (`ANDROID_WEB_PARITY.md`).
- **Выпуск:** npm 0.2.15 (владелец); backend `@animastor/installer` ^0.2.15 (lock, `1e12c89`); хаб v0.4.4
  (digest `9169d77f…`, hub `8eba50e`, deploy `7ce402a`) выкачен 2026-12-05 13:24Z: `GET /gpu/installer/sha256` →
  0.2.15, `/gpu/worker-bundle/sha256` → 3.0.1. Отчёт: `reports/2026-12-05/gpu-hub-v044-release.md`.
- **Открыто:** Qwen3-TTS грузится в bf16 на V100 без нативной bf16 — fp16 оценить отдельной задачей.

## 2026-12-03

### Инсталлер 0.2.14 — скачанные модели видны проверке (ветка `fix/installer-0214-model-dirs`)

- **Причина ложного «Models: missing»:** проверка обходила фиксированный список папок без `models/whisper`.
  Теперь папки берутся ещё и из `target_dir` загруженных манифестов; `extra_model_paths.yaml` — как раньше.
- Файлы на диске до 1 ГиБ, совпавшие по размеру с манифестом, сверяются по sha256 (раньше — только размер);
  несовпадение показывается как `checksum_mismatch`, файл не перезаписывается.
- Каждый файл модели — строка в логе: имя, размер, итог. `install`, `doctor` и `resume` дописывают лог в
  `bootstrap.log` (раньше туда писал только `animastor boot`).
- Нормативно — `04-planning/INSTALLER_ARCHITECTURE.md` §7.12. Отчёт: `reports/2026-12-03/installer-0.2.14-model-dirs.md`.
- **Выпуск:** npm 0.2.14 (владелец); хаб v0.4.3 (digest `bf47eff0…`, hub `9646e56`, deploy `c25ad95`)
  выкачен 2026-12-03 14:16Z, `GET /gpu/installer/sha256` → 0.2.14.

### Инсталлер 0.2.13 — прогон audio/qwen-tts (ветка `fix/installer-0213-audio`)

- **Отказ от загрузок:** записанное «нет» на модели и custom nodes больше не пропускает загрузку молча —
  вопрос задаётся снова, `install --yes` качает; помнит отказ только `doctor --yes` (boot). Отказ от
  опциональных workflow сохраняется. В «Actions» — только то, что будет выполнено.
- **Зависимости новых нод** платформенного ComfyUI ставятся в overlay сразу после установки ноды.
- **Worker Key и протокол хаба** проверяются до старта воркера; отозванный ключ из `.env` в интерактивном
  прогоне запрашивается заново, без терминала — fix `animastor doctor --new-key`. Ошибка хаба больше не
  показывается как «Worker → ComfyUI».
- `deps-missing` — без ожидания классов нод; build-пакеты — только после неудачной сборки из исходников;
  `--restart-platform-comfy` — с предупреждением о чужом процессе.
- Нормативно — `04-planning/INSTALLER_ARCHITECTURE.md` §7.11. Отчёт: `reports/2026-12-02/installer-0.2.13-audio-fixes.md`.
- **Выпуск:** npm 0.2.13 (владелец); хаб v0.4.2 (digest `b5414c5e…`, hub `2b758f2`, deploy `8bbcc5d`)
  выкачен 2026-12-03 13:28Z, `GET /gpu/installer/sha256` → 0.2.13.

## 2026-12-02

### Структура книги после bootstrap: no-store и перечитывание (ветка `fix/book-structure-refresh`)

- **Причина:** `reports/2026-12-02/book-structure-refresh.md`. После импорта TXT → bootstrap Навигатор
  был пуст («Книга не загружена»), хотя на сервере были 2 главы / 5 сцен. `GET /book/:id` отвечал
  слабым `ETag` без `Cache-Control`, и браузер отдавал копию до bootstrap (0 глав). Запрос до nginx
  не доходил.
- **Контракт:** `GET /book/:id` отвечает с `Cache-Control: no-store`, без `ETag` (backend
  `middleware/no-store.js`), web запрашивает его с `cache: 'no-store'` (`api/client.ts`). Медиа
  `/book/:id/<sub>` не затронуты.
- **Правило для фронтов:** когда структуру книги нужно перечитать (после bootstrap, любой записи,
  `/status` с большим числом глав, инвалидации, при пустой копии, старше 30 с) и когда можно взять
  имеющуюся копию. Web: одно место — `state/bookStructure.ts`. Android не затронут (N/A).
- Нормативно — `architecture/COMMAND_ONLY_GENERATION.md` §«Структура книги после bootstrap»,
  паритет — `architecture/ANDROID_WEB_PARITY.md` («Решения», 2026-12-02).

### Выкатка backend — всегда `up -d --no-deps` (ветка `docs/no-deps`, влита 2026-12-02)

- **Причина:** `reports/2026-12-02/prod-env-agents-check.md` §1.4–1.5 — выкатка backend 02.12 без
  `--no-deps` пересоздала `postgres` и `redis`: compose применил накопившийся с 19.11 дрейф
  config-hash (`dns_search: "."`), хотя `.env` к pg/redis не относится и их пароли и тома не менялись.
  Итог — окно недоступности БД и кэша ≈15 с без необходимости.
- **Правило:** порядок выкатки — публикация пакета (владелец) → коммит `backend/package.json` + lock →
  тесты → merge → approve-коммит → CI → digest → `up -d --no-deps backend`. `--no-deps` обязателен:
  без него compose пересоздаёт и зависимости (pg, redis), если их config-hash разошёлся с текущим
  compose/.env.
- Нормативно — `architecture/COMMAND_ONLY_GENERATION.md` §«Выкатка».

## 2026-12-01

### Паспорт героя = постоянная внешность (ветки `fix/passport-permanent-look` и `vbook-failed`, влиты 2026-12-01)

- **Причина:** разведка `reports/2026-12-01/ba_1796101363443-recon.md` §3–§4 — придуманные паспорта получили позу,
  место и эмоцию момента («stooped from sitting at screens», «long hours at a desk», «thoughtful, slightly weary
  expression», «calm, attentive expression», «lanyard at her waist»). Паспорт вставляется в каждый кадр — модель
  тянет героев к столу и экрану в любой сцене. Ни один промпт паспорта не говорил, что паспорт верен в любой сцене;
  `imagined_passport.md` приглашал «posture and expression».
- **Определение:** паспорт — нейтральный лист персонажа, верный в любой сцене книги (телосложение, лицо, волосы,
  глаза, кожа, постоянные приметы; одежда — обычный наряд). Поза, действие, место, мебель и техника, предметы в
  руках, эмоция момента — у кадра (`image.prompt`, `video.action`). Рабочие атрибуты — только если герой носит их
  всегда. Граница «паспорт / кадр» — таблица в `architecture/VBOOK_FORMAT_V4.md` §4.
- **Промпты** `characters.md`, `appearance_search.md`, `imagined_passport.md`: общий блок «Passport = permanent look»
  с вопросом-самопроверкой; `expression` → «permanent facial features»; пример хорошего/плохого паспорта; ситуация
  из текста не переносится в поля (quote дословный).
- **Проверка (только предупреждение, решение владельца 01.12):** `hero_issues` `passport_situational`
  (`{hero_id, findings: [{field, fragment, match, kind}]}`, `blocking: false`), считается на чтении книги — любой
  источник паспорта; паспорт не меняется. `console.warn` при записи паспорта анализом.
- **Фронты:** web и Android показывают предупреждение героя строкой `message` (англ.) без локализации — GAP
  в `architecture/ANDROID_WEB_PARITY.md`.
- **Пакеты (опубликованы):** `@animastor/vbook-runtime` 0.8.0, `@animastor/ai-analysis` 0.3.2; backend берёт их
  (`^0.8.0`, `^0.3.2`).
- **Примеры для модели** (`backend/ai/examples/characters/`, идут в промпт как «Reference Examples»): паспорта
  `anna_smirnova` и `dmitry_orekhov` переписаны на постоянный облик (убраны «calm focused expression», «calm reserved
  presence», «thin ironic smile», «newspaper editor»).
  Нормативно — `architecture/VBOOK_FORMAT_V4.md` §4, §4b п. 4, §10.3. Отчёт:
  `reports/2026-12-01/passport-permanent-look.md`.

### Ошибка окна VBook: стадия FAILED в прогрессе, строка с ↻/✕, `/agent-status` как источник правды

- **Причина:** окно 3 книги `ba_1796101363443` упало (`agent_sessions.status='failed'`,
  `reasoning_budget_exhausted`), а строка статуса просто исчезла: ответ `POST /bootstrap-next-window`
  не дошёл до клиента (обрыв, nginx `499`), SSE `stage:'error'` не переигралось, и в модели прогресса
  VBook не было состояния ошибки — неактивная сессия финализировалась как «Готово»
  (`reports/2026-12-01/ba_1796101363443-recon.md` §2.2).
- **Web и Android (одной задачей):** `VBookStage` += `FAILED` (+ `errorMessage`, `errorCode`,
  `sessionId`); SSE `stage:'error'` и `/agent-status` `session_status:'failed'` → FAILED с причиной;
  красная строка «VBook — ошибка окна» с ↻ «Повторить это окно» (тот же вызов, что «Генерировать
  далее», только по нажатию) и ✕ «Снять»; строка не исчезает сама, следующая команда генерации её
  убирает; `ReasoningBudgetNotice` снова показывается (по `errorMessage`); при открытии экрана /
  перезагрузке вкладки прогресс окна берётся из `/agent-status` (идёт → ANALYZING/CREATING_SCENES,
  упало и не убрано → FAILED).
- **Пакеты (опубликованы 01.12):** `@animastor/web-generator` 0.4.0,
  `@animastor/web-generator-vbook` 0.3.0, `@animastor/web-generator-sse` 0.2.0; `frontends/app`
  — `^0.4.0` / `^0.3.0` / `^0.2.0`. Android 0.3.9 (versionCode 22).
- **Тесты:** web-пакеты 105 + 51 (в т.ч. новые FAILED-кейсы), app vitest 473/0, `tsc --noEmit` OK;
  Android `testDebugUnitTest` 383/0, `./apk-build.sh release` (lintVital) OK.
- **GAP backend:** `/agent-status` не отдаёт машинный код ошибки (только `progress_msg`);
  `error_code` есть только в SSE. Нормативно — `architecture/COMMAND_ONLY_GENERATION.md`
  §«Ошибка окна VBook…», паритет — `architecture/ANDROID_WEB_PARITY.md`.

## 2026-11-29

### Придуманные паспорта — исправление: `description` не внешность (ветки `fix/imagined-passports-description`, влиты и выкачены 2026-11-29)

- **Причина:** живой прогон на nemotron (`reports/2026-11-29/imagined-passports-live-check.md` §4.5) — модель отдала
  людей без внешности (`appearance: null`, `attributes`, `evidence`), но и с обычным `description` (профессия);
  барьер принял `description` за внешность: кандидатов 0, придумывание не срабатывало ни разу, профессия попадала в
  `passport.appearance` с `origin: "text"` без цитаты.
- **При `imagined_passports = true`:** «внешность из текста» — только `passport.appearance` / `appearance` /
  `clothes`, заглушки пустые; `description` — описание героя (роль, профессия), в паспорт не идёт, в
  `imagined_passport` передаётся как контекст. `origin: "text"` — только с цитатой, найденной в тексте; облик нового
  героя без проверяемой цитаты идёт в поиск (whole_text / scout), не найдено — придумывание; не прошёл порог —
  остаётся как дала модель, без провенанса.
- **Для всех книг** (и при `false`): заглушки («Not described in the text.», «не описана», «unknown») в `appearance` /
  `clothes` / `video_tokens` — пустое поле; фрагментатор не склеивает заглушку в токен. Промпт персонажей при `false`
  побайтно прежний.
- **Пакеты (подняты, не опубликованы):** `@animastor/vbook-runtime` 0.7.1, `@animastor/ai-analysis` 0.3.1.
- Нормативно — `architecture/VBOOK_FORMAT_V4.md` §4b («Что такое внешность из текста», пп. 1, 5, 6).
  Отчёт: `reports/2026-11-29/imagined-passports-fix-description.md`.

### Придуманные паспорта, этап 1 (ветки `feat/imagined-passports`, влиты и выкачены 2026-11-29)

- **Решение владельца 27.11:** лучше придуманный герой, чем отсутствующий. Значимый герой без описанной внешности
  получает паспорт: внешность ищется дальше по книге (короткая книга ≤ 40 000 символов — один проход по всему тексту
  на книгу; большая — разведка на героя: окно → конец главы + следующая глава, ≤ 25 000, модели — только отрывки
  ±300 вокруг упоминаний, ≤ 6 на героя, ≤ 16 000 символов на вызов), иначе придумывается по эпохе / стране / стилю, роли и признакам. Шаг — в окне анализа до
  `stepCreateScenes`; GPU не участвует.
- **Порог «не массовка»** (детерминированно): роль protagonist/antagonist/supporting, или ≥ 3 упоминаний, или ≥ 2
  реплик; не generic/placeholder; ≤ 4 новых придуманных героя за окно. Счёт упоминаний — Snowball-стеммер (своя
  реализация, без зависимостей) + падежные окончания.
- **Формат:** `passport.provenance` (`origin: text | imagined | web | user`, `basis`, `quote`, `chapter_id`,
  `scene_id`, `unit_id`, `source_offset`, `confidence`) — `VBOOK_FORMAT_V4.md` §4, схема
  `architecture/schemas/animastor.character-1.schema.json` (`$defs.provenanceEntry`). Кэш поиска —
  `book.json` `analysis.imagined_passports`.
- **Флаг книги** `imagined_passports` в layer-config (PG `book_layer_config`), по умолчанию `true`; `false` —
  прежнее поведение (промпт персонажей побайтно прежний). Аддитивное поле `GET/PUT /book/:id/layer-config`;
  фронты не меняются (BACKEND-ONLY, `ANDROID_WEB_PARITY.md`).
- **Голос:** придуманный говорящий герой получает `timbre/manner` обычным шагом голоса по признакам из текста.
- **Пакеты (подняты, не опубликованы):** `@animastor/vbook-runtime` 0.7.0, `@animastor/ai-analysis` 0.3.0.
- Нормативно — `architecture/VBOOK_FORMAT_V4.md` §4b; `05-frontend/HERO_CARD.md` §7 (этап 1 без UI).
  Отчёт: `reports/2026-11-27/imagined-passports-stage1.md`.

### Release — legacy-оркестрация удалена (backend `deploy-4dfc6c3`, hub v0.4.1)

- **Merge:** backend `4dfc6c3` (ветка `a9bee4b`, approve `e346dd6`), web `788f9bb` (ветка `471738a`),
  android `eb100fe` (ветка `dfa2502` = 0.3.8 (21)), docs — этот коммит; hub `56c4029` (ветка
  `chore/installer-src-0.2.12`); deploy `819ea5b` (backend) и `c3d22ba` (gpu-hub). Ветки задачи в origin удалены.
- **Пакеты:** orchestration 2.0.0, editor 0.6.0, player 0.1.6, installer 0.2.12 опубликованы владельцем; lock bump
  `^2.0.0 / ^0.6.0 / ^0.1.6 / ^0.2.12` (ручной синхронизации `node_modules` больше нет). `test-backend.sh
  --install-packages` → 3249 passing / 0 failing, пакетные сьюты 10/10, e2e `e2e-audio.test.cjs` → 2 passing.
- **Образы:** backend `ghcr.io/animastor/animastor-backend@sha256:e920b722d30ac4faeaf92591d411f194072595f9a7c4abfae2f3ac65b73411e3`
  (`deploy-4dfc6c3`), hub `ghcr.io/animastor/animastor-gpu-hub@sha256:efea46141ccb77d4772dc3141eed6da324017584642fc2ae34f3b78645337487`
  (`v0.4.1`).
- **PG (прод):** бэкап до выкатки — `backups/release-a9bee4b-20261129T113144Z/` (полный дамп + дамп 9 таблиц);
  до выкатки живых строк в 9 таблицах 0. При старте образа — `[PG] этап 4: legacy orchestration tables dropped:
  generation_tasks, asset_states, …` (историческая строка `generation_tasks=1`), `to_regclass` по всем девяти → NULL.
- **Redis:** dry-run 32 ключа / 11 к удалению → `--apply --confirm` удалил 11 (`asset-state`, `audio-orch`,
  `circuit` ×2, `event-journal` ×2, `idempotency`, `layer-config` ×2, `runtime` ×2). Осталось 21 ключ (chunk, chunks,
  book-scenes, prompt-profiles), повторный dry-run — 0, `--include-hub-v2` — 0 (семейства протокола 2 отсутствуют).
- **Проверки на проде:** `/health` 200 `{"orch_v2":true}`, `RestartCount 0`; `GET /api/v1/worker/counts` 200;
  `GET /api/v1/book/:id/generate/progress` без cookie → 401; `POST /gpu/task/result` и `GET /gpu/task/next` → 404;
  `GET /gpu/v3/task/next` без worker-токена → 401; `/gpu/health` 200; `/gpu/installer/sha256` → 0.2.12
  (`5010653a…`).
- **Фронты:** web `788f9bb`, APK 0.3.8 (21), docs `0e067bd` — выложены; отчёт
  `reports/2026-11-29/remove-legacy-orchestration-release.md`.

---

## 2026-11-28

### Legacy-оркестрация удалена — шаги 4 и 7 этапа 4 (ветки `chore/remove-legacy-orchestration`, не влиты)

- **Развязка (шаг 4):** `workerHealth` — в хосте backend (`src/runtime/worker-health.js`), `GET /worker/counts` без
  пакета; `isV2Book` / `book-flag` и `409 book_not_v2` убраны везде (v2-ветки без условия). Колонка
  `books.orchestration` осталась следом миграции.
- **Удаление (шаг 7):** `@animastor/orchestration` **2.0.0** — только `gen` (`src/legacy/` удалён); хост-код legacy
  (адаптеры портов, `task-handler`, FSM аудио/видео, `gpu-retry-policy`, `audio-recovery`, `stage-cancellation`,
  `runtime-loop`, `gpu-dispatcher`, `queue-idempotency`, `redis-helpers`, `state/*`, `iu-processor`,
  `startup-resume`, репозитории `task` / `generation-cancel` / `iu-image-pointer`); роуты `POST /gpu/task/result`,
  `/gpu/task/error`, `POST /debug/audio/recover`, `/debug/runtime/*`; вызовы хаба `DELETE /queue/clear`.
  `@animastor/editor` 0.6.0 (без read-repair в `GET /book`), `@animastor/player` 0.1.6, `@animastor/installer` 0.2.12 —
  не опубликованы, готовы к публикации.
- **PG:** миграция удаляет `generation_tasks`, `asset_states`, `generation_cancellations`, `reconciliation_events`,
  `cache_entries`, `asset_dependencies`, `output_manifests`, `iu_image_fence_reservations`, `iu_image_pointers`; живая
  строка → ошибка `legacy_tables_not_empty`. **Redis:** `scripts/purge-legacy-redis.cjs` (dry-run по умолчанию).
- **Фронты (паритет):** убран индикатор «книга изменена» (решение владельца 28.11) и отрисовка строк
  `blocked` / `interrupted`; Android 0.3.8 (21).
- **Docs:** `architecture/ORCHESTRATION_V2.md` §4.3, §11.3, §12 (этап 4 сделан, кроме задачи H);
  `DONT_DO.md` — пункт 9 снят; `01-overview/SYSTEM_MAP.md` — баннер и разделы данных.
  Отчёт: `reports/2026-11-28/remove-legacy-orchestration.md`.

### Протокол 2 удалён в хабе и воркере — шаг 6 этапа 4 (ветки `chore/remove-protocol-v2`, не влиты)

- **Воркер 3.0.0** (animastor-worker `0d979ff`): только протокол 3. Удалены `WORKER_PROTOCOL`, `job-protocol-v2.cjs`,
  `tools/sync-protocol.cjs`, `GET /task/next`, `POST /task/result`, `POST /task/error`, `runV2Task`, `POST /beacon`.
  Лог старта `Protocol: 3`; маркеры инсталлятора «Hub heartbeat accepted — worker is ONLINE» / «Beacon failed» теперь
  пишет `/v3/beacon`. Тесты 97/0.
- **Хаб v0.4.0** (animastor-gpu-hub `938bb38` — перепин, `50feded` — удаление): `POST /task`, `GET /task/next`,
  `POST /task/result`, `POST /task/error`, `POST /beacon`, `DELETE /queue/clear` → `404`; Redis-семейства протокола 2
  и пересылка в backend `/gpu/task/*` удалены, `@animastor/contracts` убран; `/v3/beacon` пишет реестр
  `gpu-hub:workers`, `/health` → `{gpus}`. Следующий релизный тег — `v0.4.0`. Тесты 46/0.
- **Бандл:** `artifacts.lock.json` — воркер 3.0.0; install-manifests из animastor-backend `8ee3b8c` (ветка,
  изменены только три манифеста: без `job-protocol-v2.cjs` в `worker_bundle.files`). Решение владельца 28.11:
  правка манифестов — веткой в backend, код backend не трогать.
- **Backend** не менялся (`/gpu/task/*`, task-handler — шаг 7).
- **Сквозной прогон:** backend + настоящий хаб ветки + бандл 3.0.0 + мок ComfyUI — аудио от `/generate` до `done`;
  `/generate/stop` → cancel в `/v3/beacon` → `/interrupt`, PUT нет (`reports/2026-11-28/remove-protocol-v2-e2e/`).
- Нормативно — `architecture/ORCHESTRATION_V2.md` §8.3, §8.4 («Как сделано (этап 4, шаг 6)», установка воркера 3.0.0),
  §12; баннеры «historical» в `GPU_HUB_CONTRACT.md` (§16 обновлён) и `JOB_PROTOCOL_V2.md`.
  Отчёт: `reports/2026-11-28/remove-protocol-v2.md`.

### Release — протокол 2 удалён (hub v0.4.0, worker 3.0.0)

- **Merge:** worker `1fee9ff` (ветка `0d979ff`), backend `ffc9a36` (ветка `8ee3b8c` + `a68824a` — `min_version` 3.0.0
  в трёх манифестах), hub `0d8486b` (`50feded` + перепин `e29b43b`), docs — этот коммит; deploy `0553ff6`
  (merge `6c70200`, только строка `image:` gpu-hub). `main` до merge не сдвигался ни в одном репо.
- **Образ:** `ghcr.io/animastor/animastor-gpu-hub@sha256:ec1c206883f2b556ba88ab600a77f011363506eae97d980432fba92ec5aa37ea`
  (`image_tag` `v0.4.0`), revision = merge `0d8486b`.
- **Пин:** worker `1fee9ff`, backend `ffc9a36`; worker-bundle 3.0.0, 8 файлов, `20c3ff9a…`; install-manifests
  `05ba04c5…` (min_version 3.0.0). `BACKEND_URL` хаба не менялся — решение владельца.
- **Перед merge (прод, чтение):** `HLEN animastor:worker-auth` = 0, ключей `animastor:queue:*` нет.
- **Проверки на проде:** `GET /gpu/health` → 200 `{"gpus":0}`; `POST /gpu/task` и `GET /gpu/task/next` → 404;
  `GET /gpu/v3/task/next` без токена → 401; `GET /gpu/worker-bundle/sha256` → `version 3.0.0`;
  `GET /gpu/installer/sha256` → 200 (0.2.11); лог хаба без ошибок; backend (id `7109677b…`, старт 12:22:58Z)
  не перезапускался. Откат — revert deploy-коммита → `sha256:55659364…`.
- **Тесты:** backend main `4314 passing / 29 pending / 0 failing`, пакеты 10/10; хаб 46/0; инсталлятор — известный
  набор ✗, тест реального бандла после `git pull` в `src/animastor-worker` зелёный.
- Отчёт: `reports/2026-11-28/remove-protocol-v2-release.md`.

### Удалены legacy-эндпоинты генерации и импорта (ветки `chore/remove-legacy-endpoints`, не влиты)

- **Backend:** удалены `POST /api/v1/generate`, `POST /book/:id/generate-next`, `POST /book/load-vbook`,
  `POST /book/import-txt`, `POST /book/import-text`, `POST /book/:id/recover-placeholders`,
  `GET /book/:id/generation-state`, `GET /worker/status`, `POST /book/:id/regenerate`,
  `POST /book/:id/cancel-generation`, `GET /book/:id/progress-panel` (с v2-обработчиками) — ответ 404; файлы
  `progress-panel.cjs`, `recovery-routes.cjs`, `regenerate-hub-sweep.cjs`. Решение владельца 27.11: APK ≤ 0.3.4 не
  поддерживаются.
- **Оставлено до задачи H:** `progress-stream`, `cancel-worker`, `bootstrap`, `bootstrap-next-window`,
  `resume-bootstrap`, `trigger-next-window`; до шага 6 — `worker/counts`, `/gpu/task/*`.
- **Фронты:** no-store без `progress-panel` / `generation*` (backend, web, Android); классификатор отказа старта — только
  форма `/generate`; web — удалены `RegenerateRequest/Response`; Android 0.3.7 (20). UI не менялся (правило 0
  `ANDROID_WEB_PARITY.md` — запись паритета не нужна).
- Нормативно — `architecture/ORCHESTRATION_V2.md` §11.3; таблица API `08-mobile-web-migration/04-MAPPING-TABLES.md` §4.
  Отчёт: `reports/2026-11-28/remove-legacy-endpoints.md`.

### Release — legacy-эндпоинты удалены (backend `deploy-2f2e955`, web `385ebc2`, Android 0.3.7 (20))

- **Merge:** backend `2f2e955` (ветка `aa9df09`; approve `45a36ae`), web `385ebc2`, Android `894b909`,
  docs `acf42e8`; deploy `380eca9` (только строка `image:` backend). `main` до merge не сдвигался ни в одном репо.
- **Образ:** `ghcr.io/animastor/animastor-backend@sha256:e467a763f6207934ad1cdb9d784591f56d3176abc3de06165df5ffeccdae9d1b`,
  revision = merge `2f2e955`; 45/45 изменённых файлов в образе совпадают с исходниками по sha256, удалённые файлы
  (`progress-panel.cjs`, `recovery-routes.cjs`, `regenerate-hub-sweep.cjs`) отсутствуют.
- **Проверки на проде** (только чтение): `/health` 200, `restarts 0`; в таблице роутов живого процесса 204 записи,
  ни одного legacy-маршрута, `/generate`, `/generate/progress`, `/generate/stream`, `/worker/counts` смонтированы;
  `GET /worker/status` → 404 `Cannot GET`; анонимные `POST /book/:id/regenerate` и `GET /book/:id/progress-panel` →
  **401 `login_required`** (глобальный `requireIdentityForWrites` до роутера — для любого `/api/v1/book/*`, не гард
  книги), `GET /book/:id/generate/progress` → 401 (маршрут жив); в логе с 12:22:50Z ошибок нет.
- **Redis:** строк в `book_layer_config` на момент проверки 0, поэтому два ключа `animastor:layer-config:*`
  не удалялись (условие — наличие и совпадение строк — не выполнено).
- Отчёт: `reports/2026-11-28/remove-legacy-endpoints-release.md`.

### Release — layer-config в PG (backend `deploy-5dc53a7`, `@animastor/orchestration` 1.4.4)

- **Merge:** backend `5dc53a7` (ветка `3a404c9` + `e98817e` — `^1.4.4` из реестра, заглушка `restoreFromBooks`
  удалена; approve `fd21f82`), docs `9bc1e52`; deploy `7172331` → merge `2f11a8b` (только строка `image:` backend).
- **Образ:** `ghcr.io/animastor/animastor-backend@sha256:a4f6069af9b676d14ada5a6af54c8378ae16456360b31b0ba8f33cdfe55f0a62`,
  revision = merge `5dc53a7`; в образе `@animastor/orchestration` 1.4.4.
- **Проверки на проде** (только чтение): `/health` 200, `restarts 0`; таблица `book_layer_config` создана, FK → `books`
  `ON DELETE CASCADE`; в логе ошибок нет, фазы `layer_config_restore` нет. Строки книг появятся при первом чтении
  конфига (не форсировалось); два старых Redis-ключа layer-config удаляются только после появления и сверки строк.
- Отчёт: `reports/2026-11-28/layer-config-pg-release.md`.

## 2026-11-27

### layer-config → PG `book_layer_config` (ветки `feat/layer-config-pg`)

- **Хранилище layer-config — только PG:** таблица хоста `book_layer_config` (`book_id` PK → `books` ON DELETE CASCADE,
  `config jsonb`, `updated_at timestamptz`), хост-миграция в `schema.js` (не `gen/sql/007`: таблицу читает и пишет
  только хост). `get` — строка PG; нет строки — копия из `book.json` подставляется в PG; нет и её — значения по
  умолчанию без записи. `set` — одна транзакция с блокировкой книги, слияние с текущим; `book.json` — best-effort копия.
- **Redis:** `animastor:layer-config:*` не читается и не пишется; `restoreFromBooks` и фаза C6 reconcile удалены;
  семейство убрано из реестра владения Redis. API `GET/PUT /layer-config` и стоп слоя при выключении не менялись,
  фронты не трогались.
- **`@animastor/orchestration` 1.4.4** (опубликован владельцем; backend `^1.4.4` из реестра, заглушка `restoreFromBooks` в адаптере удалена — `e98817e`):
  порт O-10 — только `get`, без C6; сырые чтения Redis-ключа в legacy-рантайме — через порт. Код `gen/*` не менялся.
- Перенос данных не нужен: на проде 2 ключа, значения совпадают с `book.json` (сверка в отчёте).
- Нормативно — `architecture/ORCHESTRATION_V2.md` §4.3, §11.1 «layer-config в PG». Отчёт:
  `reports/2026-11-27/layer-config-pg.md`.

### LISTEN `gen_progress` переживает обрыв PG + `no-store` для `/book/:id/generate/*` (ветки `fix/gen-listen-nostore`, влиты и выкачены — backend `deploy-1260be9`)

- **`@animastor/orchestration` 1.4.3** (опубликован владельцем; backend поднят на `^1.4.3`, выкачен образом `deploy-1260be9`): `listenProgress` — обработчик `'error'`
  на выделенном клиенте (процесс не падает), при `'error'`/`'end'` — `release(err)` и повторный `LISTEN` с паузой
  1 → 2 → 5 → 10 → 30 с (дальше 30 с), `onReconnect` / `onDisconnect`, `close()` останавливает переподключения.
- **Backend:** хост на восстановлении рассылает подписчикам свежий агрегат (`progress-hub.resync()`, SSE
  `reason:"resync"`), в лог — одна строка на обрыв и одна на восстановление.
- **`no-store` для `/book/:id/generate/*`** во всех трёх местах: backend `middleware/no-store.js`, web
  `api/client.ts` `isNoStorePath`, Android `PollRequests.kt` (найдено при выпуске generate API v2: `GET
  /generate/progress` отдавался без `Cache-Control: no-store`, с ETag — нарушение О1). `/generate-next` не затронут.
- Нормативно — `architecture/ORCHESTRATION_V2.md` §9 «Переподключение LISTEN». Отчёт: `reports/2026-11-27/gen-listen-nostore.md`.

### Release — generate API v2 (backend `deploy-0ad9d70`, web `474f78d`, Android 0.3.5 (18))

- **Merge:** backend `0ad9d70` (approve `99c85ad`), web `474f78d`, android `529b2af`, docs `7c9ce60`; deploy `f563a67`
  (только строка `image:` backend), site `897a5e1` (version.json 0.3.5).
- **Образ:** `sha256:8d3ddbdec1d97e9caebfd0fb48a43a3fbe0efeaf87a9d75761065e82a2dfddcd`, revision = merge `0ad9d70`.
- **Проверки на проде** (тестовый аккаунт и пустая книга, созданы и удалены, снимки PG/Redis/диска до и после совпали;
  генерация не запускалась): `GET /generate/progress` → 200 `active:false`; `GET /generate/stream` → первое событие
  `reason:"connect"`; web-бандл ходит в `/generate/progress` · `/generate/stream` · `/generate/stop`; APK 0.3.5 (18) на сайте.
- **Известно:** `GET /book/:id/generate/progress` отдаётся без `Cache-Control: no-store` (список no-store backend / web /
  Android покрывает `/book/:id/generation*`, а не `/book/:id/generate/*`) — отдельная правка.
- Отчёт: `reports/2026-11-27/generate-api-v2-release.md`.

### Generate API v2 — этап 2 API (`ORCHESTRATION_V2.md` §11.1–11.2), паритет фронтов; ветки `feat/generate-api-v2`, не влиты

- **Backend `c466ea5`:** `POST /api/v1/book/:bookId/generate` `{scope, layers, mode: "missing"|"all", client_action_id}` →
  `{command_id, existing, summary, …}`, `POST …/generate/stop` `{command_id}` | `{layer}` | `{}`, `GET …/generate/progress`
  (агрегат §9), `GET …/generate/stream` (SSE, свежий агрегат при подключении и переподключении) — тонкие обёртки над
  `orchV2.*`, права — как у `/regenerate`, ошибки `{code, error}`, legacy-книга → 409 `book_not_v2`. Старые имена
  (`/regenerate`, `cancel-worker`, `cancel-generation`, `progress-panel`) не менялись, `progress-stream` переключён на
  внутренний слушатель.
- **Прогресс только через PG NOTIFY** (§4.3, §9): один `LISTEN gen_progress` на процесс, раздача SSE внутри процесса
  (`orchestration-v2/progress-hub.js`); Redis pub/sub `animastor:progress:*` для v2 не публикуется — Redis в пути
  прогресса не участвует (тест: события приходят при недоступном Redis). Рядом с генерацией Redis остаётся у
  `layer-config` (шаг 2) и у событий VBook/импорта (задача H).
- **Web `85976cf`, Android `c433435` 0.3.5 (18):** две кнопки «Сгенерировать недостающее» / «Перегенерировать»
  (подтверждение для области шире сцены), `client_action_id` на клик, `command_id`/`summary`, без `build_id`; прогресс и
  стрим — новые эндпоинты; стоп по команде / слою / книге; Android — удалены мёртвые `resumeBootstrap`,
  `triggerNextWindow`, `getGenerationState`, `regenerateBook(new_book)`. Паритет — `ANDROID_WEB_PARITY.md` (2026-11-27,
  PARITY; общие ограничения до задачи H).
- **Тесты:** backend `tests/orch-v2-generate-api.test.js` 16 кейсов, `scripts/test-backend.sh --install-packages`
  4374 passing / 29 pending / 0 failing, пакеты 10/10; web vitest 470/0, `tsc` OK, `vite build` OK; Android
  `testDebugUnitTest` 378/0, `assembleDebug` + `lintVitalRelease` OK.
- **Не делалось:** удаление legacy-кода и роутов (шаг 5), `layer-config` в PG (шаг 2), слой `vbook` (задача H),
  npm publish, выкатка. Пакет `@animastor/orchestration` не менялся (1.4.2).
- Отчёт: `reports/2026-11-27/generate-api-v2.md`.

### Release — все книги на orchestration v2 по умолчанию (миграция `006-default-v2`, backend `deploy-91f5653`)

- **Решение владельца (26.11):** legacy-оркестрация не нужна, все книги — с нуля на v2. Код legacy не удалялся —
  это этап 4 ADR (`reports/2026-11-26/legacy-removal-recon.md`).
- **PG-миграция `006-default-v2`** (`@animastor/orchestration` **1.4.2**, `src/gen/sql/006-default-v2.js`):
  `books.orchestration` `DEFAULT 'v2'` + `UPDATE books SET orchestration='v2' WHERE orchestration='legacy'`.
  Идемпотентна (статтер раннера выполняет её на каждом старте бэкенда в одной транзакции под advisory-lock);
  001 не тронут — свежая база создаёт колонку с `'legacy'` и сразу передефолтится. Новая книга (импорт, бланк)
  колонку не пишет и берёт значение по умолчанию; существующая переключается только этим `UPDATE`.
  Миграция применяется при старте v2-хоста (`ORCH_V2_ENABLED=1`). Нормативно — `architecture/ORCHESTRATION_V2.md`,
  «Дополнение 2026-11-27».
- **Прод:** backend `deploy-91f5653` (`sha256:c56f277b…`, merge `91f5653`, approve `8985793`), deploy `90beca5`
  (только строка `image:` backend). После старта: `books` → `v2 | 3`, `column_default` = `'v2'::text`,
  лог `[ORCH-V2] enabled: migration applied, sweeper + local runner started`; ошибок нет.
- **Тесты:** `scripts/test-backend.sh` теперь для пакета, объявившего `test:gen`, запускает и `npm test`,
  и `npm run test:gen` (gen-сьют пакета — 87 кейсов, миграции на реальном PG, свежая схема на кейс);
  прогон: 4358 passing / 29 pending / 0 failing, `packages-published` зелёный, пакеты 10/10.
- Отчёт: `reports/orchestration-default-v2-release.md`.

## 2026-11-26

### Release — идемпотентный bootstrap книги (backend `deploy-ee1a331`, web, Android 0.3.4)

- **Прод:** backend `deploy-ee1a331` (`sha256:3c3d070d…`, merge `ee1a331`, approve `dd55128`), deploy `1d6342c`
  (только строка `image:` backend), web `368b27f`, Android **0.3.4 (versionCode 17)** (`86eb49e`), version.json — site `aa375c5`.
  `@animastor/vbook-runtime` **0.6.0**, `@animastor/web-generator-vbook` **0.2.0** (npm).
- **Одна копия `@animastor/vbook-runtime`:** `editor` / `player` / `ai-analysis` требуют `^0.5.0` (для 0.x — `<0.6.0`),
  npm ставил им вложенные 0.5.0 без привязки `configureBooksRoot`; `backend/package.json` `overrides`
  (`"$@animastor/vbook-runtime"`) — одна копия, страж `backend/tests/packages-single-copy.test.js` (`DONT_DO.md` №14).

- **Повод:** `ba_1795695606197` — два файла «Пролог» с `chapter_index` 0: два параллельных
  `POST /bootstrap` шли двумя прогонами (`reports/2026-11-26/ba-1795695606197-prologue-dup-recon.md`).
- **Lock на книгу** (`architecture/BOOTSTRAP_IDEMPOTENCY.md`): Redis `animastor:bootstrap-lock:<bookId>`
  (`NX EX 900`, heartbeat, освобождение только своим token). Под ним — все пути к окнам: `/bootstrap`
  (с постобработкой), `/bootstrap-next-window`, `/resume-bootstrap`, `trigger-next-window`, `window-generator`.
  Занято → **409** `{ error: 'bootstrap_in_progress', book_id, session_id }`; уже bootstrapped →
  **200 no-op** `already_bootstrapped: true`. Чистка partial-глав/героев — только под lock'ом.
- **Одна глава на `chapter_index`** (`@animastor/vbook-runtime` 0.6.0): первое окно переиспользует главу и
  заменяет её сцены; два файла с одним `chapter_index` → `DuplicateChapterIndexError` вместо тихого дубля
  в `chapters_order`.
- **`chapter_id` вместо `undefined`:** чанки и placeholder-аудио `/bootstrap`, `trigger-next-window`,
  `window-generator`; ответ `/bootstrap` — `chapters[].chapter_id` (+ `chapter` = тот же id).
- **Окно 0 в PG:** `book_generation_sessions.source_offset_start/end` заполняются.
- **Клиенты:** web (`@animastor/web-generator-vbook` 0.2.0) и Android — POST отправляется один раз (web ретраев
  не делал и раньше; Android — `retryOnConnectionFailure(false)` для bootstrap-вызовов), повторный старт при
  POST в полёте игнорируется, 409 → слежение за прогрессом. Паритет — `architecture/ANDROID_WEB_PARITY.md`,
  строка 2026-11-26.
- Книга `ba_1795695606197` не чинилась (владелец удалит и импортирует заново).
- Отчёты: `reports/2026-11-26/bootstrap-idempotency.md`, `reports/2026-11-26/bootstrap-idempotency-release.md`.

## 2026-11-25

### Release — post171: свои build_id новых книг, дата пустой книги, отказ запуска при идущей генерации (backend `deploy-5beff62`, web, Android 0.3.3)

- **Прод:** backend `deploy-5beff62` (`sha256:f50657b7…`, merge `5beff62`, approve `acbc16a`), deploy `1878010`
  (только строка `image:` backend), web `e1cd6a8`, Android **0.3.3 (versionCode 16)** (`12db5fb`), version.json — site `2b338b2`.
  Образ `deploy-af7babd` (merge `af7babd`) не выкатывался: в нём был опубликованный `@animastor/editor` 0.5.0 без фикса пустой книги.
- **Дата пустой книги:** `GET /api/v1/books` — у пустой книги без `updated_at` поле `updated_at_ms` = `created_at`
  (раньше `null`, «Изменена» без даты); `updated_at` не меняется (`05-frontend/MY_BOOKS.md`).
- **build_id новых книг не общий:** пустая книга — `manual_<uuid>` (было `manual_<Date.now()>`, совпадал у двух книг одной
  миллисекунды; `@animastor/editor` **0.5.1**). Импорт `.vbook`: архив без `build_id` или с `build_id`, который уже называет
  другая книга (PG — любая таблица с `build_id` и `book_id`, или её манифест; ошибка PG = «занят»), получает `vbook_<uuid>`,
  записанный в манифест; повторный импорт той же книги свой `build_id` сохраняет.
- **`OUTPUT_DIR/default/`** каскадом удаления книги целиком не удаляется никогда — только записи самой книги, `voices/`
  остаётся (`03-audit/DELETE_LIFECYCLE_AUDIT.md` §2.2). На проде книг без `build_id` нет, каталога `default/` нет — миграции не было.
- **Отказ запуска при идущей генерации (web + Android):** если сессия шла до нажатия, отказ (409/422) возвращает
  `isRegenerating` / `newGenerationPending` / статус к значениям до нажатия; если не шла — как раньше (IDLE, флаги сброшены).
  Web `settleRefusedStart`, Android `GenerationStartArming.settleRefused`; паритет — `architecture/ANDROID_WEB_PARITY.md`,
  строка 2026-11-24 (FIXED).
- **Guard пакетов:** `backend/tests/packages-published.test.js` — `src` каждого пакета из `packages/`, который backend ставит
  из npm, должен совпадать с установленной копией (`DONT_DO.md` №12).
- Отчёт: `reports/2026-11-24/post171-fixes.md`.

## 2026-11-24

### Release — «Мои книги» (backend `deploy-43c76a8`, web, Android 0.3.2)

- **Прод:** backend `deploy-43c76a8` (`sha256:a8684646…`, merge `43c76a8`, approve `14aeac3`), deploy `fd4027c`
  (строка `image:` backend + nginx), web `99b805e`, Android **0.3.2 (versionCode 15)** (`a37182a`), version.json — site `37de256`.
- **«Мои книги»** (`05-frontend/MY_BOOKS.md`): Библиотека — вкладки «Мои книги» (`/library?tab=mine`) и «Общая библиотека»
  (`?tab=public`, «Скоро»); один экран для «Файл» → «Библиотека», Настройки → «Мои книги», меню аккаунта → «Мои книги»;
  список своих книг (недавно открытые сверху, формат VBook, «Открыта/Изменена»), «Удалить сгенерированный контент» /
  «Удалить книгу» с подтверждением, где названа книга; книга 3.1 — «устаревший формат», только удаление. Блок «Очистить»
  в Настройках убран.
- **Backend:** `GET /api/v1/books` + `vbook_version`, `last_opened_at`, `updated_at_ms`, `has_generated_content`, порядок —
  недавно открытые, `limit` ≤ 500; `POST /api/v1/book/:id/opened` пишет только `books.last_opened_at` (аноним 401, чужая 403,
  3.1 — 409). Миграция **MB-1** при старте: `books.last_opened_at BIGINT NULL` (аддитивная, без backfill).
- **Каскад удаления каталога сборки:** `DELETE /book/:id/cache` и `DELETE /book/:id` удаляют и `OUTPUT_DIR/<manifest.build_id>/`
  книги VBook 4 / v2 без чанков Redis (раньше оставался). `build_id`, который называет и другая книга (PG или её манифест;
  ошибка PG = «общий»), каталогом целиком не удаляется — только записи удаляемой книги, `voices/` и файлы другой книги остаются.
- **nginx:** `app.animastor.org/library` — экран SPA (прямая загрузка и F5 остаются в приложении); публичная
  `animastor.org/library` не менялась.
- **Таймер после отказа запуска (web + Android):** при 409 `layer_disabled`, 422 `book_has_no_text` (web также 409
  `voice_reference_required`) таймер, запущенный нажатием, возвращается к прежнему значению, поток прогресса закрывается
  (если генерация до нажатия не шла). Сетевая ошибка и 429 — без изменений. Web `d348145`, Android `0fcc69d`
  (`GenerationStartArming`); паритет — `architecture/ANDROID_WEB_PARITY.md`, строка 2026-11-24 (FIXED).
- Отчёты: `reports/2026-11-22/my-books.md`, `reports/2026-11-24/stage171-my-books-release.md`.

### Fixed — понятное сообщение при запуске генерации на книге без текста (web + Android 0.3.1)

- `POST /api/v1/book/:id/regenerate` на книге без текста отвечает **422** `book_has_no_text` (backend с 22.11,
  на проде с `deploy-12dbc4e`). Раньше web показывал английский `message` сервера в обёртке «Не удалось запустить»,
  Android — тост `HTTP 422`.
- Теперь оба фронта показывают свою строку по коду `generate_book_has_no_text` — ru: «В книге пока нет текста —
  добавьте текст в сцены и запустите генерацию.», en: «The book has no text yet — add text to its scenes, then start
  the generation.» — без обёртки; сессия не остаётся в состоянии «генерируется». Неизвестный код ошибки запуска —
  `message` с сервера (на Android раньше — транспортный `HTTP <код>`).
- Web `30b448b`; Android `e1d8bb4`, версия 0.3.1 (versionCode 14). GAP закрыт: `architecture/ANDROID_WEB_PARITY.md`,
  строка 2026-11-24.
- Отчёты: `reports/2026-11-24/frontend-book-has-no-text.md`, `reports/2026-11-24/stage170-frontend-release.md`.

## 2026-11-23

### Release — backend `deploy-4160db5` (`@animastor/assistant` 0.3.2)

- **Прод:** backend `deploy-4160db5` (`sha256:3e1cc8b1…`), deploy `100d8c2`. Промежуточный `deploy-12dbc4e`
  (assistant 0.3.1, 22.11, deploy `5e0a5df`) — честный итог правки, 422 `book_has_no_text`, каскад удаления.
- **0.3.2:** системная модель (nemotron) передаёт `edit_book` как `{"patches": "<JSON-строка массива>"}` — 0.3.1
  честно отказывала («called without patches»); `editBookPatches` разбирает такую строку, одиночную операцию и голый
  массив. Прод-проверка на тестовом аккаунте: «добавь сцену с двумя юнитами и video.action» → `edit_outcome:
  applied`, сцена и `video.action` на диске; правка текста и `video.action` существующего юнита — `applied`.
- Отчёты: `reports/2026-11-22/stage168-prod-release.md`, `reports/2026-11-23/stage169-prod-release.md`.

## 2026-11-22

### Fixed — ассистент не отвечает «Done», если книга не изменилась (`@animastor/assistant` 0.3.1 → 0.3.2)

- **Инцидент 19.11** (книга v4, backend `deploy-045328c`, assistant 0.3.0): ассистент ответил «Done. I've added … as
  Scene 2 … filled in video.action», книга осталась с одной пустой сценой. Модель ни разу не вызвала `edit_book`:
  контекст книги в системном промпте требовал «modify it as needed, and return the full changed version in your
  response», режим Edit — «Always confirm changes with the user before applying»; модель вставляла JSON сцены в текст,
  роуты отдавали её текст как есть. Разбор — `reports/2026-11-22/assistant-edit-bug.md`.
- Контекст книги — **снимок только для чтения**; в ходе с `edit_book` он указывает на инструмент, в других режимах —
  «в этом режиме книгу менять нельзя». Промпт Edit: вызывать `edit_book` в том же ходе, не заявлять правку без
  вызова; пути глав / сцен / юнитов (`add /chapters/<i>/scenes/-`, поля `text`, `audio`, `image`, `video.action`).
- **Честный итог правки** в обоих роутах (`/ai/chat`, `/ai/chat/stream`): новое аддитивное поле `edit_outcome`
  (`applied` | `rejected` | `claimed_not_applied` | `none`) в ответе и в SSE-кадре `done`. Отклонённая или
  несохранённая правка — «⚠️ The book was NOT changed: <причина>» вместо текста модели; заявление правки без вызова
  (`Done`, `I've added`, `Готово`, `добавил…`, вставленный JSON книги) — одна корректирующая повторная попытка у
  облачных провайдеров, затем «⚠️ The book was NOT changed …».
- Сцене / юниту, добавленным без id, сервер присваивает `sc-`/`iu-` + 8 hex; несколько вызовов `edit_book` за ход
  применяются накопительно и сохраняются один раз; `edit_book` вне Edit-хода (другой режим, книга `locked`)
  отклоняется — раньше встроенный в текст вызов применялся в любом режиме.
- Диагностика: строка на каждый ход (`turn session=… edit=… patches=…`, без текста промпта и ответа) и причина
  неприменённой правки. Профиль — `architecture/ai-assistant-extraction.md` §13.

### Changed — `/regenerate` на книге без текста: 422 `book_has_no_text` (backend)

- Раньше команда принималась, audio-диспетчер получал 0 задач (`no_jobs_generated`), повторял каждый тик и
  отменялся — пользователь видел только «failed». Теперь до любых задач / dirty / диспетчера (обе оркестрации):
  **422** `{error:'book_has_no_text', code:'book_has_no_text', message}`, если у книги есть сцены, но ни у одной
  нет материала для запрошенных слоёв (audio — текст; image — текст, `image.prompt` или обложка; video — то же или
  `video.action`). Книга без сцен — прежний пустой 200. `architecture/COMMAND_ONLY_GENERATION.md` §«Команды и
  отмены». Web показывает текст `message` (без ключа i18n), Android — общий «HTTP 422»: **GAP** в
  `architecture/ANDROID_WEB_PARITY.md`.

### Fixed — удаление книги дочищает IU-реестр, IU-таблицы, `gen_command_skips`, дочерние `agent_*` (backend)

- `book-deletion.cjs`: ключи `animastor:iu:<unit_id>` (ключуются юнитом — ни один шаблон `cleanBookRedisKeys` их не
  ловил; id юнитов — из бандла до `resetBook` и из PG до чистки; ключ удаляется, только если его `build_id` — сборка
  этой книги и юнит не принадлежит другой книге); таблицы `iu_image_pointers`, `iu_image_fence_reservations`; явное
  удаление `gen_command_skips` (по `gen_commands.book_id`) и `agent_messages` / `agent_conversations` /
  `agent_steps` до родителей (раньше — только через FK `ON DELETE CASCADE`).
- Сироты демо-книги `master_margarita_demo` (11 ключей Redis, `data/output/demo_static_007`)
  — следствие ручной уборки проверки 13.11 (строки PG и каталог книги удалены вручную, без `DELETE /book`), а не
  сбоя каскада. `03-audit/DELETE_LIFECYCLE_AUDIT.md` §10.

## 2026-11-20

### Changed — gpu-hub: тег образа неизменяем

- `gpu-hub-ghcr-release` отказывает, если `image_tag` уже есть в GHCR: проверка манифеста до сборки и ещё раз
  перед `docker push`; продолжает только чистый `404`, любой иной ответ, ошибка токена или таймаут — отказ
  (fail closed). Повторный релиз коммита — только с новым тегом, существующий тег не переезжает на другой digest.
  Решение владельца после релиза v0.3.5. Описание — `animastor-gpu-hub` `DEPLOYMENT.md` §4; скрипт
  `.github/scripts/ghcr-tag-absent.sh`; hub main `06c71b5`.

## 2026-11-19

### Release — VBook v4 выкачен

- **Прод:** backend `deploy-045328c` (`sha256:eba13ade…`), gpu-hub `v0.3.5` (`sha256:55659364…`), deploy `fe8b833`;
  web `38fc8e3` (`app.animastor.org`); APK **0.3.0 (13)** на сайте без принудительного обновления (§13 В29).
  Записи 12.11–18.11 с пометками «не выкачено» / «APK не выложен» этим релизом закрыты.
- **Пакеты npm (финальные, §13 В28):** `vbook-runtime` 0.5.0, `ai-analysis` 0.2.0, `editor` 0.5.0, `player` 0.1.5,
  `generation` 0.3.0, `orchestration` 1.4.1, `assistant` 0.3.0, `installer` 0.2.11, `web-editor` 0.3.0,
  `animastor-comfyui-workflow-connector` 0.2.0.
- **Worker:** нода `SaveAudioAnimastorReference` (`comfyui-nodes/animastor-voice-ref`) в main `8745ca9`; хаб отдаёт
  installer 0.2.11 с манифестом `qwen-tts.json` (`custom-node:animastor-voice-ref` @ `6a88ad9`).
- Решения владельца по шагу 6 — `architecture/VBOOK_FORMAT_V4.md` §13 В26–В30.

### Deployment / infra (релиз VBook v4)

- **gpu-hub v0.3.5 — без хостов по умолчанию** (решение владельца по вопросу 2 шага 6): `REDIS_URL` и `BACKEND_URL`
  обязательны, без них — одна строка `[FATAL]` и выход 1 до подключения к Redis; прод-compose задаёт `BACKEND_URL`
  явно (раньше работал на значении по умолчанию). `architecture/EXPERIMENTAL_BETA_DOCKER_DEPLOYMENT.md`.
- **`dns_search: .` у всех сервисов прод-compose** (решение владельца по вопросу 1): контейнер не наследует
  `search webhostbox.com` хоста; короткое имя отсутствующего сервиса больше не уходит на чужую машину. Хост не менялся
  — инструкция владельцу в отчёте релиза.
- **Пакеты:** в состав релиза добавлен `animastor-comfyui-workflow-connector` 0.2.0 (от него зависит
  `@animastor/generation` 0.3.0; в плане публикации его не было). Backend и web берут пакеты v4 из реестра вместо `file:`.

---

## 2026-11-18

### Android (VBook v4, шаг 6; ветка `feat/vbook-v4`, 0.3.0 (13), APK не выложен)

- **«Герои» вместо «Персонажи» / «Голоса» / «Поведение»:** сетка и карточка героя (личность, внешность, облики с
  назначением на главы и сцены, голос с блоком референса — статусы кандидатов, опрос раз в 3 с, закрепление только
  `ready` + `passed`, «тембр изменён», загрузка своего образца с `client_action`; привычки с выключателями правил;
  референс-картинки деградируют на 404 до шага 7), `dirty_scenes`, `possible_duplicate`, битый файл по id или по имени.
  `repository/HeroModel.kt` один в один с web `heroModel.ts` (те же фикстуры), `repository/HeroApi.kt` — все маршруты
  `VBOOK_FORMAT_V4.md` §12е (запросы сверены MockWebServer-тестом). Модели и маршруты 3.1 удалены.
- **Вкладка «Сцена»:** облик участника (`POST /looks/assign`), разовая правка `look_patch` вместо `scene.passport`,
  «Проблемы книги» (`unknown_participant`) со ссылками на сцены. **Книга 3.1** — «удалите и импортируйте заново».
- **Личный AI-провайдер:** «Отключить рассуждение модели» и `reasoning_effort` (RSN-1); `reasoning_budget_exhausted`
  — текст по провайдеру. Профиль промптов — только для чтения не-админу. Старая гостевая cookie `animastor_gid`
  удаляется. Генерация и запись — только по явному действию (тест). `testDebugUnitTest` 340/0, `apk-build.sh release`
  OK. Статусы 17 пунктов — `architecture/ANDROID_WEB_PARITY.md`; `05-frontend/HERO_CARD.md` §8.

### Backend (решения владельца по шагу 5; ветка `feat/vbook-v4`)

- **Запись `/api/v1/connectors` — только админ платформы** (коннекторы и глобальный профиль промптов — системные
  данные); `GET /auth/me` отдаёт `user.is_admin`. Аудит всех маршрутов записи под `/api/v1` — других пробелов нет
  (`architecture/AUTH_IMPLEMENTATION.md` §2b, `VBOOK_FORMAT_V4.md` §13 В23).
- **`REDIS_HOST` / `REDIS_PORT` / `PG_HOST` — только из env**, без значения backend не стартует (`[FATAL]`), коротких
  имён по умолчанию нет; `docker-compose` и CI задают значения явно. Причина — wildcard search-домен хостера в
  `/etc/resolv.conf` VPS (`architecture/EXPERIMENTAL_BETA_DOCKER_DEPLOYMENT.md`, §13 В24).
- **`reasoning_budget_exhausted` называет провайдера** (`Provider: system|personal.` в тексте, `provider_source` в
  теле 400 и событии прогресса): системный — «обратитесь к администратору», личный — `/settings/ai`
  (`architecture/EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a, §13 В25).

### Frontend (web, правки шага 6)

- Уведомление `reasoning_budget_exhausted` — по провайдеру (админу — ссылка на `/admin`); селектор профиля промптов
  в `/settings/worker` — только для чтения не-админу; `isAdminUser` по `is_admin`.

### Deploy (ветка `animastor-deploy` `feat/vbook-v4-infra-hosts`)

- `docker-compose.yml`: backend получает `REDIS_HOST=redis`, `REDIS_PORT=6379` явно (вливать вместе с релизом backend).

### Frontend (VBook v4, шаг 5 — web; ветки `feat/vbook-v4`, не выкачено, не опубликовано)

- **Карточка героя на контракте шага 4** (`animastor-web` `feat/vbook-v4`, собрана merge-коммитами из
  `feat/hero-card`, `feat/voice-references` и `main`): вкладка «Герои» — единственное место героев, блок референса
  голоса перенесён в карточку (`/heroes/:heroId/voice/…`), старые «Персонажи» / «Голоса» / «Поведение»,
  `features/voices`, `api/behaviors` удалены. Загрузка образца — команда с `client_action`; статусы кандидатов и опрос
  раз в 3 с; закреплять только `ready` + `passed`; «тембр изменён» (`reference_outdated`); битый файл по имени
  (`/hero-files?file=`); показ `message` ошибок; `dirty_scenes`; запрет `passport: null` при обликах; 201 на создание;
  `possible_duplicate` — жёлтая строка; `image-refs` 404 и книга без сборки — блок «недоступен».
  `05-frontend/HERO_CARD.md` §6, §7, §10; `architecture/VBOOK_FORMAT_V4.md` §12ж.
- **Вкладка «Сцена»:** облик участника, разовая правка `look_patch.<id>.<поле>` (`passport.*` не отправляется),
  `unknown_participant` — блок «Проблемы книги» со ссылками на сцены. **Книга 3.1** — состояние «удалите и
  импортируйте заново».
- **Настройки AI-провайдера (GAP RSN-1):** «Отключить рассуждение модели» и `reasoning_effort` в `/settings/ai` и в
  админке; `reasoning_budget_exhausted` — понятный текст со ссылкой на настройку.
  `architecture/EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a.
- **`@animastor/web-editor` 0.3.0:** только локации (схемы героев и `BehaviorAddDialog` удалены); app — через
  `file:` до публикации.
- **Паритет:** точный список для Android (шаг 6) — `architecture/ANDROID_WEB_PARITY.md`, «VBook v4 — шаг 5 (web) →
  шаг 6 (Android)».

### Backend (решения владельца по шагу 4; ветка `feat/vbook-v4`)

- **`voice.reference_outdated` — только для `source: designed`**; у загруженного образца хэш тембра не пишется
  (`VBOOK_FORMAT_V4.md` §5.2, §13 В21).
- **Гость не заводится ни на каком маршруте:** анонимный запрос к `/api/v1/book/*` и анонимная запись под `/api/v1`
  — 401 `login_required` до маршрута, без строк `users` / `workspaces` / `guests` (кроме `/auth/*` и машинных
  поверхностей со своими ключами); ранее заведённые гости работают (`architecture/AUTH_IMPLEMENTATION.md` §2a,
  §13 В22).

### Architecture (VBook v4, шаг 4 — API героя; ветка `feat/vbook-v4`, не выкачено)

- **API героя** (`@animastor/editor` 0.5.0): `GET/POST /heroes`, `GET/PATCH/DELETE /heroes/:heroId` (белый список
  полей, `if_rev` → 409 `rev_conflict`, диктора удалить нельзя — 409 `narrator_required`, `?broken=1`), правила и
  облики героя, `POST /looks/assign`, `GET/PATCH /behaviour`, `PATCH /scene` с `looks.<id>` и `look_patch.<id>.<поле>`.
  Битый файл с именем, которое не id, — `DELETE /hero-files?file=<имя>` (только имя из текущего `hero_issues`).
  Запись героя — точечная, через `characterStore`. Маршруты 3.1 `/characters`, `/voices`, `/behaviors` и временный
  409 `vbook_v4_pending` удалены. Вычисляемые поля героя: `rev`, `voice.reference_state`, `voice.reference_outdated`,
  `image_refs[].state`. `architecture/VBOOK_FORMAT_V4.md` §8.2, §12е.
- **Референс голоса — на герое**: `/heroes/:heroId/voice/candidates[/design|/upload|/:name]`, `/voice/file/:name`,
  `/voice/reference`; команды — только с `client_action.action_id` (загрузка своего образца тоже); старые
  `/voices/references…` удалены. Контракт для фронтов — `05-frontend/HERO_CARD.md` §6, §10.
- **Решения владельца 18.11 (§13 В17–В20):** audio — только при смене закреплённого референса; при закреплении
  пишется `source_timbre_sha256` (схема героя), API отдаёт `voice.reference_outdated`, ничего не перегенерируется
  само; резолвер облика в реестр инвалидации передаёт хост; нечёткое сопоставление участников убрано (картинка и
  видео — только точный id), неизвестный участник — предупреждение `unknown_participant`; возможные дубликаты
  анализа — `possible_duplicate` в `hero_issues` (`blocking: false`), хранятся в `book.json`
  `analysis.possible_duplicates`.
- **Книга 3.1** — генерация, анализ, редактор и ассистент отвечают 409 `unsupported_vbook_version` тем же телом, что
  `GET /book`; удаление книги разрешено (`architecture/VBOOK_FORMAT_V4.md` §9).
- **Ассистент** (`@animastor/assistant` 0.3.0): `edit_book` по `/heroes/<id>/…` (id, не индекс), старые пути —
  отказ с подсказкой; промпт о героях.
- **Провайдер:** тест соединения и чат-ассистент применяют `disable_thinking` / `reasoning_effort` тем же хелпером
  `ai-reasoning.js`, что анализ — `architecture/EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a.
- `@animastor/player` 0.1.5 — на `vbook-runtime` ^0.5.0.

## 2026-11-17

### Architecture (VBook v4, шаг 2б — правки по приёмке 2.6; ветка `feat/vbook-v4`, не выкачено)

- **Герои между окнами анализа не дублируются.** Шаг извлечения героев получает реестр книги (`id`, `name`,
  до 8 `aliases`, без паспортов; лимит 6000 символов, сначала герои, названные в тексте окна) и правило
  `characters.md` «известного героя вернуть с его id». Страховка: кандидат, однозначно названный алиасами из
  `mentions` окна как один герой книги, — этот герой (`matched_by_mentions`); неоднозначное не сливается. Каждое
  слияние — строка журнала с причиной и уликами. Имя, под которым модель вернула известного героя, становится
  его алиасом. `architecture/VBOOK_FORMAT_V4.md` §12в.
- **Рассуждающие модели.** У AI-провайдера (system и workspace) — настройки `disable_thinking`
  (`chat_template_kwargs: {enable_thinking:false}`) и `reasoning_effort`, по умолчанию выключены; миграция
  `RSN-1`; API: `PUT /api/v1/settings/ai/provider`, `PUT /api/v1/admin/system-ai`; в UI — позже (GAP в
  `architecture/ANDROID_WEB_PARITY.md`). Пустой ответ после исчерпания лимита на рассуждение — понятная ошибка
  без повторов. `architecture/EXPERIMENTAL_BETA_PERSONAL_AI_PROVIDER.md` §18a.
- **Лимиты шагов по числу юнитов:** визуал сцены, сверка паспортов, полировка раскадровки —
  `max_tokens = 1024 + N × норма` (4096–16384); юниты в промпте один раз; сверка и полировка возвращают только
  изменённые юниты.
- **Голоса — правила очистки v3:** суффикс «Native <язык книги> pronunciation» по языку книги и без него при
  акценте; икота, опьянение, плач, болезнь, «запыхался» не попадают ни в `timbre`, ни в `manner`.
- **Скрипт приёмки 2.6** — правило В4 по умолчанию (пустая `manner` → WARN, exit 0; пустой `timbre` — провал),
  флаг `--allow-empty-manner` убран.

### Architecture (VBook v4, шаг 3 — генерация читает героев; ветка `feat/vbook-v4`, не выкачено)

- **Картинки и видео читают внешность только через `resolveHeroLook`** (облик сцены → облик главы → паспорт,
  затем `look_patch`); `resolvePassport`, `scene.passport`, `book.characters` в генерации не читаются. Промпты книги
  v4 совпадают с эталоном 3.1 той же книги (фикстура шага 3). `architecture/VBOOK_FORMAT_V4.md` §12д.
- **Реестр инвалидации (`@animastor/generation` 0.3.0):** производный ключ `scene.resolved_looks` → image + video
  ровно тех сцен, где изменилась итоговая внешность; голос героя — `heroes.voice` (audio при смене закреплённого
  референса). `@animastor/orchestration` 1.4.1.
- **Поведение:** правила книги — из `behaviour.json` и файлов героев.
- **Референс голоса:** один слой статусов поверх `referenceState` порта.
- `scripts/audit-video-actions.js` читает героев v4. Профильные документы: `GENERATORS.md`, `IMAGINATION_UNIT.md`,
  `VBOOK_BEHAVIOUR.md`, `ai-functional-decomposition-c18.md`.

### Architecture (VBook v4, остатки шага 2б — решения владельца 17.11; ветка `feat/vbook-v4`, не выкачено)

- **Слияние героя по `mentions` — только при двух и более разных уликах**; одна улика — новый герой и строка журнала
  «Possible duplicate». `architecture/VBOOK_FORMAT_V4.md` §12г.
- **Голоса — правила очистки v4:** условие вырезается по клаузе, основная часть остаётся; из `timbre` убирается
  внешность (волосы, лысина, борода, очки, одежда), пол, возраст и телосложение остаются.
- **`video_action_polish`:** `max_tokens = 1024 + N × 60` (4096–16384).
- **Пустая `manner` героя с голосом дозапрашивается** в следующем окне, если голос не защищён; `timbre` не меняется.
- В план шага 4 — тест соединения провайдера и чат-ассистент учитывают `disable_thinking` / `reasoning_effort`.

---

## 2026-11-16

### Architecture (VBook v4, шаг 2 — анализ пишет героев; ветка `feat/vbook-v4`, не выкачено)

- **Решения владельца по вопросам шага 1** (`architecture/VBOOK_FORMAT_V4.md` §13, В8–В16) внесены в код и схему:
  схема `voice.reference` равна порту (только `.wav`; обязательны `ref_text`, `source`, `locked`; `verification`
  обязательна для `designed`, `user` — для загруженного образца); `chapters` и `source` — зарезервированные id;
  битый `behaviour.json` не роняет книгу (правила по умолчанию, блокирует запись поведения и экспорт); пустое
  значение в облике — отсутствующее, с предупреждением `empty_value`; `narrator_missing` — предупреждение, синтез
  без диктора — 409; импорт v4 поверх книги 3.1 — 409 с подсказкой удалить старую книгу.
- **Голос героя — `timbre` + `manner`** из анализа (`voice_generation.md`, `@animastor/ai-analysis` 0.2.0, не
  опубликован); сюжетные указания не попадают ни в одно поле; `instruction` нет.
- **Id героя нормализуется** (транслитерация, snake_case, суффикс при коллизии, reserved не выдаются); один и тот
  же герой в следующих окнах получает тот же id; алиасы пишутся из упоминаний; `mentions.json` не создаётся.
- **Следующее окно анализа не заменяет** голос, референс, облики и правки пользователя — только добавляет
  недостающее. Реестр героев окна читается из файлов героев.
- **Сверка паспортов** пишет `scene.look_patch` только при отличии от итогового облика (`resolveHeroLook`).
- Примеры для LLM (`backend/ai/examples`) — книга в раскладке v4.
- **Пути загрузок референса голоса**: три места в `audio/voice-references.js`, остававшиеся на `path.join`,
  переведены на `joinInside` с повторной проверкой ссылки; в отчёте шага 1 это было ошибочно указано как сделанное.
- ADR: статус, новый §12б (что сделано шагом 2 и уточнение правила «тот же id — тот же герой»), планы шагов 3
  (один слой статусов референса) и 4 (удаление битого файла по имени из `hero_issues`).

---

## 2026-11-14

### Architecture (VBook v4, шаг 1 — формат; ветка `feat/vbook-v4`, не выкачено)

- **`@animastor/vbook-runtime` 0.5.0** (не опубликован) — формат VBook 4 по `architecture/VBOOK_FORMAT_V4.md` §12,
  шаг 1: раскладка `manifest.json` (`vbook_version: 4`) / `book.json` / `behaviour.json` / `characters/<id>.json` /
  `chapters/`; модель `{manifest, book, bible, locations, behaviour, heroes[], hero_issues[], chapters[]}`;
  хранилище героев с атомарной записью; `validateCharacterFile` / `validateBehaviourGlobals`; схемы
  `character-1` и `vbook-bundle-4`; `resolveHeroLook`; порт голоса переведён на файл героя. **VBook 3.1 не
  читается**: `unsupported_vbook_version` (импорт 422, `GET /book` и скачивание 409).
- **backend**: один импорт `.vbook` вместо трёх копий, экспорт по белому списку (`?skip_broken=1`), версия в
  снимках, книга 3.1 в списке книг — `unsupported: true`.
- **Безопасность импорта**: белый список записей — раскладка v4; файлы 3.1 в архиве v4 пропускаются; путь героя и
  референса — только внутри своей папки; архив без `manifest.json` в корне — `manifest_not_in_root`.
- **ADR**: статус, §12 шаг 2 — нормализация id героя от LLM (транслитерация, детерминированное разведение
  коллизий, тесты на русские имена), новый §12а — что сделано шагом 1 и найденные расхождения Р1–Р8.
- До шагов 2–4 в ветке не работают: редактирование героев (маршруты 3.1 отвечают 409 `vbook_v4_pending`),
  ассистент по путям `/characters` / `/voices` / `/behaviors`, анализ и генерация по прежним картам.

---

## 2026-11-13

### Architecture (уточнение ADR VBook v4; код не начат)

- **Порядок работ v4** (`architecture/VBOOK_FORMAT_V4.md` §12): шаг 0 (проверка входных данных импорта) — отдельным
  релизом → влитие `feat/behaviour-p0` → влитие `feat/voice-references` с публикацией пакетов и живой проверкой на
  GPU → шаги 1–6 v4 поверх неё; ветки v4 (`animastor-backend`, `animastor-web` `feat/hero-card`) перебазируются на
  `feat/voice-references`.
- **Версии публикации** сдвинуты на минор: `vbook-runtime` 0.5.0, `editor` 0.5.0, `generation` 0.3.0,
  `web-editor` 0.3.0; `ai-analysis` 0.2.0, `assistant` 0.3.0; `orchestration` (1.4.1) и `player` — патч поверх 1.4.0 /
  0.1.3. 0.4.0 и 0.2.0 заняты задачей референсных голосов.
- **§5.2**: порт `@animastor/vbook-runtime/voice` уже существует (ветка `feat/voice-references`); v4 меняет только
  место хранения `voices.json` → `characters/<id>.json` и переносит блок референсов из вкладки «Голоса» в карточку
  героя.
- **§13**: ответы владельца 13.11 (В1–В7) — версия формата целое `4`, `source.txt` остаётся, книги 3.1 удаляются
  после релиза, APK обновляется обязательно, выбор облика в редакторе главы отложен.
- **V100 и torch** (`architecture/VOICE_REFERENCES.md` §10, ветка `feat/voice-references`): аудио-нода на sm_70 —
  torch не выше 2.10 для cu128; PyTorch 2.11 убрал Volta из cu128/cu129, остаётся cu126.

### Changed (backend + vbook-runtime; не выкачено)

- **Усилена проверка входных данных импорта.** `@animastor/vbook-runtime` **0.2.1** (прод-линия), 0.3.1
  (`feat/behaviour-p0`), в составе 0.4.0 (`feat/voice-references`); backend — общая проверка идентификаторов в запросах,
  лимиты загрузки. `.vbook` принимается в составе формата 3.1. Профиль — `architecture/AUTH_IMPLEMENTATION.md` §2–3, §5.
- **Изменение поведения:** импорт (`/book/import`, `import-txt`, `import-text`, `load-vbook`, `/generate`) и выгрузка
  книги (`download`, `storyboard`, `audio`, `export`) — только для вошедшего пользователя (гость и аноним — 401
  `login_required`); запросы без идентичности к данным книг — 401, список книг — пустой; `/api/v1/debug/*` — только
  администратор.
- **Web + Android (паритет):** любой 401 вне `/auth/*` один раз открывает окно входа; ошибка импорта —
  «Импорт и скачивание книг доступны после входа в аккаунт». Web `071d6eb`, Android 0.2.9 (11) `31263b3`.
- Удаление книги и очистка кэша затрагивают только файлы этой книги в каталоге результатов.
- Тесты backend больше не обращаются к внешним сервисам.


---

## 2026-11-12

### Architecture (решение; код backend не начат)

- **VBook v4 — «файл на героя»** (`architecture/VBOOK_FORMAT_V4.md`, ADR). Решения владельца 12.11: один JSON на героя
  `characters/<id>.json`; диктор — герой; бинарники в `.vbook` не кладутся; **миграции 3.1 → 4 и совместимой
  API-проекции нет** — импорт TXT сразу создаёт v4, книга 3.1 при открытии и импорте даёт
  `unsupported_vbook_version` с понятным текстом; API, web и Android меняются одним релизом;
  `manifest.vbook_version = 4`.
  - Герой — один объект на диске, в памяти (`book.heroes[]`) и в API (`heroes[]`): `passport`, `voice`
    (`timbre` + `manner` вместо `instruction`, `reference`), `behaviour` (`profile` + правила героя), `aliases`
    (вместо `mentions.json`), `image_refs`, `notes`. Схема — `architecture/schemas/animastor.character-1.schema.json`
    с тремя примерами.
  - **Облики героя** (§4a, дополнение владельца): именованные перекрытия паспорта `looks[]` в файле героя (поле
    облика целиком заменяет базовое); назначение `chapter.looks` / `scene.looks` (сцена важнее главы, `"base"` —
    базовый вопреки главе); разовая правка `scene.look_patch`; **один резолвер** `resolveHeroLook` в
    `@animastor/vbook-runtime` вместо четырёх; `scene.passport`, `chapter.character`, `scene.visual.character`
    удаляются. Инвалидация — производный ключ `scene.resolved_looks` → image + video только тех сцен, где изменился
    итог; аудио не затрагивается. На будущее записано: облики из текста по точной цитате (`look.evidence`).
  - Архив: единый корень, точные пути, белый список при импорте и экспорте, одно написание `behaviour`
    (`behaviour.json` — только дефолты и глобальные правила).
  - API: `/book/:id/heroes[/:heroId]`, правила героя, `if_rev`; маршруты `/characters`, `/voices`, `/behaviors` и
    поля `characters`, `voices`, `behaviors`, `behavior_rules` удаляются.
  - Атомарная запись файла героя, валидация, битый файл одного героя не ломает книгу (`hero_issues`).
  - Разведка: карта чтения / записи данных героя по репозиториям и 23 несогласованности формата (§11).
  - План по шагам с критериями приёмки и порядком публикации пакетов (§12); открытые вопросы владельцу (§13).
  - Контракт `voice.reference` (§5.2) сведён с разведкой задачи референсных голосов (коммитов у неё на 12.11 нет):
    общий порт `getCharacterVoice` / `setCharacterVoiceReference`, референс создаётся только из `timbre`,
    `build_<id>/voices/` не удаляется очисткой кэша.

### Feature (web, ветка `feat/hero-card`; не влито, не выкачено — ждёт backend v4)

- **Карточка героя** (`05-frontend/HERO_CARD.md`): вкладка «Герои» редактора вместо «Персонажи» / «Голоса» /
  «Поведение» — сетка плиток и карточка в стиле RPG. Одно сохранение — один `PATCH` только изменённых полей с
  `if_rev`; выключатели правил, закрепление референса и загрузки — сразу. Единственная команда генерации —
  «Создать кандидатов» (с `client_action`); открытие сетки и карточки ничего не запускает. Книга 3.1 — отдельное
  состояние экрана. Раздел «Облики» в духе экипировки: базовый + именованные облики,
  итоговые характеристики с подсветкой изменённых полей, место под референс облика, «где действует» с переходом в
  сцену, назначение на главы и сцены из карточки и из редактора сцены. Web `fb9f5cf` (vitest 369/0, tsc OK). Android — спецификация §8 и GAP в
  `architecture/ANDROID_WEB_PARITY.md`.

### Feature (референсные голоса героев; не влито, не выкачено)

- **Голос героя — один закреплённый референс, каждый чанк — клон с него.** Нормативный документ —
  `architecture/VOICE_REFERENCES.md`. Решения владельца (§2): референсы только в папке контента
  `build_<id>/voices/`, диктор = герой `narrator`, `locked`, генерация только по явной команде, строгая сверка
  транскрипта, без совместимости со старыми голосами (`instruction` больше не читается).
  - Голос: `voices.json[id] = {timbre, manner, timbre_source, reference}` через порт `@animastor/vbook-runtime/voice`
    (при v4 меняется только порт). Описание из анализа чистится правилами (без LLM), `timbre_source: cleaned`.
  - Кандидаты: kind `voice_reference` (orchestration v2), VoiceDesign на фразе-шаблоне языка книги (ru/en/de),
    3 seed; нода воркера `SaveAudioAnimastorReference` (ffmpeg → WAV s16le mono 24 кГц, faster-whisper,
    JSON в RIFF); backend вырезает LIST, считает sha256 хранимого файла, сверяет транскрипт строго.
  - Озвучка: нарратор — Base + `LoadAudio` → `VoiceClonePrompt` → `VoiceClone`; диалог — слоты `LoadAudio`,
    неиспользуемые слоты удаляются, VoiceDesign в рабочих workflow не грузится; язык книги → `target_language`.
    Нет закреплённого референса → `409 voice_reference_required` (`character_ids`, `reasons`), без фолбэка.
    Референсы приходят воркеру как `input_files`. Legacy-оркестрация аудио больше не делает.
  - «Очистить кэш» и cleanup не трогают `voices/`; удаление — только с книгой.
  - API `/api/v1/book/:id/voices/references…` (список, кандидаты, загрузка, прослушивание, закрепление,
    открепление, удаление). Web — блок во вкладке «Голоса»; Android — `timbre`/`manner`, блок — GAP.
  - Установка `audio/qwen-tts` 2026.11.12-r1: нода `animastor-voice-ref` из подкаталога репозитория (установщик
    0.2.11), faster-whisper small (sha256-пин), 4 workflow, VRAM 12 → 8 ГБ (оценка).
  - Пакеты (не опубликованы): `@animastor/vbook-runtime` 0.4.0, `animastor-comfyui-workflow-connector` 0.2.0,
    `@animastor/generation` 0.2.0, `@animastor/orchestration` 1.4.0, `@animastor/editor` 0.4.0,
    `@animastor/installer` 0.2.11, `@animastor/web-editor` 0.2.0.
  - Отчёты: `reports/2026-11-12/voice-references-recon.md`, `reports/2026-11-12/voice-references.md`.

Уточнение 13.11 (в том же документе, §10): аудио-нода на V100 (sm_70) — **torch не выше 2.10 для сборок cu128**, так как
PyTorch 2.11 убрал Volta из cu128/cu129 (V100 остаётся только на cu126). Симптом нарушения —
`no kernel image is available for execution on the device`.

---

## 2026-11-10

### Feature (поведения героев, фаза 0; ветка `feat/behaviour-p0` влита в main 13.11, не выкачено)

- **Поведения героев — детерминированное применение к видео** (`architecture/VBOOK_BEHAVIOUR.md`; основа — разведка
  `architecture/VBOOK_BEHAVIOUR_RECON.md`, вариант C, влита в main 10.11).
  - **`behavior.json` v2**: `{schema_version: 2, rules, characters}` на диске и в памяти; файл v2.1 мигрирует при загрузке
    (все ключи → `characters`), сохраняется всегда v2; экспорт `.vbook` — формат диска, импорт старых — миграция.
    **API без изменений для клиентов**: `GET /book` отдаёт `behaviors` плоской картой героев + `behavior_rules` (только
    чтение) — решение владельца 10.11, иначе Android ≤ 0.2.8 не разберёт книгу. `PUT /book` раскладывает плоскую карту в
    `characters` и не теряет `rules`; без `behaviors` хранимый документ не меняется (раньше сбрасывался в `{}`).
    Редактор (POST/PATCH/DELETE, каскад удаления героя) и ассистент (`edit_book`, страж путей v2.1) — `characters.<id>`.
  - **Правила** `{id, scope, character_id?, when:{emotion, unit_type?}, then:{action}, strength, probability, cooldown_iu,
    priority, enabled?}`; дефолты `backend/ai/examples/behaviour-rules.json` — 7 глобальных правил-жестов (EN, без
    внешности/одежды; `probability 0.25`, `cooldown_iu 4`, `strength 0.6`); 9 правил примера `behavior.json` — образец
    `behaviour-rules.example.json`, не загружается (ни матчером, ни промптом импорта); эффективные = дефолты ⊕ правила
    книги по `id` (поверхностное слияние, `enabled:false` выключает). Удаление героя (редактор и `edit_book`) удаляет и
    его правила `scope:"character"`.
  - **`unit.state`** — эмоция героя в IU из словаря 15 EN-слов; возвращается шагом `visuals` в том же вызове LLM,
    валидируется хостом.
  - **Матчер** — чистая функция: `seed = sha256(book:rule:unit)`, порог `probability`, `strength 0` = выкл., cooldown по
    (правило, герой) внутри сцены, одно поведение на героя в IU (priority, затем id), пропуск `behaviour_locked`/заполненных IU,
    снимок `action`; **лимит на сцену** `max_per_scene` (дефолт 2, книга переопределяет `defaults.max_per_scene`, `0` —
    выкл.; считается по IU, внутри IU — priority, id; заполненные и заблокированные IU входят в счёт). Вызов — один хук после всех LLM-шагов окна в **обоих** путях раннера; только IU окна; без правил — no-op.
  - **Видео**: фразы `<character_id> <action>` дописываются к строке сториборда; `video.action`, картинки не меняются.
  - **Инвалидация**: `unit.behaviour` → только video; `unit.state`, `unit.behaviour_locked` → ни один слой; правка правил
    dirty не ставит.
  - Web и Android фильтруют служебные ключи (паритет — `ANDROID_WEB_PARITY.md`, «Открытые GAP» 2026-11-10); Android
    0.2.9 (versionCode 11), `BookData.behaviors` — сырой `JsonElement`.
  - Пакеты: `@animastor/vbook-runtime` 0.3.0, `@animastor/editor` 0.3.0, `@animastor/assistant` 0.2.0,
    `@animastor/generation` 0.1.2 — опубликованы владельцем 12.11 (tarball'ы из npm совпадают с `packages/*` ветки);
    backend берёт их из реестра (`^0.3.0`/`^0.3.0`/`^0.2.0`/`^0.1.2`), `backend/.npmrc` удалён.
  - Документы: `architecture/VBOOK_BEHAVIOUR.md` (новый), `07-agents-and-generators/BEHAVIOR_JSON_LIFECYCLE.md`
    (переписан), `architecture/PHASE_2_CONTRACTS.md` (строка `behavior.json`). Отчёты: `reports/2026-11-10/behaviour-p0.md`, `reports/2026-11-10/behaviour-p0-fix.md`, `reports/2026-11-10/behaviour-p0-limit.md`.

---

## 2026-11-09

### Feature (orch v2, этап 3a — видео; не влито, не выкачено)

- **Видео на оркестрации v2** (`video_group` + `video_merge`) для книг `books.orchestration='v2'`. Решения владельца — ADR
  `architecture/ORCHESTRATION_V2.md` §13 п.11; поведение — §6.3, §6.5, §8.1; ход — §12 «3a». Слой `vbook` (задача H) не входит.
  - **Видео только при реальном аудио сцены** (`scene_assets(audio)` `ready`, не заглушка); аудио в работе → ожидание
    `audio_merge`; иначе `skipped_needs_audio`. Картинки: грязный IU → `skipped_image_dirty`, нет v2-картинки (в т.ч. legacy
    без `gen_parts`) → `skipped_needs_image`; IU в работе → присоединение. Причины — в `summary` команды и в прогрессе
    (`progress-panel`, строка video, поле `skipped`). Недостающее аудио и картинки команда сама не ставит.
  - **Длительности — только реальные** `end_ms − start_ms`, одна функция для плана групп (DP, `totalFrames`, `frame_idx`,
    таймкоды промпта), хэшей и склейки; IU с нулевой длительностью в видео не входит. `part_hash` группы = кадры + снимок
    workflow + длительности; хэш склейки = хэши групп + длительности. Новое аудио → видео устарело, перегенерация только
    командой (`missing`); всё готово, кроме склейки → только локальная склейка.
  - **v2 `audio_merge` пересчитывает тайминги IU** (формулы legacy IU-RECALC) в транзакции приёма; `iu-repo` хранит
    `estimated_duration_sec = 0` как 0 (раньше `0 || null` оставлял старую оценку — причина расхождений на BA).
  - **Кадры по ссылке** `GET /internal/gen/jobs/:id/input/:name` с токеном задачи (без base64); nginx уже пропускает
    (`animastor-deploy` 1b `81dff42`). Воркер **2.5.0** скачивает их в `COMFY_INPUT_DIR`, сверяет sha256, удаляет после работы.
  - Файлы: группы `{prefix}_gN.mp4` (их читают таймлайн плеера, экспорт, cleanup — имена не менялись), итог `{prefix}.mp4`
    (плеер, экспорт). Склейка звук не накладывает (звук — только экспорт → `muxVideoAudio`; «странность» разведки §10 снята).
  - Legacy-видео не трогает v2-книгу (поздний `scene_video` отклоняется до записи, `completeGroup` — `orchestration_v2`).
  - Пакеты: `@animastor/orchestration` **1.3.0** (не опубликован), воркер 2.5.0 (бандл), gpu-hub — перепин lock без релиза.
  - Разведка `architecture/ORCHESTRATION_V2_RECON_VIDEO.md`: §9 п.5 (nginx-лимит есть), §10 (видео без звука — не баг).
  - Отчёты: `reports/2026-11-09/orch-v2-stage3-video.md`, `reports/2026-11-09/orch-v2-stage3-video-durations.md`.

---

## 2026-11-07

### Fix (stage167 — по итогам разбора `reports/2026-11-07/orch-v2-image-scene-run.md`)

- **О1. Прогресс Генератора не залипает из-за HTTP-кэша (web + backend + Android).** 07.11 обычное окно
  Opera отдавало `progress-panel`, снятый в 12:57:00 (`active`, 0/1), хотя команда завершилась в 12:59:55;
  ответы несли только слабый `ETag`, без `Cache-Control`.
  - **backend:** один middleware `src/middleware/no-store.js` на `/api/v1` до маршрутов — GET/HEAD опросных
    путей (`/book/:id/{progress-panel,progress-stream,assets-state,status,agent-status,layer-config,generation*}`,
    `/scene/:b/:c/:s/status`, `/worker/counts`, `/generate/*`) отдают `Cache-Control: no-store` +
    `Pragma: no-cache`, `ETag`/`Last-Modified` подавлены, поэтому `304` на них не бывает. Тест
    `tests/no-store-headers.test.js`.
  - **web:** `api/client.ts` — `cache: 'no-store'` по умолчанию для тех же путей (`isNoStorePath`, один
    список на три стороны), SSE `progress-stream` тоже `no-store`; цикл панели: таймаут 10 с на каждый запрос
    (`POLL_REQUEST_TIMEOUT_MS`), пауза 1,5 с прерывается — `visibilitychange → visible`, `pageshow` (bfcache)
    и SSE `generation_complete` / v2 `progress` с `command_id` перезапрашивают панель сразу
    (`state/panelRefresh.ts`); запрос, пришедший во время опроса, не теряется.
  - **Android 0.2.8 (10):** у OkHttp кэша нет (закреплено тестом); `NoStoreInterceptor` ставит `no-store` на
    те же пути (`PollRequests.kt`, те же фикстуры); `withTimeout(10 с)` на панель и счётчики (read timeout
    клиента — 15 мин); пауза прерывается по SSE и `onResume`.
  - Профильный документ: `architecture/COMMAND_ONLY_GENERATION.md` §«Прогресс Генератора не залипает»;
    паритет — `architecture/ANDROID_WEB_PARITY.md` (PARITY).
- **О2. Legacy read-repair placeholder-аудио не трогает v2-книгу (I2).** `recoverMissingPlaceholders()` шёл на
  каждом `GET /book` и `POST recover-placeholders` без проверки v2 и мог создать placeholder-mp3 +
  `scene_assets(audio)` в обход приёма. Гейт — внутри функции, через общий предикат изоляции legacy
  (`PersistencePort orchestration.isV2Book`, fail-closed — тот же у scheduler, reconcile, scene window).
  `@animastor/editor` не менялся. ADR `architecture/ORCHESTRATION_V2.md` §3 I2. Тест
  `tests/orch-v2-placeholder-readrepair-gate.test.js`.
- **О3. Наблюдаемость v2.** `@animastor/orchestration` **1.2.0** (minor): строки
  `[gen-v2] command-created | claim | accept | error | requeue | command-finished` через порт логгера, поля из
  белого списка (без токенов, путей, параметров); ядро `src/gen` не вызывает `console` само;
  `scene_assets.width/height` у картинок из PNG-валидатора; принятые файлы `0644`. backend: ошибка
  NOTIFY→SSE — `console.warn` вместо пустого `.catch`. gpu-hub **v0.3.3**: access-лог (метод, путь без query,
  код, `worker_id`, мс), пустые опросы задач, 2xx beacon и `/health` — сводкой раз в минуту. ADR §7, §8.4, §9.
- **Установщик 0.2.10: бандл воркера копируется целиком.** Воркер 2.4.1 падал с
  `Cannot find module './worker-logs.cjs'`: 0.2.9 копировал только `manifest.worker_bundle.files`, а
  `worker-logs.cjs` (есть в бандле хаба и в копии внутри пакета установщика) не было ни в одном манифесте.
  Теперь копируется всё содержимое источника (список манифеста — минимальная проверка наличия; `.env`,
  `.env.*` кроме `.env.example`, `node_modules/`, `.git/`, `logs/` — никогда); список файлов бандла —
  в install-state `components.worker.bundle_files`, при обновлении удаляются файлы старой версии, которых
  нет в новой (только записанные установщиком, никогда `.env` / `node-classes.json`); перед стартом все
  локальные `require('./…')` из `worker.cjs` должны быть на диске, иначе FAILED с именем файла.
  `worker-logs.cjs` добавлен в три манифеста и `WORKER_CONFIG_FILES`. Профиль image:
  `gpu_min_vram_gb = 14` (оценка с выводом в `hardware.derivation`; карты 16 GB проходят, 12 GB — нет).
  Профильный документ: `04-planning/INSTALLER_ARCHITECTURE.md` §7.10.

- **Имена моделей в workflow приведены к манифестам (stage166 A, решение владельца).** Источник правды —
  файлы на HF в `packages/animastor-installer/ai/install-manifests`: `img-qwen-image.json` узел 1010
  `LoraLoaderModelOnly.lora_name` → `Wuli-Qwen-Image-2512-Turbo-LoRA-4steps-V3.0-bf16.safetensors`;
  `video-ltx-{1,2,3,4}p.json` узел 141 `UnetLoaderGGUF.unet_name` → `LTX-2.3-22B-distilled-1.1-Q4_K_M.gguf`
  (проверено по HF API tree: файл есть, size `17763015328` и sha256
  `cfebeb7a…1f75fbd` совпадают с манифестом `video/ltx-2.3.json`). Манифесты не менялись.
  **Гарантия-тест** `backend/tests/workflow-model-names-manifest.test.js`: для каждого workflow с профилем
  в манифесте (`provenance.workflows`) все `*_name` со значением-файлом модели
  (`.safetensors|gguf|pt|pth|ckpt|bin`) обязаны быть среди `filename` зависимостей манифеста; workflow без
  манифеста (`old_*`) — явный список в тесте (новый без профиля валит тест), известные исключения —
  отдельный `KNOWN_EXCEPTIONS` с TODO и ссылкой на отчёт, не skip всего теста.
  Оба пути картинок (legacy и v2-порт) берут workflow из одной функции `buildIUWorkflow` — отдельной правки
  не нужно.
  - **Манифесты: только производные поля** (решение владельца 07.11): `baseline_sha256` пересчитан под новые
    файлы у 5 артефактов (`img-qwen-image`, `video-ltx-1p…4p`), `revision` образ и видео → `2026.11.07-r1`;
    данные о моделях/HF не менялись. Захардкоженные хеши в тестах установщика
    (`installer-phase15`, `installer-resolver`) обновлены тем же пересчётом.
  - **`@animastor/installer` 0.2.8 → 0.2.9** (patch bump `package.json` + lock; `npm publish` — владелец).
    Зависимость backend `^0.2.4` → `^0.2.9` поднимается **только после publish**; до этого прогоны идут на
    локальном пакете (`backend/node_modules/@animastor/installer` синхронизирован с `packages/`).
  - Отчёт: `reports/2026-11-07/stage166-branches.md`.

- **Логи воркера — всегда хозяину (WLOG-2).** Решение владельца 07.11: логи пишутся у всех воркеров,
  а не только у платформенных. Читает хозяин (владелец workspace воркера) и админ платформы;
  пользователи, которым воркер расшарен (`users`-гранты и `public`), логов не видят — `404`, аноним `401`.
  `workers.log_shipping` (backend `feat/worker-logs-owner`, не влито, не выкачено) остаётся выключателем
  на будущее: миграция WLOG-2 переводит default в `TRUE` и поднимает `TRUE` неотозванным строкам один раз,
  число строк пишется в лог; `false` от оператора переживает рестарт. ADR: `architecture/ORCHESTRATION_V2.md` §8.5,
  открытый вопрос про критерий «платформенный воркер» закрыт.

### Feat

- **Оркестрация v2, этап 2a: изображения (IU) на ядре v2** для `books.orchestration='v2'`
  (backend `orch-v2/2a-image`; не влито, не выкачено, `@animastor/orchestration` 1.1.0 не опубликован).
  - **Ядро 1.1.0:** проверка PNG при приёме (структура + CRC, размеры > 0, поток пикселей, пустой /
    однотонный кадр → `invalid_result`: один повтор, затем failed; порог `ORCH_V2_MIN_LUMA_STDDEV`,
    по умолчанию 2.0); пропуск готового по IU (`part_hash` = sha256 снимка workflow); сцена `image`
    `ready`, когда приняты все IU сцены; legacy `scene-window` (окно, read-repair chunk-статусов,
    `generate-next`) не трогает v2-книгу.
  - **backend:** порты image (`planUnits` / `buildPayload` — тот же workflow, что у legacy, байт-в-байт /
    `artifactPath` — канонический `…_{unit}.png` / инвалидация превью); `/regenerate` v2-книги принимает
    `image`, `video` → `summary.skipped_unsupported`; `IU_IMAGE_VERSIONED` → 409 `v2_image_unavailable`.
  - **Фронты** не менялись: кадры v2-книги отдают прежние эндпоинты чтения (паритет не затронут).
    `assets-state` (image-счётчики) и `/chunk/:id/image` для v2-книги не обновляются — фронты по ним
    картинки не показывают; правка — с API §11.
  - **Хаб и воркер** не менялись (v3-путь типонезависим; сквозной прогон с воркером 2.4.0).
  - ADR `architecture/ORCHESTRATION_V2.md` §4.3, §6.3, §7, §12 «2a», §13 п.9; разведка
    `architecture/ORCHESTRATION_V2_RECON_IMAGE.md` (ветка `recon/image-path` влита);
    `architecture/COMMAND_ONLY_GENERATION.md` (ответ `/regenerate` для v2-книги).
  - ADR §6.5 / §13 п.10 — видео ждёт картинки (решение для этапа 3).
  - Отчёт: `reports/2026-11-07/orch-v2-2a-image.md`.

---

## 2026-11-06

### Fixed (web-auth sticky; влито в main 13.11, не выкачено)

- **«Залипание» аккаунта между `app.` и `admin.` (web-auth sticky).** Ветки `fix/auth-sticky` в `animastor-backend`, `animastor-web` и `animastor-docs` влиты в main 13.11 merge-коммитами (без force-push), не выкачено. Причина — старые host-only cookie `animastor_sid`/`animastor_gid` (до `COOKIE_DOMAIN`), которые `Set-Cookie` с `Domain=` не удаляет; чтение только первой cookie из заголовка; кэширование `/auth/me` и `/api/v1/books` браузером.
  - **backend:** login/logout дополнительно шлют host-only очистку `animastor_sid`/`animastor_gid` (`Max-Age=0`, без `Domain=`, только при заданном `COOKIE_DOMAIN`); `authContext` перебирает все дубли cookie и берёт первую живую (неревокированную) сессию, один warning `duplicate session cookies` на запрос; `Cache-Control: no-store` на `/api/v1/auth/*` и `/api/v1/books`.
  - **`@animastor/auth`:** `parseCookieHeaders` и `clearHostOnlyCookieHeaders` в cookie-грамматике, версия 0.1.1. Пакет публикуется до сборки образа — backend вызывает новые методы.
  - **web:** `fetchMe()` читает `/auth/me` с `cache: 'no-store'`; `logout()` ждёт `fetchMe()` вместо только локального сброса. Admin использует тот же store — отдельных правок не требует.

### Fix

- **`cleanBookRedisKeys` покрывает legacy-семейства ключей книги** (backend, ветка
  `fix/clean-book-redis-keys`). После `DELETE /api/v1/book/<id>` у книги, генерировавшейся через legacy,
  оставались 35 Redis-ключей (`reports/2026-11-06/orch-v2-1d-release.md` §18): `assets` и
  `artifact-manifest` (без TTL — навсегда), `fence-journal`, `fence-publish`, `fence-unrecoverable`,
  `intent`, `dispatch-intent`, `idempotency:stage-epoch`, `job`, `result-processed`,
  `dispatch-completed`, `cancelled-workers`. Добавлен шаблон на каждое семейство, все — только по id
  этой книги (форматы взяты у писателей, id экранирован; хабовый `job:{dispatch_id}:{job_id}` —
  исправлен прежний недостижимый шаблон `job:{book}_*`). `idempotency:ref` удаляется парно
  (ref + claim + маркер завершения) через `releaseClaimsForBook` — только при удалении книги;
  cache-clear освобождает claims после очистки очереди хаба (Stage 116/118), как и раньше.
  `cancelled-workers:{book}` теперь тоже в чистке, поэтому `book-deletion` взводит сигнал заново (TTL 1 ч).
  Документация: `architecture/PHASE_2_CONTRACTS.md` §9.2 п.4, `architecture/PHASE_4_BOOK_MODEL.md` §7.

### Release

- **Оркестрация v2, этап 1 выкачен на прод (1d).**
  - **Пакет:** `@animastor/orchestration` 1.0.0 в npm (shasum `78037015…ac18`); backend `^1.0.0` из реестра, `.npmrc` удалён.
  - **backend** `deploy-1189a31` `sha256:1e33a5f0…`, откат — `c0abc8ea…`.
  - **gpu-hub** `v0.3.0` `sha256:d0a64209…`: бандл 2.4.0, `/v3` relay, `BACKEND_INTERNAL_URL`, `/queue/clear` без scope → 400; откат — `v0.2.9` `6b84cc10…`.
  - **nginx:** `/internal/gen/jobs/` открыт, прочие `/internal/` → 404.
  - **Включение v2:** `ORCH_V2_ENABLED=1` (+ новый `ORCH_V2_UPLOAD_SECRET` в `.env`); на v2 переключена BA (`ba_1788172242081`), остальные книги — legacy.
  - **Проверки:** сценарии ADR §12 a–f на тестовой книге (удалена), «аудио» сцены на BA, контроль legacy до и после включения — `reports/2026-11-06/orch-v2-1d-release.md`.
- **Fix (legacy):** `window-generator.cjs` — `let chunkCount = 0;` был внутри строки-комментария (с `779cc3e`), из-за чего у следующего окна legacy-книги не создавались заглушки и счётчики сцен.

### Feat

- **Свежие логи воркера на VPS (ORCHESTRATION_V2 §8.5)** — ветки `feat/worker-logs` в `animastor-worker`, `animastor-gpu-hub`, `animastor-backend`, `animastor-docs`; не влито, не выкачено, релиза GHCR/npm нет.
  - **Воркер 2.4.1.** Кольцевой буфер последних 2000 строк / 256 КиБ всего, что пишет логгер (плюс stderr ComfyUI, если его запускает сам воркер). Каждые 30 с — только новые строки: `POST hub /v3/logs` с Bearer, gzip-JSON `{worker_id, seq_from, seq_to, lines[]}`, ≤ 64 КиБ после сжатия; нет новых строк → нет POST; ошибка/таймаут 5 с → молча, строки остаются; отправка не блокирует цикл задач. Редакция **до** отправки: `Authorization`/`Bearer`, `upload_token`, `key|token|secret/password=` + `[A-Za-z0-9_-]{32,}`, значения `.env`, зарегистрированные секреты. `WORKER_LOG_SHIP=on|off` (по умолчанию `on`); `send_log_tail:true` в ответе beacon → одноразовый сброс всего буфера.
  - **Хаб.** Маршрут **17** `POST /v3/logs`: тот же Bearer-гейт, сырое тело с потолком 128 КиБ (`413`), gunzip с потолком распаковки 1 МиБ (`413`), пересылка в backend `/internal/workers/:worker_id/logs` (`x-api-key`, docker-сеть), записи в Redis и своей копии логов нет; `worker_id` — из токена, не из тела.
  - **Backend.** Ingest `POST /internal/workers/:id/logs` (x-api-key; UUID до ФС, `400`/`404`/`413`, `log_shipping=false` → 204 без записи) → `{WORKER_LOGS_DIR}/<id>/current.log` строками `ts level msg`, права 0700/0600, ротация > 5 МБ в `current.log.1` (старый `.1` удаляется). Opt-in-колонка `workers.log_shipping BOOLEAN NOT NULL DEFAULT FALSE` + миграция **WLOG-1** (true для `mode='system'` и workspace с владельцем `role='admin'`). Одноразовый in-memory флаг: `POST /api/v1/workers/:id/request-log` → `send_log_tail` ровно в одном ответе `/internal/gen/beacon`. Чтение: `GET /api/v1/workers/:id/log?lines=N` (N ≤ 2000, по умолчанию 200), владелец workspace / админ.
  - **Тесты:** воркер 98 (`tests/run-all.cjs`), хаб 40 (`npm test`, freeze-тест пинит 17 маршрутов), backend — `tests/worker-logs.test.js` 19 и полный прогон `scripts/test-backend.sh`: **3798 passing, 28 pending, 0 failing**.
  - **Документация:** `architecture/ORCHESTRATION_V2.md` §8.5 (новая), `architecture/GPU_HUB_CONTRACT.md` §3 (маршрут 17), §12 (`V3_LOG_*` overrides), §16 (строка `/v3/logs`, guard `tests/v3-logs.cjs`).
- **Скрипт снимка исходников `scripts/source-snapshot.sh` (репозиторий `animastor-deploy`).**
  Создаёт `/home/animastor/backups/sources/animastor-sources-<UTC>.tar.zst` из деревьев
  файлов ветки `main` всех bare-репозиториев `/home/animastor/repos/*.git` (`git archive
  --format=tar --prefix=<имя>/ refs/heads/main`, явно `refs/heads/main`, не HEAD).
  В архиве `README.txt` + `MANIFEST.txt`; `--dry-run` — только список репо со sha main.
  Флаг `--upload` выгружает архив и `.sha256` на `gdrive:Animastor-source-snapshots/`
  (отдельная папка на базовом remote `gdrive:`, не внутри `gdrive-crypt`, **без
  шифрования — по решению владельца 06.11**), с сверкой загрузки через `rclone lsl`.
  Ротация: локально последние 4 архива, на Диске последние 12 (только `animastor-sources-*`).
  Cron (пользователь `animastor`): воскресенье 22:37 UTC, после `backup.sh` в 21:47.
  Это не замена `backup.sh` — без git-истории; полная история в ночных git bundle.
  Документация: `docs/BACKUP.md` §8, `prod/agents/AGENTS.md`.

### Added

- **Оркестрация v2, этап 1c: хаб v3 (relay), воркер 2.4.0 (протокол 3 + совместимость с v2), хвосты 1b**
  (хаб `orch-v2/1c` `e4e5e67`, воркер `orch-v2/1c` `32ef1e7`, backend `orch-v2/1c` `224fcc2`; не влито,
  не выкачено, npm не опубликован, релиза GHCR нет). ADR `architecture/ORCHESTRATION_V2.md` заменён
  версией владельца 06.11 (sha256 `edfd41e4…30b8`, API `generate` §11, решения §13 п.7–8); поверх —
  «как сделано» в §8 и отметка 1c в §12.
  - **Хаб.** `GET /v3/task/next` и `POST /v3/beacon` — stateless relay в backend
    `/internal/gen/claim|beacon` (новый env `BACKEND_INTERNAL_URL`, таймаут 10 с, без своих повторов;
    backend недоступен → 503). На v3-пути единственная запись в Redis — собственный heartbeat-ключ
    хаба на beacon. `DELETE /queue/clear` без `book_id` / `dispatch_id` / `workspace_id` → `400`:
    полная очистка удалена.
  - **Воркер 2.4.0.** За итерацию — v3, затем один v2-pop (`WORKER_PROTOCOL=both|v2only`).
    Результат — `PUT upload_url` потоком (без base64, до 5 попыток при сети/5xx, 409/401 → бросить),
    ошибка — `POST error_url`. Beacon v3 раз в 10 с; отмена → ComfyUI `/interrupt`, без отправки.
    Свой таймаут только прерывает ComfyUI (`error_class=timeout`).
  - **Backend.** `from_current_scene` для v2-книги → `scope.level='scenes'` (порядок книги, от текущей
    сцены до конца, как legacy `scopeBounds`; миграция ядра 003). `DELETE /book/:id/cache` для
    v2-книги не вызывает хаб, работа книги отменяется в ядре.
  - Профильные документы: `architecture/GPU_HUB_CONTRACT.md` (§3 — 16 маршрутов, §8.5, §12 env, новый
    §16 «Protocol 3 relay»), `architecture/JOB_PROTOCOL_V2.md` §1 (протокол 3 рядом с v2).

- **Оркестрация v2, этап 1b: аудио на ядре `gen` для книг `books.orchestration='v2'`** (backend
  `orch-v2/1b` `7b24fab` + `49e58d7`, deploy `orch-v2/1b` `81dff42`; не влито, не выкачено, npm не
  опубликован). Новая редакция ADR `architecture/ORCHESTRATION_V2.md` положена как приложена
  (sha256 `beb89328…e828`); §7–§8 дополнены контрактом `/internal/gen/*`, §12 — ходом реализации.
  Ядро: `gen_command_jobs` (присоединение — явной связью, прогресс и завершение — только по ней),
  `gen_jobs.build_id`/`layer`, `gen_commands.summary`, `cancel({bookId, layer})`, стоп команды не
  трогает работы другой активной команды, `invalid_result` — один повтор. Backend: мастер-флаг
  `ORCH_V2_ENABLED` (выкл. по умолчанию; нужен `ORCH_V2_UPLOAD_SECRET` и ffmpeg), порты аудио
  поверх существующего кода (тот же workflow, что старый путь, байт-в-байт), `/regenerate`
  (image/video → 409 `v2_layer_not_supported_yet`), `cancel-generation`, `cancel-worker`,
  `PUT layer-config`, `progress-panel` в прежнем формате ответа (фронты без изменений),
  удаление книги чистит `gen_*`; legacy не трогает v2-книги (единый предикат, fail-closed).
  Переключение книги: `UPDATE books SET orchestration='v2' WHERE book_id=…` (см. отчёт этапа).

## 2026-11-05

### Added

- **Оркестрация v2, этап 1a: ядро `@animastor/orchestration` 1.0.0 + схема PG** (backend
  ветка `orch-v2/1a`, коммит `4aaa791`; в main не влито, роуты не подключены, не выкачено,
  npm не опубликован). Старый код 0.3.x перенесён без изменений в `src/legacy/`, корень
  пакета отдаёт тот же API + пространство `gen`: `createCommand`, `cancel`, `claim`,
  `beacon`, `acceptResult`, `acceptError`, `sweepOnce`/`startSweeper`, `runLocalOnce`,
  `progress`/`listenProgress`, `migrate`. Схема: `gen_commands`, `gen_jobs` (§4.1–4.2, все
  индексы и CHECK), `books.orchestration` (`legacy`|`v2`, по умолчанию `legacy`),
  `workers.current_job_id`, `scene_assets.job_id`/`sha256`. Пять таблиц «никто не пишет»
  (разведка §3.3) не удалены. Гардрейлы backend PG-2/PG-5 (SQL/DDL только в host) получили
  узкое исключение для `packages/animastor-orchestration/src/gen/**` по D15.
  Уточнения к ADR, принятые в реализации (на решение владельца): `input.build_id`
  обязателен (в `gen_jobs` нет колонки build); части (чанк/IU/группа) пишутся в
  `scene_assets.metadata.gen_parts`, `ready`+`sha256` — только у `*_merge`; «присоединённые»
  юниты вычисляются по scope+слоям+времени создания (таблицы связей нет); `retryPolicy`
  получает номер попытки; `claim` — свой лейн строго первым, флаг `sharePublic`; при
  `shared_limit` выдача сериализуется advisory-lock; tmp-имя с nonce; `createCommand`
  отказывает книге не на `v2` (409) и чужому workspace (403). `architecture/ORCHESTRATION_V2.md` §12.

### Decided

- **Оркестрация генерации v2 (решение D15).** PG (`gen_commands`/`gen_jobs`) — единственная
  правда, pull-выдача через хаб без состояния, приём результата одной транзакцией; старая
  оркестрация заморожена. `architecture/ORCHESTRATION_V2.md`,
  `architecture/ORCHESTRATION_V2_RECON.md` (разведка), `architecture/decisions.md` D15.

### Changed

- **Генератор: счётчик воркеров больше не «замерзает» (задача L).** Разбор —
  `reports/2026-11-05/release-J.md` §6.6: плашка «Воркеры аудио: 0» 30 минут
  показывала снимок 08:02:11, потому что `GET /worker/counts` перестал доходить до
  сервера, а опрос progress-panel продолжался. Web: счётчики запрашиваются в том же
  цикле, что progress-panel (общий таймер и признак живости, ~каждые 5 с), с
  `cache: 'no-store'`, плюс немедленный запрос при открытии страницы и когда вкладка
  снова становится видимой; проверка восстановления через 2,5 с тоже читает счётчики с
  `no-store`. Android проверен: у OkHttp нет HTTP-кэша, цикл счётчиков живёт в том же
  `lifecycleScope`, что опрос панели, и не останавливается — правка не нужна.
  Backend: `catch` в `/worker/counts` пишет `[WORKER-COUNTS] failed: <message>` (раньше
  ошибка молча превращалась в нули; ответ не изменился). web `cba222f`, backend `5f564c9`.
  `architecture/COMMAND_ONLY_GENERATION.md` §«Счётчики воркеров на экране Генератора».
- **Генератор: строка остановленной задачи — как обычная строка выполнения (задача K,
  решение владельца 05.11).** У `interrupted` / `blocked` / `failed`: тот же макет, что у
  активной строки (название «Аудио · Пролог», ready/total, процент, прогресс-бар с текущим
  заполнением), вместо таймера — короткий статус «прервано» / «ожидает воркер» /
  «ошибка: <причина>», справа две маленькие квадратные иконки размера ■ активной строки:
  ▶ «Продолжить» (как раньше — ровно один `POST /regenerate` с `client_action`
  `generator.retry_row`) и ■ «Снять». Большая кнопка «Продолжить»/«Повторить» убрана.
  Защита от двойного тапа 400 мс (после появления строки и после принятого нажатия) +
  пока запрос строки в полёте. Активные строки не менялись. Web и Android одной задачей.
- **Backend: `POST /cancel-worker {task_id}` снимает остановленную задачу.** Раньше для
  неактивной задачи (`interrupted`/`blocked`/`failed`) ничего не делалось (ответ 200,
  `task_ids: []`), строка возвращалась при каждом опросе. Теперь: реестр и PG
  `generation_tasks` → `cancelled`, остатки (active index, lease, dispatch-состояние, PG
  pending) освобождаются тем же task-scoped путём, что для активной; ответ `task_ids:
  [task_id]`; повтор — 200 с тем же ответом; `completed` не трогается; book-wide cancel
  flag / tombstone не ставятся, другие задачи книги не затрагиваются. Само ничего не
  возобновляется. Фронты скрывают строку, только если `task_id` есть в `task_ids`.
  `architecture/COMMAND_ONLY_GENERATION.md` §«Строка остановленной задачи».

### Fixed

- **`DELETE /book` больше не оставляет `retry-budget` в Redis.** Ключ
  `animastor:retry-budget:{book}:{chapter}:{scene}:{stage}` (orchestration пишет его без TTL)
  не входил в шаблоны `cleanBookRedisKeys` и жил вечно после удаления книги — найдено при
  проверке релиза L (`reports/2026-11-05/release-L.md` §6). Теперь удаляется вместе с книгой и при
  `DELETE /book/:id/cache`; шаблон `retry-budget:{book}:*:*:*` с экранированием id, агрегаты
  `global`/`type:*`/`worker:*` не затрагиваются. Фронты не менялись. backend `6678d8e`,
  `architecture/PHASE_2_CONTRACTS.md` §9.2 п. 4.
- **«Вся книга» (аудио) больше не застревает на утечке квоты.** Инцидент BA
  (`reports/2026-11-05/live-check-A-B-C.md` §6, §10; `reconcile-quota-leak.md`): исходы
  диспатча без jobs, которые executor считал завершёнными (`already_done`,
  `recovered_via_completeChunk`), держали lease + meta + слот квоты →
  `active-audio` 8/8 при нуле задач, `BACKPRESSURE_DELAY` каждые 5 с. Теперь любой исход
  без jobs финализируется сразу; DRIFT-сверка находит фантомные диспатчи (нет
  `jobs_enqueued`, нет job в хабе) и снимает их; stale-lease recovery не понижает стадию
  с подтверждённым коммитом текущего поколения. `@animastor/orchestration` 0.3.5.
  Описание — `02-orchestration/DISPATCH_QUOTA_AND_RECONCILE.md`.
- **Решение: закоммиченное аудио не перегенерируется и не понижается.** `stale`-сцена с
  fenced-коммитом восстанавливается в `ready` без GPU (`READY_RESTORE` → `completeStage`,
  version gate решает); FSM `DONE` + коммит завершает стадию тем же путём; recovery
  `completeChunk` — под живым `dispatchId`. «Генерировать аудио → Вся книга» = доделать
  недостающее. `02-orchestration/AUDIO_READY_SEMANTICS.md` инвариант 8.
- **Задача не висит и не исчезает молча.** Готовность аудио в progress-panel — по стадиям
  READY, не по записям чанков (раньше 31/31 `done` при 13 stale-сценах → клиент скрыл
  строку). backpressure без живых воркеров типа → `blocked no_worker:<type>`; серия исходов
  без движения (≥3 попыток, ≥5 мин) → `failed` `error_class=no_progress`. Реестр задач
  продлевает TTL, пока есть нетерминальная задача. Строки по числу воркеров не
  фильтруются. Фронты не менялись. `architecture/COMMAND_ONLY_GENERATION.md`
  §«Задача не висит и не исчезает молча».

## 2026-11-04

### Fixed

- **`/regenerate` больше не сносит на хабе чужие задачи книги.** Инцидент
  04.11 (`reports/2026-11-04/gpu-generation-stall.md` §5.3, §9.1): `/regenerate`
  одной сцены (audio) закончился book-wide `DELETE /queue/clear?book_id=` —
  хаб удалил running-запись image-задачи другой сцены (результат отклонён
  409 и потерян) и queued-задачу (вернулась через 7 мин stale-lease
  recovery). Теперь повторная уборка — только `?dispatch_id=` сцена×стадий,
  сброшенных этим вызовом; book-wide — только при полном перезапуске всей
  книги (`whole_book` + `rebuild_all` + все включённые слои). В
  `@animastor/orchestration` 0.3.3 (не публиковался, вошёл в 0.3.4) `clearHubDispatches([], {book_id})` —
  fail-closed (нужен `allowBookSweep: true`), `resetScenes` возвращает
  `dispatchIds`. Лог `[REGENERATE] … hub sweep scope=… dispatch_ids=[…]
  book_sweep=…`. Backend `d123410` (merge `5960af6`). Описание —
  `architecture/COMMAND_ONLY_GENERATION.md` §«Уборка хаба при /regenerate».
- **Отклонённый хабом результат не теряется молча.** Хаб v0.2.9
  (`047098b`, merge `fa3b036`): тело 409 `stale_or_unknown_dispatch` с
  `detail` (`no_running_record` | `dispatch_mismatch`), `job_id`,
  `dispatch_id`; при `no_running_record` — один сигнал backend'у через
  `/gpu/task/error` (`reason=stale_dispatch_result`, `error_class=transient`,
  фолбэк `animastor:error:*`). Backend сверяет identity dispatch'а: живой —
  сразу `failStage` и повтор по политике (через 30 с, только под живой
  командой); отменённый — `rejected`. «Осиротевший» результат не
  принимается (PW-4). Воркер 2.3.0 (`f3ff2ec`, merge `c34c4ea`) пишет тело
  409 в лог; хаб `f5ca702` пинит бандл 2.3.0. Контракт —
  `architecture/GPU_HUB_CONTRACT.md` §11.1.
- **Генератор шлёт `/regenerate` только по клику (паритет web + Android).**
  Команда 13:49:28Z пришла из `app.animastor.org/generate` через диалог
  масштаба («Текущая сцена» → «Запустить»); других отправителей в коде нет.
  Теперь `startGeneration` без `UserAction` клика отказывает, в тело
  добавлено `client_action {kind, source, action_id, trusted}` (backend
  логирует, старые клиенты — `absent`), «Запустить» игнорирует нажатия
  первые 400 мс после открытия диалога. Web `5f8379b` (merge `6f29cfc`),
  Android 0.2.6 (versionCode 8) `8473182`.
- **`animastor doctor` больше не перезапускает здоровый или занятый воркер
  (установщик 0.2.8).** Основание: `reports/2026-11-04/gpu-generation-stall.md`
  §8 — рестарты audio 13:55:15Z и image 13:58:52Z пришлись между задачами
  случайно. Причина в 0.2.7: `configureEnv()` переписывал неизменённый `.env`,
  его mtime становился новее процесса воркера, и `startWorker()` убивал воркер
  как «устаревший». Теперь: неизменённый `.env` не переписывается; запущенный
  воркер без изменений конфигурации (`.env`, бандл) не трогается —
  `worker already running (pid N), left as is`; при изменённой конфигурации
  свободный воркер перезапускается, занятый (задача в его логе:
  `Task <id>` без `Done`/`Failed`) — после окончания задачи, ожидание до
  `--wait-job-ms` (по умолчанию 600 с), иначе FAILED с объяснением и exit 1;
  обойти — только `--force`. Boot-путь (`doctor --yes` без TTY) поднимает
  воркер, только если он не запущен. `doctor` и `animastor status` печатают
  `current job: none|<id>`. Документ: `04-planning/INSTALLER_ARCHITECTURE.md`
  §7.2, §7.3, §7.9. Backend `aa673f0` (merge `2294cf3`); хаб v0.2.9 пинит
  installer-src 0.2.8 (`0bfd894`, merge `c9aa24f`) — едет в образе хаба.
- **«Готовое» аудио — только при коммите GPU, заглушка никогда не `ready`.**
  Основание: `reports/2026-11-04/audio-placeholder-ready.md` — сцена
  `sc-4bb85e02` (тишина-заглушка импорта, 0 чанков) стала `ready` без GPU, и
  команды «аудио» отвечали `already_ready` / `already_done`. Теперь: заглушка
  помечена sidecar-маркером; `ready` / `already_ready` / `already_done`
  требуют канонический файл без маркера **и** чанки сцены на диске
  (`isSceneAudioCommitted`); FSM `DONE` без коммита сбрасывается и стадия
  уходит на GPU; ветка «файл > 8192 Б ⇒ ready» удалена; подъём записи в
  `ready` — только с `{committed:true}`; `hasRealAudio` (reconcile,
  scene-window, scene-restoration) — тот же предикат. Настоящее аудио,
  опубликованное поверх заглушки, снимает её маркер (backend `c577a22`, merge
  `6fbb191`). Доказательство коммита — чанки на диске: `KEEP_AUDIO_CHUNKS`
  должен быть включён везде, где работает backend (по умолчанию в коде выкл.). Пакет
  `@animastor/orchestration` **0.3.4** = 0.3.3 + этот фикс, одна публикация.
  Backend `2e3bc91` + `b4c5847` (merge `3ba7862`). Документ:
  `02-orchestration/AUDIO_READY_SEMANTICS.md`. SQL-исправление данных
  (`scripts/fix-fake-ready-audio-20261104.sql`) — после выкатки, отдельно.

### Checked

- Гейт исполнителя `hasLiveExecutorForLane` (§9.3 отчёта о зависании): у
  idle-воркера heartbeat есть — `/beacon` каждые 10 с пишет его с TTL 30 с.
  Гипотеза не подтвердилась, гейт не менялся; закреплено тестами (backend
  `tests/worker-liveness-idle.test.js`, хаб `tests/stale-dispatch-409.cjs`).
- Кнопки Генератора против защиты «команда только по клику» (интеграция
  A+B+C, `reports/2026-11-04/integration-A-B-C.md` §6). Ни одна кнопка не
  заблокирована: «Генерировать аудио / изображения / видео» (все масштабы) и
  «Повторить» / «Продолжить» строки шлют ровно один `/regenerate` с
  `client_action`; «Стоп», «Стоп всё», стоп строки — `/cancel-worker`,
  `/cancel-generation`. «Генерировать всё» и «Генерировать VBook» — **не**
  `/regenerate`, а окно VBook (`/bootstrap` / `/bootstrap-next-window`) на
  обоих фронтах; задач GPU они не создают, выбранный в диалоге «всё» масштаб
  никуда не передаётся (только в тост). Это поведение было и до 04.11; решение
  о нём — за владельцем (`architecture/COMMAND_ONLY_GENERATION.md` §Правило).
  Backend: `/regenerate` без `client_action` и с `trusted=false` → 200, задача
  создаётся (только лог). Тесты: web `50dcdd8` (merge `3df2ae4`), Android
  `026713d` (merge `cba096f`), backend `tests/regenerate-scene-sweep.test.js`.

---

## 2026-11-03

### Added

- **Фронты: статус `failed` и пауза повтора GPU-задачи (паритет web +
  Android).** По ТЗ `reports/2026-11-02/gpu-retry-policy.md` §«ТЗ фронтам».
  Строка `failed` — классифицированная причина (ComfyUI: нет нод / нет модели /
  отклонил задачу, воркер не ответил, не хватило видеопамяти, неизвестная
  ошибка) + кнопка «Повторить» (новая явная команда); подпись сцены падения
  при scope ≠ `current_scene`. Строка `retrying` остаётся активной, под ней —
  отсчёт «Повтор N/M через mm:ss» по часам клиента и причина последней ошибки.
  Web: `@animastor/web-generator` 0.3.0 (`b95a5e8`, аддитивно:
  `failureText`, `formatFailureText`, `retryLine`, `formatRetryCountdown`,
  `failedSceneCaption`, состояние `failed`), app (`8f8d06f`). Android 0.2.5
  (versionCode 7, `642e81d`). Правила — `architecture/COMMAND_ONLY_GENERATION.md`
  §«Отображение на фронтах»; GAP 2026-11-02 «GPU retry policy» в
  `architecture/ANDROID_WEB_PARITY.md` → FIXED.

---

## 2026-11-02

### Changed

- **Повтор GPU-задачи после ошибки воркера — по классу ошибки и только под
  живой командой (решение владельца 02.11).** Основание: задача 6323 —
  6 dispatch'ей за 85 с, каждый «No prompt_id» через 0.1 с
  (`FAIL-STAGE → PENDING`, retry budget 10, остановил circuit breaker).
  Теперь каждая ошибка попытки (хаб `/gpu/task/error`, watchdog застоя,
  reconcile-доигрывание `animastor:error:*`) классифицируется:
  `deterministic` (ComfyUI отклонил prompt) — без повтора; `transient`
  (таймаут, сеть/5xx, воркер пропал) — до 2 повторов через 30 с и 120 с;
  `oom` — 1 повтор через 60 с; `unknown` — без повтора. Повтор — только если
  в конце паузы задача реестра `active`, слой включён и отмены нет; рестарт
  backend во время паузы → `interrupted`, не повтор. Терминальный провал:
  задача реестра и PG `generation_tasks` → **`failed`** (новый статус в
  реестре), PG `scene_assets` pending → `failed`, причина сохраняется; повтор —
  кнопкой (`/regenerate` вытесняет failed-задачу). Каждая попытка с причиной —
  в журнале сцены (`GPU_ATTEMPT_FAILED` … `GPU_FAILURE_TERMINAL`).
  `GET /progress-panel`: новые поля строки `failed`, `failed_scene`,
  `error_class`, `error_code`, `error_message`, `retrying`, `retry_no`,
  `retry_max`, `retry_at`. Протокол `task/error`: необязательные
  `error_class` + `comfy_status` (воркер 2.2.3 шлёт, хаб v0.2.8 пересылает;
  для 2.2.0–2.2.2 — классификация по тексту `reason`). Воркер 2.2.3 сразу
  сообщает `execution_error` ComfyUI (раньше ждал таймаута результата, OOM
  выглядел как таймаут). Реализация на стороне хоста:
  `@animastor/orchestration` не менялся, публикация npm не нужна; retry budget
  и circuit breaker пакета остаются внешней защитой. Описание:
  `architecture/COMMAND_ONLY_GENERATION.md` §«Повтор после ошибки воркера»,
  `architecture/GPU_HUB_CONTRACT.md` §9 п.4, §13. Фронты (web + Android,
  паритет) — отдельной задачей, ТЗ в `reports/2026-11-02/gpu-retry-policy.md`.
  backend `e88210f` (merge `1900578`), worker `262d08a` (merge `6443aa2`),
  gpu-hub `fcba751` + repin `0311abc` (merge `c190ce2`: v0.2.8 = бандл 2.2.3
  `2d919524…` + установщик 0.2.7). Прод-выкатка — отдельной задачей.

### Added

- **Воркер 2.2.2 + установщик 0.2.7: воркер берёт задачи только когда в
  ComfyUI есть ноды профиля.** Разведка 02.11 11:08–11:12: воркер 2.2.0
  против ComfyUI без qwen-нод взял 6 audio-dispatch'ей за 85 с. На каждый
  ComfyUI отвечал отказом (`No prompt_id`), каждый `task/error` превращался в
  повтор backend. Теперь готовность = ComfyUI API отвечает **и**
  `/object_info` содержит классы нод профиля. До этого нет heartbeat и
  `task/next`, в лог пишется одна строка с причиной, проверка повторяется с
  backoff 5 → 300 с. Отказ ComfyUI перезапускает проверку, а в `task/error`
  уходит причина ComfyUI. Список классов задаётся `REQUIRED_NODE_CLASSES`
  или `<worker>/node-classes.json`, без списка работает как раньше + один
  warn. Установщик 0.2.7 пишет `node-classes.json` из `provides_classes`
  манифестов при установке, обновлении бандла и в каждом doctor/boot, так
  что уже установленная нода (TIR) получит его при следующем doctor/boot.
  Описание: `04-planning/INSTALLER_ARCHITECTURE.md` §7.8. animastor-worker
  `22ebe8e`, backend `7df8d81`. Релиз хаба (тег v0.2.8 = бандл 2.2.2 +
  установщик 0.2.7) делается отдельной выкаткой. Repin `artifacts.lock.json`
  сделан: gpu-hub `b9d5b03` (worker `cd7386d`, backend `002d61f`), образ
  собирается `workflow_dispatch image_tag=v0.2.8` отдельной задачей.
  Образ v0.2.8 до сборки дополнен бандлом **2.2.3** (поле `error_class` в
  `task/error`, §Changed выше) — repin обновлён.

- **Установщик 0.2.6 — замены версий в overlay зависимостей нод; правило
  «одна GPU-нода — один профиль»**. E2E 02.11 (TIR, `audio/qwen-tts`): overlay
  `~/animastor/pydeps` (первый в `sys.path` всего ComfyUI) молча заменил версии
  платформы — transformers 5.0.0→4.57.3, huggingface_hub 1.3.5→0.36.2,
  cryptography 3.4.8→50.0.2 (qwen-tts пинит `transformers==4.57.3`).
  Теперь после установки зависимостей overlay сравнивается с Python платформы
  (`python -I`, `importlib.metadata`); каждая замена — в лог и в RESULT строкой
  `[i] <pkg> platform X → overlay Y (needed by <node>)`, смена major — `!`;
  список — в install-state `installer_options.nodeDeps.overrides`, doctor
  показывает его при каждом запуске (engine больше не теряет
  `installer_options.nodeDeps`). Если на этой ComfyUI установлен или
  устанавливается другой профиль и замена затрагивает пакет его ноды (или,
  при нескольких профилях, пакет ядра ComfyUI с несовместимым диапазоном) —
  нужно согласие: вопрос (по умолчанию «нет») или
  `--accept-node-deps-overrides`, ответ записывается
  (`nodeDeps.accepted`); `boot` и `--yes` согласия не дают — FAILED с причиной,
  overlay восстанавливается из копии, снятой до pip. Для одной аудио-ноды
  поведение не меняется. Описание и правило:
  `04-planning/INSTALLER_ARCHITECTURE.md` §7.7. backend `b367432`. Релиз хаба —
  отдельным тегом (v0.2.8).

- **Выкладка зеркала документации — `prod/scripts/deploy-docs.sh
  [--dry-run]`** (animastor-deploy `944cf51`). Зеркало `www/docs`
  (`animastor.org/docs`, bind-mount `:ro`) обновляется только этим
  скриптом, ручной rsync/cp запрещён (секция в `prod/agents/AGENTS.md`).
  Скрипт по образцу `deploy-web.sh`: чистый `src/animastor-docs` на
  `main` = `origin/main`, бэкап `backups/www-docs-pre-<commit7>-<UTC>/`,
  `rsync -a --delete --exclude .git --exclude history` (каталог `www/docs`
  не подменяется), проверки (`diff -rq -x .git -x history`, sha256
  `CHANGELOG.md` в контейнере = хосту, 200 на `/docs/` и
  `/docs/CHANGELOG.md`), печать команды отката; `set -euo pipefail`.
  `--dry-run` печатает изменения и отдельно удаления через `rsync -ain`.
  Выяснена причина «пустого» пробного rsync: `rsync -a -n` **без `-v`/`-i`
  не печатает ничего** даже при различающихся файлах и удалениях —
  пустой вывод ≠ отсутствие различий. Регламент:
  `architecture/DEPLOY_WEB_APK.md` § deploy-docs.sh.

### Changed

- **`deploy-apk.sh --dry-run` больше не падает на устаревшем `www/site`**
  (animastor-deploy `4d2e917`). После коммита `version.json` в
  `animastor-site` (до `git -C www/site pull --ff-only`) dry-run выдавал два
  FAIL — «HEAD != origin/main» и «version.json 0.2.3 != 0.2.4» — и exit 1,
  хотя выкладке это не мешает: `pull` в dry-run всё равно не выполняется.
  Теперь dry-run печатает `➡️ www/site: будет pull --ff-only: <HEAD> →
  <origin/main>` и сверяет `version` с `origin/main`, а не с рабочим
  деревом; `fail` остаётся только для расхождения, которое не fast-forward,
  и для отсутствия `downloads/version.json` в `origin/main`. Проверено:
  dry-run с `www/site` = `origin/main` и с отстающим на один коммит
  (`87d4ce6 → 644998c`) — обе ветки печатают корректно; ненулевой код даёт
  только защита «versionCode не больше текущего» (0.2.4 уже на сайте).

### Fixed

- **GPU-цепочка: публикация аудио, recovery, audio-orch, отмена, `workers`**
  (`reports/2026-11-02/gpu-e2e-installer-025-logs.md` §6.1, §6.2, §8 п.1–6;
  backend `d3f35cd`, `@animastor/orchestration` 0.3.2). Фронты не меняются,
  контракт API тот же.
  - **Trim до commit.** Дополненный TTS-чанк обрезается до staging, manifest
    описывает итоговый файл. Merge больше не переписывает закоммиченные
    чанки. Инвариант: canonical не меняется вне fence.
    `architecture/GPU_RESULT_PUBLICATION.md`.
  - **Fence unrecoverable.** `canonical_content_mismatch` без staged-копии
    пишет `animastor:fence-unrecoverable:<task>` (причина, время) и один
    warn, без повтора каждые 60 с. Новый fence задачи не пропускается,
    успешная публикация снимает запись. Ручная чистка fence `3227a8b2c281`
    не делается: после выкатки backend пометит его сам.
  - **Эпоха dispatch в audio-orch.** Новый dispatch даёт новое состояние
    (`started_at=now`, `dispatch_id`, `expected_count`, без
    `fail_reason`/`failed_at`). Watchdog застоя проваливает только запись
    живого dispatch'а. Запись без `dispatch_id` или другого dispatch'а
    получает `stale_state_ignored`. `failStage` без `dispatch_id` тоже
    возвращает `stale_state_ignored`, без `[INVARIANT]`.
    `architecture/COMMAND_ONLY_GENERATION.md` §«Эпоха dispatch».
  - **Отмена чистит сцену.** `cancel-generation` и
    cancel-worker/layer-config удаляют `audio-orch`/`video-orch` (кроме
    DONE) и dispatch-receipts отменённых job'ов.
  - **`workers.last_seen` и `workers.revoked_at` в секундах** (миграции
    WL-1/WL-2 мс-значений + CHECK; backend `d3f35cd`, `c6f631a`), API
    по-прежнему отдаёт мс. Перед откатом backend на образ без WL-1/WL-2
    нужно снять оба CHECK (`private-worker-setup-contract-api.md`). `verify` ставит `online`, reconcile раз в
    60 с переносит heartbeat'ы хаба в PG `status/last_seen/version`.
    `04-planning/private-worker-setup-contract-api.md`.
  - Найдено и не менялось: ошибка воркера внутри активной команды остаётся
    `transient` с retry-budget/circuit breaker. Закрыто политикой повторов
    (§Changed выше, `COMMAND_ONLY_GENERATION.md` §«Повтор после ошибки
    воркера»).
  - Шаги владельца: публикация `@animastor/orchestration` 0.3.2 в npm, затем
    bump в `backend/package.json` и выкатка backend.
- **Переключатели слоёв (web + Android) — один PUT на действие пользователя
  с итоговым состоянием**. Один клик давал 2–3 `PUT /book/:id/layer-config`,
  в т.ч. с устаревшим телом: `image_enabled=true` висел 0.36 с (E2E 02.11,
  логи backend 12:24:00.311 и 12:39:24.724), и в этом окне воркер уже был на
  `image=false` — бэкенд мог работать с включённым слоем, который пользователь
  уже выключил. Теперь отправка сериализована: в полёте не более одного PUT,
  каждое тело — актуальные флаги (изменение, пришедшее пока PUT в полёте, уходит
  после его подтверждения), синхронные setters одного действия схлопываются в
  один PUT. `pending` (флаги ≠ подтверждённые или PUT в полёте) блокирует
  переключатели и кнопки генерации слоёв до подтверждения сервером; ошибка PUT
  держит `pending` и `lastError` и повторяет только следующим действием
  пользователя (без авто-ретраев); `reset` после GET не затирает несохранённый
  клик. Логика: web `features/generation/layerSync.ts` + `layerSync.test.ts`
  (6 кейсов) и `state/generateStore.ts` (`layerConfigSaving`);
  Android `ui/LayerConfigSync.kt` + `LayerConfigSyncTest.kt` (6 кейсов) и
  `GenerateViewModel.layerConfigSavingFlow` / `GenerateFragment` (чипы
  disabled, alpha 0.5). web `edada68` (vitest 217/0, `tsc --noEmit` OK),
  android `2c09dbf` (0.2.4, versionCode 6, `testDebugUnitTest` 204/0,
  `./apk-build.sh release` OK). Выкатка — `deploy-web.sh` / `deploy-apk.sh`
  после ревью.

- **Установщик 0.2.5 — E2E 02.11, нода типа A (TIR, ComfyUI платформы от root,
  pid 370, `/usr/bin/python3`; переживает рестарт только `/home`)**. 0.2.4
  поставил зависимости qwen3-tts в `/usr/bin/python3`, завершился ✗ «restart is
  off» с fix `~/.local/bin/animastor doctor --restart-platform-comfy`, но
  `animastor` остался 0.2.3 / бандл 2.2.0 (выход до шага «install management
  tools»); doctor 0.2.3 молча проглотил флаг и снова советовал `animastor
  doctor` — цикл. Описание и ADR: `04-planning/INSTALLER_ARCHITECTURE.md` §7.6,
  boot-сценарий — `04-planning/INSTALLER_BOOT_STARTUP.md`. backend `6a11796`
  (merge `1125a03`).
  - **Инструменты и бандл — до любого ✗**: `animastor` (персистентная копия
    установщика, shim, ссылка в `~/.local/bin`) и установленный бандл воркера
    приводятся к версии текущего установщика первым шагом install/doctor (не
    при `--no-tools`/`--dry-run`/несовпадении владельца). Не удалось — в RESULT
    строка ✗ «Management tools»/«Worker bundle» с версиями. Тест: каждая
    напечатанная fix-команда разбирается CLI той же версии.
  - **CLI**: неизвестный флаг, флаг без значения, значение у булева флага,
    лишний аргумент → ошибка, exit 2, до каких-либо действий; `--key=value`
    поддержан; неизвестная команда — как раньше (usage, exit 1).
  - **Зависимости кастом-нод переживают рестарт ноды**: overlay-venv
    `~/animastor/pydeps/py<X.Y>` (`--without-pip --system-site-packages`, pip
    платформы ставит только недостающее, torch закреплён) + сгенерированная
    нода `custom_nodes/animastor-pydeps/prestartup_script.py`, которую ComfyUI
    исполняет до импорта нод. Root-pip писал в
    `/usr/local/lib/python3.10/dist-packages` (схема `posix_local`, проверено
    на Ubuntu 22.04 / Python 3.10.12 сервера, не на самой ноде). Без
    prestartup-поддержки / без venv — прежнее поведение 0.2.4 с
    предупреждением. Overlay и нода — owned, удаляются `uninstall`.
  - **`--restart-platform-comfy`**: снимок `/proc/<pid>` (argv, cwd, environ;
    нечитаемо или EPERM — ничего не останавливается), SIGTERM ровно этому pid,
    30 с на подъём самой платформой, иначе запуск той же командной строки в
    том же cwd с тем же окружением (detached, лог
    `~/animastor/logs/comfyui-restart.log`), ожидание `/system_stats` по
    исходному `--baseurl` и классов в `/object_info`. Перезапуск решается по
    факту отсутствия классов (флаг перезапускает и без новой установки).
    Согласие: флаг > записанный ответ > boot (да) > интерактивный вопрос (по
    умолчанию да); голый `--yes` согласием не является.
  - **Причина «node classes missing»** в doctor: нет пакетов / IMPORT FAILED
    из лога ComfyUI (`/internal/logs`, stdout процесса, лог перезапуска) /
    нужен рестарт — и своя fix-команда; голого `animastor doctor` для этой
    проверки больше нет.
  - Тесты (`packages/animastor-installer`, mocha по файлам): 438 passing,
    0 failing (база 414; +23 `installer-v025.test.js`, +1 X6b); script-тесты
    без изменений относительно `origin/main` (cpu 41/4, resume 11/2 — те же
    известные падения; cli, engine, security, uninstall — зелёные).

- **Web: скачивание книги сохранялось как `<id>.vbook.txt`.** `getBlob()`
  собирал `new Blob(chunks)` без типа, поэтому браузер считал файл
  `text/plain` и дописывал расширение. MIME теперь выбирается на клиенте по
  типу экспорта и принудительно проставляется на blob перед `<a download>`:
  `book` → `application/octet-stream` (не `application/zip`, иначе Android
  дописывает `.zip`), `storyboard` → `application/zip`, `audio` →
  `audio/mpeg`, `video` → `video/mp4`; `getBlob()` сохраняет `Content-Type`
  ответа как fallback. Пакет `@animastor/web-file` 0.1.1 (npm publish —
  владелец; после публикации — зависимость app `^0.1.1` и
  `npm install --package-lock-only`). Backend `GET /book/:id/download` не
  менялся: `Content-Type: application/zip` + `Content-Disposition:
  attachment; filename="<id>.vbook"`. Android для паритета использует SAF
  `CreateDocument("application/vnd.animastor.vbook+zip")` — расхождения нет.
  Выкатка — только через `prod/scripts/deploy-web.sh <commit>`.
  Состояние 02.11.2026: `@animastor/web-file` 0.1.1 опубликован,
  web `c9bde25` выкачен (app.animastor.org).

- **docs-browser на `animastor.org/docs/` висел на «Loading...».**
  `index.html` ссылался на ассеты браузера от корня
  (`/docs-browser.css`, `/docs-browser.js` → 404, `Content-Type:
  text/html`), поэтому JS вообще не загружался. Пути исправлены на
  `/docs/docs-browser.css` и `/docs/docs-browser.js` (а также
  `/styles.css`, `/site.js`, `/logo.png`, favicon — остаются из site,
  они 200). Захардкоженное оглавление `TREE` в `docs-browser.js`
  заменено на `fetch('/docs/tree.json')` до первого `route()`: при ошибке
  загрузки в `#docs-content` выводится «Не удалось загрузить
  оглавление» вместо вечного Loading; в `renderDir` объявление `keys`
  перенесено выше `fetchFile` — в `.catch` (каталог без `README.md`)
  больше нет ReferenceError. `tree.json` генерируется
  `prod/scripts/deploy-docs.sh` после rsync (только `*.md`, без `.git`
  и `history/`, запись через tmp+mv; в rsync и `diff -rq` исключён как
  генерируемый файл). Проверки скрипта дополнены: `/docs/tree.json` →
  200 и валидный JSON (jq), `/docs/docs-browser.js` → 200.
  `Content-Type` в `prod/nginx/default.conf` уже корректный
  (`application/javascript`, `text/css`) — правка nginx не
  потребовалась.

- **docs-browser на animastor.org/docs — относительные ссылки в markdown
  переписываются в hash-маршруты** (`docs-browser.js`): `#/<путь>`
  относительно каталога текущего документа (нормализация `../` и `./`,
  ведущий `docs/` отбрасывается), якорь `#section` сохраняется,
  ссылки на каталог → `#/<каталог>`, на не-`.md` файлы → `/docs/<путь>`,
  http(s) — без изменений, `target="_blank"`.
- **11 битых относительных ссылок починены** (проверка без `history/`):
  `README.md` (6 — `02-orchestration/*` и `04-planning/MIGRATION_PLAN.md`
  переехали в `99-archive/`, пути обновлены), `08-mobile-web-migration/TODO.md`
  (4 — лишний префикс каталога убран), `architecture/repository-split-post-split-audit.md`
  (1 — ссылка на несуществующий `build-apk.sh` убрана, текст оставлен).

---

## 2026-11-01

### Fixed

- **GPU-результат обрабатывается один раз** (P1 из
  `reports/2026-11-01/gpu-audio-image-run-analysis.md`: HTTP-push hub → backend,
  затем reconcile Phase A через 20–60 с повторно обрабатывал оставшийся
  `animastor:result:*` мимо `animastor:result-processed:*` → 3× ложный
  `no_active_dispatch`, 1× `duplicate_same_fence`, `iu-progress` = 3 при 2 IU).
  Описание: `architecture/GPU_HUB_CONTRACT.md` §8.1, §8.5, §10 п. 2a.
  - **ACK — на стороне hub** (единственный писатель ключа и единственный, кто
    видит ответ backend): после `2xx {ok:true}` или `{ok:true, rejected:true}`
    ключ удаляется атомарно «если значение не изменилось» (ключ — на сцену×тип,
    следующий IU той же сцены мог его перезаписать). При `deduped`, не-2xx и
    нечитаемом ответе ключ остаётся для reconcile. gpu-hub `d2b49db`, релиз
    по регламенту (тег `v0.2.6`) — владелец; не выкачено.
  - **Reconcile** (`@animastor/orchestration` 0.3.1, npm publish — владелец):
    перед `handleTaskResult` читает маркер маршрута; `done:<dispatch_id>` того же
    dispatch → ключ удаляется молча. Маркер `'1'`, другого dispatch или его
    отсутствие — как раньше, через fence. Терминальный отказ дубля — info,
    сироты — warn. backend `3a09756`.
  - **Маршрут** `/gpu/task/result`: завершённая доставка пишет маркер
    `done:<dispatch_id>` (ключ по-прежнему не зависит от dispatch).
  - **`iu-progress`**: инкремент один раз на IU×fence
    (`animastor:iu-progress-ids:*`, SADD); повтор с тем же fence не считается,
    перегенерация (новый fence) — считается. Ключ счётчика — по-прежнему число,
    чтение с клампом; старые значения допустимы, миграции нет.
  - Не менялись: fence/receipt-гейт, dedup маршрута, command-gate Stage 155.
    Перегенерация audio/video в пределах TTL по-прежнему публикуется через
    reconcile (очистка маркера для audio пишет ключ без `build_id` — no-op;
    отдельная находка, не исправлялась).
  - Тесты (тестовый стек, orchestration 0.3.1 из ветки): 3655 passing,
    29 pending, 0 failing; база main `0b3ca54` — 3649 / 28 / 0 (+7 новых,
    +1 pending — byte-sync npm-копии пропускается до публикации 0.3.1).
    gpu-hub `npm test` 35/0, пакет orchestration 42/0.

### Changed

- **Диагностика GPU-прогона 01.11** (ветка `fix/gpu-run-log-noise`; разбор —
  `reports/2026-11-01/gpu-audio-image-run-analysis.md`):
  - backend: `preview source not found` для ещё не сгенерированного IU — одна
    строка info на IU вместо `⚠️` на каждый запрос (404 не изменился);
    `CANONICAL IU IMAGE` — только при смене файла/размера/mtime, а не на каждом
    цикле reconcile;
  - gpu-hub: истёкший heartbeat без running-джобов — info
    `[GPU] worker offline`; `💀 GPU timeout` — только при живых джобах, с их
    числом;
  - `POST /api/v1/worker/verify` принимает необязательный `worker_version` и
    сохраняет его в `workers.version` (диагностика; старые бандлы его не шлют —
    предыдущее значение сохраняется);
  - `animastor-deploy/nginx`: `client_body_buffer_size 4m` в `location /gpu/`,
    чтобы ~1,5 МБ base64 результата не уходили в temp-файл.

### Added

- **Единые скрипты выкладки фронтов** (`animastor-deploy`, ветка
  `deploy-scripts`): `scripts/deploy-web.sh <commit> [--dry-run]` и
  `scripts/deploy-apk.sh <apk> [--dry-run]` — выкладка web-фронтенда и
  Android APK только этими скриптами, ручной rsync/cp запрещён
  (`agents/AGENTS.md`). deploy-web: чистый src + HEAD=commit → сборка →
  бэкап `www-app-pre-<commit>-<UTC>` → rsync в три шага (без index.html →
  index.html → --delete) → diff/sha256 в proxy/curl 200+бандл 200.
  deploy-apk: apksigner (сертификат `aa65465a…fd0b`) → aapt2 versionCode >
  текущего в `data/downloads` → сверка `version.json` (коммит в
  animastor-site + `git -C www/site pull --ff-only`) → бэкап
  `apk-pre-<версия>-<UTC>` → tmp+mv → curl sha256 = исходному.
  Оба: `set -euo pipefail`, итог + команда отката, `--dry-run` без выкладки.
  Прогнаны dry-run на текущих версиях (web 5c595e6 — OK; APK 0.2.3/5 —
  корректный стоп «versionCode не больше текущего»).
  Документация: `architecture/DEPLOY_WEB_APK.md`.

---

## 2026-10-31

### Changed

- **Экран установки GPU-воркера во фронтах** (контракт `@animastor/installer`
  0.2.4: один шаг `curl -fsSL "<url>" | bash`, URL в кавычках; версия
  установщика в `backend/package.json` — после bump на 0.2.4).
  - `@animastor/web-workers` **0.2.0** (`a64e444`): legacy-нормализатор шагов
    (`normalizeInstallSteps`/`bootstrapOneLiner`) удалён — на контракте 0.2.4
    это no-op; экран установки: копирование команды одной кнопкой, ключ
    скрыт/показ (`maskSecret`), «воркер · тип», статус из backend/hub;
    i18n ru/en. typecheck 0, 107 тестов, tsup build OK.
  - Android `209a179` **0.2.3** (versionCode 5): то же в
    `WorkerSetupWizardFragment` (`maskSecret` + JVM-тест на тех же фикстурах),
    текст шага ru/en; `testDebugUnitTest` 198/0 (база 197),
    `apk-build.sh release` OK.
  - Публикация (владелец): `@animastor/installer` 0.2.4 — tarball сверен с
    `artifacts.lock` хаба (37 файлов, tree `c94036b7…`); `@animastor/web-workers`
    0.2.0 — `shasum dfcc7570…` совпал с локальной сборкой `a64e444`.
  - backend `e285141` (main): `@animastor/installer` ^0.2.4 + lock (integrity
    registry), тест контракта переписан под один шаг; `scripts/test-backend.sh`
    3649/28/0. approve-коммит `0b3ca54` (`APPROVED_COMMIT` = `e285141`); образ —
    dispatch `commit=0b3ca54`, `image_tag=deploy-e285141`.
  - web app `5c595e6` (main): lock на `@animastor/web-workers` ^0.2.0;
    typecheck 0, 211/211, vite build OK.
  - Выкатка 01.11: backend образ `sha256:d9cff390…` (compose `99c602b`;
    в образе installer 0.2.4, контракт `[run-bootstrap, verify]`, команда
    в кавычках), web app `index-BJ3WC8gk.js` (211/211, build OK), APK 0.2.3
    (10 634 099 B, sha256 `c3d8c040…ff31`, site `fd40643`). Проверки: app 200,
    `/health` 200, setup без сессии 401, APK 200, `version.json` 0.2.3.
    Отчёт: `reports/2026-10-31/fronts-installer.md` §11.

- **Фронты под Stage 155 «генерация только по команде»** (web + Android в одной
  задаче, правило паритета 0). Панель генератора:
  - blocked → «Нет воркера: аудио/изображения/видео» + «Повторить»;
  - interrupted → «Прервано» + «Продолжить» (повтор — новая явная команда
    `/regenerate` с тем же типом и scope);
  - cancelled → «Отменено» (раньше показывалось как «Готово»);
  - остановленные строки без спиннера и таймера, не считаются «в работе».

  `/regenerate` 409 `layer_disabled` → «Включите слой «…», чтобы генерировать».
  Автозапусков генерации во фронтах не найдено; мёртвый Android
  `regenerateFromSnapshot` удалён.
  - web: `@animastor/web-generator` 0.2.0 (`e02646b`, опубликован), app `70a404b`,
    bump `cdb7158` (main); пакет 82 теста, app 211 (база 206), typecheck 0, vite build OK.
  - Android: `7ef0754`, 0.2.2 (versionCode 4); `testDebugUnitTest` 197/0 (база 186),
    `apk-build.sh release` OK.
  - Выкатка 31.10: web app `cdb7158` → `www/app` (`index.html` sha256 `2728008d…`);
    APK 0.2.2 (versionCode 4, sha256 `9b2f05fa…`, тот же ключ) →
    `downloads/animastor-android-latest.apk`; animastor-site `5d7f598`
    (version.json 0.2.2).
  - `ANDROID_WEB_PARITY.md`: GAP Stage 155 → FIXED.

- **Генерация только по явной команде** (правило владельца; разбор инцидента
  BA `reports/2026-10-31/auto-image-task-ba-incident.md`). Описание и полная
  таблица бывших автозапусков: `architecture/COMMAND_ONLY_GENERATION.md`.
  backend ветка `fix/command-only-generation` (`e03bc9a`, `e0074f1`),
  `@animastor/orchestration` 0.3.0 (npm publish — владелец). Без выкатки.
  - Инвариант: сцена×стадия попадает в active index и dispatch только при
    активной задаче реестра этой стадии, включённом слое и отсутствии отмены
    (`runtime/command-gate.js`).
  - Удалены `PROGRESS_TO_IMAGE` / `PROGRESS_TO_VIDEO` и `isInFlight`-override.
    Ремонтные фиксы reconcile — только под командой. C8 и старт backend работу
    не создают: задачи → `interrupted`, сессии окон не возобновляются.
  - `no_worker_available` → стадия и задача `blocked` («нет воркера <type>»),
    без автоповтора. force — только для сцен×стадий команды.
  - `PUT /layer-config` с выключенным слоем останавливает стадию.
    cancel-worker и cancel-generation переводят PG `scene_assets` pending →
    `cancelled`. `/regenerate` — только для включённых слоёв (409
    `layer_disabled`).
  - progress-panel — только реальные задачи (без `task_id=null`), новые поля
    `status/blocked/blocked_reason/interrupted`.
  - window-generator больше не ставит сцены на GPU (не пишет в active index);
    следующее окно и автосдвиг окна сцен — за флагом `WINDOW_AUTO_NEXT_ENABLED`
    (по умолчанию выкл.).
  - Живой режим (генерация на лету со стриминговым буфером) отложен решением
    владельца из-за стоимости GPU; продукт — студия. Возврат — только отдельной
    явной командой «смотреть вживую», не фоном.
  - Новые статусы: задачи `blocked` / `interrupted`, `scene_assets.cancelled`
    (таблица — в документе).
  - Тесты (тестовый стек, orchestration 0.3.0 из ветки): 3649 passing,
    28 pending, 0 failing; базовая линия main `4892781` — 3631 / 28 / 0.
  - Паритет: GAP — отрисовка blocked/interrupted и обработка 409 на web и Android.

- **Установщик воркера 0.2.4 — `animastor boot` и зависимости кастом-нод
  запущенного ComfyUI** (живые прогоны 31.10 на TIR, тип A: TIR запускает
  ComfyUI только после завершения startup-скрипта — ожидание внутри скрипта
  = взаимная блокировка, doctor сдался 05:19:06, `main.py` стартовал 05:19:35;
  после рестарта pip-пакеты ComfyUI-Qwen3-TTS пропали → «ComfyUI node classes
  missing: Qwen3TTS*»). Коммиты: backend `4892781` (`@animastor/installer`
  0.2.4), gpu-hub — repin `artifacts.lock.json`. Без выкатки.
  - **`animastor boot`** — весь startup-скрипт на обоих типах нод: сразу
    отделяет `doctor --yes --comfy-wait-ms 600000` (setsid, stdin
    `/dev/null`, лог `~/animastor/logs/bootstrap.log` с заголовком времени
    загрузки) и возвращает 0. Итог установки печатает готовую строку для
    startup-скрипта.
  - **Зависимости нод в Python запущенного ComfyUI**: интерпретатор — из
    `/proc/<pid>` процесса `main.py`; `requirements.txt` каждой обязательной
    ноды профиля проверяется в нём (без сети), недостающее — `pip install -r`
    с закреплённым torch платформы. boot/`--yes` — без вопроса, интерактивно —
    один вопрос.
  - **Перезапуск платформенного ComfyUI** — только при включённой опции
    (`--restart-platform-comfy` / `--no-restart-platform-comfy`, запись
    `installer_options.restartPlatformComfy`, в boot на типе A — по умолчанию
    да): останавливается ровно проверенный pid, ожидание нового pid +
    `/system_stats` + классов нод. Не поднялся / без классов / опция выключена
    — FAILED с причиной, воркер не запускается.
  - **Классы нод не FAILED сразу**: после доустановки зависимостей или смены
    pid ComfyUI — перепроверка до конца окна ожидания.
  - **Тип B**: зависимости — в Python своего ComfyUI (процесс, иначе venv),
    перезапуск своего процесса; boot типа B больше не ждёт платформенный
    ComfyUI.
  - Тесты: `tests/installer-boot-v024.test.js` (X1–X9c, 20 тестов); mocha —
    414 passing, 0 failing. Ранее существовавшие падения script-тестов
    (`installer-cpu` 11/16/24/25, `installer-resume` R2/R9 — те же на
    `40656a0`) раньше скрывались таймингом `mocha --exit`; теперь их итог
    успевает вывестись и `npm test` возвращает 1. Не исправлены в этой задаче.
  - Документы: `04-planning/INSTALLER_BOOT_STARTUP.md` (переписан: тип A и
    B — `animastor boot`, почему не `exec`/ожидание в скрипте),
    `04-planning/INSTALLER_ARCHITECTURE.md` §7.5.

- **Установщик воркера 0.2.3 — boot-режим типа A ждёт платформенный ComfyUI**
  (живой прогон 31.10 на TIR: стартовый скрипт `animastor doctor --yes
  --comfy-wait-ms 180000` запустился раньше платформенного `main.py`; 0.2.2
  сразу запустил воркер со старым адресом из `.env`, через 90 с `start worker
  — FAILED`, итог с fix «start your ComfyUI on port 8888» без префикса).
  Коммиты: backend `@animastor/installer` 0.2.3, gpu-hub — repin
  `artifacts.lock.json` (`installer-src` на коммит 0.2.3). Без выкатки.
  - **Ожидание по записи «ComfyUI принадлежит платформе»**
    (`comfy-owner.platformOwnedByRecord`: `comfy_owner.owner = foreign`,
    записываемый теперь каждым прогоном, либо `mode existing` /
    `startComfyui=false` при не созданном установщиком ComfyUI). Пока
    проверенного платформенного процесса нет — ждать до `--comfy-wait-ms`
    появления `main.py` И ответа `/system_stats`, на каждом шаге заново
    определяя адрес из cmdline; прогресс в лог раз в 30 с. Только после этого
    — пересчёт `COMFY_URL` / `COMFY_PORT` / `NOTEBOOK_PATH`, запуск воркера,
    ожидание «ComfyUI ready».
  - **Не поднялся — FAILED без воркера**: «ComfyUI is started by the platform;
    it did not come up in N s», fix — `animastor doctor` после того, как
    ComfyUI поднимется. Engine не запускается (нет воркера со старым адресом,
    нет переписывания `.env`). Адреса в итоге — всегда полные, с префиксом.
  - **90 с «worker → ComfyUI ready» отсчитываются после ответа ComfyUI**
    (`worker.waitForWorkerReady({ comfyUp })`).
  - **`animastor status`**: ComfyUI, запущенный не установщиком, —
    «started by the platform (pid …)» с адресом из его cmdline, а не «your own».
  - **Косметика порта**: при чужом ComfyUI нет «reusing remembered setting:
    comfyPort=<старый>» и не выполняется логика своего порта («remembered
    port … is now used by another service — picking a new one»); выбор порта
    в managed (тип B) не изменился.
  - Тесты: `tests/installer-boot-v023.test.js` (W0-W7). `npm test` в
    `packages/animastor-installer` — **394 passing, 0 failing**. Документы:
    `04-planning/INSTALLER_ARCHITECTURE.md` §7.4,
    `04-planning/INSTALLER_BOOT_STARTUP.md`.

## 2026-10-30

### Changed

- **Установщик воркера 0.2.2 — владелец ComfyUI по факту, принудительный
  fix-список и boot-режим** (третий проход E2E 30.10 на TIR-ноде V100, «тип A»:
  платформа сама запускает `main.py --listen 0.0.0.0 --port 8888
  --baseurl /notebook/…`, без префикса `/system_stats` даёт 404; установщик
  0.2.1 предложил верный `COMFY_URL`, но `.env 0 updated` и поднял второй
  ComfyUI на 8188 из-за записанного `managed / startComfyui=true`). Коммиты:
  backend `@animastor/installer` 0.2.2, gpu-hub — repin `artifacts.lock.json`
  (`installer-src` на коммит 0.2.2).
  - **Владелец ComfyUI — по факту, не по записи** (`engine/comfy-owner.js`).
    Процессы `main.py` читаются из `/proc` (`probe.listRunningComfyUI`):
    адрес берётся из `--listen/--port/--baseurl` самого процесса и
    подтверждается `GET <url>/system_stats` с ComfyUI-ответом (есть `system`;
    пустой 200/HTML/чужой JSON — не доказательство). Чужой (платформенный)
    процесс → `mode=existing`, его адрес идёт в `COMFY_URL`, свой ComfyUI НЕ
    поднимается;    `managed` — только когда ComfyUI поставил установщик и никто
    другой его не запускает. Если нет ни одного процесса, решает диск:
    ComfyUI, который создал установщик, поднимается (`managed`); лежащий в
    корне, но не запущенный ComfyUI остаётся `existing` (чужой инстанс не
    перехватывается); чистый корень — `managed` (первая установка).
    Противоречие install-state с фактом
    (`mode`, `startComfyui`, `comfyPort`, наличие своего второго процесса)
    печатается и исправляет запись; запущенный «свой» экземпляр при наличии
    чужого предлагается остановить (сигнал — только процессу, который
    классифицирован как наш). Решение о запуске — одна точка
    `decideStartComfy()`: чужой инстанс важнее флага и памяти.
  - **Fix-список применяется реально.** `COMFY_URL`, `NOTEBOOK_PATH`,
    `COMFY_PORT` переписываются в `.env` (в списке — только реальные разницы,
    по одному пункту на ключ), повторный прогон по исправленному `.env`
    fix-списка не показывает. Адрес пересчитывается при каждом `install` /
    `doctor` / `start` (порт и префикс меняются между загрузками).
  - **`doctor`: реальный режим, версия хаба, тот же fix-список.** Версия хаба:
    bootstrap-env → `state.hub_version` → `<hub>/health` →
    `ANIMASTOR_HUB_VERSION` из отдаваемого установщика — вместо «hub unknown».
    Ответ «n» на optional workflows (и отказ от моделей/нод) запоминается и
    при повторном прогоне не спрашивается, в том числе под `--yes`.
  - **PATH и автозапуск после рестарта.** Дотфайлы сбрасываются при загрузке
    → `install`/`doctor`/`animastor start` восстанавливают PATH-блок при
    каждом запуске и печатают полный путь команды (`~/.local/bin/animastor`).
    `~/animastor/start-worker.sh` заменяется обёрткой
    `exec ~/.local/bin/animastor start "$@"` (старый — в
    `start-worker.sh.bak`), `animastor doctor --yes` без TTY — boot-режим:
    ждёт платформенный ComfyUI до `--comfy-wait-ms` (180 с по умолчанию), в
    `managed` поднимает свой, ставит пропавшие apt-пакеты, печатает ОДНУ
    строку и выходит с 0/≠0. Готовые startup-скрипты типа A и B —
    `04-planning/INSTALLER_BOOT_STARTUP.md`.
  - Тесты: `tests/installer-owner-v022.test.js` (O1-O6 владелец и конфликты,
    F1-F2 fix-список, D1 запомненные ответы, H1 версия хаба, P1 PATH, S1
    обёртка автозапуска, B1-B3 boot-режим). `npx mocha` в
    `packages/animastor-installer` — **382 passing, 0 failing**. Документ:
    `04-planning/INSTALLER_ARCHITECTURE.md` §7.3.
- **Установщик воркера 0.2.1 — системные пререквизиты, повторная установка и
  рестарт ноды** (второй проход E2E 30.10: `python3.X-venv` требовался в
  `existing` при найденном ComfyUI и моделях, повторная установка дала
  `0 key(s) preserved, 8 added` и снова спросила ключ, после рестарта ноды
  пропадала команда `animastor`). Коммиты: backend `f9d1e26`
  (`@animastor/installer` 0.2.1), gpu-hub — repin `artifacts.lock.json`
  (`installer-src` на `f9d1e26`).
  - **Пререквизиты ставятся на месте.** Root или `sudo -n true` → один вопрос
    `Install <pkg> now? [Y/n]` (Enter = да) → `apt-get install -y`;
    `apt-get update` — максимум один раз и только если apt сообщил об устаревшем
    индексе (`Unable to locate package` / `no installation candidate`); занятый
    dpkg-lock — понятное сообщение «apt/dpkg занят, дождитесь и повторите», а
    не голый код возврата. После установки проверка повторяется, и установка
    **продолжается в том же прогоне** — без перезапуска. `--yes` ставит без
    вопроса; без прав (или без терминала и без `--yes`) ничего не ставится,
    печатается прежнее сообщение с точной командой. Код:
    `prereq.canElevate()`, `installHostPackages()`,
    `resolveHostPrerequisite()`, `linux.hostInstallCommand()`.
  - **venv (и прочие пререквизиты) — только если план их использует.** План
    теперь строится до гейта: `install-plan.planNeedsPythonRuntime()` отвечает
    «да» только для установки/обновления ComfyUI, установки custom nodes и
    отсутствующего/несовместимого `runtime:python`/`runtime:torch` (движок сам
    готовит venv). В `existing` с рабочим ComfyUI, моделями и нодами Python не
    трогается — venv не требуется и не ставится «впустую». Раньше глубокий
    зонд venv запускался безусловно до построения плана.
  - **Повторная установка поверх `~/animastor/worker` сохраняет `.env`.**
    `configureEnv()` считает `preserved` по всем неизменённым ключам (в логе
    реальные числа: `7 key(s) preserved, 0 added`), ключ никогда не
    перезаписывается. Запись воркера в резолвере сообщает реальное состояние
    `.env` и при отсутствующем/неполном бандле (`env: { present,
    missing_required }`) — «бандл missing ⇒ .env missing» больше не
    додумывается, шаг `worker-key` создаётся только при реально отсутствующем
    секрете (пустой secret-шаг раньше мог останавливать прогон). CLI
    дополнительно не спрашивает ключ, если он есть в `.env`
    (`worker.hasEnvKey()`); отвергнутый хабом ключ меняется только через
    `animastor doctor --new-key`.
  - **Живучесть после рестарта E2E-ноды (сохраняется только `/home`).**
    `animastor` ставится в `~/.local/bin` **и под root** (вместо
    `/usr/local/bin`), PATH идемпотентно дописывается в `~/.bashrc` и
    `~/.profile` (`management.ensurePathEntry()` — один блок, без дублей).
    Всё состояние в `$HOME`: `~/ComfyUI` (+venv), `~/animastor/{worker,tools,
    installer}`, логи `~/animastor/logs`. После рестарта `animastor doctor` /
    `animastor start` работают без переустановки; `doctor` поднимает воркер
    (и свой ComfyUI в `managed`; `--no-start-worker` отключает) и, если
    системный пакет пропал, предлагает его поставить по п.1.
  - Тесты: `tests/installer-e2e-fixes.test.js` (P1-P8 пререквизиты и apt,
    V1-V4 gating venv, E1-E5 `.env`/ключ, L1-L4 `~/.local/bin` + PATH,
    D1 doctor). `npx mocha` в `packages/animastor-installer` — **365 passing,
    0 failing**. Документ: `04-planning/INSTALLER_ARCHITECTURE.md` §7.2.
- **GPU-установщик воркера — одна команда и честный итог** (по прогону E2E
  30.10: V100, ComfyUI и модели Qwen3-TTS уже стояли). Коммиты в `main`:
  backend `057cea2` + `6048569` (`@animastor/installer` 0.2.0), worker
  `3602b10` (бандл 2.2.0), gpu-hub `0dc9071` (bootstrap 1.2.0) + `18bc392`
  (repin `artifacts.lock.json` на worker `3602b10` / backend `6048569`),
  web `afd0b70` (`@animastor/web-workers` 0.1.1).
  - Команда установки — **одна строка** `curl -fsSL "<url>" | bash`, URL в
    кавычках (без кавычек `&` уводил команду в фон, терялись `mode`/`platform`
    → `Mode: managed`). Setup Contract: один шаг `run-bootstrap`; веб сливает
    старые два шага сам (`normalizeInstallSteps`).
  - Работа через пайп: весь интерактив и скрытый ввод ключа — из `/dev/tty`;
    bootstrap целиком в `main()`, stdin установщика — терминал; без TTY —
    понятная ошибка (exit 3). Двойной вывод меню убран (свой построчный
    редактор вместо readline; план не повторяет вопросы).
  - Режим: без `--mode` найденный ComfyUI (в `~/ComfyUI` или корень
    запущенного процесса) → `existing`; молчаливого `managed` нет; флаги CLI
    (`| bash -s -- --mode …`) переопределяют вшитые значения.
  - Детект моделей: папки из `extra_model_paths.yaml`; метафайлы репозитория
    (`.gitattributes`, `README.md`, `configuration.json`) не делают модель
    «incomplete»; причина incomplete — список отсутствующих файлов / `.part`;
    качаются только отсутствующие файлы; в плане — только реально
    отсутствующее с размером.
  - Авто-исправление одним вопросом «Исправить?»: `WORKER_TYPE` из профиля,
    `NODE_BIN` (Node ≥ 20 — тот же бинарь у установщика, `start-worker.sh` и
    `animastor`), `COMFY_URL` пробой (`127.0.0.1` без префикса, notebook-префикс
    только если без него не отвечает) + `NOTEBOOK_PATH`, устаревший бандл
    воркера (обновление, `.env` сохраняется), `npm ci` — только если бандл
    объявляет зависимости. **Решение:** бандл воркера остаётся без
    зависимостей (Node 20 global fetch) — `npm install` на машине не нужен;
    причина «не стартовал без npm install» была в проверке `node-fetch`,
    которого бандл не использует (проверка убрана).
  - Шаг «start worker» = done только после `ComfyUI ready` в логе воркера;
    итог — e2e: ComfyUI API → воркер `ComfyUI ready` → heartbeat на хабе
    (маркер воркера `Hub heartbeat accepted — worker is ONLINE`). Каждый ✗ —
    одна строка причины + точная команда (`animastor doctor`,
    `animastor doctor --new-key`, …); все ✓ — «Done — return to the Animastor
    page». «scroll up» убран.
  - Инструменты: `animastor start|stop|status|logs|doctor` в PATH
    (`~/.local/bin`, root → `/usr/local/bin`) на постоянную копию установщика
    `~/animastor/installer`; `doctor` — идемпотентный повторный прогон;
    повторный запуск ничего не перекачивает.
  - ASCII-баннер ANIMASTOR с версиями (installer, worker bundle, profile, hub,
    bootstrap). `audio/qwen-tts`: `gpu_min_vram_gb = 12` (оценка, вывод в
    `hardware.derivation`).
  - `start-worker.sh`: тип из `.env` (аргумент только переопределяет), Node ≥ 20,
    ждёт ComfyUI до выбора префикса, `READY` только после `ComfyUI ready`
    (таймаут → причина + путь к логу).
  - Документ: `04-planning/INSTALLER_ARCHITECTURE.md` §7, §7.1.
- **Очистка worker после split репо.** Удалён `packages/animastor-worker/new/`
  (устаревшие ops-скрипты: `start-worker.sh` с `${1:-image}` и
  `apt-get remove nodejs`, `bootstrap-*.sh`, `fix-nodes-*.sh`, `mc.sh`,
  `start-video.sh`, `new/MEMORY.md`, `new/SYSTEM.md`). Ни бандл
  `packages/animastor-worker/worker/`, ни `gpu-hub/scripts/stage-artifacts.cjs`
  (ставит `packages/animastor-worker/worker`) на него не ссылались.
  Коммит: `26b0f97` (merge `029489d` в `main`, репо `animastor-worker`).
- **gpu-hub GHCR release workflow — валидация `image_tag`, checkout@v5.** Коммит
  `b7c2568` (merge `5e1bc02` в `main`, репо `animastor-gpu-hub`):
  - Первый шаг `gpu-hub-ghcr-release` валидирует `inputs.image_tag` по
    регулярке `^v[0-9]+\.[0-9]+\.[0-9]+$` и падает с сообщением
    `image_tag must look like v0.2.1, got '<...>'`;
  - Тег используется только в кавычках (buildx `name=`, `docker tag`, `docker
    push`, шаг сумMARY);
  - `actions/checkout` с `@v4` на `@v5` (все три checkout-шага).

### Fixed

- **Установщик:** `resolveRepoRoot()` в распакованном бандле хаба указывал
  за его пределы — бандл воркера и workflows из tarball не находились;
  `io.fs.statSync` не отдавал `mtimeMs` — проверка «.env новее процесса
  воркера» всегда была false (воркер не перезапускался после правки `.env`);
  обёртки management-tools указывали на `cli.js` во временном каталоге
  bootstrap (удаляется на выходе).
- **`artifacts.lock.json`:** текст формулы digest приведён к реализации
  (строки упорядочены по relpath) — закрыт known issue ниже.
- **Инсталлятор-тесты: путь к бандлу через `resolveRepoBundleDir` post-split.**
  Backend больше не содержит `packages/animastor-worker` (воркер — отдельный репо).
  - `installer-setup-contract.test.js`: версия бандла читается через
    `resolveRepoBundleDir` (канон `packages/animastor-worker/worker`);
    пропускается, если бандла нет локально.
  - `installer-platform.test.js`: `require('@animastor/gpu-hub/…)` берётся из
    `backend/node_modules`; `WORKER_BUNDLE_DIR` — синтетическая фикстура.
  Коммит: `e203b3c` (merge `a7a4114` в `main`, репо `animastor-backend`).
  Проверено: `npx mocha` в `packages/animastor-installer` — 341 passing, 1 pending,
  0 fail. В `backend` нет failing тестов, ищущих `packages/animastor-worker` /
  `WORKER_BUNDLE_DIR` (остальные failing — пред-existing, не связаны со split
  воркера: версия инсталлятора IB-G9, Stage 118/122 GPU, stage 50,
  synthetic-null-recreation).

### Not done (owner decisions)

- Релиз хаба (`gpu-hub-ghcr-release`, workflow_dispatch) с `a1e1589` +
  `0dc9071` + repin `18bc392` и выкатка на прод — по решению владельца.
- Публикация в npm `@animastor/installer` 0.2.0 (backend до неё и бампа
  зависимости отдаёт старый двухшаговый контракт) и `@animastor/web-workers`
  0.1.1 + обновление lock приложения (до этого веб-UI — пакет 0.1.0).
- Android: ANDROID GAP — `architecture/ANDROID_WEB_PARITY.md` «Открытые GAP».

### Verified

- **GPU-цепочка (воркер → hub → backend) — совместимость и сухой прогон.**
  Продовый бандл воркера (`2.1.1`, digest `417c0ad4…`) байт-идентичен
  `main` `animastor-worker`; контракт `POST /task/result` согласован по
  обязательным полям (`job_id`, `build_id`, `dispatch_id`,
  `protocol_version = 2`, `result_base64`; fence/intent/receipt/epoch — только
  backend, idem-key/fence считаются из dispatch-receipt и
  `sha256([workspaceId, jobId, jobType, buildId, inputSha256(params), epoch])`).
  Сухой прогон на изолированном стенде (продовые образы хаба `3611c644…` и
  backend'а `f85470bb…`, пустая тестовая книга): image 2/2, audio 1/1,
  video 1/1, 0 отклонений, 0 дублей; сценарии «дубликат доставки», «убийство
  воркера», «перезапуск backend», «отмена» — PASS, публикация ровно одна.
  **Изменений в воркере не требуется**, `GPU_FENCING_MODE=off` не нужен
  (fence-цепочка целиком backend↔Redis). Правку хаба `a1e1589`
  (`PUBLIC_HUB_URL` → `.org` + прокидывание env в `server.js`) выкатить со
  следующим релизом `gpu-hub-ghcr-release`.
  Документ: `04-planning/GPU_RESTART_PREREQUISITES.md` (разделы 4–5); отчёт:
  `reports/2026-10-29/gpu-chain-dry-run.md`.

### Known issues

- **GPU: replay сохранённого результата после рестарта backend** — результат,
  сохранённый хабом при недоступном backend'е, на старте отклоняется
  `no_active_dispatch` (dispatch-identity теряется); восстановление идёт
  повторным диспатчем через worklist (одна лишняя генерация). Для `observe`
  не блокер, кандидат на улучшение отдельной задачей.
- ~~**`gpu-hub/artifacts.lock.json`** — формула digest описана как «по порядку
  строк хэшей» (`c91f9e7c…`), фактическая реализация `scripts/stage-artifacts.cjs`
  считает по rel-path (`417c0ad4…`, совпадает с lock); правка — со следующей
  правкой lock.~~ Исправлено в gpu-hub `18bc392`.

---

## 2026-10-29

### Changed

- Утверждены правила паритета фронтов (architecture/ANDROID_WEB_PARITY.md).
- **`POST /api/v1/book/blank`** — mandatory owner (the book row is created
  with the caller's workspace; failure rolls back), accepts `language`
  (default title set by the backend). Backend Stage 153 (`41c101f`,
  `@animastor/editor` 0.2.0; in production: backend `12d6bf0`, digest
  `1fde561c…`). Web sends `{ language: resolveLanguage() }` instead of a
  hardcoded title (`38c59ad`, deployed to `www/app`). Android sends the UI
  language (`f384cb0`, in APK 0.2.0).
- **`ai_chat_sessions`** — `created_at` / `updated_at` are epoch **ms**
  (column defaults in ms; startup migration multiplies second-valued rows
  once, idempotent). Backend `8ad67e7`, in production with Stage 153.

### Fixed

- **Web AI chat: SSE `event: error` frame** — the frame was ignored and the
  turn was shown as a successful answer (partial text or tool results). It now
  marks the turn failed (localized text by error code, partial answer kept),
  same as Android. Web `609b8b1` — deployed to app.animastor.org 2026-10-29.
- **Book deletion** — the `animastor:cancelled-workers:{bookId}` signal now
  gets a 1 h TTL (it was never cleaned up for deleted books). Backend
  `e654a58` — in backend `main`, **not yet in production**.

### Android (APK 0.2.0, versionCode 2 — android `main` `2d23f49`)

- **AI chat over SSE** (`POST /ai/chat/stream`, LLM Sharing Phase 3 parity):
  incremental text, source badge (Private / Shared / Cloud / System), working
  **Stop** button, streaming / cancelled / failed states; a mid-stream error is
  appended to the partial answer. Android `5a868ac`..`9d5a487`.
- **Generation progress arrives in real time** — the progress SSE (and the
  chat stream) were buffered until the stream ended by the BODY-level OkHttp
  logging interceptor; SSE clients now use a client without it
  (`4960b1d`).
- **HTTP logging**: off (`NONE`) in release builds; `Cookie`, `Set-Cookie`,
  `Authorization` redacted. (0.2.0 on the site was still a debug build with
  BODY logging; superseded by the 0.2.1 release build below.)
- Base URL `app.animastor.org` (the previous site APK, 0.1.0, still pointed
  at `app.animastor.in`).

### Android 0.2.1 (versionCode 3 — android `main` `5699746`)

- **Release build with a permanent signing key** — the site now serves a
  release APK (not debuggable, `BuildConfig.DEBUG=false` → HTTP logging
  `NONE`). **Certificate change: the previous (debug-signed) app must be
  uninstalled once before installing 0.2.1.** Certificate
  `CN=Animastor, O=Animastor`, RSA 4096, valid until 2056-10-21,
  SHA-256 `aa65465afd300876493037735ce47288f526c588609902bcf93059bcb1fefd0b`.
- Build: `./apk-build.sh release`; Gradle reads `signing.properties` from env
  `ANIMASTOR_SIGNING_PROPS` (no env/file → release build fails with a clear
  error; debug unaffected). Key and `signing.properties` on the server:
  `/home/animastor/prod/secrets/android/` (600, in `secrets.tar.zst`
  backup), never in git. See `animastor-android/README.md` «Release
  signing».
- Fixed: chat bubble layout `item_chat_message.xml` had a misspelled
  `android` namespace URI since `5a868ac` (0.2.0) — all its `android:*`
  attributes were ignored; found by release lint (`b4aa6b6`).
- Fixed: session-list error toast showed a raw `%1$s` (`04bf8f3`).

### Инфраструктура — зеркало GitHub

- **Удаление веток зеркалируется.** `post-receive` при удалении ветки в origin
  (`newrev = 0`) удаляет её и на GitHub (`git push github --delete <ветка>`),
  а не оставляет висеть.
- **Повтор при сбое.** Репозиторий с неудачным зеркалированием попадает в
  `/home/animastor/repos/mirror-pending`; `mirror-retry.sh` (cron, каждые
  15 мин) повторяет `git push github --mirror` и убирает запись при успехе;
  ошибка остаётся в списке и пишется в `mirror-errors.log`.
- **Хук — один файл.** `/home/animastor/repos/post-receive` (исполняемый), в
  `repos/*.git/hooks/post-receive` — симлинки вместо копий (копии
  расходились). Проверено: ветка `mirror-test` в `animastor-docs` появилась на
  GitHub при создании и исчезла при удалении.
- **animastor-gpu-hub: `master` → `main`.** Владелец переименовал ветку на
  GitHub; bare-репо переименован напрямую (`branch -m master main`,
  `symbolic-ref HEAD refs/heads/main`), GitHub `main` = origin `main`
  (`0f489c7`, расхождений в коммитах не было — только имя ветки).
- **Правило удаления влитых веток.** Ветки, полностью влитые в `main`,
  удаляются в origin (`git push origin --delete <ветка>`) — хук удаляет их на
  GitHub; влитые ветки не накапливаются. Правило закреплено в AGENTS.md
  (`animastor-deploy`).

### Инфраструктура — разбор невлитых веток (backend, gpu-hub)

- **Удалено:** backend `hotfix/d1-d2-a1` (`b07b11a`) — `git cherry main` дал
  только `-` (оба коммита patch-эквивалентны `main`); содержимое уже в `main`.
- **В архив:** backend `wip/stage143a-uncommitted-20261028` →
  `archive/wip/stage143a-uncommitted-20261028` (тот же `a82eaea`). Черновик
  143a, ему не место среди рабочих веток.
- **В feature:** backend `stage143a-foundation-phase1` →
  `feature/gpu-queue-143a` (тот же `dc9cbac`); gpu-hub
  `import/monorepo-gpu-hub-20261028` → `feature/gpu-hub-monorepo-import`
  (тот же `38c09c6`). SHA не менялись, старые имена удалены в origin — хук
  удалил их и на GitHub, `ls-remote` = origin для обоих репо.
- **Добавлено:** `04-planning/GPU_RESTART_PREREQUISITES.md` — что сделать до
  включения GPU-воркеров: перенос `feature/gpu-queue-143a` в `main` (22 общих
  файла, `main` +41 коммит), сверка `feature/gpu-hub-monorepo-import`,
  очистка накопленной очереди (478 + 8 задач, решение владельца).

### Инфраструктура — перенос GPU-очереди (backend) в ветке

- **`feature/gpu-queue-143a` смержена с `main`** (`0da4f12`, merge-коммит;
  `main` не тронут): 32 коммита stages 114–147 + 41 коммит `main`, 22 общих
  файла, 8 конфликтов разобрано (версии `@animastor/*`, `.mocharc.json`,
  CHANGELOG orchestration, тест phase5, `docs/pgsql-roles-logging.md` — версия
  `main`). Аудит: `reports/2026-10-29/gpu-143a-port-audit.md`.
- **Тесты:** backend `3625 passing / 6 failing / 28 pending` — только 6
  ожидаемых Stage 76 synthetic-null (базовая линия `main`: `3312 / 8 / 28`,
  новые падения не появились); `stage143a-*` 100 passing, `gpu-*` 237 passing;
  packages: orchestration 42, player 17 — 0 failing.
- **Пакеты:** итог — `@animastor/orchestration@0.2.0` (включает линию
  `0.1.7`), `player@0.1.3`, `backend` зависит от `^0.2.0` / `^0.1.3`; в
  коммите нет `file:`/`tgz`-ссылок. Публикация: сначала orchestration
  `0.2.0`, затем approve и CI-образ.
- `04-planning/GPU_RESTART_PREREQUISITES.md` п.1 — статус обновлён.

### Инфраструктура — подготовка Stage 154 (GPU-очередь в `main`)

- **`@animastor/orchestration@0.2.0` опубликован и запинен.**
  `backend/package-lock.json`: integrity из registry
  (`sha512-G98OHbid…`, сверено с tarball `orchestration-0.2.0.tgz`) вместо
  integrity локальной пре-релизной сборки; версия и `resolved` не менялись.
  Тесты: `3625 passing / 28 pending / 6 failing` — только ожидаемые Stage 76
  synthetic-null.
- **`feature/gpu-queue-143a` влита в `main` fast-forward** (`e654a58` →
  `a824eb4`, 34 коммита, stages 114–147); ветка удалена в origin и на GitHub.
- **Approve: `e2305d3`** (`APPROVED_COMMIT = a824eb4`). Workflow
  `backend-ghcr-release.yml` — только `workflow_dispatch`: push approve-коммита
  ничего не собирает и не публикует. CI и деплой **не запускались**, образ не
  собран, прод не менялся.
- **Очередь GPU очищена 2026-10-29** (Stage 154 prep, до выкатки). Очереди
  хаба после части 2 Stage 150 остались пустыми (0 задач, 0 в полёте, новых
  отправок нет). Маркеры: `scene_assets` 434 `stale` + 2 `pending` → 421
  `ready` (файл валиден на диске) + 15 `DELETE` (сироты), итог 439 `ready` /
  9 `placeholder`; `scenes.is_dirty` 8 и `dirty_unit_ids` 1 → 0; Redis
  `asset-state:*` 13 ключей удалено. Тамбстоны `generation_cancellations`
  оставлены (backend сам не отправит). Бэкап:
  `backups/pre-queue-cleanup-20261029T125514Z/` (BGSAVE + `dump.rdb`,
  `pg_dump` `scene_assets`/`scenes`/`generation_tasks`/
  `generation_cancellations`).
- **Флаги Stage 143a в проде:** `GPU_FENCING_MODE` и `IU_IMAGE_VERSIONED` не
  заданы ни в `prod/.env`, ни в compose, ни в контейнере — действуют
  умолчания `observe` и «выключено».
- `04-planning/GPU_RESTART_PREREQUISITES.md` п.1 — «в `main`, ждёт выкатки
  Stage 154»; п.3 — «очередь очищена 2026-10-29» с числами.

### GPU в проде — Stage 154 (backend `e2305d3`, digest `f85470bb…`)

- **Выкачено.** GPU-очередь 143a (stages 114–147, 32 коммита) +
  `@animastor/orchestration` 0.2.0: идемпотентная отправка задачи, intent-fence,
  атомарная публикация результата (pointer), versioned image-пути под
  `IU_IMAGE_VERSIONED`. Плюс TTL 1 ч у `animastor:cancelled-workers:{bookId}`.
- Digest `1fde561c…` → `f85470bb…`, тег `deploy-e2305d3`, revision
  `e2305d3f…`; в образе orchestration 0.2.0 / editor 0.2.0 / player 0.1.3 /
  assistant 0.1.1. Deploy-коммит animastor-deploy `a04fd4f`, пересоздан только
  `animastor-backend` (13:28:20Z).
- Флаги `GPU_FENCING_MODE` и `IU_IMAGE_VERSIONED` не заданы (умолчания
  `observe` / «выключено»).
- Проверки: 0 ошибок старта, DDL `iu_image_*` не выполнялся (набор таблиц 43
  не изменился), `/health` 200, 10 мин — 129 тиков `Active: 0, Dispatched: 0`,
  hub и Redis без задач, `scene_assets` без `stale`/`pending`; смоук на
  тестовом аккаунте (книга, AI-сессия в мс, удаление — диск/PG/Redis 0,
  `cancelled-workers` TTL 3595 с). Откат: `1fde561c…` + `up -d backend` (PG не
  восстанавливать — миграций нет).
- Наблюдение: reconcile раз в минуту логирует 8 invariant-несоответствий
  `audio-orch`/`video-orch` против очищенного `asset-state:*` — действий и
  диспатчей нет; таблицы `iu_image_pointers`/`iu_image_fence_reservations`
  существовали до выкатки (пусты).

Parity: `architecture/ANDROID_WEB_PARITY.md` is now the canonical parity
document (rules, decisions, chat-stream divergences).

### Инфраструктура — финальная подготовка к GPU-воркерам

- **Reconcile: 8 invariant-несоответствий закрыты** (5 сцен книги
  `import_1786345731767_…`: 5 `audio-orch` + 3 `video-orch` в `DONE` против
  очищенного `asset-state:*`). Штатная пересборка asset-state (C8
  `rebuildWorkList`, startup-only) неприменима: она fail-closed пропускает книги
  с тамбстоном отмены, а её предикат дал бы 2 новых `partial_audio_only`.
  Удалены 8 осиротевших terminal-записей `audio-orch`/`video-orch`
  (BGSAVE-бэкап `backups/pre-orch-orphan-cleanup-20261029T135943Z/`). Проверено:
  3 цикла `0 inconsistencies`, `[INVARIANT]` 0, диспатчей 0, `scene_assets`
  448 строк / тот же md5, `asset-state:*` пуст.
- **gpu-hub `feature/gpu-hub-monorepo-import` (`38c09c6`) — не влита.**
  `tests/run-all.cjs` 22/22 зелёные, но импорт противоречит `main`: нет
  `GET /worker-source` (13 маршрутов вместо 14), обратный порядок резолва
  артефактов (`baked-in > mount`, без валидации env), нет `INSTALLER_PKG_DIR`,
  `server.js` не прокидывает artifact-dir env, `artifacts.lock.json` в другом
  формате пинит worker-bundle `c59dab5d…` (7 файлов) и installer-src
  `777e4ade…` (до фикса `ff27e291…`); CI `ghcr-release` на таком lock падает.
  Прод не менялся: образ `sha256:3611c644…` (тег `v0.2.0`), коммит `0f489c7`,
  версия пакета в контейнере `0.1.0`. Ветка переименована в
  `archive/gpu-hub-monorepo-import-20261028` (тот же `38c09c6`), старая удалена
  в origin, origin == GitHub. Аудит старого домена (read-only): единственное
  место `animastor.in` — `gpu-hub.js:1686`, `publicHubUrl()` fallback для
  bootstrap `/installer`; в артефактах образа уже `animastor.org`.
- `04-planning/GPU_RESTART_PREREQUISITES.md` — статусы A/B и новый раздел
  «Первое включение воркера» (один воркер, одна тестовая книга, `observe`/off,
  что смотреть в логах, критерии остановки).

### gpu-hub — канонический домен в bootstrap `/installer`

- **`PUBLIC_HUB_URL` задан в проде.** animastor-deploy `f18e556`: сервис
  `gpu-hub` → `PUBLIC_HUB_URL=https://animastor.org/gpu`; пересоздан только
  `gpu-hub` (pg/redis/proxy — прежний аптайм). Проверено: env контейнера,
  `/health` 200 `{"gpus":0,…,"running":0}`, публичный
  `https://animastor.org/gpu/installer` — только `animastor.org` (до правки
  тоже `.org`, другим путём — через `Host`).
- **Fallback `.in` исправлен в `main` gpu-hub** (`a1e1589`):
  `publicHubUrl()` → `https://animastor.org/gpu`; `server.js` (и standalone-блок)
  теперь прокидывает `PUBLIC_HUB_URL` в config — до этого env-ключ был мёртв в
  контейнере; `publicHubUrl` открыт для тестов, 4 проверки (fallback, приоритет
  env, проброс в `server.js`, отсутствие `animastor.in` в исходниках),
  `tests/run-all.cjs` 27/27. **Образ не пересобран** — уйдёт со следующим
  релизом хаба; до него прямой вызов контейнера без `Host` отдаёт `.in`
  (образ `0.1.0`).

### Безопасность — ротация секретов после засветки в логе сеанса

- **Причина:** агентский сеанс вывел развёрнутый env (`docker compose config`
  без `--no-interpolate`) — в лог попали `OPENROUTER_API_KEY`, `PG_PASSWORD`,
  `WORKSPACE_SECRET_KEY` (значения в отчёты/CHANGELOG не переносятся).
- **PG_PASSWORD ротирован** (2026-10-29): `ALTER ROLE animastor_app`, новый
  случайный пароль, `prod/.env` обновлён (600), пересоздан только backend.
  Проверено: `/health` 200, 0 ошибок PG/аутентификации в логе, `backup.sh
  --dry-run` OK. Роль `animastor_app` (backend); суперроль `animastor` —
  `POSTGRES_PASSWORD` тоже был в старых артефактах, не менялась (решение
  владельца).
- **OPENROUTER_API_KEY — ждёт владельца:** новый ключ создаёт владелец,
  старый отзывает; процедура обновления `.env` + перезапуск подготовлена.
  Тот же ключ используется локальным tooling (`~/.config/opencode/opencode.json`,
  `~/.local/share/opencode/auth.json`) — обновить и там, иначе сеансы
  агентов останутся на отозванном ключе. Базовая проверка до ротации:
  `GET /models` у `AI_API_BASE_URL` — 200.
- **WORKSPACE_SECRET_KEY — не ротирован, нет штатной процедуры.** Ключ шифрует
  `api_key_enc` (`workspace_ai_providers` — 1 строка, `system_ai_providers` —
  0; AES-256-GCM, `iv:tag:cipher`, версии ключа в конверте нет, rewrap-функции
  в коде нет). Для ротации нужен одноразовый скрипт: decrypt старым → encrypt
  новым по каждой строке в транзакции, затем смена ключа и перезапуск.
  Смена ключа без rewrap сделает сохранённые провайдерские ключи нечитаемыми.
- **Сеансовые артефакты:** 28 файлов с секретами зачищено `shred -u` (копии
  `.env`, развёрнутые compose-рендеры, inspect-JSON, логи и shell-output
  агентов, транскрипты чатов). Живые хранилища (транскрипт текущего чата,
  `opencode.db` открытый процессом) зачищаются после завершения сеансов.
- **`/tmp/opencode`:** удалены файлы старше 7 сут (≈2,9 ГБ из 5,2 ГБ);
  исключены файлы, открытые живыми процессами.
- **AGENTS.md** (animastor-deploy `ac722a1`): «Никогда не выводить `.env` и
  секреты: `docker compose config` — только с `--no-interpolate`; не
  `cat`/`grep` `.env` и `secrets/`; при подозрении на засветку — сообщить
  владельцу».

---

## [Unreleased] — 2026-09-01

### Added

- **Worker Sharing V1 (SH-1)** — flag-gated sharing of a private worker's
  spare capacity with the community pool, per
  `docs/04-planning/worker-sharing-model-design.md` §13.1. Dormant by
  default: `SHARE_FEATURES_ENABLED=0` (kill-switch, default OFF) keeps the
  system bit-for-bit identical to pre-sharing behavior.
  - **Schema**: new `share_policies` table (one ACTIVE policy per worker,
    partial unique index; `scope_kind CHECK ('public')` in V1 — V2 widens
    to `users`; optional `expires_at`; `revoked_at` doubles as the
    auto-expiry marker). Migration SH-1 is purely additive.
  - **API** (404 while the kill-switch is off): `POST/DELETE/GET
    /api/v1/workers/:workerId/share` — start (with optional future
    `expires_at`), stop (idempotent, requires NO queue cleanup) and owner
    read. Workspace-scoped authorization (`userWorkspaceGuard` +
    `WHERE workspace_id = $2`): foreign workers 404 indistinctly,
    workspace-less SYSTEM workers are unreachable; only `mode='private'`
    workers are policy-addressable. mode NEVER changes — sharing is a
    policy, not a mode flip.
  - **Hub**: mirror/beacon identity payload gains an optional
    `share_policy {policy_id, scope_kind, expires_at}` (PG is the source
    of truth; mirror is a cache); the pop gains lane-priority step 2 —
    owner's private lane STRICTLY first, then the system pool as spare
    capacity (kill-switch + expiry re-checked on every read, so a stale
    mirror can never extend a policy); borrowed claims finish normally
    (claim bound to the credential, not the policy); poison-write guard
    holds per lane.
  - **Counts (D3)**: `system.*` is normatively a capacity indicator — a
    policy-active private worker counts in BOTH the owner's `private_*`
    bucket and the global pool; without an active policy the old
    invariant ("private never in the global count") holds unchanged.
  - **Tests**: `backend/tests/worker-share-policy.test.js` — authz matrix,
    lane priority, expiry re-check, stale-mirror, kill-switch, D3 counts.

- **Worker Sharing V2 (SH-2)** — personal sharing: a private worker's
  spare capacity routed to specific registered users, alongside the V1
  public pool behind the same `SHARE_FEATURES_ENABLED` kill-switch
  (default OFF). V1 is unchanged when the flag is off.
  - **Schema** (SH-2 migration, additive): `scope_kind` CHECK widened to
    `('public','users')`; new `share_policy_grants` table — one row per
    (policy, user), partial unique index, `workspace_id` denormalized for
    the workspace-scoped guard. Grants die with their policy (stop =
    hard DELETE; stop/restart starts a FRESH audience).
  - **API** (404 while the kill-switch is off): `POST /share` now accepts
    `scope` (`public`|`users`) + `users`; `POST/DELETE/GET
    /share/users` manage recipients (unknown username → 400, self-grant
    → 400, duplicates idempotent); `GET /api/v1/workers/shared-with-me`
    (registered before `/:workerId`) lists personal grants with
    `access_reason.shared_by`; `GET /api/v1/users/lookup?username=<exact>`
    — exact match, authenticated only, public projection. Stopping a
    users policy drains its lane back into the public pool (markers
    stripped).
  - **Hub**: per-policy lane `queue:{type}:policy:{id}`. A users-scoped
    worker pops owner lane first, then ITS policy lane — never the
    system pool (no public leak). `POST /task` accepts the
    backend-authored `policy_id` stamp (XOR with `workspace_id`); poison
    guards are per-lane (foreign policy_id in a lane → dead-letter);
    orphan sweep requeues policy-lane tasks to their own lane. Users
    markers ride the heartbeat but never count toward public global
    capacity.
  - **Dispatch**: `sendUnified` routes book jobs to the grant's policy
    lane when the workspace has no private worker and the owner holds a
    personal grant; `policy_id` is backend-authored only (client value
    stripped/overwritten).
  - **Events**: minimal contract (`share-events.js`) — structured
    `[SHARE-EVENT]` log + sink; one `worker.shared_with_user` event per
    newly granted recipient.
  - **Tests**: `backend/tests/worker-share-grants.test.js` — grant
    lifecycle, authz matrix, policy-lane pop precedence, poison guards,
    orphan requeue, dispatch routing, kill-switch dormancy, route order,
    lookup, event contract.
  - **UI/UX** (SH-2 frontend layer — web Preact app): three-tab Workers
    management view (My Workers / Shared with me / Community) rendered
    only when `features.share=true` from `GET /api/v1/config`; when
    kill-switch is off the section is the unchanged pre-SH-1 worker
    manager (zero share requests). Owner controls: Sharing modal (Off →
    Public / Specific users, optional expiry via datetime-local, exact-
    username lookup recipient staging before start, per-user add/remove,
    stop sharing). Shared with me: server-derived personal grant list with
    `access_reason` ("Shared by \<username\>"), expiry, online status;
    badge counter reflects unseen personal shares this session (session-
    only seen marker, never the source of truth for access). Community:
    shared system-pool capacity per D3 (no browsable public-worker
    directory — V1/V2 design). Notification adapter: `onShareNotice`
    subscribe seam + `syncSharedWithMe` state-diff emitter (ready for a
    future inbox/SSE transport). Config: `GET /api/v1/config` exposes
    `features.share` (lazy, env-mirrored) so the client never probes V2
    endpoints when the flag is off. Types + pure helpers in
    `sharing.ts` + `shareNotifications.ts` (217 vitest, 5 config-route
    tests pass).
  - **Android parity** (SH-2 client, 2026-09-02 — `ANDROID_WEB_PARITY.md`
    checkpoint 4): kill-switch probe (GET /config → `features.share`,
    read once, fail CLOSED), three-tab Workers section (My Workers /
    Shared with me / Community), per-row access badge (Private / Public /
    Users) with the same badge pair in the details dialog, owner Sharing
    modal (Off → Public / Specific users radio, exact-username lookup
    recipient staging before start, expiry presets 1h / 4h / until
    stopped per §10, per-user add/remove on an active users policy, stop
    with confirmation), "Shared with me" rows ("Shared by \<username\>" +
    expiry + 90s online window), Community = system-pool counts per D3
    (empty state at 0). Wire models in `PrivateWorkerModels.kt`, 7 new
    endpoints in `BackendApi.kt`, pure helpers in `ui/WorkerSharingHelpers.kt`
    (17 JVM tests mirroring `sharing.test.ts`); strings EN/RU. The
    backend is the single source of truth — every mutation re-reads the
    canonical owner/recipient view; no V2 endpoint is called when the
    kill-switch is off.
- **Generate chips: physical worker union (D3-safe)** — web parity for
  commit `57b1e26c`. `WorkerCounts` gains `available_audio/image/video`
  (+ `_active_*`); the Generate audio/image/video chips now use the
  deduplicated union (`available_*` when present, raw sum otherwise)
  so a policy-active private worker is counted ONCE for its owner
  instead of double-counted across the overlapping D3 buckets. Mixed-
  version fallback (raw sum) keeps old backends working.
- **Android share-notification adapter** — `ui/ShareNotifications.kt`
  mirrors the web's `shareNotifications.ts` (SH-2 UX §5/§6): session-
  only unread badge (`syncSharedWithMe` seeds, `markSharedSeen` clears
  on tab open), state-derived notice transport seam (`onShareNotice` /
  `emitShareNotice` — a future SSE/WS/inbox plugs in here). The
  "Shared with me" tab label shows `(N)` inline; each new grant raises
  a localized toast «X поделился воркером "Y" с вами». Backend state
  stays the single source of truth — the seen marker is session sugar.

---

## [Unreleased] — 2026-08-27

### Added

- **Private Worker Installer — Phase 2.1** (finish execution engine, prepare
  real E2E). Hardened the Phase 2 engine for safe use on a clean GPU instance:
  - **Real `resume`**: `animastor-installer resume` loads
    `install-state.json`, prints prior progress, skips already-completed
    operations, retries the first incomplete one, and re-runs verification.
    With no state file it prints `No resumable installation state found.` and
    does NOT silently start a new install. Non-secret decisions are persisted
    in state so resume does not re-prompt.
  - **Idempotency**: re-running `install` never re-downloads a verified model,
    never re-clones an installed node, never overwrites a user workflow, and
    never replaces a valid `.env` token (merge semantics). Proven by test.
  - **Runtime safety gate**: an existing-but-mismatched Python/Torch/CUDA
    runtime is now BLOCKED behind an explicit `accept_runtime_change` decision
    instead of being silently replaced.
  - **Secret hygiene**: the Worker Key no longer rides on the result object;
    it is passed privately to verification. Install state is scrubbed of any
    secret-named keys before persisting.
  - **Shared-profile verdicts**: blocked shared installs now carry a
    machine-readable `code` (`REQUIRES_ISOLATION` / `SHARED_CONFLICT`) surfaced
    in the plan text; incompatible profiles are never silently merged.
  - **CLI fixes**: `--dry-run` no longer crashes during probing (probe is
    read-only and runs on the real IO; the mutation guard wraps only the
    engine); `manifest.load()` corrected to `manifest.loadManifest()`; profile
    list normalized onto `flags.profiles`.
  - **New test suites** (all passing):
    - `installer-resume.test.js` — 11 scenarios: resume-from-crash, transient
      download retry, checksum-mismatch safety, custom-node failure/retry,
      ComfyUI health failure, invalid-workflow rejection, registration failure,
      user-workflow preservation, no-auto-downgrade, no-silent-torch-replace.
    - `installer-cli.test.js` — 7 CLI smoke tests incl. a recursive
      filesystem-hash snapshot proving `--dry-run` performs zero mutations /
      zero downloads / zero process starts.
    - `installer-security.test.js` — 8 tests: Worker Key / HF token absent
      from logs, state, plan, result, verification and 401/403 error paths;
      logger redaction; state secret-scrub; shared isolation; idempotent re-run.

### Verified (this phase)

- Phase 1 resolver: 26/26 · Phase 1 manifest: 24/24 · Phase 1.5 scenarios:
  28/28 · Phase 2 engine: 20/20 · Phase 2.1 resume/safety: 11/11 ·
  Phase 2.1 CLI: 7/7 · Phase 2.1 security: 8/8. Full backend mocha suite:
  ~1620 passing; the only failures are the pre-existing, flaky
  `TXT Import Ownership Dedup` tests (Postgres state contention, unrelated to
  the installer — confirmed failing on a clean tree).

### Blocked

- **Real E2E acceptance** on a clean E2E Networks GPU instance is NOT yet run.
  Blocker: this development host has no NVIDIA GPU (Virtio VGA only, no
  `nvidia-smi`, no `/dev/nvidia*`) and the repo/env provides no E2E Networks
  provisioning tooling or credentials to create a fresh instance. Per the
  Phase 2.1 brief the result is not simulated; see
  `docs/04-planning/private-worker-installer-e2e-acceptance.md`.

---

## [Unreleased] — 2026-08-26

### Added

- **Private Worker Installer — Phase 2** (executable installation engine).
  Real installation on clean GPU instances with no provider-specific hacks:
  - IO abstraction (`engine/io.js`): real filesystem + HTTP download + memory
    FS + dry-run guard + SHA-256 hashing.
  - Environment probe (`engine/probe.js`): GPU, ComfyUI, Python, Torch,
    Node.js, custom nodes, models, workflows, worker detection.
  - State persistence (`engine/state.js`): `install-state.json` for resume
    support; atomic writes, artifact tracking.
  - Resumable downloader (`engine/downloader.js`): `.part` files, HTTP Range,
    atomic rename, SHA-256 verification, retry with backoff, HF/ModelScope
    adapters.
  - ComfyUI lifecycle (`engine/comfyui.js`): install, update, start, health
    check, system stats, object_info probe, static workflow validation.
  - Custom node installer (`engine/nodes.js`): git clone + pin + pip deps.
  - Baseline workflow installer (`engine/workflows.js`): never overwrite
    user-customized copies; fresh official copies to distinct paths.
  - Worker bundle deploy (`engine/worker.js`): .env merge, key prompt,
    registration verify against Hub.
  - Orchestrator (`engine/engine.js`): detect → resolve → plan → execute →
    verify; idempotent, resume-capable, dry-run safe.
  - CLI (`cli.js`): `detect`, `plan`, `install`, `verify`, `resume` commands;
    `--dry-run`, `--profile`, `--yes`, `--root`, `--worker-dir`, `--hub-url`;
    hidden secret prompt via raw stdin.
  - 20 mocked execution scenarios passing (engine tests).
  - E2E acceptance document (`docs/04-planning/private-worker-installer-e2e-acceptance.md`).

- **Private Worker Installer — Phase 1.5** (existing ComfyUI, workflows,
  flexible profile mode). Architecture + manifest/resolver foundation only;
  no installer executable, no downloads, no writes:
  - Baseline workflows are first-class install artifacts: `workflows`
    section (policy `editable-baseline`) in all three canonical manifests,
    with sha256 of the canonical production files; a baseline is an editable
    starting point — the installer never overwrites a user-customized copy
    (fresh official copies go to a distinct `.animastor-baseline` path).
  - Resolver: new entry kinds `workflow` and `worker` (statuses
    required/installed/missing/incompatible/unused/unknown; customized
    workflow = installed, not an error), new non-destructive action
    `configure` for interactive worker/.env setup.
  - New pure planning modules: `install-plan.js` (canonical 12-step
    interactive flow, plan rendering, confirmation gates),
    `workflow-artifacts.js`, `download-planner.js` (resumable
    HF/ModelScope specs; unresearched sources are `ready:false` — URLs are
    never invented), `safety-rules.js` (never-automatic operations,
    confirmation gate, secret redaction), `verification-report.js`
    (INSTALLATION COMPLETE / FAIL / WARN).
  - Worker secrets are modeled by key names + boolean flags only; values can
    never enter reports, plans, logs, or argv.
  - 78 installer tests (mocha), incl. the 15 required Phase 1.5 scenarios;
    no real model downloads in tests.
  - Docs: `docs/04-planning/private-worker-installer-phase15.md`;
    architecture draft updated with the fixed pipeline and runtime modes.

---

## [Unreleased] — 2026-08-24

### Added

- **Fail-closed worker authorization (PW-4)** — three-mode identity model
  enforced at every boundary:
  - **PRIVATE** — owned by a workspace, serves only that workspace.
  - **SHARE** — owned by a workspace, volunteered to the community pool.
  - **SYSTEM** — Animastor-operated pool (promo/trials/commercial lanes).
  - Critical rule: a missing or invalid credential **never** becomes SYSTEM or
    SHARE; such a worker is `UNAUTHORIZED`/`OFFLINE`, excluded from counters
    and dispatch.
  - Schema: `workers.mode` CHECK extended to `('private','share','system')`.
    `workers.workspace_id` is now nullable — `NULL` only for `mode='system'`
    (Animastor-operated), enforced by `workers_scope_check` constraint.
  - Hub (`gpu-hub.js` v0.2.0): all four worker-facing endpoints (`/beacon`,
    `/task/next`, `/task/result`, `/task/error`) return `401
    worker_authentication_failed` when no Bearer credential is presented.
    The legacy uncredentialed lane is removed.
  - `requireApiKey` now denies with `503` when `GPU_HUB_API_KEY` is unset;
    `GPU_HUB_ALLOW_OPEN=1` is the explicit dev-only opt-out.
  - Backend (`worker-health.js` v3.0.0): heartbeat without `mode` is
    `UNAUTHORIZED` — excluded from all counts.
  - `POST /api/v1/worker/verify` — fail-closed credential check returning
    `worker_id`, `name`, `worker_type`, `mode`, `workspace_id`,
    `workspace_name`. Used by the worker CLI for first-run identity
    confirmation.
  - `POST /api/v1/admin/workers/system` — admin-only SYSTEM worker creation
    (one-time token). `GET`/rotate/revoke follow the same pattern.
  - Worker client (`worker.cjs` v2.0.0): refuses to start without
    `ANIMASTOR_WORKER_TOKEN`; calls `/api/v1/worker/verify` on startup to
    confirm identity and display mode. `401` from hub → terminal exit.
  - Tenant seams: `POST /api/v1/workers` accepts `mode='share'` with
    `confirm_share=true`; `mode='system'` is rejected (admin-only path).
  - 18 new tests + 4 rewritten legacy-lane tests (134/134 pass).

- **Worker: точечный cleanup временных файлов ComfyUI** (`b860162`) — после
  каждой job worker удаляет только свои temp-файлы: все input reference images
  (image single + video multi-image) и один output (png/mp3/mp4). Output
  удаляется только после успешного `downloadResult()` + `sendResult()`
  (HTTP 200); при ошибке доставки output сохраняется. `safeUnlink`
  идемпотентен (ENOENT = success), ошибка удаления одного файла не останавливает
  остальные. Модуль `worker/worker/worker-cleanup.cjs`. Тесты:
  `backend/tests/worker-cleanup.test.js`.

- **Worker: crash-safe recovery cleanup** (`e874761`) — worker-local persistent
  journal `worker/worker/worker-cleanup-journal.cjs` фиксирует lifecycle
  CREATED→GENERATED→DELIVERED→CLEANED (атомарные записи tmp→fsync→rename).
  Если worker упал после доставки результата в hub, но до cleanup, при restart
  `recoverCleanupJournal()` (до `workerLoop()`) дочищает файлы: delivered →
  input+output; created/generated → только input (output без proof DELIVERED
  сохраняется). Частичный cleanup держит запись; повреждённый journal
  пропускается, orphan-файлы без journal не трогаются. Настраивается через
  `WORKER_JOURNAL_DIR`. Backend/Redis/PG не менялись. Тесты:
  `backend/tests/worker-cleanup-journal.test.js` (16 сценариев).

- **docs**: аудиты `docs/03-audit/COMFYUI_TEMP_FILES_CLEANUP_AUDIT.md` и
  `docs/03-audit/COMFYUI_CLEANUP_RECOVERY_AUDIT.md` — полная разведка lifecycle
  временных файлов ComfyUI и recovery через orchestration state (коммиты
  `7840a55`, `cca01a2`).

- **Security hardening (urgent)** — `GPU_HUB_API_KEY` is now set in prod
  `.env`. `/gpu/task` and `/gpu/queue/clear` are no longer exposed to the
  internet without authentication.

---

## [Unreleased] — 2026-08-17

### Added

- **Backend: fix pass над глубоким cleanup при удалении Scene / Unit** — четыре
  пункта из code-review (аудит → реализация → fix pass):
  - **Partial cleanup / retry**: каждый шаг purge отчитывается отдельно
    (`pg_purge`, `dispatch_cancel`, `redis_cleanup`, `active_index`, `filesystem`,
    `invalidate_scene`). Частичный сбой НЕ прячется в успешный DELETE — статус
    возвращается в `cleanup: { complete, failed_steps }` ответа, а неудачная
    сцена/юнит попадает в set `animastor:pending-purge`, который ретраится
    периодическим reconcile-циклом (новая фаза C7 в `reconciliation-engine`,
    хелпер `retryPendingPurges`). После 5 неудачных попыток маркер снимается
    (лог + счётчик попыток), чтобы не крутиться в hot loop. Всё идемпотентно.
  - **Полный Unit lifecycle**: помимо `image_units` + IU keys + PNG purge теперь
    удаляются legacy `animastor:result:*` и `animastor:error-processed:*` ключи
    job_id юнита; добавлен отменяющий in-flight `dispatch_cancel` для всей сцены
    (иначе уже отправленный на GPU-хаб job удалённого юнита мог «воскресить» IU
    после purge).
  - **Dirty/invalidation semantics**: удаление Unit помечает родительскую сцену
    dirty по `audio`+`image`+`video` через тот же канонический путь, что и
    редактирование (reuse `bookSync.reconcileFromDiff` + `sceneAssetsRepo.
    bumpSceneVersions` → content_version++ / is_dirty), а `dirty_unit_ids`
    удалённого юнита — вычищается (`array_remove`), т.е. «исчезает», а не
    триггерит force-regen несуществующего юнита. Scene-делит ничего не инвалидирует
    (сцена исчезает целиком).
  - **Filesystem безопасность**: сопоставление файлов сцены по точным canonical
    именам (`filesystem-store.makeSceneAudioFilename` + `{prefix}.mp4`) и границе
    `{prefix}_` — более короткий id главы/сцены (напр. `sc-abc` vs `sc-abcX`)
    больше НЕ удаляет файлы длинного соседнего id (prefix collision устранён).

- **Backend: глубокий cleanup при удалении Scene / Unit (`entity-cleanup.cjs`)** —
  entity-delete раньше чистил только JSON-слой (saveBookBundle). Теперь после
  удаления сцены или модуля выполняются:
  - **PostgreSQL**: переиспользован `bookSync.purgeRemovedSceneRows` (scene_assets,
    generation_tasks, image_units, storyboard_elements, audio_layers, scenes) +
    добавлены ранее пропущенные таблицы `asset_states` и `cache_entries`;
    для unit — удаление строки `image_units` и чистка `dirty_unit_ids` сцены.
  - **Redis**: чанки сцены + их id из set `animastor:chunks:{bookId}`, per-asset
    states (`asset-state`, `assets`), audio/video-orch state machines,
    `audio-scene-lock`, `scene-video`, `iu-progress`, iu-registry/iu-in-flight,
    dispatch-lease/dispatch-meta, retry-счётчики, GPU dedup `job`/`result`/
    `result-processed`; для unit — iu-registry/in-flight/GPU-dedup ключи.
  - **Active index**: переиспользован `scheduler.removeSceneFromActiveIndex` — сцена
    снимается с `animastor:active-scenes`.
  - **In-flight генерация**: переиспользованы `dispatch.clearLeasesForScenes`
    (снятие lease + возврат квоты) и `clearHubDispatches` (отмена на GPU Hub).
  - **Filesystem**: удаление файлов сцены (mp3, chunk-аудио/PNG, IU/превью PNG,
    mp4) и unit (IU/превью PNG) по префиксу во всех build-каталогах OUTPUT_DIR.
  Все шаги best-effort (ошибка cleanup логируется, но не отменяет успешный
  ответ delete). Встраивание — в DELETE-хендлеры `/scenes/:sceneId` и
  `/units/:unitId` (`entity-crud-routes.cjs`).

- **Документация: аудит жизненного цикла удаления Chapter / Scene / Unit
  (`docs/03-audit/DELETE_LIFECYCLE_AUDIT.md`)** — read-only-аудит по всему стеку
  (JSON → filesystem → PostgreSQL → Redis → генерационные очереди → recovery →
  локальные кеши → dirty/regeneration → frontend state). Вывод: entity-delete
  чистит только JSON-слой; найдены 3 Critical (утечка PG-строк, «призрачные»
  сцены в Redis-очереди воспроизведения, неотменяемая in-flight генерация),
  2 High, 5 Medium, 3 Low. Исправления не вносились.

- **Editor: ручное добавление и удаление персонажей, локаций и голосов
  (Android + web)** — единый переиспользуемый паттерн Add/Delete на странице
  «Редактор», поверх существующих таблиц селекторов Characters/Locations/Voices:
  - **Add**: круглая «+»-кнопка в правом верхнем углу каждой таблицы
    (overlay/absolute — не занимает место в layout и не сдвигает первую строку)
    → modal/dialog с формой по существующей JSON-схеме сущности → Save с
    валидацией обязательных полей и уникальности ID → таблица обновляется без
    перезагрузки страницы. ID генерируется из свободного ввода через
    существующую транслитерацию `cyrToLatin` + snake-case
    (`backend/src/utils/entity-id.js`); валидный введённый ID используется как есть.
  - **Delete**: компактная «−»-кнопка (мягкий красный акцент) в заголовке строки
    рядом с ID → confirmation dialog («Удалить персонажа/локацию/голос?»,
    Отмена/Удалить) → удаляется ВЕСЬ JSON-объект сущности (не только ID) через
    существующий `book.saveBookBundle` → таблица обновляется сразу, выбранная
    сущность корректно снимается.
  - **Архитектура**: один паттерн на три сущности без дублирования — web
    (`frontends/app/src/lib/entityEditor.tsx`: `EntityAddButton`,
    `EntityDeleteButton`, `EntityEditorDialog`, `DeleteConfirmDialog` + схема
    полей в `EditPage.tsx`), Android (`EditFragment.kt`: `EntityKind` enum +
    схемы полей + общие dialog-построители). Пригоден для последующего
    переиспользования при Add/Delete Unit и Scene.
  - **Backend**: `POST /api/v1/book/:bookId/entities/:kind` и
    `DELETE /api/v1/book/:bookId/entities/:kind/:id`
    (`backend/src/routes/book/entity-crud-routes.cjs`) — добавление/удаление
    целой сущности через существующий механизм сохранения книги;
    `backend/src/utils/entity-id.js` — генерация snake-ID.
  - Проверки: backend mocha-сьют (1164 passing, +14 новых тестов
    `entity-crud-routes.test.js`); web `tsc --noEmit` + vitest (38 passing) +
    `vite build`; Android `compileDebugKotlin` + `assembleDebug` + unit-тесты.

- **Editor: «Глава» — отдельный первый селектор (Android + web).** Информация о
  главе (ID + название) вынесена из таба «Сцена» в собственный первый таб
  «Глава». Новая иерархия селекторов: Глава → Сцена → Аудио → Модуль/Юнит →
  Characters/Voices/Locations/Global (порядок остальных табов не менялся).
  - **Web** (`frontends/app/src/pages/EditPage.tsx`, `app/i18n.ts`): таб
    `edit_chapter_tab` первым в `TABS`; отдельный chapter-level компонент
    `buildChapterFields` (chapter_id read-only + редактируемый chapter_title —
    сюда позже добавляются chapter-level параметры, напр. перекрытия паспортов);
    `buildSceneFields` очищен от главы — остаются только Scene ID и scene-поля;
    сохранение с таба «Глава» отправляет только `chapter_title`, с таба «Сцена»
    он больше не отправляется.
  - **Android** (`EditFragment.kt`, `fragment_edit.xml`, `strings.xml`): первый
    TabItem «Глава»; `buildChapterFields` (id + название); `buildSceneFields`
    очищен; индексы табов сдвинуты (rebuildContent, `ENTITY_TABS`, кнопка «+»,
    таб по умолчанию, ветки сохранения Global/Locations/Characters/Voices).
  - Проверки: web `tsc --noEmit` + vitest (38 passing); Android
    `compileDebugKotlin` OK.

- **Android: выбранный по умолчанию таб «Модуль» центрируется в скролл-строке**
  (`EditFragment.kt`) — `TabLayout.select()` прижимал таб к правому краю
  (после добавления «Главы» таб по умолчанию уехал вправо); теперь после
  scroll-анимации выбора таб выравнивается по центру полосы (web-паритет).

- **Видео: профильное выравнивание 8N+1 — trim и keyframe'ы как свойства
  профиля** (backend, `video-merge.js`). Налог выравнивания LTX (8n+1) —
  свойство активного видео-профиля (`ai/profiles/video/ltx-2.3.json`, секция
  `video`: `frameAlignment=8`, `requiresTrim`, `requiresKeyframeForcing`), а не
  безусловная глобальная логика. Экспорт получает то же выравнивание, что и
  player-merge:
  - `resolveVideoProfileMeta()` — резолвер по приоритету user override →
    дефолт коннектора (`profile.videoProfile`) → null (старое поведение);
  - `alignGroupClips()` обрезает каждый групповой чанк до точного аудио-числа
    кадров (`trimVideoToFrames`, frame-exact `-c copy` + faststart) и пропускает
    trim при `requiresTrim=false`; шаг матчинга берётся из `frameAlignment`
    (threading в `computeGroupTargetFrames`/`toValidLTXFrames`);
  - `forceKeyframesAtUnitBoundaries()` — keyframe'ы на границах юнитов на
    заданном битрейте (SOURCE для экспорта, PLAYBACK для player);
  - `mergeBookVideosFromSources()` выравнивает и форсирует keyframe'ы на
    границах юнитов перед concat; одно-групповые сцены выравниваются так же
    (таймлайн книги = аудио).
  - Backward-compatible: `null`-профиль сохраняет прежнее безусловное
    поведение (для чанков с точным числом кадров trim — no-op).
  - Проверки: backend mocha-сьют (1164 passing).

### Changed

- **Player: единая master timeline — аудио. Убран `video_start_ms` из Player.**
  (Android + web). Аудио-шкала — единственная семантическая шкала приложения:
  юнит живёт на ней (`start_ms`), сториборд принадлежит юниту, видео —
  подчинённый визуальный поток. Вторая шкала (`video_start_ms`, PTS-анализ
  merged-файла) убрана из Player — она создавала вторую временную модель и,
  как показали замеры, в принципе не могла надёжно попасть в первый кадр
  целевого юнита: кадр «первый ≥ границы» на границе LTX-клипа оказывался
  ПОСЛЕДНИМ кадром предыдущего (n-1). Теперь:

  - Android (`PlayFragment.kt`): `unitStartMs()` возвращает только аудио-
    `startMs`; reveal-гейт `videoSeekInFlight` + `pendingRevealPosMs =
    startPosMs + 150ms` — поверхность скрыта (сториборд выбранного юнита,
    аудио-шкала), видео раскрывается только когда позиция реально внутри
    юнита (pos ≥ start + 150ms), в same-scene и full-build путях. Watchdog
    в READY снимает `videoSeekInFlight` по сырой позиции seek.
  - Web (`playbackStore.ts`): аналогичный гейт — `videoSeekInFlight` +
    `pendingVideoRevealSec = target + 150ms`; при unit seek элемент скрыт
    (сториборд выбранного юнита), reveal через `timeupdate` когда
    `currentTime` дошёл до позиции внутри юнита. `onVideoFirstFrame` не
    раскрывает раньше гейта.
  - `videoStartMs` убран из `IuImageItem`/`IuItem`/`StoryboardIu`/`RawIu` и
    из маппинга на обоих клиентах. Backend продолжает отдавать
    `video_start_ms` (безвредный best-effort) — на него больше ничего не
    завязано в Player; точное выравнивание — задача video profile/assembly.

### Added

- **video_start_ms — модельно-агностичное выравнивание таймлайна видео**
  (backend). Измерение реального видео-таймлайна через ffprobe:
  1) merged-файл `{prefix}.mp4` (если выровнен, ±0.5s) — probe frame PTS и
  первый кадр at-or-after каждой аудио-границы; 2) групповые файлы `_gN.mp4` —
  толерантный матчинг: измеренный group frame count может равняться и точной
  сумме (non-LTX, напр. Minimax H3), и LTX-округлённому значению (8n+1);
  3) identity-фолбэк: видео = аудио (без допущения о налоге).
  Роут `/api/v1/scene/:bookId/:chapterId/:sceneId/storyboard` отдаёт
  `video_start_ms` на каждый юнит (best-effort, кэш 5 мин). Значение остаётся
  в API для Final Assembly (точные границы при экспорте), но Player его
  не использует.
  - Для exact-timed билдов (не-LTX) измерение равно `start_ms` — no-op.

### Fixed

- **Web: долгая/бесконечная буферизация после повторного включения видео-слоя
  во время идущего playback** (`frontends/app/src/state/playbackStore.ts`,
  `setLayerVideo`). При включении слоя web безусловно звал
  `ensureSceneVideo(key, null)` → `seekAttachedVideo(null)` →
  `applyVideoSeek(null)` — audio-sync seek **уже прикреплённого и уже играющего
  видео** (Android на re-enable источник с видео НЕ трогает: «instant re-show via
  updateLayers, no re-download» — `PlayFragment.kt` layerVideo listener).
  Seek сбрасывал буфер и делал свежий Range-фетч в позицию аудио → `waiting` →
  видео-буфер-гейт (дебаунс 300 мс, адаптивный resume-таргет 6→20 c с
  эскалацией при повторных underrun) паузил весь плеер в «Загрузка…»; если
  Range-фетч не прогрессировал, пока элемент прижат гейтом — бесконечная
  загрузка. Дополнительно: гейт отключён при выключенном слое
  (`enterVideoBuffering` рано выходит на `!layerVideo.value`), поэтому скрытое
  видео могло молча стопориться и дрейфовать позади аудио — seek на re-enable
  становился глубоким. Теперь `setLayerVideo(true)` различает два случая:
  видео уже прикреплено для сцены → только re-show + `play()` если элемент
  приостановлен (при дрейфе > 0.5 c — контролируемый ре-синк по аудио);
  видео не загружалось (слой был выключен на загрузке сцены) → прежний
  late-video путь `ensureSceneVideo`. Проверено: `tsc --noEmit` + `vite build` OK;
  воспроизведение подтверждено пользователем.

- **Android: временно отключены все показы картинки-«покрывала» при
  переключении юнитов** (`PlayFragment.kt`). Пользователь просил убрать
  неверную картинку, накрывающую чёрный экран во время подгрузки видео.
  Закомментированы: вызов `showSelectedUnitImageNow` в `stopAll`
  (keepSurface-оверлей выбранного юнита), `observeManualUnitChange()`
  (показ картинки по позиции), `showCurrentIu()` в `resumePlayback` и в
  `onHiddenChanged(false)`. Видео раскрывается штатно на первом
  отрисованном кадре; вместо картинки во время загрузки — подложка
  (обложка/шторы) и чёрная поверхность. Все выключения помечены
  `TEMP-DISABLED` с комментарием как вернуть.

- **Android: «чужая, соседняя» картинка сториборда после «Загрузка...» при
  unit-seek — `showCurrentIu` показывал СТАРЫЙ юнит по устаревшему
  `currentUnitIndex`** (`PlayFragment.kt`). Из логов: `manualPos i3 →
  showCurrentIu idx=4 → stopAll seek=i3` — правильная картинка выбранного
  юнита (manualPos) перезаписывалась картинкой ПРЕДЫДУЩЕГО юнита прямо перед
  переключением (вызов из `onHiddenChanged(false)` при возврате с Navigator).
  `showCurrentIu` теперь резолвит юнит по `pendingExternalSeek.unitId`
  (авторитетен с момента тапа в Navigator, до stopAll), fallback —
  `pendingExternalUnitId` / `currentUnitIndex`.

- **Android: «экзоплеер умер» после unit-seek с play=false** — reveal-гейт в
  `startIuCycling` стоял ПОСЛЕ `if (isPaused) continue`, поэтому при
  позиционированной паузе видео никогда не раскрывалось (`PlayFragment.kt`).
  Гейт перенесён до проверки паузы; добавлен watchdog в STATE_READY:
  `videoSeekInFlight` сбрасывается и по достижению целевой позиции (на случай
  отсутствия `DISCONTINUITY_REASON_SEEK` при seek на уже достигнутую позицию).

- **Android: «чужая, соседняя» картинка сториборда после «Загрузка...» при
  unit-seek — `currentIuSequence` больше не обнуляется в `stopAll` при
  keepSurface-seek** (`PlayFragment.kt`). Конфликт двух фиксов: оверлей
  `showSelectedUnitImageNow` (8093532) показывал ПРАВИЛЬНУЮ картинку
  выбранного юнита, но `stopAll` тут же обнулял `currentIuSequence`, и блок
  SCENE_READY (5d580db) видел пустую последовательность → `hasUnitImage` =
  false → прятал правильную картинку → открывалась generic cover / старый
  кадр (соседний юнит). Теперь при keepSurface (внешний unit-seek той же
  сцены) последовательность сохраняется (меняется только `currentIuIndex` +
  seekTo), обнуляется только при реальном stop. Reveal видео дополнительно
  гейтится флагом `videoSeekInFlight` (ставится при `seekTo`, снимается по
  `DISCONTINUITY_REASON_SEEK`) + позицией ≥ target — старый кадр не
  показывается как «покрывало» даже при seek в позицию 0 (первый юнит).

- **Android: «чужая, соседняя» картинка сториборда после «Загрузка...» при
  unit-seek — потеря seek-контекста при нажатии Play** (`PlayFragment.kt`).
  Корневая причина найдена по git-истории: `stopAll` при внешнем unit-seek
  обнулял `currentPlayerSceneKey` — из-за этого (1) `targetScene` всегда
  пересобирал источник (`same=false` на каждом переключении юнита той же
  сцены, повторная загрузка видео вместо мгновенного `seekTo`) и (2)
  `resumePlayback` при нажатии Play видел «нет загруженной сцены» и
  принудительно перезагружал сцену через `playNext` — а тот вне режима
  внешнего seek сбрасывал `currentUnitIndex=0` и `pendingExternalUnitId=null`,
  и `handleChunk` показывал картинку ПЕРВОГО юнита и seek'ал видео в 0.
  Теперь `stopAll(keepSurface=true)` сохраняет `currentPlayerSceneKey` /
  `currentPlayerHasVideo`: unit-навигация той же сцены идёт мгновенным
  `seekTo` без пересборки/повторной докачки, а Play просто возобновляет
  воспроизведение с выбранной позиции. В same-scene проверку добавлена
  `currentPlayerVideoVersion` (?v= URL) — после регенерации сцены инстант-seek
  откажется от устаревшего источника и пересоберёт его заново.

- **Android: «чужая» картинка после «Загрузка...» при выборе юнита — это
  обложка, а не соседний юнит** (`PlayFragment.kt`). Диагностика на
  устройстве показала: механизм seek корректен (`extId → seekTo → READY pos`
  совпадают), но collector на `SCENE_READY` безусловно прятал `resultImage`
  (потому что `state.previewImage` всегда null — `setPreviewImage` никем не
  вызывается), и после подъёма скрима «Загрузка...» вместо картинки
  выбранного юнита показывалась обложка (сториборд cover-сцены — то есть
  «картинка от другого юнита»). Теперь на `SCENE_READY` картинка, которую
  поставил `handleChunk`, сохраняется (позиционировано-пауза показывает
  сториборд выбранного юнита); скрытие осталось только когда картинки нет
  (boot / конец очереди / missing unit).

### Debug (temporary)

- **Android: временный on-screen debug переключения юнитов**
  (`PlayFragment.kt` + `fragment_play.xml`): маленький жёлтый оверлей сверху
  плеера с таймлайном unit-switch — `stopAll` (seek id/index), `chunk`
  (extId/ius/byId/seekTo/seekMs), `target` (same/pos/video), `READY` (pos),
  `cycle` (позиция → индекс → unitId), `SCENE_READY hide`. Для диагностики
  «после Загрузка показывается картинка соседнего юнита». Будет удалён после
  проверки.

### Fixed

- **Выбор юнита из Navigator — маппинг по `unitId`, а не по индексу
  (Android `PlaybackViewModel.kt`/`PlayFragment.kt` + web `playbackStore.ts`).**
  Seem «смещение на один юнит»: выбор 2-го юнита показывал картинку/видео
  1-го. Причина: Навигатор передаёт `unitIndex` по `scene.units` книги, а
  плеер работает со списком `ius` из сториборда — эти два списка могут быть
  смещены (ведущий cover-юнит / юниты из `dialogue_blocks`), и поиск по
  индексу попадал на предыдущий юнит. Теперь целевой юнит резолвится по
  `unitId` в последовательности сториборда (`resolveUnitIndexForSequence` —
  Android VM, `resolveUnitIndexForSequence` — web store), индекс остаётся
  только запасным вариантом (legacy-сики без id). Применено везде, где юнит
  превращается в картинку/seek: `handleChunk` (картинка + позиция видео),
  same-scene оверлей `showSelectedUnitImageNow`, `observeManualUnitChange`
  (Android); `handleChunk` (web). `pendingExternalUnitId` живёт от
  `executePendingSeek` до не-внешнего продвижения/closeBook.

- **Android: переключение юнитов из Navigator — без промежуточного кадра
  старого юнита** (`PlayFragment.kt`). При внешнем unit-seek `stopAll`
  больше не оставляет старый видео-кадр/сториборд видимым во время загрузки:
  живая Surface сразу накрывается нейтральной подложкой (обложка/шторы), а
  затем — **картинкой выбранного юнита** (`showSelectedUnitImageNow` +
  `overlaySelectedUnitImage`): для юнита той же сцены — мгновенно из уже
  загруженной IU-последовательности (снапшот берётся до очистки
  `currentIuSequence` в `stopAll`), для другой сцены — быстрым одиночным
  запросом IU-картинки (для прелоаженных сцен она в дисковом кэше).
  Дальше `handleChunk` штатно подставляет картинку из бандла и видео
  раскрывается на первом кадре. Ген-гард `selectedUnitImageGen` бросает
  устаревшие фетчи; при слое картинки OFF остаётся обложка. Визуальная
  цепочка: видео юнита A → сразу сториборд юнита B → видео юнита B, без
  чёрного квадрата и без старого кадра.

### Changed

- **Android: persistent disk-cache для видео (Media3 SimpleCache +
  CacheDataSource)** (`util/VideoCache.kt`, `PlayFragment.kt`). Видео-URL
  сцены стримится через `CacheDataSource.Factory` поверх штатного upstream:
  уже полученные Range-диапазоны пишутся на диск и при повторном seek
  читаются из кэша без сети; недостающие диапазоны запрашиваются HTTP Range
  и затем кэшируются (stream-as-you-play — ничего не пре-скачивается).
  Кэш — application-scoped синглтон, лимит 250 МБ с LRU-eviction
  (`LeastRecentlyUsedCacheEvictor`), переживает пересоздание Fragment и
  открытия Player Screen; при порче БД — одноразовый wipe + rebuild, при
  неудаче плеер играет без кэша. Задействуется только для сетевого
  видео-URL: audio-only сцены, выключенный видео-слой и локальное аудио
  видео-кэш не трогают (аудио осталось на своей фабрике, аудио-кэш
  SimpleDiskCache не тронут). Один живущий ExoPlayer, `setMediaItem` при
  смене сцены и мгновенный `seekTo` внутри сцены сохранены. Проверено на
  устройстве: первый проход — `cacheSpace` 0 → `VID-NET open` (Range) →
  данные легли в кэш; повторный — `readFromCache=9,9MB`, сетевых open'ов
  нет; кэш переживает закрытие Player Screen. Временные диагностика
  (`VID-CACHE`/`VID-NET`/on-screen оверлей) после проверки удалена;
  остались обычные logcat-логи `VID-LC` (включая `error.cause` в
  `VID-LC error`).

- **Android: видеодвижок переведён с MediaPlayer на Media3 ExoPlayer**
  (`PlayFragment.kt`). Причина: старый цикл create→prepare→seek→play→destroy
  на каждое действие давал неустранимые гонки — «UI показывает готово, а video
  player ещё не готов»; ранний Play терялся (start() в состоянии Preparing
  бросал IllegalStateException и проглатывался); async-seek гонялся со start()
  и падал. Теперь: ОДИН ExoPlayer на весь экран Player (release только в
  onDestroyView), сцены/позиции переключаются через
  `setMediaItem(url, startPos) + prepare()`; `STATE_READY` — честный сигнал
  «видео готово» (ExoPlayer рендерит кадр позиции даже в паузе — хак
  peek-render больше не нужен); ранний Play не теряется:
  - если Play нажат, пока видео готовится — старт откладывается (интент
    `pendingVideoPlay`), аудио+видео стартуют вместе с позиции выбранного
    юнита, UI честно показывает «Загрузка…»;
  - нормальный старт сцены — видео «догоняет» живую позицию аудио (join-seek
    на READY), рассинхрон на слабой сети исключён;
  - внутри-сценный unit-seek — мгновенный `seekTo` без переподготовки;
  - буфер-гейт «Загрузка…» срабатывает только на реальные underrun'ы после
    первого READY, а не на первичную загрузку;
  - скорость-лок аудио/видео переведён на `setPlaybackSpeed` (геттер —
    `playbackParameters.speed`; в media3 1.5.1 нет `getPlaybackSpeed()`).
  Аудио осталось на MediaPlayer (локальные файлы — работает стабильно).

### Fixed

- **Android: первый быстрый тап юнита в Navigator на холодном старте больше не
  теряется** (`PlaybackViewModel.kt`). Причина: `seekToPosition` при ещё
  неинициализированном плеере (книга восстанавливается — `GenVM.bookId` уже
  есть, а `PlaybackVM.preparePlayback` приходит только после загрузки обложки)
  обнулял `pendingExternalSeek` и ставил `missingIuPosition` → команда
  «открыть юнит» выбрасывалась, на Play-табе `clearMissingIu` стирала оверлей,
  и первый тап после установки давал «шторы → обложка → ничего», пока повторный
  тап того же юнита не срабатывал (к тому моменту плеер уже инициализирован).
  Фикс (вариант 1 — отложить, не выбрасывать): в ветке `bookId.isBlank()` seek
  остаётся в `pendingExternalSeek`; `executePendingSeek` при пустой очереди /
  пустом bookId НЕ потребляет команду и возвращается — следующая эмиссия
  состояния (`SCENE_READY` после `preparePlayback`/`ensureInitialized`)
  перезапускает её через `observeExternalNavigation`/`checkPendingExternalSeek`.
  Существующий механизм отложенного исполнения, `missingIuPosition` для
  реально отсутствующих сцен, пауза «позиционирован и ждёт Play» при внешнем
  seek и дизайн без искусственных задержек не менялись.
  Проверка: `compileDebugKotlin` ✓; цепочка прослежена для обоих путей
  (новый фрагмент: `checkPendingExternalSeek` → defer → `preparePlayback` →
  `observeExternalNavigation` → `executePendingSeek`; существующий фрагмент:
  `onHiddenChanged(false)` → defer → следующая эмиссия → execute).

- **Android: холодный старт + быстрый тап юнита + Старт больше не играет первый
  юнит вместо выбранного** (`PlaybackViewModel.kt`, `PlayFragment.kt`).
  Причина: отложенный seek исполнялся только через коллектор фрагмента на
  следующей эмиссии — если пользователь успевал нажать Старт на `SCENE_READY`
  (пока seek ещё отложен), `handlePlayButton` уходил в `playSceneQueue`
  (сцена 0, юнит 0), а затем отложенный seek исполнялся с `currentIndex=0`
  (отложенная ветка не ставила индекс сцены) и гонка двух `playNext`
  (сцена 0 + выбранная сцена) оставляла плеер на первой сцене — «первый юнит
  и Воспроизведение…, а само висит». Фикс:
  (1) `seekToPosition` во ВСЕХ ветках ставит `chunkId = sceneKey` —
  `executePendingSeek` выводит индекс сцены из `chunkId`, а не из
  `currentIndex` (web-паритет: web ищет сцену по chunkId); если chunkId задан,
  но сцены нет в очереди — честный оверлей «не найдено» вместо проигрывания
  неверной сцены;
  (2) `preparePlayback` синхронно исполняет отложенный seek сразу после
  наполнения очереди (как на web) — фаза `SCENE_READY` с отложенным seek
  больше не наблюдается, гонка со Стартом исключена в корне;
  (3) страховка: ветка кнопки Старт при `SCENE_READY` + `pendingExternalSeek`
  исполняет seek вместо `playSceneQueue`.
  Проверка: `compileDebugKotlin` ✓; цепочки прослежены — холодный старт,
  Старт до инициализации, Старт на SCENE_READY, обычный (не холодный) тап
  (chunkId → индекс совпадает с прежним `currentIndex`), EditFragment-навигация.

- **Android: при переключении юнитов из Navigator убран «последний кадр
  предыдущего юнита» — тройное промигивание ушло** (`PlayFragment.kt`,
  `stopAll(keepSurface)`). Причина: при внешнем unit-seek
  `stopAll(keepSurface=true)` держал SurfaceView VISIBLE с последним кадром
  старого видео (чтобы новый кадр менялся без чёрной вспышки), а `resultImage`
  делал INVISIBLE — во время загрузки новой сцены старый видео-кадр оказывался
  сверху и висел «на секунду» (первый шаг тройного промигивания: старый кадр →
  сториборд нового юнита → первый кадр нового видео). Фикс: поверхность
  остаётся ЖИВОЙ (не уничтожается — иначе re-attach и чёрная вспышка до
  первого кадра), но сразу накрывается сторибордом предыдущего юнита
  (уважая выключенный слой картинки; фолбэк — обложка/шторы), затем
  `handleChunk` подставляет картинку ВЫБРАННОГО юнита, и видео раскрывается на
  первом отрисованном кадре как обычно. Визуальный lifecycle: сториборд
  (текущий) → сториборд выбранного юнита → видео — без старого видео-кадра.
  UI-оверлеи (previewOverlay/subtitle/fullscreen) подняты над слоями, как в
  `updateLayers`. Web не затронут: там элемент очищается от src в stopAll и
  гейт `videoHasFrame` уже держит сториборд до первого кадра.
  Проверка: `compileDebugKotlin` ✓; цепочка прослежена: тап → stopAll
  (сториборд поверх поверхности) → DOWNLOADING (сториборд виден) → handleChunk
  (картинка нового юнита) → READY/первый кадр → видео; слой картинки off →
  обложка; нет обложки → шторы; missing-IU → обложка.

- **Web Player: тот же фикс потерянного первого тапа на холодном старте
  (`frontends/app/src/state/playbackStore.ts`).** Аудит показал: web имеет ту же
  схему сброса команды — `seekToPosition` при пустом `bookId` ставил
  `missingIuPosition` и обнулял `pendingExternalSeek`, а `preparePlayback`
  в конце безусловно делал `pendingExternalSeek.value = null` (даже если бы
  команда сохранилась — инициализация её бы стёрла). Окно гонки на вебе уже,
  чем на Android (в `restoreBookSession` нет загрузки обложки перед эмиссией
  `playbackPrepared` — только один `getJson(/book/…)`), но триггер тот же:
  быстрый тап юнита после свежей загрузки страницы до инициализации плеера
  терялся (повторный тап работал). Фикс — вариант 1: (1) ветка `!bId` в
  `seekToPosition` сохраняет команду в `pendingExternalSeek` (chunkId = sceneKey)
  вместо сброса; (2) `executePendingSeek` при пустой очереди/пустом bookId
  НЕ потребляет команду и возвращается; (3) `preparePlayback` после наполнения
  очереди сам исполняет отложенный seek (если целевая сцена есть в очереди),
  иначе обнуляет его (stale-seek от другой книги не запускает новую книгу
  через `playSceneQueue`). Плюс: web-специфика — нет коллектора uiState как на
  Android, поэтому триггер исполнения встроен в `preparePlayback` (единая точка
  инициализации, покрывает и `ensureInitialized`).
  Проверки: `tsc --noEmit` + `vite build` OK.

- **Android: после внешнего unit-seek больше не промигивает картинка первого
  юнита** (`PlayFragment.kt`). Причина — «чужой» `SharedPositionManager.navigateTo`
  warmup'а восстановления сессии / завершения генерации (GenerateViewModel
  ставит позицию на ПЕРВУЮ сцену, юнит 0, без игнорирования контекста):
  (1) `observeManualUnitChange` реагировал на любое изменение позиции и
  показывал `ius[pos.unitIndex]` ТОЛЬКО по индексу, без проверки сцены —
  warmup'овый `navigateTo(0)` давал одно-кадровую вспышку `ius[0]` текущей
  сцены поверх играющего видео (видео при этом не трогалось и продолжало
  играть выбранный юнит); (2) `handleChunk` читал seek-цель из
  `SharedPositionManager.current.value.unitIndex` — если warmup попадал в окно
  DOWNLOADING, цель сбрасывалась на 0 и видео начало бы играть с начала.
  Фикс: `handleChunk` использует авторитетный `playbackViewModel.currentUnitIndex`
  (ставится `executePendingSeek`/`playNext`, внешние navigateTo его не трогают;
  web-паритет — web читает свой `currentUnitIndex`, не позицию);
  `observeManualUnitChange` игнорирует позиции вне загруженной сцены
  (сверка chapterId/sceneId) — легитимные внутри-сценные смены проходят как
  раньше. Проверка: `compileDebugKotlin` ✓.

- **Web Player: паритет поведения с Android — silent-сцены продвигаются на
  следующую сцену, silent-циклинг возобновляется после паузы, видео без
  чёрного старта** (`frontends/app/src/state/playbackStore.ts`):
  - **Silent-сцены (без аудио) больше не циклируют картинки вечно**: после
    последнего юнита сцена продвигается на следующую (Android parity —
    `PlayFragment.startSilentIuCycling` вызывает `onAudioCompleted` после
    последнего юнита; web циклил `(i+1) % len` бесконечно). Раньше сцена с
    упавшей загрузкой аудио навсегда застревала на картинках и никогда не
    доходила до следующей сцены.
  - **Silent-циклинг возобновляется после паузы/возврата с другой вкладки**:
    `resumePlayback` теперь стартует `startSilentIuCycling` для сцен без аудио
    (Android parity); раньше `startIuCycling` (требует аудио-плеер) ничего не
    делал и картинки после resume оставались статичными.
  - **Видео не рисует чёрный прямоугольник поверх сториборда до первого
    кадра**: новый флаг `videoHasFrame` (аналог Android `videoReadyToShow`) —
    `<video>` видим только после `loadeddata` (первый кадр декодирован);
    сбрасывается при назначении нового src (новая сцена / re-mount элемента)
    и в stopAll/detach; при same-scene seek и переключении слоёв уже видимый
    кадр не пропадает. Раньше элемент показывался сразу после `src=` и
    красился чёрным, пока декодировался первый кадр (на медленной сети — весь
    период «Загрузка…»).
  - Проверки: web `tsc --noEmit` + `vite build` OK.

- **Android: аудит ExoPlayer — three fixes** (audit-driven).
  1. **Same-scene seek в позицию 0** (`PlayFragment.kt`): guard
  `if (startPosMs > 0)` исключал 0 — навигация на ПЕРВЫЙ юнит той же сцены
  (в т.ч. последний→первый) не вызывала `seekTo(0)`, и плеер оставался на
  старой позиции. Теперь 0 — валидная seek-цель, `seekTo` вызывается всегда.
  2. **Версионированный cache key видео** (backend + Android): проверка
  показала, что `build_id = build_<bookId>` immutable на книгу, а регенерация
  заменяет видео **на месте** (тот же URL, новые байты) — SimpleCache без
  ревалидации отдавал бы stale-видео после регенерации. Бэкенд теперь отдаёт
  `video_version` (mtime видео-файла, тот же источник, что ETag) в
  `/scene/.../status`; Android пробрасывает его (`SceneStatusResponse` →
  `PreloadedScene` → `emitScene` → `currentVideoVersion`) и добавляет в URL
  видео как `?v=…` — cache key меняется ровно когда меняется контент, старые
  диапазоны уходят по LRU, весь кэш не уничтожается. При 0/legacy бэкенде
  URL без `?v=` (прежнее поведение).
  3. **Показ видео после возврата — по штатному `onRenderedFirstFrame`**
  (`PlayFragment.kt`): вместо слепой фиксированной задержки 150 мс видео
  поднимается в момент, когда кадр реально отрисован на пересозданной
  поверхности (`pendingRevealGen` + gen-guard); 150 мс остаётся только
  страховкой для источников без callback'а (audio-only/края).
  Архитектура кэша/плеера (SimpleCache + CacheDataSource +
  ProgressiveMediaSource + MergingMediaSource + один ExoPlayer) и поведение
  слоя video OFF не менялись.

- **Android: переходы между сценами + сцены без видео** (`PlayFragment.kt`,
  `PlaybackViewModel.kt`). (1) Флаг `video_ready` из бэкенда больше не
  теряется: `emitScene` пробрасывает `hasVideo`, и `handleChunk` строит
  источник с учётом реального наличия видео-файла сцены. Сцена без видео
  играет **аудио-только источником** (ExoPlayer нативно играет аудио без
  видео-дорожки — без merge с мёртвым URL и без ожидания 404); раньше
  несуществующий видео-URL ронял весь `MergingMediaSource` (включая аудио) —
  сцена «не работала» и ломала переход на следующую. (2) Страховка в
  `onPlayerError`: если видео-дорожка всё же ошиблась (флаг устарел / файл
  пропал) — фолбэк на аудио-только источник, сцена продолжает играть.
  (3) Silent-сцены (без аудио) после последнего юнита продвигаются на
  следующую сцену (раньше циклировали картинки вечно). (4) Watchdog
  перехода: если `STATE_ENDED` не пришёл (нюансы merged-длительности),
  iuCycling продвигает сцену сам; `advancePending` защищает от двойного
  срабатывания (STATE_ENDED + watchdog).

- **Android: весь сценарий одной сцены играет ОДНИМ плеером (Media3
  ExoPlayer + `MergingMediaSource`)** (`PlayFragment.kt`). Исследование
  (ExoPlayer docs: "two tracks synchronized using the same internal clock")
  показало: два независимых плеера (аудио MediaPlayer + видео ExoPlayer) —
  антипаттерн; у них разные clock'и, а у video-only ExoPlayer clock ведётся
  рендером кадров и замирает при пересоздании поверхности (Навигатор↔Плеер)
  — отсюда «жуткие тормоза», рассинхрон и никогда не срабатывавший ручной
  буфер-гейт. Теперь локальное аудио-файл сцены и сетевой видео-URL
  мержатся в ОДИН ExoPlayer-источник (`MergingMediaSource`): единый clock →
  дрейф/рассинхрон невозможны; `STATE_BUFFERING` паузит ОБЕ дорожки самим
  плеером (аудио физически не может убежать вперёд) — «Загрузка…» стала
  нативной, ручной гейт, speed-sync, join и deferred-play удалены (−371
  строка нетто). Seek по юнитам — `seekTo` обеих дорожек сразу (same-scene —
  без пересборки источника); слой video OFF = аудио-только источник (ноль
  видео-трафика). Переходы между сценами: `STATE_ENDED` → `playNext()`
  (аудио следующей сцены уже прекэшировано в ViewModel — граница короткая;
  цена — отказ от gapless-цепочки MediaPlayer ради отсутствия дрейфа).

- **Android: видеослой гарантированно убирается на сценах без видео**
  (`PlayFragment.kt`). Раньше при переходе с видеосцены на сцену без видео
  (аудио-только источник) `STATE_READY` всё равно срабатывал и поднимал
  surface с последним кадром предыдущего видео поверх сториборда — экран
  «залипал» на последнем кадре (toggle не помогал: `videoReadyToShow` оставался
  true), а через Navigator поверх сториборда был чёрный экран. Теперь
  `updateLayers` различает источники БЕЗ видео-дорожки (`hasVideoTrack` =
  плеер есть && `currentPlayerHasVideo`): для аудио-только источника surface
  скрывается ЦЕЛИКОМ (`INVISIBLE`, `videoSurfaceAlive=false`) — последний кадр
  не висит, сториборд виден; `targetScene` не воскрешает surface для
  аудио-только источника; listener ставит `videoReadyToShow` только при
  наличии видео-дорожки. Работает одинаково для автоматического перехода и
  навигации через Navigator; следующая видеосцена пересоздаёт surface
  штатно (ExoPlayer re-attach на surfaceCreated).

- **Android: видео больше не «якорится» к старту юнита после unit-seek**
  (`PlayFragment.kt`). `pendingVideoTargetMs` (цель unit-навигации) не
  потреблялся в same-item ветке `playVideoFromUrl` (seek по той же сцене):
  цель применялась через `seekTo`, но флаг оставался установленным. Из-за
  этого `syncVideoFrame()` (возврат на экран Player) и `resumePlayback()`
  каждый раз тянули видео НАЗАД к старту юнита, пока аудио оставалось на
  живой позиции → после возврата из Навигатора видео застревало на секунды
  позади аудио (тормоза + рассинхрон, буфер-гейт не срабатывал — данные-то
  были в буфере). Теперь цель потребляется сразу после `seekTo` в same-item
  ветке; в new-item ветке (prepare) цель сохраняется — на ней держатся
  детект отложенного Play и guard `syncVideoFrame`. Возврат теперь
  синхронизирует видео по фактической позиции аудио: мягкое продолжение
  без рассинхрона.

- **Android: автопауза при уходе с экрана Player срабатывает в любом активном
  состоянии** (`PlayFragment.kt`). Раньше гейт был `phase == PLAYING` — фазы
  BUFFERING («Загрузка…», отложенный Play) и silent-сцены выпадали из
  автопаузы: плеер мог продолжить играть на скрытом экране (audio слышно на
  вкладке Навигатор — self-heal буфер-гейта/отложенного Play на STATE_READY),
  а по возвращении рассинхрон `isPaused`/`phase` ломал кнопку Старт/Пауза.
  Теперь `autoPauseForBackground()` (вызывается из `onHiddenChanged(true)` и
  `onPause`) паузит аудио+видео при PLAYING **и** BUFFERING и корректно
  записывает паузу (включая silent-сцены); `STATE_READY` при скрытом экране
  буферизует видео, но не стартует воспроизведение (`isHidden`-guard) — на
  возврате кнопка честно показывает Play и один тап возобновляет с нужной
  позиции. Silent-сцены после resume снова циклируют картинки по таймеру
  (`startSilentIuCycling`).

- **Android: стабильное возвращение к воспроизведению после ухода с экрана
  Player** (`PlayFragment.kt`). При переключении на другой таб (hide) или уходе
  приложения в фон SurfaceView уничтожается, а при возврате ExoPlayer
  пере-рендерит кадр на новую поверхность асинхронно — при этом
  `videoReadyToShow` оставался `true`, и `updateLayers()` поднимал поверхность
  раньше, чем кадр появился → чёрная вспышка / «видео не вернулось». Теперь на
  возврате (`onHiddenChanged(false)` и `onResume`) сториборд удерживается
  сверху (`revealVideoAfterReturn`, 150 мс) до пере-рендера, а затем видео
  плавно возвращается; таймер generation-guarded — новая сцена/seek отменяет
  отложенный показ. `syncVideoFrame()` больше не пытается синхронизировать
  IDLE-плеер без медиа.

- **Android: видео больше не «падает» при быстром взаимодействии**
  (`PlayFragment.kt`). Три причины «плеер умирает → остаётся только слой
  картинок»: (1) гонка пересоздания — поздний `onError`/`onInfo` от `release()`
  старого MediaPlayer срабатывал против НОВОГО плеера и убивал его; добавлен
  `videoPlayerGeneration`-guard (события от освобождённых плееров игнорируются);
  (2) `updateLayers` прятал SurfaceView в асинхронном окне доставки видео →
  поверхность уничтожалась на каждом seek/смене сцены (чёрный экран +
  server-died); поверхность, хоть раз отрендерившая видео, теперь живёт
  постоянно (`videoSurfaceAlive`) и лишь прикрывается сторибордом;
  (3) переключение слоя video ON пересоздавало плеер даже когда он жив — теперь
  только `updateLayers` (мгновенный возврат без чёрного рестарта).

- **Android: видео при seek/подготовке стартует без чёрного экрана** —
  `videoReadyToShow`: сториборд (кадр юнита) остаётся сверху, пока видео не
  отрисовало первый кадр, затем поверхность поднимается наверх. Быстрый тап во
  время подготовки больше не роняет плеер: start/pause аудио обёрнуты
  `runCatching` (IllegalStateException на освобождённом плеере).

### Added

- **Android: буфер-гейт (паритет web)** — при нехватке данных видео на слабой
  сети весь плеер паузится в «Загрузка…» вместо рассинхрона
  (`PlayFragment.kt`, `PlaybackViewModel.kt`, `GenerateViewModel.kt`):
  `MediaPlayer.setOnInfoListener` → `MEDIA_INFO_BUFFERING_START` паузит аудио и
  ставит `PlayerPhase.BUFFERING` (статус/прогресс «Загрузка…», кнопка — пауза);
  `MEDIA_INFO_BUFFERING_END` ре-синхронизирует видео по аудио (SEEK_CLOSEST при
  дрейфе > 500 мс) и продолжает воспроизведение. Ошибка стрима во время буфера
  разблокирует плеер и уходит на сториборд.

- **Экспорт: фолбэк на playback-файлы** (`export-routes.cjs`, `video-merge.js`) —
  если у сцены нет исходников `_gN.mp4` (prebuilt/demo-книги), экспорт собирает
  сцену из merged playback-файла вместо 404 (качество playback-профиля, но
  лучше, чем отсутствие экспорта).

- **Кап битрейта источников при приёме (ingest)** (`runtime-config.js`,
  `video-orchestrator.js`, `video-merge.js`) — нода SaveVideo в ComfyUI не имеет
  параметров битрейта (проверено по документации), поэтому сырые клипы приходят
  по 4–6+ Мбит/с. `SOURCE_VIDEO_BITRATE_KBPS=3500` капит каждый `_gN.mp4` ОДИН
  раз при приёме (идемпотентно): хранение и вход merge-энкода стартуют с
  разумного битрейта, экспорт остаётся near-transparent (PSNR ~39,8 дБ).
  `reencode-playback.js --sources` применил кап к существующим данным
  (g1: 6,3→3,5; g5: 3,8→3,5 Мбит/с; остальные уже ≤3,5). 0 — отключить.

### Fixed

- **Playback-профиль видео (Source/Playback/Export)** — Player получает лёгкую
  производную (~2 Мбит/с), экспорт остаётся в master-качестве
  (`backend/src/config/runtime-config.js`, `backend/src/video/video-merge.js`,
  `backend/src/routes/book/export-routes.cjs`, `backend/scripts/reencode-playback.js`):
  - **Причина:** битрейт merged-файла 5,47 Мбит/с (ре-энкод CRF 18 раздувал 27,7 МБ
    источников до 43,6 МБ) превышал фактическую скорость мобильной сети (~4,3 Мбит/с)
    → постоянная буферизация; YouTube 720p играл, т.к. его битрейт ниже и есть ABR.
    Эксперимент на устройстве подтвердил: 2 Мбит/с играет непрерывно.
  - **`PLAYBACK_VIDEO_BITRATE_KBPS`** (по умолчанию 2000; 0 — откат к CRF 18):
    ре-энкод в `forceKeyframesAtUnitBoundaries` и single-group merge теперь капит
    битрейт (VBV `-b:v/-maxrate/-bufsize`), сохраняя faststart и unit-boundary
    keyframes (проверено PTS: 7.500≤7.512, 22.542≤22.560, 34.042≤34.056, 54.417≤54.456).
  - **Экспорт строится из источников** `_gN.mp4` (concat -c copy, master ~3,45 Мбит/с)
    вместо playback-файлов — финальное качество не деградирует.
  - **`reencode-playback.js`** — батч для существующих книг (идемпотентный,
    keyframes из `{prefix}.chunk-durations.json`); применён к текущим данным:
    merged-файл сцены 43,6 МБ → 16,0 МБ / 2,0 Мбит/с, moov@0%, 206/Range работает.
  - Хранилище на сцену: sources (27,7 МБ) + playback (16 МБ) ≈ 44 МБ вместо 71 МБ.

### Fixed

- **Player (web): видео-буфер-гейт — при слабом интернете плеер не уходит в
  рассинхрон, а останавливается в статус «Загрузка…» и сам возобновляется**
  (`frontends/app/src/state/playbackStore.ts`, `frontends/app/src/pages/PlayPage.tsx`):
  - аудио — локальный blob (не тормозит), видео — сетевой стрим; раньше при нехватке
    данных видео замирало, а аудио продолжало играть (рассинхрон).
  - теперь `waiting` видео (дебаунс 300 мс — быстрый Range-fetch после unit-seek не
    мигает статусом) → пауза всего плеера + статус/прогресс «Загрузка…»;
    возобновление, когда буфер впереди ≥ 3 с, с ре-выравниванием видео по аудио;
    гейт держится паузой самого `<video>` (браузер докачивает, но не играет раньше нас).
  - гейтится и первичная загрузка: если первые байты идут медленно, плеер показывает
    «Загрузка…» вместо «аудио играет, видео присоединяется позже/в рассинхроне».
  - тап по кнопке во время «Загрузка…» — обычная пауза (прерывает ожидание).
  - **анти-дёргание:** фиксированный порог возобновления 3 с давал на слабой сети
    быстрые циклы «пауза→старт→пауза» (буфер не успевал накопиться за время
    воспроизведения). Теперь порог адаптивный: базовый 6 с, при повторном underrun
    в течение 10 с после resume эскалируется ×1.5 (кап 20 с) — паузы становятся
    реже и длиннее (как YouTube), здоровый прогон возвращает порог к базовому;
    на новой сцене/стопе порог сбрасывается. Замер буфера исправлен: учитывается
    только непрерывный диапазон от currentTime (после seek'ов buffered может быть
    фрагментирован — прежний замер по концу последнего диапазона переоценивал
    доступное впереди и вызывал мгновенный стад после resume).

### Fixed

- **Player: выбор юнита в Navigator надёжно позиционирует цельный scene-video на таймстемп юнита; переключение слоёв video/storyboard больше не ломает видео; этап завершён, временный debug удалён**
  (`docs/05-frontend/PLAYER_SEEK_ENGINEERING.md`,
  `frontends/android/app/src/main/java/com/example/animastor/ui/PlayFragment.kt`,
  `frontends/android/app/src/main/java/com/example/animastor/ui/PlaybackViewModel.kt`,
  `frontends/android/app/src/main/java/com/example/animastor/repository/Repository.kt`,
  `frontends/android/app/src/main/java/com/example/animastor/repository/BackendApi.kt`,
  `frontends/app/src/state/playbackStore.ts`,
  `backend/src/video/video-merge.js`,
  `backend/src/video/video-timeline.js`):
  - **Архитектура:** сцена играется двумя независимыми элементами (аудио + цельный
    видеофайл сцены); канонический таймлайн — аудио (`start_ms`); видео выровнено по
    нему на merge (`alignGroupClips` + `forceKeyframesAtUnitBoundaries`).
  - **Исправлено (Android):** explicit unit-target включая 0; `SEEK_CLOSEST` для
    точных mid-unit позиций; poll-в-паузе + peek-render вместо гонки seekTo↔start();
    переключение слоёв через z-order (поверхность никогда не скрывается — скрытие
    убивает MediaPlayer); keepSurface при unit-seek (старый кадр держится, новый
    приходит без флэша); speed-lock через `setPlaybackParams` (дрейф ~0.7% часов
    двух плееров ограничен без прыжков).
  - **Исправлено (web):** unit-target (включая 0) на load/resume; навигация внутри
    сцены не перезагружает видео-элемент (ключ сцены) — без чёрного промежутка.
  - **Отклонено:** переиспользование плеера на Android при навигации (seek на живом
    плеере в паузе мигает поверхностью на устройстве) — возвращено к rebuild+keepSurface.
  - **Диагностика:** SEEK_REQUEST/SEEK_RESULT/SEEK_TRACE/FRAME_CAPTURE/LOCK_CHECK
    через временный `POST /api/v1/debug/video-seek` (JSONL + кадры, флаг
    VIDEO_SEEK_DEBUG) — полностью удалено, методика зафиксирована в документации.
  - Проверки: Android `compileDebugKotlin` OK; backend mocha-сьют зелёный; web
    `tsc --noEmit` + `vite build` OK; дерево чистое, временные артефакты удалены.

### Changed

- **Подгрузка контента Player: видео больше не скачивается в составе бандла сцены и
  не прелоадится наперёд; выключенный слой видео = ноль трафика на видео**
  (исследование: `docs/05-frontend/VIDEO_LOADING_RESEARCH.md`;
  `frontends/app/src/state/playbackStore.ts`,
  `frontends/android/app/src/main/java/com/example/animastor/ui/PlaybackViewModel.kt`,
  `frontends/android/app/src/main/java/com/example/animastor/ui/PlayFragment.kt`):
  - **Причина:** оба клиента скачивали весь цельный MP4 сцены (~43 МБ) до создания
    плеера (web: fetch→Blob→objectURL; Android: `body.bytes()`→temp file), плюс
    `preloadAhead(3)` качал полные видео 3 сцен (~150 МБ), плюс видео качалось даже
    при выключенном слое — тесты за день сжигали гигабайты трафика.
  - **Web:** `PreloadedScene` больше не несёт видео (`videoReady` из status вместо
    blob); `fetchSceneData` отдаёт аудио+IU, дедупликация in-flight загрузок одной
    сцены (`inflightAssets`) с per-call object URLs; видео подключается on-demand
    через `ensureSceneVideo` (Cache API → network) только когда сцена реально
    играет со включённым видео-слоем; re-enable слоя докачивает и синхронизирует
    видео; unit-навигация внутри сцены по-прежнему просто сикает прикреплённый
    элемент (`seekAttachedVideo`).
  - **Android:** видео убрано из `fetchSceneData`; on-demand через
    `ensureSceneVideo` → `videoDelivery` (Channel) → фрагмент `observeVideoDelivery`
    прикрепляет байты (`playVideoOverlay`); выключенный слой = fetch не запускается;
    re-enable слоя запрашивает видео с синхронизацией по аудио; `executePendingSeek`
    больше не прелоадит текущую сцену дважды.
  - **Итог:** прелоад 3 сцен ≈ 18 МБ вместо ~150 МБ; при выключенном видео-слое
    экономия ~43 МБ/сцену; тап юнита не удваивает загрузку текущей сцены. Прогрессив-
    ный стриминг (варианты B/C из отчёта) — отдельный этап.
  - Проверки: web `tsc --noEmit` + `vite build` OK; Android `compileDebugKotlin` OK.

- **Backend: moov-атом в начало всех MP4, которые отдаются плеерам/экспорту
  (`-movflags +faststart`)**
  (`backend/src/video/video-merge.js`):
  - Проверено на реальном файле (43.6 МБ): moov перемещается с 100.0% на 0.0%
    файла, размер не меняется (`-c copy`, без ре-энкода).
  - `concatVideos` (склейка групп сцены и книг), `forceKeyframesAtUnitBoundaries`
    (полный re-энкод — флаг почти бесплатен), single-group путь в
    `mergeSceneVideoGroups` (вместо копии — faststart-remux, с фолбэком на копию),
    `muxVideoAudio` (экспорт book.mp4).
  - Без этого даже прогрессивный стриминг по прямому URL не мог бы стартовать:
    moov в конце файла заставлял качать весь файл до первого кадра/seek.
  - Проверки: полный backend mocha-сьют 1141 passing; syntax-smoke OK.

- **Web Player: видео стримится прогрессивно по прямому URL с Range вместо
  скачивания целиком в Blob** (вариант B из `docs/05-frontend/VIDEO_LOADING_RESEARCH.md`,
  `frontends/app/src/state/playbackStore.ts`, `frontends/app/src/api/client.ts`):
  - `ensureSceneVideo` больше не качает MP4 через fetch→Blob→objectURL: `<video>`
    получает прямой URL `/api/v1/scene/.../video?build_id=`, браузер сам делает
    progressive download (moov + первые выборки → первый кадр за ~1 с) и Range
    запросы для seek (backend отвечает 206, файлы faststart).
  - Блоб-кэш видео (Cache API) не используется; аудио и IU-картинки по-прежнему
    в бандле сцены с кэшированием.
  - `onVideoError` → сброс src: при 404/сетевой ошибке стрима показывается
    сториборд вместо чёрного элемента.
  - Проверка end-to-end на реальном файле: `206 Partial Content`,
    `Accept-Ranges: bytes`, `Content-Range: bytes 0-1023/43626301`, в первых
    байтах ответа `ftyp` → `moov` (moov в начале).
  - Существующие 6 MP4 в `data/output` переобработаны батч-ремuxом
    `-c copy -movflags +faststart` (все `moov@front`, временных файлов нет).
  - Проверки: web `tsc --noEmit` + `vite build` OK.

- **Android Player: видео стримится по прямому HTTP URL вместо скачивания целиком
  в файл** (вариант C из `docs/05-frontend/VIDEO_LOADING_RESEARCH.md`,
  `frontends/android/.../ui/PlaybackViewModel.kt`, `ui/PlayFragment.kt`):
  - `ensureSceneVideo` больше не качает байты через `Repository.getSceneVideo`:
    по каналу доставляется прямой URL `{BASE_URL}api/v1/scene/.../video?build_id=`,
    `MediaPlayer.setDataSource(url)` + `prepareAsync()` делают прогрессивный
    download (moov + первые выборки → первый кадр быстро; seek через Range/206
    бэкенда — файлы faststart).
  - Убран весь файловый путь: `currentVideoFile`/`cacheVideoFile`/temp-файлы
    `video-*.mp4` — видео не пишется на диск; ошибка стрима (404/сеть) →
    фолбэк на сториборд (release + null + updateLayers) вместо чёрной поверхности.
  - Весь seek-инжиниринг (explicit unit-target, SEEK_CLOSEST, poll-в-паузе,
    peek-render, speed-lock, z-order слоёв) сохранён — поменялся только источник.
  - Проверки: Android `compileDebugKotlin` OK.

- **Backend: HTTP-кэш для медиа (ETag/Last-Modified + 304 + If-Range) в
  `streamFileWithRange`** (`backend/src/routes/generation-routes.cjs`,
  `backend/tests/scene-audio-range.test.js`):
  - Ответы аудио/видео отдают `ETag` (size+mtime), `Last-Modified` и
    `Cache-Control: public, max-age=0, must-revalidate` — браузерный media-кэш
    обслуживает повторные просмотры сцены и докачивает только недостающие
    диапазоны вместо повторной загрузки 20-43 МБ.
  - `If-None-Match`/`If-Modified-Since` → 304 (без тела); `If-Range` совпал →
    206 (продолжение буферизованных диапазонов); `If-Range` не совпал → полный
    200. `immutable` сознательно НЕ используется: backend регенерирует файлы
    на месте (тот же build_id/URL), поэтому контент обязан ревалидироваться.
  - Проверено живьём: 304 / 206 / 200-full на реальном 43.6 МБ файле; полный
    backend mocha-сьют 1146 passing (добавлено 5 тестов кэш-поведения).

---

## [Unreleased] — 2026-08-14

### Fixed

- **Прогресс генерации изображений падал с «4/5» вместо перехода в «5/5 → 100%»: задача с несколькими target'ами создавала строки прогресса с одним task_id, и общий per-task таймстамп завершения сбрасывал финальную зелёную строку**
  (`backend/src/routes/book/generation-routes.cjs`,
  `backend/tests/generation-routes.test.js`,
  `frontends/app/src/state/generateStore.ts`,
  `frontends/app/src/pages/GeneratePage.tsx`,
  `frontends/android/app/src/main/java/com/example/animastor/ui/GenerateViewModel.kt`):
  - **Проблема (книга `import_1786345731767_1786345734345`, сцена `sc-45d38693`, 5 IU):**
    при генерации изображений по скоупу (current_scene и т.п.) роут `/regenerate`
    молча подмешивал ОБЛОЖКУ как второй target той же задачи (обход scope-фильтра)
    → progress-panel отдавал ДВЕ строки с одним `task_id` (обложка 1/1 + сцена 5/5).
    Фронт (`computeProgressRows`) хранил монотонный floor и таймстамп завершения
    ПО `task_id`, а не по строке: когда быстрая строка обложки завершалась, её
    `completedAt` записывался под общий ключ, и 10-секундное окно показа done-строк
    мгновенно «съедало» ещё работающую строку сцены в момент её перехода в 5/5 —
    финальный зелёный «5/5 → 100%» не отрисовывался вовсе, панель финализировалась
    (generationCompleted, SUCCESS, скрытие) при фактически успешной генерации, а
    общий floor «протекал» между строками («4/1» и т.п.).
  - **Фикс 1 (backend):** обложка добавляется в dirty-сцены только для скоупа
    `whole_book`; scoped-генерация больше не тащит обложку вторым target'ом.
  - **Фикс 2 (frontend web + Android, паритет):** floor/`completedAt`/frozen-elapsed
    ключуются по СТРОКЕ (`task_id:type:chapter:scene`), а не по task_id — каждая
    строка multi-target задачи живёт своим окном: зелёное «5/5 → 100%» гарантированно
    показывается свои 10 секунд, прежде чем панель финализируется; готовые старые
    строки-соседи не могут откатить/погасить более новое состояние.
  - **Фикс 3 (web):** уникальные React-ключи строк (две строки с одним task_id больше
    не конфликтуют при реконсиляции).
  - Проверки: полный mocha-сьют (1134 passing, +3 обновлённых/новых теста на cover-scope);
    web `tsc --noEmit` + `vite build` OK; Android `compileDebugKotlin` OK; симуляция
    точного сценария «обложка + сцена с одним task_id» — старое поведение воспроизводит
    баг (финализация на 5/5 без зелёной строки, «2/1»), новое — зелёное «5/5 DONE»
    видимо 10 с до финализации.

---

## [Unreleased] — 2026-08-13

### Added

- **Синхронизация аудио/видео: raw audio chunks = источник истины для таймингов**
  (`docs/02-orchestration/AUDIO_VIDEO_SYNC.md`):
  - `segments.js`: каждый TTS-сегмент (= чанк) знает свой `unit_id`
    (dialogue — напрямую, narration — `assignNarrationUnitIds` по позиции в тексте);
  - `generation.js` + `redis-helpers.cjs`: `unit_id` пробрасывается в Redis-ключ
    `animastor:chunk:*` (в т.ч. при приёме чанка — баг `saveChunk`, стиравший
    `unit_id`, исправлен);
  - `pipeline.js` (`trackChunkDurations`): замер `raw/tail` длительностей каждого
    чанка перед merge → `<scene>.chunk-durations.json` (флаг `TRACK_CHUNK_DURATIONS`);
  - `scene-callbacks.js` (IU-RECALC): вместо пропорционального сплита —
    кумулятивные фактические границы юнитов (последний чанк по tail);
  - Проверено на `sc-45d38693`: Σ таймингов = 63.720 с = merged-файл (Δ = 0.000);
    отклонения границ юнитов в видео упали с ±0.28…0.77 с до ±0.00…0.23 с.

- **LTX-группировка видеочанков: DP-минимизация «налога» выравнивания 8n+1**
  (`video-workflows.js` `selectWorkflowGroups`):
  - жадный сплит заменён на DP, минимизирующий суммарное округление кадров
    (≤ 4 юнита/группа, ≤ 30 с/группа, мягкий штраф > 20 с);
  - на реальной сцене налог снижен с +12 до +3 кадров (0.50 с → 0.125 с);
  - 4 новых теста в `tests/video-workflows.test.js`.

### Fixed

- **Circuit breaker: авто-восстановление после таймаута (баг «вечный OPEN»)**
  (`backend/src/runtime/circuit-breaker.js`, `dispatch-engine.js`):
  - `tryRecover` существовал, но **нигде не вызывался** — после 5 фейлов circuit
    навсегда оставался OPEN (видео/аудио заблокированы до ручного сброса Redis);
  - добавлен `checkDispatchWithRecovery`: OPEN + прошедший `recoveryTimeoutMs` →
    HALF_OPEN + тестовый диспатч (ограничен `halfOpenMaxRequests`);
  - `recordSuccess` в HALF_OPEN теперь **закрывает** circuit (heal),
    `recordFailure` в HALF_OPEN — немедленно открывает заново;
  - `forceOpen` (аварийный стоп) ставит timestamp, чтобы cooldown соблюдался;
  - 7 новых тестов в `tests/circuit-breaker-recovery.test.js`.

---

## [Unreleased] — 2026-08-12

### Added

- **Доменная архитектура: приложение → `app.animastor.in`, сайт `animastor.in` — публичный**
  (`proxy/conf/default.conf`, `docker-compose.yml`):
  - `app.animastor.in` — единое responsive-приложение (MobileShell/DesktopShell),
    весь frontend закрыт существующим Nginx Basic Auth (тот же `.htpasswd`);
    единственный публичный роут — `app.animastor.in/library` (alias на публичную
    Library сайта, точный `location = /library` без SPA-fallback — исключение не
    открывает приложение).
  - `animastor.in` — публичный сайт (landing, Library, net-disk) **без** Basic Auth.
  - `m.animastor.in` — legacy compatibility-редирект (301) на `app.animastor.in`
    с сохранением пути.
  - Frontend: `LibraryPage` использует относительный `/library` (без hardcoded
    hostname); Android `BASE_URL`/Library → `app.animastor.in`; тестеры
    (`mobile-web-tester`, `desktop-web-tester`) по умолчанию на `app.animastor.in`.
  - Проверки: `nginx -t`, docker-compose re-create nginx, curl-сценарии
    (public website 200, app 401, app/library 200, m → 301).

- **SSL: сертификат расширен на `app.animastor.in` (certbot --expand, webroot)** —
  SANs теперь: `animastor.in, app.animastor.in, m.animastor.in, www.animastor.in`
  (истекает 2026-11-10), TLS-валидация `https://app.animastor.in` проходит без
  ошибок (`ssl_verify_result 0`). Бонус: починен устаревший webroot-маппинг в
  `/etc/letsencrypt/renewal/animastor.in.conf` (`frontends/main` → `frontends/website`,
  оставшийся после переименования каталогов) — без этого авто-продление падало бы.
  → **Решение:** `m.animastor.in` выведен из эксплуатации (см. «Removed» ниже),
  сертификат перевыпущен на 3 SANs, продление проверено `--dry-run` — success.
  - **SSL:** сертификат расширен на `app.animastor.in` (см. `docs/CHANGELOG.md`,
    2026-08-12). Кавеат: для авто-продления нужна A-запись `m.animastor.in`
    (LE валидирует все SANs).

- **Семантическое переименование каталогов: `frontends/{main,mobile,frontend}` → `frontends/{website,app,android}`**
  - `frontends/main` → `frontends/website` (публичный сайт);
    `frontends/mobile` → `frontends/app` (responsive веб-приложение);
    `frontend` → `frontends/android` (Android-приложение).
  - Обновлены: `docker-compose.yml` (volume-маунты nginx), `mobile-web-rebuild.sh`,
    `apk-build.sh`, `tools/*/gradlew` (`frontends/android/gradle-8.12`),
    `frontends/app/package.json` (`animastor-app`), README, `PROJECT_STRUCTURE.md`.
  - В корне добавлен `ARCHITECTURE.md` — карта доменов и каталогов.

### Removed

- **`m.animastor.in` выведен из эксплуатации** (решение 2026-08-12, `proxy/conf/default.conf`):
  - Домен был адресом «мобильной» эпохи (Mobile Web), всегда за Basic Auth — реального
    внешнего трафика не имел; тестеры уже пересобраны на `app.animastor.in`.
  - nginx: удалён 443-блок с 301-редиректом и `m.` из HTTP `server_name` (домен
    удалён из DNS панели хостинга).
  - SSL: сертификат перевыпущен без SAN `m.animastor.in` — теперь `animastor.in`,
    `www.animastor.in`, `app.animastor.in`; `certbot renew --dry-run` проходит
    полностью (ранее падал с NXDOMAIN на m.).
  - Renewal conf очищен от записей `m.animastor.in`.

---

## [Unreleased] — 2026-08-11

### Fixed

- **Долгая видео-генерация больше не убивается как timeout: per-job timeout пробрасывается backend → gpu-hub → worker, watchdog учитывает layer-config**
  (`gpu-hub/gpu-hub.js`,
  `worker/worker/worker.cjs`,
  `backend/src/runtime/reconciliation-engine.js`,
  `backend/tests/orchestration-stabilization.test.js`,
  `backend/tests/reconciliation-engine.test.js`):
  - **Проблема:** видеогенерация архитектурно долгая (LTX 190с уже сейчас, 5–10 мин в норме,
    20–30+ мин на слабом GPU), но в трёх местах висели короткие фиксированные потолки:
    1. **gpu-hub терял `timeout_ms`:** backend шлёт `timeout_ms` в теле POST /task (per-book
       `video_timeout_minutes` из layer-config, дефолт 60 мин, диапазон 10–180), но hub не
       читал его из body и не сохранял в очередь → `running.timeout_ms = null` → per-job
       timeout = базовый `GPU_TIMEOUT_MS` (10 мин) → любое видео дольше 10 мин убивалось
       как `worker_timeout` и уходило на retry.
    2. **worker `RESULT_TIMEOUT_MS = 600000` (10 мин):** `waitResult` убивал нормальную
       долгую генерацию, не зная таймаута задачи; `timeout_ms` из задачи игнорировался.
    3. **Watchdog видео-застоя фиксированным 60 мин:** мог сработать РАНЬШЕ реального
       per-job timeout (до 180 мин из layer-config) и зафейлить сцену при живой генерации.
  - **Фикс 1 (gpu-hub):** `timeout_ms` читается из body и сохраняется в задаче очереди
    (`task.timeout_ms`) и в `running.timeout_ms`; per-job timeout = `timeout_ms || GPU_TIMEOUT_MS`;
    защита: per-job timeout не может быть МЕНЬШЕ `GPU_TIMEOUT_MS` (иначе job убьётся раньше
    базового порога).
  - **Фикс 2 (worker):** `waitResult(prompt_id, workflow, timeoutMs)` — приоритет у
    `task.timeout_ms` из задачи (backend → gpu-hub → worker); per-type fallback: видео —
    новый `VIDEO_RESULT_TIMEOUT_MS` (дефолт 2 часа, `process.env`), остальные — прежний
    `RESULT_TIMEOUT_MS`. Отличие «долго генерируется» от «завис/worker умер» — на стороне
    per-job timeout из layer-config, а не произвольного короткого дефолта.
  - **Фикс 3 (reconciliation-engine):** `checkStalledVideoScenes` использует динамический
    порог застоя — реальный `video_timeout_minutes` книги из layer-config (fallback
    `VIDEO_CHUNK_STALL_MS`), порог = timeout + запас (вместо фиксированных 60 мин).
  - **Параллельность (проверено, правок не потребовалось):** image и video генерируются
    полностью независимо — `shouldScheduleAssets` не имеет глобального «wait until all
    images»; видео сцены ждёт только `image=ready` СВОЕЙ сцены (reference-изображения для
    injection), остальные сцены/стадии диспатчатся параллельно.
  - Проверки: +тесты (gpu-hub пробрасывает `timeout_ms` в очередь, worker уважает
    `task.timeout_ms` и видео-fallback ≥ 1 часа, `checkStalledVideoScenes` учитывает
    layer-config); весь mocha-сьют (1065, было 1058) проходит.

- **VERSION-GATE больше не блокирует READY для legacy-книг без version-схемы (замкнутый круг «DONE → DIRTY → fast-track → DONE»)**
  (`backend/src/orchestration/orchestrator.js`,
  `backend/tests/happy-path.test.js` +2 теста):
  - **Проблема (найдена при live-тесте 11.08, книга `import_1786345731767_1786345734345`):**
    сцена после успешной склейки видео (DONE, `scene.mp4` создан, registry `ready`)
    НЕ получала `READY` и каждый тик планировщика крутилась в
    `dirty → fast-track merge → DONE → VERSION-GATE stale → dirty`. Причина: у
    legacy-книг (импорт без version-схемы) в PG **нет строки в таблице `scenes`** —
    `completeStage` работал fail-closed: `SELECT content_version FROM scenes` → 0 строк
    → `shouldWriteReady=false` → DIRTY. А строка `scene_assets` video создаётся ТОЛЬКО
    `markReady`, который вызывается ПОСЛЕ gate — замкнутый круг, READY был недостижим.
  - **Фикс:** при `sceneResult.rows.length === 0` (сцена без version-схемы) gate
    считается пройденным — сцена не может устареть относительно несуществующей
    версии. Fail-closed для РЕАЛЬНЫХ version-схем сохранён (устаревшие версии asset
    по-прежнему блокируют READY — контрольный тест).
  - Проверки: 2 новых теста (legacy без строки scenes → READY + markReady; stale-версии
    при существующей схеме → DIRTY, fail-closed не сломан); весь mocha-сьют (1067, было
    1065) проходит; live: сцена `sc-45d38693` получила `[PG-VIDEO-READY] status=ready`,
    активный индекс опустел, цикл остановлен.

- **Fast-track merge видео падал с `orchestrator is not defined`**
  (`backend/src/orchestration/scene-orchestrator.js`):
  - **Проблема (найдена при live-тесте 11.08):** при полном cache-hit (все группы на
    диске) `executeVideoDispatch` вызывал `videoOrch.completeGroup(..., { orchestrator,
    dispatchId })`, но переменная `orchestrator` не была импортирована (сверху только
    деструктуризация `{ completeStage, failStage, ... }`) → `ReferenceError` →
    `DISPATCH_FAILED: orchestrator is not defined` → сцена в вечном fast-track-цикле
    без склейки.
  - **Фикс:** полный `const orchestrator = require('./orchestrator')` добавлен рядом с
    деструктуризацией (нужен как `deps.orchestrator` для `completeGroup`).
  - Проверки: весь mocha-сьют (1067) проходит; live: fast-track merge отработал
    (`5/5 groups cached → MERGING → DONE → PG-VIDEO-READY`).

- **Debug-логи для трассировки видео-цепочки при тестировании**
  (`backend/src/orchestration/scene-orchestrator.js`,
  `backend/src/services/video-orchestrator.js`,
  `backend/src/services/task-handler.cjs`,
  `backend/src/routes/generation-routes.cjs`,
  `backend/src/video/video-merge.js`,
  `gpu-hub/gpu-hub.js`,
  `worker/worker/worker.cjs`):
  - Сквозная трассировка `ComfyUI → gpu-hub → worker → backend → merge → serve` по
    одному job_id: `VIDEO_DISPATCH groups=[...]`, `📥 Task ... timeout_ms:...` (hub),
    `waitResult: ... timeoutMs=...` (worker), `[VIDEO-RESULT] scene_video: group='_g2'`
    (backend), `[VIDEO-ORCH] completeGroup: ... X/5 groups received`,
    `[VIDEO-MERGE] mergeSceneVideoGroups suffixes=[...]`, `[VIDEO-SERVE] merged scene.mp4`.
  - Проверки: весь mocha-сьют (1067) проходит; live-тест проследил полную цепочку от
    dispatch до READY.

### Added

- **Video Orchestrator: видео-группы сцены проходят полный lifecycle, чанки не теряются, склейка — только для плеера**
  (`backend/src/services/video-orchestrator.js` (новый),
  `backend/src/video/video-merge.js`,
  `backend/src/video/video-service.js`,
  `backend/src/orchestration/scene-orchestrator.js`,
  `backend/src/services/task-handler.cjs`,
  `backend/src/routes/generation-routes.cjs`,
  `backend/src/orchestration/orchestrator.js`,
  `backend/src/runtime/reconciliation-engine.js`,
  `backend/src/config/runtime-config.js`,
  `backend/tests/video-orchestrator.test.js` (новый, 18 тестов)):
  - **Проблема (2026-08-11, книга `import_1786345731767_1786345734345`):** сцена
    разбивалась на 5 групп (`_g1`..`_g5`), но приём результатов был «первый забрал всё»:
    первый пришедший результат вызывал `completeStage` → `finalizeDispatch` удалял
    metadata/lease, и группы `_g2`..`_g5` отклонялись с `no_active_dispatch` — на диск
    попадал только первый файл, плеер видел «один чанк».
  - **Архитектура (вариант B по ТЗ):** новый `video-orchestrator.js` — единая state
    machine на Redis (`animastor:video-orch:{book}:{ch}:{sc}`), зеркало
    `audio-orchestrator`: `GENERATING → WAITING_CHUNKS → MERGING → DONE / FAILED`.
    Группы остаются отдельными файлами `_gN.mp4` (первая группа тоже получила суффикс
    `_g1` — `scene.mp4` теперь резервируется под результат склейки); при приходе ВСЕХ
    групп происходит `mergeSceneVideoGroups` (ffmpeg concat в `scene.mp4` для плеера)
    и только тогда `completeStage('video')`. Групповые файлы НЕ удаляются после склейки —
    нужны для точечной dirty-регенерации.
  - **Dirty-регенерация:** video-orch state хранит маппинг `unit_ids → группа`;
    `executeVideoDispatch` читает dirty-unit id из PG и перегенерирует только группы,
    содержащие грязные юниты (плюс группы с изменившимся составом — границы групп
    пересчитываются по длительности). Полный cache-hit → fast-track merge без отправки
    job'ов. Пропущенные группы помечаются done в state сразу.
  - **Stale-accept:** группы от старого dispatch принимаются, пока сцена в
    `WAITING_CHUNKS/MERGING` (роут `/gpu/task/result` и task-handler — как у аудио).
    `completeGroup` использует `dispatch_id` из ТЕКУЩЕЙ metadata — поздняя группа
    со stale-dispatch не ломает `verifyDispatchIdentity` в `completeStage`.
  - **Recovery:** `checkStalledVideoScenes` (watchdog застоя, `VIDEO_CHUNK_STALL_MS`),
    `recoverVideoOrchStates` (startup), `checkVideoOrchInvariants` (DONE ⇔ READY);
    `recoverResultKeys` теперь удаляет терминально отклонённые результаты
    (`no_active_dispatch`/`stale_dispatch` и др.) вместо бесконечного ретрая каждые 60 с.
  - **Роуты отдачи:** `resolveSceneVideoFile` предпочитает склеенный `scene.mp4`, иначе
    первый групповой файл (сцена в процессе генерации).
  - **Merge-lock guard:** два одновременно пришедших результата не валят сцену в FAILED —
    проигравший NX-лок merge видит «in progress» и ждёт победителя.
  - Проверки: 18 новых тестов video-orchestrator (переходы, completeGroup по одной группе,
    merge-failure, lock-гонка, stale-dispatch, failWaitingScene, helpers); весь mocha-сьют
    (1058, было 1015) проходит; `node --check` всех изменённых файлов OK.

---

## [Unreleased] — 2026-08-10

### Added

- **Инструмент «Mobile Web Tester»: телефонный viewport для тестирования мобильного веба на планшете**
  (`tools/mobile-web-tester/` (новый Gradle-проект),
  `docs/08-mobile-web-migration/07-MOBILE-WEB-TESTER.md` (новый), `README.md`):
  - Мини-приложение-«телефон» для визуальной проверки `frontends/mobile` на планшете:
    WebView в рамке **390×844 CSS px** (переключатель 360×800 / 390×844 / 430×932),
    mobile user-agent, touch, вертикальная ориентация. CSS viewport задаётся шириной
    рамки в dp (в Android WebView 1 CSS px = 1 dp); высота автоматически поджимается
    под экран планшета, рамка пересчитывается при изменении размера контейнера.
  - URL по умолчанию `https://m.animastor.in` (переопределяется `-PTESTER_URL=...`
    при сборке или полем ввода в приложении, запоминается в SharedPreferences).
  - **Авто-авторизация Basic Auth** (`m.animastor.in` защищён):
    `onReceivedHttpAuthRequest` → `handler.proceed(AUTH_USER, AUTH_PASS)` — креды
    константами в `MainActivity.kt`; долгое нажатие ⟳ очищает cookies/кэш/HTTP-auth.
  - Только framework + Kotlin (без сторонних зависимостей), minSdk 26 / targetSdk 34 /
    compileSdk 35, AGP 8.7.3 (та же связка, что у `frontend/`); сборка
    `tools/mobile-web-tester/build-apk.sh` → копия в net-disk (`mobile-web-tester.apk`,
    установка с `https://animastor.in/net-disk/mobile-web-tester.apk`).

### Fixed

- **Mobile Web Tester: полностью отключён полноэкранный режим — больше нельзя «застрять» в фуллскрине**
  (`tools/mobile-web-tester/app/src/main/java/com/animastor/tester/MainActivity.kt`,
  `tools/mobile-web-tester/app/src/main/res/layout/activity_main.xml`,
  `tools/mobile-web-tester/app/src/main/res/values/strings.xml`,
  `tools/mobile-web-tester/README.md`,
  `docs/08-mobile-web-migration/07-MOBILE-WEB-TESTER.md`):
  - **Проблема:** кнопка «во весь экран» мобильного плеера (`requestFullscreen`)
    уводила тестер в фуллскрин, из которого не было выхода: современный WebView
    рендерит element-fullscreen внутри себя (не вызывая `onShowCustomView`),
    а кнопка выхода у самого фронта свёрстана вне фуллскрин-контейнера.
  - **Фикс (сделано по запросу — «просто убери»):** полноэкранный режим
    отключён начисто. `injectFullscreenBlock` на каждой загрузке подменяет
    `Element.prototype.requestFullscreen`/`webkitRequestFullscreen` на reject-
    заглушку, `HTMLMediaElement.prototype.webkitEnterFullscreen` — на no-op,
    `document.exitFullscreen` — на resolve: кнопка плеера просто не работает.
    Видео-фуллскрин (`onShowCustomView`) отклоняется сразу
    (`callback.onCustomViewHidden()`). Все попытки «выхода» (✕-оверлей, ловец
    касаний, JS-мост с поллингом, `FLAG_FORCE_NOT_FULLSCREEN`) вычищены из кода.
  - **Заодно:** убрана кнопка-стрелка ▾/▴ сворачивания верхней панели — она
    находилась внутри сворачиваемой панели и, сворачивая её, прятала саму себя
    (выглядело как «фуллскрин, из которого не выйти»). Панель всегда видна.
  - Проверки: `assembleDebug` без предупреждений; в dex-строке APK блокировка
    `requestFullscreen` на месте, следов оверлеев/стрелки ноль.

- **Генерация падала сразу после «Сборки локаций»: `Assignment to constant variable`**
  (`backend/src/services/agent/pipeline-runner.js`,
  `backend/tests/pipeline-runner-placeholder.test.js` +1 тест):
  - **Проблема (книга `import_1786344649131_1786344659769`):** пайплайн прошёл
    `analyze_structure` → `analyze_characters` → `generate_voices` → `analyze_locations`
    (4 локации) и упал в `runPipeline` (pipeline-runner.js:431) с
    `TypeError: Assignment to constant variable` — сессия `failed`, шаг разбивки сцен не
    начался, `POST /bootstrap → 400`.
  - **Причина:** тот же коммит `c058d8c` (блок «no placeholder values» —
    `sanitizeEnvironment` на merge локаций) добавил в цикл
    `for (const loc of newLocations)` строку `loc = …` — переприсвоение переменной
    цикла, объявленной `const`. Ветка слияния исполняется только при НЕпустой
    экстракции локаций с `environment`, а тест того коммита мокал
    `stepExtractLocations: async () => []` — ветка не покрывалась, и регрессия ушла
    в прод (в предыдущих книгах локаций было 0 или пайплайн до этого места не доходил).
  - **Фикс:** санитизация пишется в новую переменную `let cleanLoc`; ссылки внутри
    цикла переведены на неё. Скан кодовой базы: других переприсвоений переменных
    `for...of` нет (`create.js` локации пишет через `locations[locId] = entry` — безопасно).
  - **Проверки:** +1 регрессионный тест — непустая экстракция локаций с
    плейсхолдерными значениями (`season: 'not applicable'`, `weather: '—'`): merge не
    падает, реальное значение сохраняется, плейсхолдер дропается, локация с одними
    плейсхолдерами теряет `environment` целиком. Точка краша проверена напрямую. Весь
    mocha-сьют (1015, было 1014) проходит.

- **Генерация падала между «Сборкой персонажей» и «Сборкой локаций»: `hasRealAppearance is not a function`**
  (`backend/src/utils/character-identity.js`,
  `backend/tests/coreference-agent.test.js` +3 теста):
  - **Проблема (книга `import_1786342460269_1786342470718`):** пайплайн успешно проходил
    `analyze_structure` и `analyze_characters`, затем падал в `stepGenerateVoices` — статус
    сессии `failed`, `progress_msg = «Ошибка: hasRealAppearance is not a function»`, шаг
    `analyze_locations` не достигался. Фронт (Android, экран Генератор) показывал упавший
    прогресс на «Сборка персонажей — сборка локаций».
  - **Причина:** коммит `c058d8c` (общая `hasRealAppearance` для пайплайна и create.js)
    забыл добавить функцию в `module.exports` `character-identity.js`. Два импортёра
    (`pipeline-steps.js` стр. 23 — фильтр голосовых кандидатов, `create.js` стр. 10 —
    фильтр passport-персонажей) получали `undefined` → рантайм-краш. Тесты рефакторинга
    проверяли поведение `isPlaceholderCharacter`/`mergeCharacterLists`, но не факт экспорта
    самой `hasRealAppearance`, поэтому регрессия прошла незамеченной.
  - **Фикс:** `hasRealAppearance` добавлена в `module.exports` (экспорт-гард).
  - **Проверки:** +3 теста — экспорт как callable-функция + require обоих production-импортёров
    (упал бы при отсутствии экспорта), семантика (реальная внешность с placeholder-идом =
    настоящий персонаж; пустой/шаблонный бойлерплей — нет). Точка краша проверена напрямую:
    `characters.filter(c => c.id && c.name && hasRealAppearance(c))` → `['berlioz']`. Весь
    mocha-сьют (1014, было 1011) проходит.

- **Обложка не создавалась для книг, где название стоит отдельной строкой с декоративной точкой («За пределами алгоритмов.» — `ba_1786339258534`)**
  (`backend/src/services/structure-detector.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/ai/rules/structure.md`,
  `backend/tests/structure-detector.test.js` +4 теста):
  - **Проблема:** первая строка «За пределами алгоритмов.» (классическая форма
    русского титульного листа — название с декоративной точкой) не распознавалась
    как название, поэтому `create.js` не создавал главу-обложку («No cover chapter —
    no title detected»). Две причины:
    1. **Детерминированный детектор:** `isConfidentTitle` требовал
       `!first.sentencePunctuation`, а декоративная точка делала строку «прозой» →
       `title = null`. Экспериментально подтверждено: тот же текст без точки даёт
       название, с точкой — нет.
    2. **LLM-путь:** модель отвечала ПРАВИЛЬНО (`title: «За пределами алгоритмов»`,
       confidence 0.98), но привязывала ответ к кандидату `c1` (строка «Пролог…»),
       потому что сам кандидат `c0` (строка названия, `headingLikelihood` 0.15)
       отфильтровывался из payload (`>= 0.3`) и не был доступен для якоря →
       антигаллюцинационный слой (`sanitizeStructure`/`textConsistentWithLine`)
       отбрасывал ответ как неконсистентный → merged title = null.
  - **Фикс 1 (`structure-detector.js`):** новый `isDecorativePeriodTitle` — короткая
    standalone-строка (3+ слова, ≤ 60 симв, единственная терминальная точка, без
    `?!…`/`,;:`) не дисквалифицируется за декоративную точку; название сохраняется
    без точки. Защита от ложных срабатываний: 2-словное нарративное начало
    («Он проснулся.») остаётся прозой (тест).
  - **Фикс 2 (`pipeline-steps.js`):** в `stepAnalyzeStructure` payload кандидатов для
    LLM включает standalone-кандидатов из head-зоны (`inHeadBlock && standalone`) —
    строка названия всегда доступна для якоря, LLM больше не вынужден цепляться к
    чужому кандидату.
  - **Фикс 3 (`structure.md`):** явное правило — название может заканчиваться
    декоративной точкой, это всё ещё название (точку снимает программа).
  - **Проверки:** 4 новых теста (детекция с точкой, структура пролог+главы, merge с
    НЕВЕРНЫМ якорем LLM сохраняет детерминированное название, 2-словное нарративное
    начало не становится названием); end-to-end: import «За пределами алгоритмов.» →
    `book.json.title` + cover-глава первая в `chapters_order`; весь mocha-сьют
    (1009, было 1005) проходит.

---

## [Unreleased] — 2026-08-07

### Added

- **Восстановление сессии книги между клиентами: сервер отдаёт список книг, клиенты запоминают и восстанавливают открытую книгу**
  (`backend/src/routes/book/recent-books-routes.cjs` (новый),
  `backend/src/routes/book-routes.cjs`,
  `backend/src/storage/postgres/repositories/book-source-repo.js` (`listRecent`),
  `backend/tests/recent-books.test.js` (новый, 9 тестов: 6 логики + 3 регрессионных на регистрацию роута),
  `frontend/.../GenerateViewModel.kt` (`restoreBookSession`),
  `frontend/.../MainActivity.kt`,
  `frontend/.../BackendApi.kt`, `Repository.kt`, `BookModels.kt`,
  `frontends/mobile/src/state/generateStore.ts` (`restoreBookSession`),
  `frontends/mobile/src/main.tsx`, `frontends/mobile/src/api/models.ts`):
  - **Проблема:** каждая книга открывалась только на одном клиенте: Android-фронт
    при холодном старте намеренно стирал `bookId`/`buildId`, поэтому после
    перезапуска процесса показывал «Начните генерацию…»; мобильный веб хранил
    `bookId` только в памяти — после обновления страницы всё терялось; сервер не
    имел эндпоинта «какие книги есть на сервере», поэтому один клиент не мог
    узнать о книге, импортированной/открытой другим (веб → Android).
  - **Архитектура:** источник правды — сервер. Связка SHA-256 TXT → `book_id` уже
    жила в PG-таблице `book_source` (дедупликация при импорте). Добавлен
    **`GET /api/v1/books`** — последние книги на сервере (PG `book_source` + скан
    диска для vbook-импортов, с `state`, `title`, `build_id`, `updated_at`;
    сортировка по активности, лимит 20).
  - **Android:** убран сброс сессии при холодном старте; новый
    `GenerateViewModel.restoreBookSession()` валидирует сохранённый id через сервер,
    при отсутствии/удалении книги — берёт самую свежую с сервера и прогревает плеер
    (сцены + обложка, как при импорте). При недоступности сервера id держится
    оптимистично (prefs не чистятся — самовосстановление при следующем запуске).
  - **Web:** `bookId`/`buildId` персистятся в `localStorage`
    (`animastor:currentBook`), `restoreBookSession()` вызывается при старте из
    `main.tsx`: валидация → fallback на `/api/v1/books` → прогрев плеера, без
    авто-навигации по вкладкам.
  - Защита от гонок: тёплый эмит не перезатирает книгу, открытую deep-link'ом
    (`?book=…`) / импортом в тот же момент (guard после fetch на обеих платформах).
  - Проверки: весь mocha-сьют (844) + 9 новых тестов, web `tsc --noEmit`, Android
    `compileDebugKotlin` — OK.

### Fixed

- **Android: приложение больше не «забывает» открытую книгу после перезапуска процесса**
  (`frontend/app/src/main/java/com/example/animastor/ui/MainActivity.kt`):
  - **Проблема:** `MainActivity.onCreate` при `savedInstanceState == null` вызывал
    `viewModel.closeBook()` + `playbackViewModel.closeBook()` — стирал `bookId`/
    `buildId` из SharedPreferences при каждом холодном старте (свайп из «недавних»,
    перезагрузка телефона, «Остановить» в настройках). Механизм восстановления из
    prefs (`GenerateViewModel.init`) был фактически мёртвым кодом: `init`
    восстанавливал id, `onCreate` тут же его стирал.
  - **Фикс:** блок сброса удалён; вместо него — `restoreBookSession()` (см. выше).
    Явное закрытие книги («Создать новую книгу», «Удалить vBook», «Очистить кэш»)
    по-прежнему чистит id — это намеренное действие пользователя.

- **Бэкенд падал при старте после добавления `/api/v1/books`: `TypeError: log is not a function`**
  (`backend/src/routes/book/recent-books-routes.cjs`):
  - **Проблема:** регистрация роута доставала `log` из корня `deps`, но в production-форме
    `routeDeps` (`backend.cjs`) логгер живёт в `deps.utils.log`. Краш ловился только в рантайме
    (синтаксис-проверки и unit-тесты логики его не видели) — контейнер уходил в crash-loop.
  - **Фикс:** `const log = (deps.utils && deps.utils.log) || (() => {});` + 3 регрессионных теста
    (production-форма deps, отсутствие `deps.utils` вовсе, HTTP-вызов `/api/v1/books` на реальном
    express) — теперь регистрация покрыта тестом, а не только docker'ом.

- **GPU-поля паспорта персонажей получали русский текст: `%LANGUAGE%` заменялся только в первом вхождении, а EN-мандат стоял только в конце `characters.md`**
  (`backend/ai/rules/characters.md`,
  `backend/src/services/agent-prompts.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/tests/lang-instruction.test.js` (+6 тестов),
  `docs/07-agents-and-generators/LANGUAGE_ARCHITECTURE.md`):
  - **Проблема (книга `royallib_com_1786082999587`):** агент выдал `passport.appearance` /
    `passport.clothes` на русском, хотя эти поля идут в English-only генерационные модели
    (LTX 2.3, Qwen-Image). Две системные причины:
    1. `%LANGUAGE%` (→ `Russian (ru)`) стоял в `characters.md` **4 раза** (description,
       traits, name/description в JSON-примере), а `pipeline-steps.js` подменял его
       через `.replace()` — JS-метод с строковым паттерном заменяет **только первое
       вхождение**. Агент видел смесь: одно поле «in Russian (ru)», остальные — сырой
       `%LANGUAGE%`. В `locations.md` плейсхолдер тоже был 2 раза (заменялся один).
    2. Мандат «appearance MUST be written in ENGLISH» стоял **в самом конце файла**,
       за блоком JSON-примера, а рядом с `appearance`/`clothes`/`video_tokens` локального
       указания языка не было — агент «заражался» языком соседних user-facing полей
       (`description` — in Russian (ru)) и исходным текстом книги.
  - **Фикс 1 (`agent-prompts.js`):** новый `fillLang(template, lang)` — split/join по
    `%LANGUAGE%` заменяет **все** вхождения. `pipeline-steps.js` (structure, characters,
    locations, scenes, voice_generation) собирает промпт через `fillLang`.
  - **Фикс 2 (`characters.md`):** EN-мандат продублирован **инлайн** в описании каждого
    GPU-поля: `appearance`/`clothes` — «**MUST be written in ENGLISH (en)** — it is
    injected verbatim into English-only image/video prompts»; `video_tokens` — «**All
    features MUST be written in ENGLISH (en)**» (по образцу `locations.md`, где мандат
    стоит рядом с полем — поэтому локации не страдали). JSON-пример размечен «(in ENGLISH)».
  - Проверки: 6 новых тестов `fillLang` (все вхождения в characters/locations/structure,
    шаблон без плейсхолдера, null/undefined); весь mocha-сьют (853) проходит.

- **`scenes.md`: снят лексический конфликт «название сцены» vs «заголовок главы» — агент разбивки стал пропускать `title` сцен**
  (`backend/ai/rules/scenes.md`,
  `backend/tests/lang-instruction.test.js`):
  - **Проблема:** блок «CRITICAL: Do NOT create chapter-header scenes…» и правило
    «title (REQUIRED)» крутились вокруг одного слова «название» — модель начинала
    объединять две независимые задачи и временами не заполняла `title` сцен
    (этап «Разбивка на сцены» — самый долгий в генерации, нагрузка на промпт
    только усугубляла). Заголовки глав в текст разбивки в штатном сценарии не
    попадают вовсе (карта глав режет границы, `findNarrativeStartOffset` скипает
    шапку, окно не пересекает границу главы — проверено на реальных книгах),
    поэтому 6 строк CRITICAL-правила были мёртвым грузом в happy-path.
  - **Фикс (реструктуризация промпта):**
    1. Позитивная инструкция «Scene titles — REQUIRED for every scene» вынесена
       в начало файла, отдельным смысловым блоком, как часть формирования сцены
       («сцена никогда не рождается без собственного названия»);
    2. Блок про заголовки глав переименован в «Input text cleanup — stray chapter
       headings» и переписан без слова «название/title» — заголовок главы
       трактуется как «technical artifact of the input» («Глава 7», «Часть II»,
       ALL-CAPS строка, номер страницы): skip, не включать в текст сцены,
       не делать его темой сцены;
    3. Два блока лексически развязаны — модель воспринимает их как две
       независимые задачи, а не две соседние инструкции про «названия»
       (примеры названий оставлены только в output-format — без дублей
       в верхнем блоке; в блоке очистки сохранён запрет bridge/transition-сцен).
  - Сопутствующее: `scenes.md` теперь несёт `%LANGUAGE%` дважды (секция названий +
    формат вывода) — тест подстановки переведён с `.replace` (первое вхождение)
    на `fillLang` (все вхождения, 2 × German (de)).
  - Проверки: весь mocha-сьют (853) проходит; блок очистки не содержит слов
    title/name (проверено скриптом).

- **`scenes.md`: тональные отрицания переписаны позитивно — «не думай о камере» убрано, здоровые инварианты сохранены**
  (`backend/ai/rules/scenes.md`):
  - **Проблема:** вводный блок («Think like a literary editor, **not** a film
    director. **Do not** think about camera shots... **Focus only** on...»),
    «**Do NOT split** just because...», «Split **only** when», «you do NOT need
    to repeat it» — оборонительные формулировки, которые в контексте модели
    «заражают» её лишним контекстом: каждое «не делай X» усиливает X
    (тот же паттерн, что уже был вычищен из `visuals.md`).
  - **Фикс:** все тональные отрицания переписаны в позитивной форме — интро
    теперь «Think like a literary editor reading a manuscript... Follow the
    events, the characters, and the natural flow of the prose»; «Do NOT split
    just because» → «Keep together — these all belong to one scene»;
    «Split only when» → «Split when»; «you do NOT need to repeat it» →
    «Every scene inherits this default automatically».
  - **НЕ тронуты здоровые запреты/инварианты пайплайна:** verbatim prefix
    coverage («do not skip, overlap, paraphrase»), «NEVER cut mid-sentence»,
    «NEVER leave characters_present empty», «ZERO EXCEPTIONS» на `location.id`,
    EN-мандат `environment` values, «NEVER: first sentence / Scene N / Untitled»
    для title — их проверяет программа (coverage-валидатор, ретраи, редактор).
  - Проверки: скрипт-чек (8 тональных фраз ушли, 7 инвариантов на месте,
    `%LANGUAGE%`/`%BOOK_DEFAULT%` целы); весь mocha-сьют (853) проходит.

- **`ERR_ERL_UNEXPECTED_X_FORWARDED_FOR` от express-rate-limit в каждом запросе через nginx-прокси**
  (`backend/src/backend.cjs`):
  - **Проблема:** nginx (docker-compose proxy) проксирует запросы и проставляет
    `X-Forwarded-For`, а у express `trust proxy` был выключен — express-rate-limit v8 бросал
    `ERR_ERL_UNEXPECTED_X_FORWARDED_FOR` на каждый проксированный запрос (запросы проходили,
    но логи засорялись).
  - **Фикс:** `app.set('trust proxy', 1)` сразу после создания app, ДО подключения
    helmet/rate-limit — express доверяет только непосредственно предыдущему hop (nginx),
    и `req.ip`/rate-limit используют реальный IP клиента.

---

## [Unreleased] — 2026-08-06

### Changed

- **Video tokens: агентная двухэтапная схема**:
  - `characters.json` → `passport.video_tokens` теперь массив 1–4 коротких визуальных
    признаков (галстук, очки, лысина, красная куртка...), которые выбирает агент
    (`ai/rules/characters.md`, мягкая инструкция); regex-фрагментирование
    (`fragmentAppearanceForVideo`) осталось только аварийным фолбэком.
  - `passport_reconciliation` получил сценный контекст участников (сцены с ≥2
    участниками) и корректирует токены так, чтобы они не пересекались внутри сцены;
    результат пишется в `scene.passport[charId].video_tokens` (только при отличии от
    текущих эффективных) и подхватывается видео-билдером с приоритетом над глобальным.
  - `video-workflows` рендерит массив/legacy-строку токенов и отбрасывает точные дубли
    внутри сцены (второй участник уходит на глобальный токен).
  - `prompt-dependency-registry` теперь отслеживает `video_tokens` в глобальном паспорте
    (`extractPassport`) — смена токена помечает video-зависимости на перегенерацию.
  - `lazy-book/create.js` пробрасывает `scene.passport` при сохранении сцен.
  - Старые книги (строковые `video_tokens`, без сценных перекрытий) продолжают работать —
    формат обратно совместим; сценные токены появятся при перегенерации.

- **Паспорт персонажа упрощён: 4 поля → 2** (`characters.json` → `passport.*`):
  - Было: `base_appearance`, `detailed_appearance`, `clothing_base`, `clothing_details`
    (базовое и детальное описания практически совпадали — оба попадали в итоговый промпт,
    раздувая его и дублируя информацию).
  - Стало: `appearance`, `clothes` (+ `video_tokens` остаётся без изменений). Глобальный
    паспорт по определению базовый, поэтому детализация/изменения делаются только через
    scene-level overrides: `scene.passport[charId].{appearance, clothes}`.
  - Код: `buildImagePrompt` → `resolvePassport`/`buildCharacterPassport`
    (`backend/src/image/prompt-builder.js`), `extractPassport`
    (`prompt-dependency-registry.js`), агентский пайплайн (voices / passport-reconciliation
    / visuals в `pipeline-steps.js`), `lazy-book/create.js` (пишет `appearance`+`clothes`
    из полей агента), `core-routes.cjs` (PUT-merge / PATCH character).
  - Разделение «внешность/одежда» делает АГЕНТ (`ai/rules/characters.md` — отдельные
    поля `appearance` и `clothes`); программа только проверяет результат и заполняет
    безопасные дефолты, без regex-эвристик (regex-split удалён).
  - Фронтенды: `CharPassport` (web `models.ts` + Android `BookModels.kt`), редакторы
    passport-перекрытий (`EditPage.tsx`, `EditFragment.kt`), строки `field_appearance` /
    `field_clothes` (i18n web + strings.xml ru/en).
  - AI-правила: `ai/rules/passport_reconciliation.md`, пример `ai/examples/characters.json`.
  - Примечание: существующие книги со старым форматом паспортов перегенерируются
    пользователем (старые поля `base_appearance`/`detailed_appearance`/`clothing_*`
    кодом больше не читаются). ВАЖНО: scene-level перекрытия `scene.passport[charId]`
    в старом формате (`clothing_base` и т.п.) тоже игнорируются до перегенерации —
    старые сцены потеряют такие перекрытия молча.

### Fixed

- **Название приложения всегда «Animastor» (латиницей), независимо от языка UI**
  (`frontend/app/src/main/res/values-ru/strings.xml`):
  - **Проблема:** в русской локали Android тулбар (и иконка лаунчера) показывали
    «Анимастор» — `values-ru/strings.xml` переопределял `app_name`. Веб уже хардкодит
    «Animastor» (AppShell toolbar), расхождение было только на Android.
  - **Фикс:** значение `app_name` в `values-ru/strings.xml` заменено на «Animastor»
    (бренд не локализуется). Остальные русские строки не тронуты.

- **Кнопка «Генератор» в нижней навигации: зелёный SUCCESS-пульс определён явными longhand-свойствами**
  (`frontends/mobile/src/styles/base.css`):
  - **Проблема:** пользователь видел сплошной зелёный сразу после генерации — без
    12-секундной пульсации (как в бандлах до фикса eb24853: `--success { color }` без
    animation). Текущий исходник уже содержал корректный пульс (`animation: tab-pulse
    1.5s 8 ease-in-out`), но одна скрытая поломка shorthand (минификатор/браузер)
    вернула бы «сплошной зелёный» без каких-либо ошибок.
  - **Фикс:** правило `tabbar__pulse--success` переписано на явные longhand-свойства
    (`animation-name/duration/timing-function/iteration-count: 8`) — намерение
    «8 × 1.5s = 12s пульс, затем 10s сплошной» теперь самодокументируемое и не зависит
    от разбора shorthand. RUNNING/ERROR (infinite) оставлены как были.
  - **Проверка:** e2e в headless Chrome на реальном бандле: RUNNING — золотой пульс
    (1.6s infinite), SUCCESS — зелёный пульс 8 итераций (opacity 1→0.35→1 каждые 1.5s,
    ~12s), затем сплошной зелёный (opacity 1) до авто-сброса в IDLE через 22s
    (таймер + watchdog generateStore). Если пользователь видел сплошной зелёный
    сразу — это устаревший бандл/кэш: dist пересобран.

- **Пустой редактор сразу после генерации: позиция не была установлена на первый юнит**
  (`frontends/mobile/src/state/generateStore.ts`,
  `frontends/mobile/src/pages/EditPage.tsx`):
  - **Проблема:** после завершения НОВОЙ генерации вкладка «Редактор» открывалась пустой
    (idle), пока пользователь не выбрал позицию в плеере/навигаторе. Причина:
    RAW_IMPORTED книга на момент импорта не имела сцен, поэтому `importBookFromFile`
    навигировал на `null`-позицию; после генерации `applyGenerationResults` позицию не
    выставлял, а EditPage грузит содержимое только при `chapterId + sceneId`.
  - **Фикс (generateStore.applyGenerationResults):** если после генерации позиция не
    выбрана (`position.chapterId == null`), устанавливается первый юнит первой сцены
    (cover-first, как в `importBookFromFile`/Android `importBookFromFile`).
  - **Фикс (EditPage):** паритет с Android `EditFragment.loadBookAndAutoPosition` — если
    редактор открыт при загруженной книге и null-позиции (mount / смена книги), он сам
    навигирует на первую сцену первого chapter, unit 0. Вместе это покрывает и сценарий
    «сразу на Редактор после генерации», и прямой вход в редактор без выбора позиции.
  - **Проверка:** e2e в headless Chrome: после генерации переход на /edit показывает
    «Chapter 1 / Scene 1 — Scene 1 / Unit 1» и поля юнита; `tsc --noEmit` + `vite build` OK.

### Added

- **TXT-импорт v2: структура книги определяется как «кандидаты → LLM → карта глав», а не «окно → глава»**
  (`docs/04-planning/TXT_IMPORT_STRUCTURE_V2.md` (новый),
  `backend/src/services/structure-detector.js` (новый),
  `backend/tests/structure-detector.test.js` (новый, 21 тест),
  `backend/src/book/lazy-book/parser.js`,
  `backend/src/book/lazy-book/parse.js`,
  `backend/src/book/lazy-book/create.js`,
  `backend/src/book/lazy-book/chapter-utils.js`,
  `backend/src/book/lazy-book/index.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/src/services/agent/bootstrap.js`,
  `backend/src/services/source-coverage.js`,
  `backend/ai/rules/structure.md`):
  - **Проблема (аудит `ba_1785985491053`):** название книги не определялось (первая
    строка не попадала ни в одну главу), пролог с собственным заголовком
    («Пролог. Мир на переломе эпох») полностью терялся, глава 1 определялась криво,
    остальные главы сливались в одну: структура строилась по окнам символов,
    а реальные границы глав на структуру не влияли.
  - **Архитектура:** программа (детерминированный `structure-detector.js`) ищет
    КАНДИДАТОВ — короткие отдельные строки (над нарративным абзацем, между пустыми
    строками, ALL-CAPS, с номером/римской цифрой; слова Глава/Chapter/Пролог/etc. —
    только буст-гипотеза, не решение). LLM классифицирует каждого кандидата
    (название? автор? пролог+название? глава+название?) с confidence. Результат
    сшивается в карту глав (`title/author/segments`), которая управляет нарезкой
    окон и созданием глав.
  - **Карта глав:** пролог = отдельная глава (index 0), главы 1..N; у каждой главы
    типографическая сцена («Пролог\n…», «Глава N\n…»), озвучивается диктором;
    обложка создаётся ТОЛЬКО при реальном названии (не из имени файла).
    «За пределами алгоритмов. С.А. Хабаров.» разбирается на название + автора
    (с инициалами, на одной или разных строках).
  - **Антигаллюцинационный слой (`sanitizeStructure`):** элементы LLM обязаны
    ссылаться на существующий `candidate_id` (или дословную строку) — выдуманный
    offset невозможен; форма имени автора, длина/форма названий, номер главы
    1–999, `confidence < 0.5` = reject; пустой title главы не теряет границу
    (детерминированный title сохраняется); parts обязаны существовать в тексте.
  - **Универсальность:** отсутствие названия/автора/пролога/глав — нормальная
    ситуация, а не ошибка: стихотворение, отрывок, несколько предложений → один
    сегмент `body` без навязанной «Глава 1» и без обложки. Механизм масштабируется
    на эпилоги/предисловия/послесловия/приложения/стихотворные вставки без
    изменения программной части.
  - **Окна:** `getWindowText` не пересекает границы глав (clamp к концу сегмента);
    AI-уточнённая карта персистится в `window_data.structure.segments` и
    используется следующими окнами; структура анализируется ДО нарезки окон.
  - Проверки: 21 новый тест (детерминированная карта, универсальность, merge,
    hallucination guard, splitIntoChapters, интеграция createFromAnalysis);
    весь mocha-сьют (767) проходит.

- **Автор vs персонаж: surname-frequency check (агент отвечает «есть ФИО» → программа проверяет текст)**
  (`backend/src/services/structure-detector.js`,
  `backend/ai/rules/structure.md`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/tests/structure-detector.test.js`, +8 тестов):
  - **Проблема:** строка без разделителя «За пределами алгоритмов С. А. Хабаров» —
    неясно, где кончается название и начинается ФИО; фамилия из титульной строки
    могла оказаться именем ПЕРСОНАЖА книги («Жизнь Хабарова» — это название, а не
    автор, если Хабаров фигурирует в прозе).
  - **Механизм:** `splitTitleAuthor` получил `trailingFullNameIndex` — детерминированный
    разбор «Title ФИО» на одной строке (фамилия обязана сидеть в КОНЦЕ строки и иметь
    инициалы; заголовочная часть ≥ 3 слов — иначе «Звали его Д. И. Иванов» не
    сплитится; ФИО внутри текста названия — часть названия). Затем `extractSurname` +
    `countSurnameInText` (с учётом склонений: Хабаров/Хабарова/Хабаровым) считают
    вхождения фамилии в нарративе ПОСЛЕ титульной строки: ≥ 2 → это персонаж, автор
    отбрасывается, чистый заголовок сохраняется; 0 → автор подтверждается. Проверка
    встроена в оба пути — детерминированный и LLM (`sanitizeStructure`/`mergeAiDecisions`
    через `sourceText`).

- **Шаблонное обучение глав + постер-фильтр (Мастер и Маргарита: 32 главы + эпилог)**
  (`backend/src/services/structure-detector.js`,
  `backend/tests/structure-detector.test.js`, +10 тестов):
  - **Идея:** если первые 2+ уверенные границы — главы вида «Глава N», остальные
    главы обязаны следовать ТОМУ ЖЕ шаблону. `learnKeywordTemplate` (переиспользует
    `extractNumber` — поддерживает и римские цифры) фиксирует шаблон, а
    `applyKeywordTemplate` отбрасывает не-keyword «афиши» внутри глав.
  - **Постер-фильтр точечный:** строка считается декором только когда (a) приклеена
    в ≤4 строки к keyword-заголовку, ИЛИ (b) это многострочный постер-блок
    («ПРОФЕССОР ВОЛАНД» + короткая строка без точки + длинная проза) — в реальной
    книге афиша стоит на 28 строк ниже «Глава 10», поэтому близость недостаточна.
    Дальняя ненумерованная секция («ВМЕСТО ЭПИЛОГА») в смешанной книге остаётся
    главой — структура не теряется. Без шаблона (книга без слова «Глава») поведение
    не меняется.
  - **Прочие фиксы детектора (проверены на `import_1785599281392_1785599293479`):**
    инвертированный титул (автор первой строкой «Михаил Афанасиевич Булгаков»,
    название ниже) — распознаётся как автор+название; многострочные заголовки с
    запятой/`!` («ШИЗОФРЕНИЯ, КАК И БЫЛО СКАЗАНО», «ПОРА! ПОРА!») склеиваются с
    «Глава N» (смягчён штраф пунктуации для ALL-CAPS строк: −0.15 вместо −0.4);
    «ЧАСТЬ ПЕРВАЯ/ВТОРАЯ» — декоративное деление, глав не создаёт; диапазон годов
    «1929 — 1940» в конце книги не считается главой.
  - Проверки: 42 теста structure-detector (было 24, +18 суммарно), весь mocha-сьют
    (788) проходит; реальная книга даёт 32 главы + эпилог без афиш и годов.

- **Инвертированный титул с инициалами (title = author = «С.А. Хабаров» в `ba_1786022092582`)**
  (`backend/src/services/structure-detector.js`,
  `backend/tests/structure-detector.test.js`,
  `docs/04-planning/TXT_IMPORT_STRUCTURE_V2.md`):
  - **Проблема:** автор первой строкой в формате «инициалы + фамилия» («С.А. Хабаров»)
    не распознавался — инвертированный титул требовал ≥ 3 слов имени, поэтому первая
    строка становилась НАЗВАНИЕМ, а настоящий title «За пределами алгоритмов.»
    (с декоративной точкой) терялся; вдобавок LLM-вариант названия без финальной
    точки отбрасывался как «незаякоренный» (точное сравнение со строкой-кандидатом).
  - **Фикс:** (1) для 2-словной строки решающий сигнал — наличие инициала
    («Анна Каренина» без инициалов по-прежнему не автор); (2) снимается только
    декоративная точка с названия, `?`/`!`/`…` сохраняются («Кто виноват?» цел);
    (3) якорь `line_text` в `sanitizeStructure` нормализует пунктуацию — название
    без точки находит строку-кандидат. Эпиграф «К. Симонов» + название —
    документированный трейд-офф (трактуется как инвертированный титул).
  - Проверки: 48 тестов structure-detector (было 42, +6), весь mocha-сьют (809)
    проходит; реальная книга `ba_1786022092582` → title «За пределами алгоритмов»,
    author «С.А. Хабаров», пролог + 3 главы.

### Changed

- **Video Action Polish учитывает длительность модуля: полировка заполняет доступное время, а не только согласует движения**
  (`backend/ai/rules/video_action_polish.md`,
  `backend/ai/rules/video_action_reconciliation.md`,
  `backend/ai/rules/visuals.md`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/scripts/dryrun-visuals-iu.js`,
  `backend/tests/video-action-polish.test.js` (новый, 7 тестов),
  `backend/tests/visuals-duration.test.js` (новый, 2 теста)):
  - **Проблема:** полировка видеодвижений работала только со смыслом и согласованностью.
    Длительность модуля (время звучания текста = длительность видеочанка) агент не знал:
    короткое действие («быстро машет рукой») в длинном модуле оставляло модели секунды,
    которые она заполняла собственными галлюцинациями.
  - **Источник тайминга:** фронтенд показывает `estimated_duration_sec` (→ `duration_ms`),
    приходящий из `generation-routes.cjs` и `image_units.estimated_duration_sec`. На момент
    polish-пасса юниты ещё не персистятся в `image_units`, поэтому длительность считается
    по той же речевой эвристике, что юнит-сплиттер и видеочанкинг:
    `estimateSpeechDurationSec(unit.text)` (~0.3с/слово, минимум 2с) — тот же номер,
    который видит пользователь до появления реального аудио.
  - **Фикс (pipeline-steps.js):** `unitRow()` добавляет `estimated_duration_sec` в каждую
    JSON-строку юнита; user-сообщение `stepPolishVideoActions` просит агента учитывать
    время модуля.
  - **Фикс (video_action_polish.md):** новый ключевой чек «Timing realism» — короткий
    модуль (~2–4с): одно действие; средний (~5–9с): действие + естественное продолжение;
    длинный (~10–20с): последовательность поведения (жест → продолжает говорить →
    спокойная смена позы → ещё один жест). Явный запрет посекундной хореографии
    («2 секунды машет рукой») — длительность это ограничение темпа, а не формат вывода.
    Длительности соседних модулей учитываются совместно — временная непрерывность
    последовательности поверх смысловой.
  - **Бонус (video_action_reconciliation.md):** краткая секция «Timing» — тот же
    `estimated_duration_sec` виден и reconciliation-пассу (он генерирует экшены для пустых
    модулей с нуля), чтобы заполнение времени шло и там; без посекундной хореографии.
  - **Бонус (visuals.md + stepCreateVisuals):** длительность прокинута и в ПЕРВИЧНУЮ
    генерацию `video.action` — каждая строка юнита во входе шага visuals несёт
    `estimated_duration_sec` (формат синхронизирован с `dryrun-visuals-iu.js`), а в
    секцию «video.action — write it independently» добавлена МЯГКАЯ рекомендация
    «Align the motion with it» (короткий модуль — один жест, длинный — полное поведение),
    без жёстких правил polish-пасса — полировка останется финальным доводчиком темпа.
  - Проверки: 9 новых тестов (7 polish + 2 visuals), dryrun-visuals-iu.js ALL CHECKS
    PASSED; весь mocha-сьют (797) проходит.

---

## [Unreleased] — 2026-08-05

### Added

- **Лимит промпта кадра (2000 симв) в редакторе Android и web — значение приходит с бэкенда**
  (`backend/src/routes/config-routes.cjs` (новый),
  `backend/src/backend.cjs`,
  `frontend/app/src/main/java/com/example/animastor/repository/AppConfig.kt` (новый),
  `frontend/app/src/main/java/com/example/animastor/repository/BackendApi.kt`,
  `frontend/app/src/main/java/com/example/animastor/repository/Repository.kt`,
  `frontend/app/src/main/java/com/example/animastor/ui/EditFragment.kt`,
  `frontends/mobile/src/api/models.ts`,
  `frontends/mobile/src/pages/EditPage.tsx`,
  `frontends/mobile/src/styles/base.css`):
  - **`GET /api/v1/config`** (новый роут) отдаёт `{ limits: { image_prompt_max_chars: 2000 } }`
    из `IMAGE_PROMPT_MAX_CHARS` — редакторы enforce тот же потолок, что сервер валидирует
    при сохранении (`core-routes.cjs`). Контракт `{ limits: {...} }` задуман расширяемым:
    если лимит станет пользовательской настройкой (Settings), эндпоинт прочитает его из
    хранилища настроек, а клиенты не изменятся.
  - **Android (EditFragment):** поле `image.prompt` и `video.action` получили live-счётчик
    `N/2000` (Material `setCounterEnabled`/`setCounterMaxLength`) и жёсткий фильтр длины
    (`InputFilter.LengthFilter`). `setText` идёт ДО назначения фильтра — legacy-промпты
    длиннее лимита не обрезаются при отображении, счётчик покажет превышение, сервер
    отклонит сохранение. Конфиг фетчится один раз при создании фрагмента; если ответ
    пришёл после первой сборки — текущая вкладка пересобирается (fieldValues сохраняются).
  - **Web (EditPage):** `maxLength` + счётчик `N/2000` под полем; отдельный `counterTick`
    гарантирует ре-рендер счётчика на каждый ввод (markDirty early-return не тянет
    рендер после первого символа). Стиль `.edit-field__counter` в base.css.
  - Проверки: `node --check` + E2E-смоук эндпоинта (200, payload верный); web
    `tsc --noEmit` + `vite build` OK; Android `compileDebugKotlin` OK.

### Changed

- **Video Reconciliation стал точечным: запускается только для юнитов, где `video.action` — статичная копия `image.prompt`**
  (`backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/ai/rules/visuals.md`,
  `backend/tests/video-action-reconciliation.test.js` (новый)):
  - **Проблема:** `stepReconcileVideoActions` прогонял LLM по ВСЕМ юнитам окна на каждом
    прогоне, даже когда агент visuals уже сформировал самостоятельный `video.action`
    (правила в `visuals.md` это позволяют). Лишний LLM-вызов + риск переписывания хороших
    экшенов. И не было детерминированной гарантии: если reconciliation-шаг падал или
    пропускался, статичная копия (fallback `video.action = image.prompt` из
    `stepCreateVisuals` и passport/storyboard-пассов) могла дожить до GPU.
  - **Фикс (pipeline-steps.js):** новые детерминированные хелперы `isStaticActionCopy` /
    `needsVideoActionReconciliation` — нормализованное равенство или полное включение
    (`action === prompt`, либо один целиком содержит другой). Перефразированный экшен
    считается самостоятельным результатом агента и НЕ трогается. `stepReconcileVideoActions`
    отправляет модели ТОЛЬКО такие юниты (плюс пустые экшены — правило «Empty → GENERATE»):
    копий нет → шаг пропускается без AI-вызова и без записи шага; мёрж применяется только
    к отправленным юнитам (галлюцинированные юниты модели не могут перезаписать авторские
    экшены).
  - **Фикс (pipeline-runner.js):** детерминированный финальный sweep после video-action
    polish — если в окне осталась копия/пустой экшен (транзиентный сбой первого прохода,
    повторная копия из polish-пасса), reconciliation запускается ещё раз. Степ сам
    фильтрует — при чистом окне это дешёвый no-op без AI-вызова.
  - **visuals.md:** добавлена секция «video.action — write it independently» (позитивная
    формулировка, парные примеры static prompt → motion action) — чтобы агент чаще
    генерировал `video.action` сам, и reconciliation не требовался.
  - 13 новых тестов; весь mocha-сьют (745) проходит.

### Fixed

- **Web: блок статуса/прогресса VBook не исчезает и таймер не застывает — 30-секундный таймаут веб-клиента обрывал блокирующий POST /bootstrap**
  (`frontends/mobile/src/api/client.ts`,
  `frontends/mobile/src/state/generateStore.ts`):
  - **Проблема (репродукция: книга `ba_1785944053477`, TXT без описаний персонажей):**
    на мобильном web во время генерации VBook на одном из первых этапов (сборка персонажей)
    блок статус/прогресс полностью исчезал, на следующем этапе (сборка локаций) появлялся
    снова, но таймер застывал на ~30 секундах. На Android тот же текст работал корректно.
  - **Причина:** web-клиент применяет ко ВСЕМ запросам таймаут `REQUEST_TIMEOUT_MS = 30 000`
    (комментарий «OkHttp default read timeout»), а Android OkHttp сконфигурирован на
    `readTimeout=15 min` / `callTimeout=15 min`. Эндпоинты `POST /bootstrap` и
    `POST /bootstrap-next-window` **блокирующие** — обрабатывают всё окно AI-пайплайна
    (персонажи, локации, сцены, юниты, визуалы, пассы) синхронно, по несколько минут.
    Через 30 с браузер обрывал fetch → catch в `startVBookGeneration` вызывал
    `clearVBookProgress()` + `stopTimer()`: блок исчезал, таймер застывал на ~30 с, а бэкенд
    продолжал генерацию. SSE-события следующего шага затем «воскрешали» блок
    (`handleProgressEvent` → `vbookProgress` ANALYZING), но таймер (timerStartedAt=-1) уже
    не перезапускался. Персонаж `unknown` — штатный fallback пайплайна при пустом результате
    извлечения персонажей (не причина бага).
  - **Фикс (client.ts):** `request()`/`postJson()` принимают опциональный `timeoutMs`;
    новый `postJsonLong()` + `LONG_REQUEST_TIMEOUT_MS = 15 мин` (зеркало Android OkHttp).
  - **Фикс (generateStore.ts):** `startVBookGeneration` вызывает `/bootstrap` и
    `/bootstrap-next-window` через `postJsonLong` — таймаут больше не срабатывает в середине
    окна. В catch добавлен reconcile: перед teardown проверяется `/agent-status` — если агент
    всё ещё активен, UI остаётся живым и `pollVBookProgress` доводит прогресс до конца
    (защита от любых сетевых обрывов). В `pollVBookProgress` safety-cap увеличен 5 мин → 60 мин
    и сделан не активностным дедлайном: если кап достигнут при активном агенте, SUCCESS/
    stopTimer/applyGenerationResults НЕ выполняются (их доведёт панельный poll).
  - Проверки: `tsc --noEmit` + `vite build` — OK.

- **Полировка сториборда больше не «съедает» невидимую часть промпта: обрезка 200/300/150 символов убрана, добавлен лимит-потолок и валидация при сохранении**
  (`backend/src/services/agent-prompts.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/routes/book/core-routes.cjs`):
  - **Проблема:** шаги реконсиляции/полировки (`storyboard_polish`, `passport_reconciliation`,
    `video_action_reconciliation`, `video_action_polish`) показывали модели только первые
    200/300/150 символов `image.prompt`, а результат модели **целиком заменял** оригинал.
    Модель физически не могла «сохранить основную композицию» (правило `storyboard_polish.md`):
    невидимые ~78% промпта переписывались по тексту сцены. Как только промпт превышал лимит
    (ручной ввод, богатое описание) — детали (свет, окружение, одежда, реквизит) тихо терялись.
  - **Политика (agent-prompts.js):** `IMAGE_PROMPT_MAX_CHARS = 2000` (потолок промпта/экшена),
    `UNIT_TEXT_MAX_CHARS = 500` (verbatim текст юнита), `SCENE_TEXT_MAX_CHARS = 2700`
    (полный текст сцены — сцена ≤120с ≈ 2700 симв ограничена дизайном).
  - **Фикс (pipeline-steps.js):** в 4 шагах промпты передаются **целиком** (JSON-строки:
    scene_index, unit_index, scene_title, type, verbatim text, shot, prompt, action — кавычки
    и переносы больше не ломают формат); текст сцены 1200 → 2700. Промпты/экшены длиннее
    потолка (legacy или случайная вставка) **исключаются из запроса к модели** и **никогда не
    перезаписываются** её результатом (guard в мерже). Логи: `N reviewed, M excluded (prompt
    >2000 chars)`.
  - **Фикс (core-routes.cjs):** валидация длины при сохранении — `PATCH scene` (dotted keys
    `image.prompt`/`visual.prompt`/`video.action`, nested `image: {prompt}`, full scene replace)
    и `PUT /book` (полная замена) возвращают 400 с понятным сообщением при промпте длиннее
    потолка. Простыня ловится на границе «нажал Сохранить» с сообщением, а не молча внутри
    пайплайна.
  - Проверки: syntax check OK; функциональный тест (мок AI + БД) — out-of-format юнит не
    перезаписывается, in-format получает результат модели; 108 точечных тестов проходят.

---

## [Unreleased] — 2026-08-01

### Removed

- **`location.cinematic_space` — мёртвый дубликат `name` убран полностью**
  (`backend/src/book/lazy-book/create.js`,
  `backend/src/image/prompt-builder.js`,
  `backend/ai/rules/locations.md`,
  `frontend/.../EditFragment.kt`, `frontend/.../BookModels.kt`,
  `frontend/.../values/strings.xml`, `frontend/.../values-ru/strings.xml`,
  `backend/tests/coreference-image.test.js`, `backend/tests/book-metadata-patch.test.js`):
  - **Проблема:** `cinematic_space` всегда был равен `name` — `locations.md` запрещал LLM
    его выдавать, а `create.js` писал его с фоллбэком `loc.cinematic_space || loc.name`.
    Смысловой нагрузки ноль: поле не несло информации сверх имени.
  - **Фикс:** `create.js` больше не пишет `cinematic_space`; `resolveLocationFromPrompt`
    матчит локацию по `id` + `description` (английской, категория C) вместо
    `cinematic_space`; поле убрано из модели `Location` (BookModels.kt), редактора
    локаций (EditFragment.kt) и строк `field_cinematic_space`; фикстуры тестов очищены.
  - **Строка запрета лишних полей в `locations.md` удалена целиком** (вместе с
    `default_mood` — тоже давно мёртвое поле): LLM больше не видит имена dead-полей
    (`visual_style`, `cinematic_space`, `default_mood`) ни в одном системном промпте —
    упоминание несуществующих полей в запрете только «заражает» модель.
  - Матчинг не деградировал: description теперь содержит кинематографическое описание
    (проверено тестом `matches location via transliteration word overlap` — score ≥ 0.25
    по id и description).

- **`location.visual_style` — мёртвый код убран полностью**
  (`backend/src/image/prompt-builder.js`,
  `backend/src/services/prompt-dependency-registry.js`,
  `frontend/.../EditFragment.kt`, `frontend/.../BookModels.kt`,
  `frontend/.../values/strings.xml`, `frontend/.../values-ru/strings.xml`,
  `backend/tests/coreference-image.test.js`, `docs/02-orchestration/ORCHESTRATION.md`):
  - **Проблема:** поле `visual_style` у локаций — dead code. `locations.md` запрещает LLM
    его выдавать (`do NOT add extra fields like visual_style, cinematic_space, default_mood`),
    `create.js` не пишет его в `locations.json` (CHANGELOG 2026-07: «убраны поля-пустышки»).
    Но оставались хвосты: `prompt-builder.js` читал `loc.visual_style` (ветка никогда не
    срабатывала — чистое dead code в сборке image-промпта), а редактор локаций показывал
    всегда пустое поле «визуальный стиль».
  - **Фикс:** удалены `loc.visual_style`-ветка из `buildImagePrompt` (оставлен только
    `loc.description`), поле `visual_style` из `Location` (BookModels.kt), inputCard
    «визуальный стиль» из вкладки «Локации» (EditFragment.kt), строки `field_visual_style`
    (values/values-ru), комментарий `bible.locations[locId].visual_style` из реестра
    зависимостей и `[location_visual_style]` из формулы промпта в ORCHESTRATION.md,
    фикстуры `visual_style` из тестов. Упоминание `visual_style` также убрано из
    промпт-правила `locations.md` (строка запрета лишних полей) — LLM больше не видит
    это поле ни в одном системном промпте.
  - **НЕ тронут `cinematic_space`:** он жив — `create.js` пишет его с фоллбэком
    `loc.name`, а `resolveLocationFromPrompt` использует для fuzzy-матчинга локации.

### Changed

- **Промпт-правило `visuals.md` переписано в позитивной формулировке — убраны отрицания и «оборонительные» ходы**
  (`backend/ai/rules/visuals.md`,
  `docs/07-agents-and-generators/IMAGINATION_UNIT.md`,
  `docs/07-agents-and-generators/IMAGINATION_UNIT_VERIFICATION.md`):
  - **Проблема:** секция «Core philosophy» строилась через противопоставления:
    «not a character», «not necessarily with people», «do NOT invent any»,
    «Never pad a character-less frame». Для LLM это создаёт конкурирующие инструкции
    (информационный шум): каждое «не делай X» усиливает X в контексте модели.
  - **Фикс:** дефиниция Imagination Unit переписана позитивно — «the complete visual
    image a reader forms in their mind», с перечислением возможных образов
    (characters, groups, landscapes, architecture, interiors, objects, memories, dreams,
    imagined visions, symbolic scenes). Ветка «есть участники → character_id / нет
    участников → описать сам образ» переформулирована без запретов.
    «The guiding question»: вместо «do NOT answer what is happening» — «describe the
    visible frame, not the plot». «Character-less units»: убрано «do not add people»
    (избыточно после новой дефиниции).
  - **НЕ тронуты** Character rules, STRICT RULE, FORBIDDEN content, Grounding — там
    отрицания несут инварианты пайплайна: `image.prompt` сканируется регуляркой на
    `character_id`, и по нему инжектятся паспорта персонажей.
  - **Проверки:** `node backend/scripts/dryrun-visuals-iu.js` — 14/14 PASS,
    ALL CHECKS PASSED (якорные фразы `Core philosophy`, `no participants`,
    `WHO exactly is in the frame`, `Character-less units`, `generic collective nouns`
    сохранены). Весь mocha-сьют (723 теста) проходит.

- **Дефолтные `country`/`epoch` книги проброшены агенту разбивки сцен; редактор сцены получил поля `env.country`/`env.epoch`**
  (`backend/ai/rules/scenes.md`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/src/services/agent/bootstrap.js`,
  `frontend/.../EditFragment.kt`,
  `frontend/.../BookModels.kt`,
  `docs/07-agents-and-generators/SYSTEM_PROMPT_RULES_MIGRATION.md`):
  - **Проблема 1 (backend):** правило в `scenes.md` гласило «пиши `country`/`epoch`
    только когда они отличаются от дефолта книги», но дефолт книги (`bible.country` /
    `bible.epoch`) агенту не передавался — он должен был угадывать его из окна текста.
  - **Фикс 1:** новый плейсхолдер `%BOOK_DEFAULT%` в `scenes.md` (секция «Book default
    setting»). `stepCreateScenes` принимает `bookDefault` и подставляет его в промпт;
    когда дефолт неизвестен — пишет «not specified — infer from the text».
    `pipeline-runner.js` строит `bookDefault` из `options.country`/`options.epoch`
    (оба вызова `stepCreateScenes` — включая retry по coverage); `bootstrap.js`
    передаёт `country`/`epoch` из `structure` (шаг 0) в оба вызова `runPipeline`
    (первое окно + последующие). `processCachedScenes` не вызывает `stepCreateScenes`
    (сцены приходят из кеша) — там проброс не нужен.
  - **Проблема 2 (frontend):** в редакторе сцены (селектор → вкладка «Сцена» → секция
    «Локация») не было полей `env.country`/`env.epoch` — задать флешбек/другую страну
    на уровне сцены вручную было нельзя (только глобально, вкладка «Мир»).
  - **Фикс 2:** поля `env.country` и `env.epoch` добавлены в `buildSceneFields`
    (список env-ключей), `readField` и `fieldLabel`; `EnvironmentData` в
    `BookModels.kt` получил поля `country`/`epoch`. Бэкенд уже был готов:
    `PATCH env.X → location.environment.X` (`core-routes.cjs`) и строки
    `field_country`/`field_epoch` уже существовали.

- **`location.description` теперь всегда на английском (категория C)**
  (`backend/ai/rules/locations.md`,
  `backend/tests/lang-instruction.test.js`,
  `docs/07-agents-and-generators/LANGUAGE_ARCHITECTURE.md`):
  - **Проблема:** `locations.md` требовал `description` в `%LANGUAGE%` (русский для
    `language=ru`), но `description` инжектится **verbatim** в финальные промпты:
    `prompt-builder.js` (image) и `video-workflows.js` (video). Русский текст попадал
    в English-only модели (LTX 2.3, Qwen Image).
  - **Фикс:** `description` переведён в категорию C — мандат
    `description` values MUST be written in ENGLISH (вместе с `environment.*`).
    `name` остаётся user-facing (`%LANGUAGE%`). В редакторе пользователь видит
    английское описание — документированный трейд-офф (см. LANGUAGE_ARCHITECTURE.md,
    раздел 7 — будущая кнопка перевода).
  - Fallback `create.js` (`${loc.name} — location from the source text`) уже был
    на английском — не менялся.

- **Отдельный этап Scene Enrichment удалён — обогащение перенесено в разбивку сцен**
  (`backend/ai/rules/scenes.md`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/src/services/agent-prompts.js`,
  `backend/ai/rules/enrich_scenes.md` → удалён,
  `backend/tests/lang-instruction.test.js`):
  - **Зачем:** `stepEnrichScenes()` дублировал работу шага разбивки: title и location.id
    уже генерирует `stepCreateScenes()` (scenes.md: title REQUIRED, location.id REQUIRED),
    а env-override по первым 500 символам текста сцены давал слабый сигнал без контекста
    (сезон/погода часто задаются несколькими сценами раньше). Убран лишний LLM-проход
    (~1 вызов на окно) и риск замены хорошего title на худший по 500 символам.
  - **`scenes.md`:** добавлена секция «Scene environment — override the location's global
    template»: агент разбивки получает глобальные шаблоны локаций (уже были в контексте)
    и для каждой сцены пишет `location.environment` только для отличающихся полей
    (правило «только переопределения», перенесено из enrich_scenes.md; значения —
    ENGLISH, country/epoch — только при отличии от дефолта книги).
  - **`pipeline-steps.js`:** `stepEnrichScenes` удалён; `stepCreateScenes` нормализует
    `location.environment` (только известные поля, непустые значения) и логирует
    `env.override=N/len` — метрика срабатывания override.
  - **`pipeline-runner.js`:** вызовы `stepEnrichScenes` удалены из `runPipeline`
    и `processCachedScenes` (fallback-сцены: title через `extractSceneTitle`, location null
    обрабатывается `resolveSceneLocation` — деградация приемлема на аварийном пути).
  - **`agent-prompts.js`:** `enrich_scenes` убран из RULES, `enriching_scenes` из
    PROGRESS_STAGES.
  - **`lang-instruction.test.js`:** мандат ENGLISH для `environment` проверяется на
    `scenes.md` (вместо удалённого enrich_scenes.md).
  - **Документация:** AGENTS.md, SYSTEM_MAP.md, DATA_FLOW.md, ARCHITECTURE.md,
    SYSTEM_OVERVIEW.md, SCENE_PIPELINE.md, LANGUAGE_ARCHITECTURE.md,
    SYSTEM_PROMPT_RULES_MIGRATION.md, COREFERENCE_RESOLUTION.md, DIALOGUE_TTS_PIPELINE.md
    — упоминания enrichment-шага заменены на environment-override в шаге 3.
  - Принцип: каждый LLM-проход должен окупаться; информация, получаемая в существующем
    вызове, не требует отдельного этапа.

### Added

- **Архитектура языков: язык книги как параметр генерации**
  (`docs/07-agents-and-generators/LANGUAGE_ARCHITECTURE.md`,
  `backend/src/services/agent-prompts.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/src/services/agent/bootstrap.js`):
  - **Правило (RFC, docs/LANGUAGE_ARCHITECTURE.md):** все данные, используемые как вход
    AI-моделей (image.prompt, video.action, паспорта персонажей, environment, voice/TTS
    инструкции), всегда хранятся на английском. Локализуются только user-facing поля
    (scene.title, имена, описания) — по параметру `language` из book.json. Категории
    A (контент/verbatim — не переводится), B (пользовательские — локализуются),
    C (AI-facing — English). Исключение: текст TTS (audio.full_text) — на языке книги.
  - **`agent-prompts.js`:** новые хелперы — `buildLangInstruction(lang)` (значение для
    плейсхолдера `%LANGUAGE%`, напр. `Russian (ru)`), `resolveBookLanguage(draft)`
    (book.language → defaults.language → detectLanguage(sourceText) → 'ru').
  - **`ai/rules/*.md`:** плейсхолдер `%LANGUAGE%` расставлен **точечно** у user-facing
    полей UI-правил (structure: author/title/части/главы; characters: name/description/
    traits; locations: name/description; scenes: title; enrich_scenes: title), а GPU-поля
    внутри них (characters.appearance, locations.environment, enrich.environment)
    получили явный мандат `MUST be written in ENGLISH`. GPU-facing правила (visuals,
    storyboard_polish, video_action_*, passport_reconciliation) — фиксированная
    `Result language: English (en)`; `voice_generation.md` — English для инструкции голоса
    + `TTS output language: %LANGUAGE%` для маркера «Native <Lang> pronunciation».
  - **`pipeline-steps.js`:** 6 текстовых шагов (structure, characters, locations,
    scenes, enrich_scenes, voice_generation) принимают `language` и заменяют плейсхолдер
    `%LANGUAGE%` при сборке промпта (`.replace`). Визуальные шаги (visuals, polish,
    reconcile) параметр не получают — их выход всегда English.
  - **`pipeline-runner.js`:** `runPipeline` и `processCachedScenes` читают
    `options.language` (default 'ru') и пробрасывают в шаги.
  - **`bootstrap.js`:** `resolveBookLanguage(draft)` на входе обоих бутстрапов
    (первое + последующие окна, cached scenes) → `language` в options.
  - Никаких каталогов примеров на каждый язык — KISS, новые языки добавляются
    без изменения кода.
  - Тесты проходят, syntax check OK.

### Fixed

- **Фантомные статусы на экране Generator: зелёный 100% бар давно завершённых задач при открытии страницы**
  (`frontends/mobile/src/state/generateStore.ts`,
  `frontend/app/src/main/java/com/example/animastor/ui/GenerateViewModel.kt`):
  - **Проблема:** при открытии экрана Generator иногда на несколько секунд появлялся
    зелёный прогресс-бар 100% для задачи, завершённой ранее (например, аудио из прошлого
    запуска), затем он исчезал и начинал отображаться прогресс реально активной генерации
    (например, изображений).
  - **Причина:** бэкенд `/progress-panel` намеренно держит недавно завершённые задачи
    ~30с (TERMINAL_RETENTION_MS) и может отдавать активную задачу с готовыми ассетами
    как done — это нужно для показа состояния «Готово». Но клиентский
    `computeProgressRows` (идентичный порт на web и Android) считал ЛЮБОЙ done-ряд,
    увиденный впервые, «только что завершённым» и показывал его зелёным 100% баром 10с
    (COMPLETED_TASK_DISPLAY_MS). На свежем открытии страницы клиент не знал, что задача
    завершилась в ПРОШЛОЙ сессии, и флешил её как свежую. Существующий new-gen gate
    закрывал только флеш сразу после старта новой генерации с этой страницы.
  - **Фикс (клиент, web + Android зеркально):** STALE-DONE GATE в `addFromServer` —
    done-ряд отображается только если задача началась в ТЕКУЩЕЙ сессии просмотра:
    если сессия не стартовала (`timerStartedAt <= 0`) или `started_at` задачи раньше
    старта сессии (с допуском 3с на рассинхрон часов клиент/сервер), ряд пропускается
    ДО записи в ready-floor/completedAt. На открытии страницы показываются только
    активные процессы; зелёный «Done» остаётся только для задач, завершившихся на
    глазах пользователя. Строго отфильтрованные панели уходят в Hidden без финализации
    (SUCCESS/refresh не срабатывают ложно).
  - `tsc --noEmit` + `vite build` — OK.

- **Генерация обложки не запускалась для современных книг (mobile web vs Android расхождение)**
  (`backend/src/routes/book/generation-routes.cjs`,
  `backend/src/routes/book/chunks-routes.cjs`,
  `backend/src/routes/book/progress-panel.cjs`,
  `backend/src/book/index.js`,
  `backend/src/services/chat-engine.cjs`,
  `backend/src/services/source-coverage-audit.js`,
  `backend/tests/generation-routes.test.js`):
  - **Проблема:** при генерации изображений выбранной сцены, если обложка книги отсутствует, её
    генерация не запускалась: не появлялась отдельная строка статуса/прогресса обложки на экране
    «Генератор». Расхождение с Android (там обложка генерировалась) объясняется форматом книги:
    современные lazy-book главы (chapter-utils.js/create.js) хранят id в поле `chapter_id`, а
    legacy parse.js-главы — в поле `chapter`.
  - **Причина:** cover check в `/regenerate` читал только `coverCh.chapter` → для современных книг
    `coverChapterId = undefined` → обложка добавлялась в dirty scenes с `chapter_id: undefined` →
    `targetsForType` отфильтровывал сцену без chapter_id → задача для обложки вообще не создавалась.
    Android выглядел «работающим», потому что тестировался на книгах legacy-формата с полем `chapter`.
  - **Фикс (бэкенд — единое поведение для всех клиентов):** нормализация поля id главы
    `chapter_id ?? chapter` во всех местах чтения глав книги: cover check `/regenerate`,
    cover-подсчёт в `chunks-routes` (assets-state scope), `resolveLabels` в progress-panel (метки
    сцен, включая Cover), `collectScenes`/`collectSceneList` (book/index.js), контекст позиции в
    chat-engine, source-coverage-audit.
  - 2 новых regression-теста (modern `chapter_id` + legacy `chapter`); 723 теста проходят.

- **Кнопка «Генератор» в нижней навигации: зелёная индикация SUCCESS больше не зависает навсегда**
  (`frontends/mobile/src/state/generateStore.ts`,
  `frontends/mobile/src/app/AppShell.tsx`):
  - **Проблема:** после завершения генерации зелёная индикация (пульс 12с → сплошной
    зелёный 10с) иногда оставалась навсегда и сбрасывалась только при повторном
    открытии экрана «Генератор».
  - **Причина:** web-порт скопировал Android-воркараунд `updateNavIconStatus`
    (пере-применение статуса на переключении вкладок, нужное там из-за того, что
    Material Components теряет кастомный tint/pulse при re-layout). В вебе CSS-пульс
    при навигации не теряется, но `rearmSuccessStatusTimer` при каждом переключении
    вкладки перезапускал 22-секундный таймер авто-сброса, продлевая зелёный индикатор
    бесконечно. Плюс единственный `setTimeout` мог задерживаться/теряться в фоновой
    вкладке.
  - **Фикс:** авто-сброс SUCCESS→IDLE привязан к метке времени `successSince`
    (момент перехода в SUCCESS), а не к «сейчас» при каждом arm — плюс
    self-healing watchdog (интервал 1с) возвращает иконку в IDLE в течение ~1с после
    окончания окна 22с, даже если таймер был задержан браузером. Эффект re-arm на
    смене маршрута убран из `AppShell` (в вебе пульс не теряется при навигации).
    Дополнительно: в ветке `computeProgressRows` «нет воркеров» статус RUNNING
    сбрасывается в IDLE, если генерация завершилась, пока страница была закрыта
    (иконка не остаётся пульсировать с пустым прогрессом).
  - `tsc --noEmit` + `vite build` — OK.

---

## [Unreleased] — 2026-07-31

### Added

- **Scene Character Overrides — перекрытие паспортов персонажей на уровне сцены**
  (`frontend/.../EditFragment.kt`, `frontend/.../BookModels.kt`,
  `backend/src/services/prompt-dependency-registry.js`,
  `backend/src/workflows/video/video-workflows.js`,
  `backend/tests/scene-passport-patch.test.js`):
  - **Паттерн:** тот же принцип, что у локаций — у сцены появилось поле
    `passport: { <charId>: { base_appearance, detailed_appearance, clothing_base,
    clothing_details, video_tokens } }`. При генерации `resolvePassport()` берёт
    перекрытие сцены с наивысшим приоритетом; неперекрытые поля остаются из
    глобального паспорта персонажа.
  - **`prompt-dependency-registry.js`:** `scene.passport` добавлен в `SCENE_FIELDS`
    (layers image + video, без audio) — изменение перекрытия помечает сцену на
    перегенерацию image+video.
  - **`video-workflows.js`:** `buildVideoPrompt` читает `scene.passport[id].video_tokens`
    с приоритетом над глобальным `passport.video_tokens` персонажа.
  - **Frontend (вкладка «Сцена» селектора):**
    - Таб разделён на логические секции: **Общие** (chapter_id, chapter_title, scene_id,
      scene_title, type, style) → **Персонажи** (participants + перекрытия) →
      **Локация** (location.id, env.*).
    - В секции «Персонажи» — блоки **«Перекрытия персонажей»**: поле `character id`
      + 5 полей паспорта. Блок считается использованным, когда заполнен ID **и** хотя
      бы одно поле — тогда ниже авто-добавляется следующий пустой блок; всегда остаётся
      один свободный; лишние пустые схлопываются; количество заполненных блоков
      ограничено числом участников сцены (`participants`).
    - Сохранение: ключи `passport.<charId>.<field>` уходят **отдельным** PATCH-запросом
      **без `unit_id`** (основной PATCH с `unit_id` маршрутизирует поля в юнит);
      diff против текущих перекрытий сцены, очищенные поля отправляются как `''`
      и становятся `null` на сервере (фоллбэк на глобальный паспорт); оптимистичное
      локальное обновление без перезагрузки.
  - **`BookModels.kt`:** `Scene.passport: Map<String, CharPassport>?`.
  - 7 новых тестов (PATCH-флоу, bookDiff dirty layers, resolvePassport override/fallback);
    687 тестов проходят, frontend `compileDebugKotlin` OK.

- **Система локаций: глобальный `environment` как fallback + редактор локаций на фронте**
  (`backend/src/image/prompt-builder.js`,
  `backend/src/workflows/video/video-workflows.js`,
  `backend/ai/rules/locations.md`,
  `backend/ai/rules/enrich_scenes.md`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/book/lazy-book/create.js`,
  `backend/src/routes/book/core-routes.cjs`,
  `backend/src/services/prompt-dependency-registry.js`,
  `frontend/.../BookModels.kt`,
  `frontend/.../EditFragment.kt`,
  `frontend/.../BackendApi.kt`,
  `frontend/.../Repository.kt`,
  `frontend/.../strings.xml`, `frontend/.../values-ru/strings.xml`):
  - **Паттерн:** у каждой локации в `locations.json` появился глобальный `environment`
    (time, season, lighting, weather, mood, atmosphere) — шаблон типичного состояния.
    При генерации промпта он работает как фоллбэк, а `scene.location.environment`
    перекрывает его **по-полю** (тот же принцип, что с паспортами персонажей).
  - **`prompt-builder.js` / `video-workflows.js`:** мёрж `locations[locId].environment`
    + `scene.location.environment` на этапе чтения промпта (read-only, дешёвый).
  - **`locations.md`:** агент извлекает `name` + `environment` локаций.
  - **`enrich_scenes.md`:** правило «писать только переопределения» — если поле сцены
    совпадает с шаблоном локации, оно опускается (система подставит фоллбэк).
  - **`pipeline-steps.js`:** `buildLocationsContext()` показывает агенту дефолтный
    environment каждой локации (в 4 шагах пайплайна).
  - **`create.js`:** локации сохраняют `name` + `environment` (бэкфилл имени для
    существующих локаций без него).
  - **`core-routes.cjs`:** новый `PATCH /api/v1/book/:bookId/locations/:locationId`
    с `setDeep`, `bookDiff`-reconcile и bump версий затронутых сцен — изменение
    шаблона локации перегенерирует image+video всех её сцен.
  - **`prompt-dependency-registry.js`:** label `bible.locations` уточнён (включает
    `environment` локаций).
  - **Frontend:**
    - `BookModels.kt` — `Location.environment: EnvironmentData?`, `EnvironmentData.season`,
      удалено мёртвое `default_mood`.
    - `EditFragment.kt` — вкладка «Локации»: **name жирным**, секция «Окружение»
      с 6 полями (time/season/lighting/weather/mood/atmosphere), сохранение по каждой
      локации через `patchLocation` (ключи `loc.<id>.*`), оптимистичный апдейт
      с корректной очисткой полей (`'' → null`).
    - `BackendApi.kt` / `Repository.kt` — метод `patchLocation`.
    - Строки: добавлены `field_environment/time/season/lighting/weather/mood/atmosphere`,
      удалён `field_default_mood`.
  - 3 новых теста на фоллбэк environment; 676 тестов проходят, frontend
    `compileDebugKotlin` OK.

---

## [Unreleased] — 2026-07-29

### Fixed

- **AI Editor mode: сырые `<tool_call>` теги в чате + пустой ответ при tool calls**
  (`backend/src/routes/ai-routes.cjs`,
  `frontend/.../AiAssistantFragment.kt`,
  `frontend/.../AiChatModels.kt`,
  `frontend/.../ChatMessage.kt`):
  - **Проблема:** AI-модели при вызове `edit_book` возвращали `content: null`
    и `<tool_call>` маркеры. Фронтенд отображал пустую строку или сырые
    `tool_call>` теги. `edit_book` выполнялся, но пользователь не видел ни
    результата, ни ошибки.
  - **Фикс (backend):** стриппинг `<tool_call>` тегов из reply; при пустом
    content генерируется понятное сообщение (`✅ Changes applied: N patch(es)`
    или `⚠️ Edit error: ...`). Устранена двойная валидация `applyPatches`.
  - **Фикс (frontend AiChatModels.kt):** добавлены `toolResults` и
    `patchesApplied` в `AiChatResponse`.
  - **Фикс (frontend AiAssistantFragment.kt):** обработка tool_results —
    если reply пустой, формируется сообщение из результатов вызова
    инструментов.
  - **Фикс (frontend ChatMessage.kt):** fallback-стриппинг `<tool_call>`
    тегов в markdown-рендерере.
  - Syntax check OK.

- **F1: sync asset.audio → FAILED in recoverAudioOrchStates (2 missing branches)**
  (`backend/src/runtime/reconciliation-engine.js`):
  - **Проблема:** R3-патч синхронизировал asset.audio после `setDone` (MERGING→DONE),
    но две другие ветки recoverAudioOrchStates (GENERATING/WAITING_CHUNKS→FAILED
    и MERGING→FAILED) не синхронизировали asset.audio → FAILED после `setFailed`.
    При рестарте backend сцена оказывалась в DIRTY без записи об AUDIO_FAILED в
    журнале — расследовать инциденты было сложно.
  - **Фикс:** добавлен `unsafeRestoreAssetState('audio', FAILED)` после каждого
    `audioOrch.setFailed()` в recoverAudioOrchStates — по аналогии с R3.
  - 598 тестов проходят.

- **F2: redundant raw audioOrch.setFailed removed from /gpu/task/error + added in failStage**
  (`backend/src/routes/generation-routes.cjs`,
  `backend/src/orchestration/orchestrator.js`):
  - **Проблема:** в `/gpu/task/error` был прямой вызов `audioOrch.setFailed()`
    перед `orchestrator.failStage()`. Между ними — окно, где audio-orch FAILED,
    а asset.audio ещё GENERATING. chunk-specific причина терялась, в journal
    писался только общий `worker_error`.
  - **Фикс:** raw `audioOrch.setFailed` удалён из роута. `failStage` фасада
    теперь сам синхронизирует audio-orch phase → FAILED для stage='audio'.
  - 598 тестов проходят.

- **F4: legacy workers field comment in progress-panel.cjs header**
  (`backend/src/routes/book/progress-panel.cjs`):
  - Добавлен комментарий, что JSON-поле "workers" в API-ответе legacy,
    retained for backward compatibility — предотвращает случайное переименование.
  - 598 тестов проходят.

- **W1: resetScenes — try/catch гарантирует addSceneToActiveIndex при ошибке markDirty**
  (`backend/src/orchestration/orchestrator.js`):
  - **Проблема:** `markDirty` (шаг 8) бросал исключение → `addSceneToActiveIndex`
    (шаг 9) не выполнялся → сцены исчезали из active index → scheduler их не видел →
    сцены зависали навсегда.
  - **Фикс:** `markDirty` обёрнут в try/catch. При runtime-ошибке (PG failure, Redis
    timeout) логируется `warn`, `marked` = `{ marked: 0 }`, и выполнение продолжается.
    `addSceneToActiveIndex` (шаг 9) и journal (шаг 10) выполняются всегда.
    Проверка `bookDiff` оставлена снаружи try/catch — programming error падает жёстко.
  - 598 тестов проходят.

### Added

- **R1: validateAssetTransition + journal events в setScene* (4 функции)**
  (`backend/src/orchestration/orchestrator.js`, `backend/src/orchestration/event-journal.js`):
  - `setScenePending`, `setSceneGenerating`, `setSceneAllReady`, `setScenePlaceholder`:
    каждая теперь читает текущее состояние, вызывает `validateAssetTransition`, при
    невалидном переходе пишет `INVALID_STATE_CALLBACK` в journal, после успешной записи —
    `SCENE_PENDING/GENERATING/ALL_READY/PLACEHOLDER`.
  - Добавлены 4 новых EventType: `SCENE_PENDING`, `SCENE_GENERATING`, `SCENE_ALL_READY`,
    `SCENE_PLACEHOLDER`.
  - Все callers продолжают звать те же методы — контракт не сломан.

- **R3: sync asset state после audioOrch.setDone() в recoverAudioOrchStates**
  (`backend/src/runtime/reconciliation-engine.js`):
  - При MERGING→DONE recovery: после `audioOrch.setDone()` теперь вызывается
    `state.unsafeRestoreAssetState(audio, READY)`. Закрывает пробел в инварианте
    `audio-orch.DONE ⇔ asset.audio.READY`.

- **R6: Тест на audio-orch инвариант**
  (`backend/tests/orchestration-stabilization.test.js`):
  - 3 теста: (1) completeStage(audio) с ok → asset READY, (2) failStage(audio) → asset
    FAILED→PENDING, (3) completeStage(audio) с ok:false → ноль writes.
  - 598 тестов проходят.

### Changed

- **R7: bookDiff обязательный в resetScenes**
  (`backend/src/orchestration/orchestrator.js`):
  - Удалён неатомарный fallback (markDirtyScene в цикле).
  - Теперь `if (!bookDiff) throw new Error(...)` — жёсткий контракт.

---

## [Unreleased] — 2026-07-24

### Fixed

- **Worker icon logic: неверное отображение иконок в GenerateFragment**
  (`frontend/.../GenerateFragment.kt`):
  - **Проблема:** когда worker есть (total > 0) но не активен (active == 0), иконка показывалась
    перечёркнутой (iconInactiveRes), будто worker отсутствует.
  - **Фикс:** `updateSectionHeader()` теперь принимает `isEnabled`. Показывает normal-иконку
    (без пульсации) когда `total > 0 && isEnabled`. Перечёркнутая иконка только при `total == 0`
    или выключенном переключателе.

- **Pulse-анимация продолжалась после потери соединения с GPU**
  (`frontend/.../MainActivity.kt`):
  - **Проблема:** при ошибке `getWorkerCounts()` catch-блок только выставлял "?", но не
    отменял pulse-анимацию — иконки продолжали пульсировать.
  - **Фикс:** catch отменяет все pulseAnimators + сбрасывает tint/alpha чипов.

- **Cover-воркеры не отображались в секции Image; Video шёл в Image контейнер**
  (`frontend/.../GenerateFragment.kt`):
  - **Проблема:** `renderWorkersToSections()` не маршрутизировал "cover" тип никуда (отбрасывался),
    а "video" ошибочно шёл в imageContainer.
  - **Фикс:** `"cover" → imageContainer` (теперь "Генерация обложки" и "Генерация изображений"
    показываются в одной секции); `"video" → videoContainer`.

- **VBook button text теперь зависит от реального содержимого книги**
  (`frontend/.../GenerateFragment.kt`):
  - **Проблема:** `updateVBookButtonText()` использовал локальный `_vbookWindowGenerated` флаг,
    который становился true только после первого клика. При открытии книги с уже готовыми сценами
    кнопка всё равно показывала "Generate VBook" вместо "Generate VBook Next".
  - **Фикс:** проверка `bookData?.chapters?.any { has scenes }` — реальное содержимое.
    Удалён мёртвый `_vbookWindowGenerated`.

- **VBook секция пульсировала при генерации аудио**
  (`frontend/.../GenerateFragment.kt`, `backend/.../generation-routes.cjs`,
  `backend/.../ai-service.js`, `frontend/.../WorkerCounts.kt`):
  - **Проблема:** VBook header использовал `counts.audio` / `counts.active_audio` — при генерации
    аудио VBook иконка пульсировала, хотя VBook не был запущен.
  - **Фикс (бэкенд):** `/api/v1/worker/counts` теперь возвращает `vbook` и `active_vbook`.
    `vbook` = 1 если LLM API жив (ключ + квота), 0 если нет. `active_vbook` = 1 если есть
    running agent session.
  - **Фикс (ai-service.js):** добавлена `checkAIHealth()` — минимальный `POST /chat/completions`
    с `max_tokens=1` для реальной проверки валидности ключа и наличия квоты. Кеш 60s.
  - **Фикс (WorkerCounts.kt):** добавлены поля `vbook`, `active_vbook`.
  - **Фикс (GenerateFragment.kt):** VBook читает `counts.vbook`/`counts.active_vbook` с бэкенда.

- **Пропал диалог выбора Scope перед генерацией**
  (`frontend/.../GenerateFragment.kt`, `frontend/.../dialog_generate_scope.xml`):
  - **Проблема:** Generate на Audio/Image/Video сразу запускал `whole_book` без диалога.
  - **Фикс:** `showScopeDialog()` восстановлен. Показывает: Current Scene → Current Chapter →
    **From This Scene Onward** (новый) → Whole Book.
  - Scope `from_current_scene` добавлен в RadioGroup, маппинг на бэкендовое значение.
  - Также добавлен вызов диалога в `onGenerateAllClicked()`.

- **cancelGeneration не закрывал SSE-канал**
  (`frontend/.../GenerateViewModel.kt`):
  - **Проблема:** `cancelGeneration()` не вызывал `stopProgressStream()` — SSE оставался открыт.
  - **Фикс:** добавлены `stopProgressStream()` + `resetWorkerState()` в cancelGeneration.

- **Kotlin warning: неиспользуемые параметры `_chId`, `_scId`**
  (`frontend/.../GenerateFragment.kt`):
  - **Фикс:** переименованы в `_, _` (стандартная Kotlin конвенция).

### Added

- **Новый экран Generate — вся генерация на отдельном экране**
  (`frontend/.../GenerateFragment.kt`, `frontend/.../fragment_generate.xml`,
  `frontend/.../GenerateViewModel.kt`, `frontend/.../MainActivity.kt`,
  `frontend/.../FileFragment.kt`, `frontend/.../strings.xml`):
  - **Экран Generate** — новый фрагмент с секциями VBook, Audio, Image, Video.
    Верхняя панель: Book / Chapter / Scene / Imagination Unit (как на других экранах).
  - **Глобальная секция** — кнопки Generate All / Stop All в самом верху.
  - **Generate VBook Next** — после первого окна кнопка меняет текст на «Generate VBook Next».
    Каждое следующее нажатие запускает следующее окно сцен вручную.
  - **Worker-тогглы** — VBook Switch (всегда включён), Audio / Image / Video Switch
    с пульсацией иконок при активных воркерах.
  - **Кнопка Generate в тулбаре** — всегда активна, открывает экран Generate (не запускает генерацию).
  - **TXT импорт больше не запускает авто-генерацию** — после импорта пользователь переходит
    на экран Generate и сам решает, когда нажимать Generate VBook / Generate All.
  - **WindowTriggerManager отключён** — автоматический запуск следующего окна при активации
    последнего IU удалён. Только ручное нажатие Generate VBook Next.
  - Build: frontend BUILD SUCCESSFUL.

- **Per-worker stop buttons + Cancel All + backend per-type cancel API**
  (`frontend/.../item_worker_progress.xml`, `frontend/.../activity_main.xml`,
  `frontend/.../strings.xml`, `frontend/.../GenerateViewModel.kt`,
  `frontend/.../MainActivity.kt`, `frontend/.../BookModels.kt`,
  `frontend/.../BackendApi.kt`, `frontend/.../Repository.kt`,
  `backend/src/routes/book/generation-routes.cjs`,
  `backend/src/routes/book/progress-panel.cjs`,
  `backend/src/runtime/dispatch-engine.js`):
  - **Backend: per-type cancel API** (`POST /api/v1/book/{bookId}/cancel-worker`):
    - Cancels only the specified worker type (audio/image/video/cover/vbook) without affecting others.
    - Stores cancelled type in Redis set `animastor:cancelled-workers:{bookId}`.
    - For GPU types: clears dispatch leases + quotas only for that stage via
      `clearLeasesForBookByStage()`. Does NOT clear GPU hub queues (non-cancelled types keep jobs).
    - For cover: cancels audio+image dispatches.
    - For vbook: sets agent_sessions status to 'cancelled' in Postgres.
    - /regenerate now clears the cancelled-workers set.
  - **Backend: progress-panel returns `cancelled` flag** — reads `animastor:cancelled-workers:{bookId}`
    and sets `cancelled: true` on each worker entry.
  - **Backend: `clearLeasesForBookByStage()`** in dispatch-engine.js — cancels leases for a specific
    stage across all active scenes, leaving other stages intact.
  - **Frontend: simplified state management** — `_cancelledWorkers` set and `isWorkerCancelled()`
    removed from `GenerateViewModel`. Frontend no longer tracks cancellation state locally.
    `cancelWorker(type)` calls the backend API and lets the server handle cancellation.
  - **Frontend: per-row stop button** — each worker progress row has a small square ImageButton
    with stop icon (tinted cinema_error). Click opens PopupMenu with «Отменить». Row highlights
    semi-transparent red while popup is open. ProgressWorker model now includes `cancelled: Boolean`.
  - **Frontend: cancelled state rendering** — cancelled workers show muted red "Done — WorkerName"
    row with 0% progress, hidden stop button. `WorkerUi` has `cancelled: Boolean` field.
  - **Frontend: Generate button simplified** — always shows "GENERATE", never toggles to CANCEL.
    Can start new generation while another is running (no `_isRegenerating` guard).
  - **Frontend: Cancel All button** — red-outlined MaterialButton with stop icon appears right of
    Generate button when any generation is active. Shows confirm dialog before calling `cancelGeneration()`.
  - Build: frontend BUILD SUCCESSFUL, 577/578 backend tests pass (1 pre-existing failure).

- **trigger-next-window создавал бесконечный цикл — возвращал triggered:true после cancelled, фронт вызывал снова**
  (`backend/src/routes/book/import-routes.cjs`):
  - **Проблема:** trigger-next-window проверял статус ПОСЛЕДНЕЙ agent_session. Если cancel-worker отменил старые сессии, но bootstrapNextWindow создал новую (status=running), проверка `=== 'cancelled'` не срабатывала. Код вызывал bootstrapNextWindow через setImmediate (которая возвращала all_done через Redis check), НО ответ фронту уже был отправлен как `triggered: true`. Фронт видел `triggered: true` и вызывал trigger-next-window снова — бесконечный цикл.
  - **Фикс:** Redis `cancelled-workers:{bookId}` проверка для 'vbook' добавлена в ОБА пути trigger-next-window (TXT agent path + VBook/windowGenerator path) ДО вызова bootstrapNextWindow или создания gen_session. При cancelled возвращает `{ triggered: false, all_done: true }`, разрывая цикл.

- **VBook агент не убиваем — window-generator.cjs перезаписывал cancelled на failed и не передавал redis в bootstrapNextWindow**
  (`backend/src/services/window-generator.cjs`):
  - **Проблема:** `window-generator.cjs` вызывал `bootstrapNextWindow(bookId, progress)` БЕЗ `redis`, из-за чего Redis cancelled-workers проверка в bootstrap.js пропускалась. Хуже того: catch-блок ВСЕГДА ставил `status='failed'`, перезаписывая `cancelled`. После этого `trigger-next-window` не находил cancelled сессии и запускал новые окна — бесконечный цикл.
  - **Фикс:** импортирован `isBookCancelled` из agent-session. `redis` передаётся в `bootstrapNextWindow(bookId, progress, null, redis)`. Catch-блок проверяет `err.code === 'SESSION_CANCELLED' || isBookCancelled(bookId)` — если cancelled, сохраняет `status='cancelled'`.

### Fixed

- **Stale cancelled sessions убивали новую VBook генерацию — isBookCancelled находил старую cancelled сессию**
  (`backend/src/services/agent/bootstrap.js`):
  - **Проблема:** `isBookCancelled()` в `checkCancelled()` (LEVEL 2) искал ЛЮБУЮ сессию
    со `status='cancelled'` для этой книги в PostgreSQL. Если пользователь когда-то нажал Stop,
    cancelled-статус оставался в БД навсегда. При новом старте VBook после извлечения персонажей
    `checkCancelled()` находил старую cancelled-сессию → SESSION_CANCELLED → агент падал.
    Фронтенд видел `active: false`, через 2 поллинга ставил COMPLETED (100%),
    `applyGenerationResults()` запускался без сцен → тихий return. Пользователь видел
    100% прогресс и пустую структуру.
  - **Фикс:** перед созданием новой сессии в `bootstrapWithAgent()` чищу старые cancelled-сессии:
    `UPDATE agent_sessions SET status='failed' WHERE book_id=$1 AND status='cancelled'`.
  - Фронтенд: убран `VBookStage.FAILED` (вызывал краш приложения).

- **VBook Stop не останавливал агента — checkCancelled проверял sessionId, а новая сессия имела status=running**
  (`backend/src/services/agent-session.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/src/services/agent/bootstrap.js`,
  `backend/src/routes/book/import-routes.cjs`):
  - **Проблема:** `checkCancelled()` проверял `isSessionCancelled(sessionId)` — статус ТЕКУЩЕЙ сессии. Но cancel-worker отменяет ВСЕ сессии book_id. Если `bootstrapNextWindow` создавал НОВУЮ сессию ПОСЛЕ cancel, новая сессия имела status='running', и `checkCancelled()` не видел отмены.
  - **Фикс (agent-session.js):** добавлена `isBookCancelled(bookId)` — проверяет наличие ЛЮБОЙ cancelled сессии для книги.
  - **Фикс (pipeline-runner.js):** `checkCancelled()` проверяет ДВА условия: `isSessionCancelled(sessionId)` И `isBookCancelled(bookId)`. Если найдена отмена на уровне книги — обновляет и текущую сессию до 'cancelled'.
  - **Фикс (bootstrap.js):** `bootstrapNextWindow()` проверяет Redis `cancelled-workers:{bookId}` на 'vbook' ДО создания новой сессии.
  - **Фикс (import-routes.cjs):** `trigger-next-window` проверяет `status === 'cancelled'` наравне с `'completed'`.
  - 578/578 тестов проходят.

### Fixed

- **VBook Stop/Cancel All не останавливали VBook генерацию — агент продолжал работу**
  (`backend/src/services/agent-session.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/src/services/agent/bootstrap.js`,
  `backend/src/routes/book/generation-routes.cjs`):
  - **Проблема:** per-worker stop и Cancel All не останавливали VBook генерацию.
    Cancel-worker проставлял `status='cancelled'` в БД, но агент не проверял этот статус
    между шагами AI пайплайна. `bootstrapNextWindow` не проверял cancelled-статус предыдущей
    сессии и создавал новую с `status='running'`, которая игнорировала отмену. Глобальный
    cancel-generation вообще не отменял VBook.
  - **Фикс (`agent-session.js`):** добавлена `isSessionCancelled(sessionId)`.
  - **Фикс (`pipeline-runner.js`):** `checkCancelled()` между ВСЕМИ шагами пайплайна.
    При cancelled статусе кидает `SESSION_CANCELLED`.
  - **Фикс (`bootstrap.js`):** catch-блоки не перезаписывают `cancelled` на `failed`.
    `bootstrapNextWindow` проверяет `prevStatus === 'cancelled'`.
  - **Фикс (`generation-routes.cjs`):** глобальный `cancel-generation` теперь тоже отменяет
    VBook agent sessions.
  - 578/578 тестов проходят.

- **Cancel All кнопка — красная подсветка строки держится только мгновение**
  (`frontend/.../MainActivity.kt`):
  - **Проблема:** при открытии PopupMenu красная подсветка строки пропадала через ~1.5с
    при следующем цикле поллера (`renderWorkers()` сбрасывал фон в TRANSPARENT).
  - **Фикс:** добавлены `_highlightedWorkerType` и `_highlightColor`. `renderWorkers()`
    восстанавливает подсветку в каждом цикле для строки с открытым поп-апом.

### Changed

- **Cancel All кнопка переделана на квадратную тёпло-красную с иконкой стоп**
  (`frontend/.../activity_main.xml`, `frontend/.../colors.xml`,
  `frontend/app/src/main/res/drawable/ic_cancel_bg.xml`):
  - **Проблема:** Cancel All была текстовой кнопкой с красным контуром (MaterialButton).
    Не вписывалась в общий дизайн.
  - **Фикс:** FrameLayout 36х36dp со скруглённой прямоугольной тёпло-красной подложкой
    (ic_cancel_bg.xml, cinema_cancel = #E55353), иконка ■ Stop (18dp, белая).
    Ripple-эффект через selectableItemBackgroundBorderless.

- **Prompt Profiles — model-specific правила промптинга вынесены из хардкода в скилл-файлы**
  (`backend/src/services/ai-loader.js`, `backend/src/services/prompt-profile-loader.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent/pipeline-runner.js`,
  `backend/src/routes/connector-routes.cjs`,
  `data/connectors/*.json`,
  `frontend/.../SettingsFragment.kt`, `frontend/.../fragment_settings.xml`,
  `frontend/.../strings.xml`, `frontend/.../BackendApi.kt`, `frontend/.../ConnectorModels.kt`):
  - **Проблема:** правила промптинга для LTX 2.3 (temporal/dynamic, reference image = identity)
    были зашиты в JS-константы `SYSTEM_PROMPTS.video_action_reconciliation` и
    `video_action_polish` в `agent-prompts.js`. При добавлении новой модели (Veo, V1, Kling, Wan)
    требовалось менять код агента.
  - **Решение:** модель-специфичные правила промптинга хранятся как markdown-файлы в
    `backend/ai/skills/{type}/{profile}.md` и загружаются агентом перед генерацией промпта.
  - **Скилл-файлы (новые):**
    - `backend/ai/skills/video/ltx-2.3.md` — LTX 2.3 I2V: temporal-only, camera vocabulary,
      motion vocabulary, reference image = identity.
    - `backend/ai/skills/image/qwen-image.md` — Qwen Image: natural language, spatial arrangement,
      composition-first ordering.
    - `backend/ai/skills/audio/qwen-tts.md` — Qwen TTS: clean text, proper punctuation.
  - **ai-loader.js:** рекурсивный обход поддиректорий (".md" в `video/`, `image/`, `audio/`),
    ключи вида `"video/ltx-2.3"`. `getDirMtime` теперь рекурсивный.
  - **prompt-profile-loader.js:** новый модуль — `getVideoProfile()`, `getImageProfile()`,
    `buildSkillSection()` для инъекции скилла в system prompt.
  - **pipeline-steps.js:** 4 шага (`stepCreateVisuals`, `stepReconcileVideoActions`,
    `stepPolishStoryboard`, `stepPolishVideoActions`) — читают `promptProfiles` из параметров
    и inject скилл-секцию перед основным промптом.
  - **pipeline-runner.js:** передаёт `options.promptProfiles` во все шаги (по умолчанию
    `undefined` — система работает без изменений, постепенный rollout).
  - **Connector profile:** в каждый `data/connectors/*.json` добавлено поле `profile`:
    `videoProfile: "ltx-2.3"`, `imageProfile: "qwen-image"`, `audioProfile: "qwen-tts"`.
  - **API endpoint:** `GET /api/v1/connectors/profiles` — агрегированные профили по типам.
  - **Frontend:**
    - `fragment_settings.xml` — секция Prompt Profiles (Audio → Image → Video) над Workflow Manager.
    - `SettingsFragment.kt` — загрузка профилей через API при открытии настроек.
    - `BackendApi.kt` / `ConnectorModels.kt` — модель `ConnectorProfilesResponse`.
  - **Design doc:** `docs/07-agents-and-generators/AGENT_PROMPT_PROFILES.md`.
  - 577/578 тестов проходят (1 pre-existing failure).

### Fixed

- **IU тайминги диалоговых юнитов: text_length считался от audio.text вместо unit.text**
  (`backend/src/image/iu-processor.js`):
  - **Проблема:** `saveIUMetadata()` использовал `unit.audio?.text || unit.text || ''` для `iuText`.
    Для диалоговых юнитов `audio.text` содержал только реплику без атрибуции ("Дайте нарзану" = 13 символов),
    а `unit.text` — полный текст с репликой ("— Дайте нарзану, — попросил Берлиоз." = 39 символов).
  - **Следствие:** `text_length` в PG был в 3-4 раза короче реального → при пересчёте IU таймингов
    в `handleAudioCompleted()` диалоговые юниты получали непропорционально мало времени (5% вместо 9.5%,
    4.6% вместо 16.1% и т.д.). Первый нарративный юнит забирал 78.2% длительности сцены вместо 49.9%.
  - **Почему баг проявлялся не сразу:** `saveIUMetadata` вызывается при генерации IU image (асинхронный
    шаг, может выполняться через часы после импорта). До этого момента сториборд/timings endpoint
    держал в PG правильные значения из `unit.text`. После IU image generation данные перезаписывались
    неправильными — тайминги ломались.
  - **Фикс:** `const iuText = unit.text || '';` — всегда использовать `unit.text` (полный текст).
    Комментарий с объяснением добавлен.
  - Баг жил с 12 июля 2026 (коммит `d5d59a4` — «iu.audio: first phase of modal refactoring»).
  - 577/578 тестов проходят (1 pre-existing failure в audio stall detection).

### Added

- **Разделение post-processing: два новых шага для video.action**
  (`backend/src/services/agent-prompts.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent/pipeline-runner.js`):
  - **Проблема:** `video.action` всегда равнялся `image.prompt` — оба пост-процессинговых шага
    (`stepReconcilePassports`, `stepPolishStoryboard`) перезаписывали `video.action` значением
    `image.prompt`, полностью теряя семантику temporal/dynamic.
  - **Фикс бага:** в `stepReconcilePassports` и `stepPolishStoryboard` `video.action` теперь
    сохраняется: `original.video?.action || mergedPrompt` вместо `mergedPrompt`.
  - **Шаг A — `stepReconcileVideoActions` (новый):** Простой положительный промпт.
    Исправляет `video.action`: убирает static composition, оставляет только temporal/dynamic
    (жесты, движения, camera motion, delivery cues). Работает по одному юниту.
  - **Шаг B — `stepPolishVideoActions` (новый):** Перепроверка концепции + согласование ряда.
    Смотрит последовательность video.actions: непрерывность жестов, соответствие сюжету,
    эмоциональная дуга, кросс-сценные переходы. Работает со всеми юнитами окна (≥2).
  - **Новые системные промпты:** `video_action_reconciliation` и `video_action_polish`
    в `agent-prompts.js`.
  - **Итоговый поток:** `createVisuals` → `passportReconcile (image)` → `videoReconcile` →
    `storyboardPolish (image)` → `videoPolish`.
  - 577/578 тестов проходят (1 pre-existing failure в audio stall detection).

- **Аудио-прогресс: expected_count-based total + таймер выполнения**
  (`backend/src/routes/book/progress-panel.cjs`,
  `frontend/.../GenerateViewModel.kt`, `frontend/.../MainActivity.kt`,
  `frontend/.../activity_main.xml`):
  - **Проблема:** прогресс генерации аудио считался по количеству GPU-чанков (TTS сегментов).
    Total = количество всех chunk ID в Redis. Каждый новый чанк увеличивал total на 1
    (напр. 25 → 30 → 34), прогресс дёргался, в конце показывал некорректные значения.
  - **Фикс (backend):** Прогресс аудио переведён на `expected_count`-базу.
    Каждая сцена при диспатче сохраняет `expected_chunk_count` в чанк-метаданных
    (устанавливается один раз, не меняется). В `/progress-panel`:
    `total = сумма expected_count по уникальным сценам` — растёт только при появлении
    НОВОЙ сцены (напр. +5 за раз), а не на каждый отдельный чанк.
    `ready = количество готовых чанков` (как было).
    Добавлена защита от NaN в `parseInt`.
  - **Фикс (frontend):** Добавлен клиентский таймер выполнения — `elapsedSeconds` StateFlow
    в `GenerateViewModel.kt`. Стартует при `startGeneration().onSuccess`, стопается при
    `applyGenerationResults()` / `cancelGeneration()` / `closeBook()`.
    `resetWorkerState()` не трогает таймер. В `MainActivity.kt` — lifecycleScope-подписка,
    формат `HH:MM:SS`, показывается в `generationTimerRow` над списком воркеров.
  - **Layout:** `activity_main.xml` — `generationTimerRow` с `generationTimer` TextView
    внутри `generationProgressContainer`.
  - 12/12 тестов проходят, syntax check OK.

- **Таймер: переезд в строку воркера + переделка на прямой polling**
  (`frontend/.../GenerateViewModel.kt`, `frontend/.../MainActivity.kt`,
  `frontend/.../item_worker_progress.xml`):
  - **Проблема 1:** таймер висел отдельной строкой (`generationTimerRow`) над воркерами,
    слева. Должен быть в правом углу каждой строки воркера.
  - **Проблема 2:** таймер всегда показывал `00:00:00` — корутина в ViewModel (StateFlow +
    `timerJob`) отменялась до первого инкремента, значение застывало на 0.
  - **Фикс (таймер):** Вся логика таймера перенесена из ViewModel в MainActivity.
    `_elapsedSeconds` StateFlow + корутина заменены на `@Volatile var timerStartedAt: Long`.
    `startTimer()` просто сохраняет `System.currentTimeMillis()`, `stopTimer()` сбрасывает в 0.
    MainActivity в `lifecycleScope` запускает `while(true) { delay(500); elapsed = (now - start) / 1000 }`
    — читает `viewModel.timerStartedAt` напрямую, без промежуточных корутин и StateFlow.
    Таймер не может быть отменён, так как MainActivity владеет циклом.
  - **Фикс (позиция):** `item_worker_progress.xml` — добавлен `workerTimer` TextView справа от
    `workerPercent`. `generationTimerRow` скрыт при показе воркеров (оставлен для DoneRow).
    Timer observer обновляет `workerTimer` во всех видимых строках каждые 500ms.
  - **Фикс (шрифт):** `workerTimer` согласован с `workerCount` — 12sp, без кастомного
    fontFamily/letterSpacing.
  - Syntax check OK, code review OK.
  - Syntax check OK, code review OK.

- **DoneRow: таймер справа на строке при 100% + финальное время + bold**
  (`frontend/.../activity_main.xml`, `frontend/.../GenerateViewModel.kt`,
  `frontend/.../MainActivity.kt`):
  - **Проблема:** при глобальном прогрессе 100% (DoneRow) таймер висел на отдельной
    строке слева под статусом. Должен быть справа на строке, как в обычных воркерах.
  - **Фикс (позиция):** `generationTimerRow` удалён из `activity_main.xml`.
    `generationTimer` перенесён внутрь `generationDoneRow`, после `100%` — справа.
    DoneRow: `[Готово — Audio ...] [100%] [00:01:42]`.
  - **Фикс (финальное время):** в `GenerateViewModel.kt` добавлено
    `@Volatile finalElapsedSeconds: Long`. `stopTimer()` сохраняет elapsed до остановки.
    `timerStartedAt = -1L` как sentinel «остановлен». Таймер показывает итоговое
    время, а не 00:00:00.
  - **Фикс (bold):** в `MainActivity.kt` timer loop ставит `typeface = DEFAULT_BOLD`
    на `generationTimer` и все `workerTimer` при `timerStartedAt == -1L`.
  - Syntax check OK, code review OK.

- **Таймер: старт до API-вызова + bold только при реальной остановке**
  (`frontend/.../GenerateViewModel.kt`, `frontend/.../MainActivity.kt`):
  - **Проблема:** `startTimer()` вызывался только внутри `.onSuccess` API-вызова.
    После `closeBook()` в `onCreate` `timerStartedAt = -1L`. В промежутке между кликом
    Generate и ответом API (секунды) таймер-луп читал `-1L` → `00:00:00` + bold
    (`isStopped = true`). Если API-вызов падал — `startTimer()` вообще не вызывался.
  - **Фикс:** `startTimer()` перенесён в начало `startGeneration()` — вызывается
    **синхронно** перед корутиной API-вызова. Таймер стартует немедленно при клике.
  - **Bold:** `shouldBold = isStopped && finalElapsedSeconds > 0L` — жирный шрифт
    только когда таймер был реально остановлен после работы, а не при холодном старте.
  - `stopTimer()` добавлен в `.onFailure` — останавливает таймер при ошибке API.
  - Syntax check OK, code review OK.

- **Таймер: запуск при VBook-импорте (txt → AI-агент)**
  (`frontend/.../GenerateViewModel.kt`):
  - **Проблема:** `startTimer()` вызывался только в `startGeneration()` (GPU-генерация
    audio/image/video). При VBook-импорте txt-файла `startTimer()` никогда не вызывался →
    таймер всегда показывал `00:00:00` (`timerStartedAt == -1L` после `closeBook()`).
  - **Фикс:** три добавления в `importBookFromFile()`:
    (1) `startTimer()` перед `bootstrapBook()` — таймер стартует при начале VBook-обработки;
    (2) `stopTimer()` после `pollAgentProgress()` — останавливается при завершении;
    (3) `stopTimer()` в catch-блоке — останавливается при ошибке импорта.
  - `stopTimer()` идемпотентен (двойной вызов при cancel безопасен).
  - Syntax check OK, code review OK.

- **A0: Детерминированное перечисление чанков — enumeration вместо readdir**
  (`backend/src/audio/chunks.js`):
  - `findExistingSceneChunks()` теперь принимает опциональный `expectedCount`.
    Когда известен — перечисляет `1..expectedCount` детерминированно (никакого readdir).
    Когда не известен — fallback к readdir + .sort().
  - Callers (generation.js, pipeline.js) передают `expectedChunkCount`.
  - filesystem-store.js имеет свою копию (не в аудио-пути, не тронута).

- **A2: Таймауты через формулу — GPU_TIMEOUT_MS как single source of truth**
  (`backend/src/config/runtime-config.js`, `gpu-hub/gpu-hub.js`):
  - `GPU_TIMEOUT_MS` (env, default 600000) → `STALL_FAILSAFE_MS = GPU_TIMEOUT_MS * 3`
    → `LEASE_TTL_S.AUDIO = ceil(STALL/1000) + 60`.
  - Инвариант GPU_TIMEOUT < STALL < LEASE теперь гарантирован математически.
  - Backend + gpu-hub синхронизированы (оба читают `GPU_TIMEOUT_MS`,
    fallback к старому `GPU_TIMEOUT`).
  - Startup warning при изменении env.
  - Тесты переписаны на проверку формул (8/8).

- **A3: Phase guard удалён — dispatch-engine lease + timeout formula**
  (`backend/src/orchestration/scene-orchestrator.js`):
  - WAITING_CHUNKS/MERGING guard удалён: A2 гарантирует LEASE > STALL > GPU_TIMEOUT,
    так что lease переживает watchdog, и stale re-dispatch невозможен.
  - Stale recovery WAITING_CHUNKS/MERGING теперь падает через deleteState+reinit
    (не оставляет сцены зависшими навсегда).

### Changed

- **batch dispatch commit message** was already in the changelog from 2026-07-20

## [Unreleased] — 2026-07-20

### Added

- **Batch dispatch: narration → dialogue — минимизация переключения моделей ComfyUI**
  (`backend/src/audio/generation.js`):
  - `sendPerSegmentAudio()` группирует сегменты: сначала все narration чанки, затем все dialogue.
    Narration workflow загружает 1 модель (VoiceDesign 1.7B), dialogue — 2 (VoiceDesign + Base).
    При чередовании N→D→N→D модель перезагружалась 4 раза за сцену; батч сократил до 1 переключения.
  - Оригинальные `chunkIndex` сохраняются (`idx = i + 1`) — мердж не зависит от порядка отправки.
  - Коммит: `1ce49ee`

### Fixed

- **IU timing calculation — narration/perception units получали `text_proportion=0` в смешанных сценах (диалог + нарратив)**
  (`backend/src/image/iu-processor.js`):
  - **Проблема:** `saveIUMetadata()` использовал только `unit.audio?.text` для расчёта пропорции текста юнита.
    Поле `audio.text` устанавливается ТОЛЬКО для диалоговых юнитов (`type: "dialogue"` с `audio.speaker`).
    Для нарративных/перцептивных юнитов `audio.text == undefined` → `iuText = ''` →
    `text_length = 0` → `text_proportion = 0` → `estimated_duration_sec = 0`.
  - **Следствие:** `needsDuration` в сториборде становился `false` (диалоговые юниты имели ненулевые
    значения), fallback-пересчёт из `u.text` не срабатывал. Вся длительность сцены уходила только
    в диалоговые юниты. Нарративные юниты схлопывались до 200ms, диалоговые получали
    непропорционально большие тайминги (напр. 21.7s на одном юните), захватывая аудио соседних
    юнитов → рассинхрон.
  - **Фикс:** `unit.audio?.text || unit.text || ''` — добавлен fallback на `unit.text` для юнитов
    без `audio.text`. Все 576 тестов проходят.
  - Сравнение с бэкапом `animastor-src-2026-07-14_05-33-26-Dialogue-Good.zip` подтвердило:
    код `saveIUMetadata` идентичен, баг существовал всегда, но не проявлялся в чисто-нарративных
    сценах (там все юниты имели `estimated_duration_sec = 0` → `needsDuration = true` →
    fallback из `u.text`).

### Refactored

- **Аудио-оркестрация: retry-таймер заменён на event-driven модель + watchdog (T-A1…T-A7)**
  - **T-A1** (`197f838`): `completeChunk` при неполном наборе чанков больше не заводит `setTimeout`-цепочку — пишет `chunks_received`/`last_chunk_at` и выходит. Merge триггерит приход последнего чанка (event-driven). Новая `failWaitingScene()` — единственный владелец `WAITING_CHUNKS → FAILED` (чистка hub-dedup, сброс metadata, `orchestrator.failStage`). Удалены `animastor:audio-merge-retry:*` ключи.
  - **T-A3** (`134db6a`): 4 retry-константы заменены на `AUDIO_CHUNK_STALL_MS=300000` (5 мин). Обновлены инварианты.
  - **T-A2** (`b7ad7fc`): watchdog `checkStalledAudioScenes` в `reconcileCycle` (фаза B1). Сканирует audio-orch states в `WAITING_CHUNKS`, при застое > STALL_MS вызывает `failWaitingScene()`.
  - **T-A5** (`19eb680`): `[DEBUG-*]` console.logs удалены из 4 файлов (заменены на `helpers.log`/`warn`).
  - **T-A6** (`74e2f45`): 5 новых тестов, 576 passing.
  - Подробный план: `docs/03-audit/AUDIO_ORCH_INTEGRATION_TODO.md`

### Fixed

- **Qwen3-TTS выдавал 0-секундное аудио для voice instruction с "Hoarse, raspy" через API**
  (`backend/src/audio/generation.js`):
  - **Проблема:** голосовая инструкция `ivan_ponyrev` содержала `"Hoarse, raspy tenor"`.
    Ручная загрузка workflow в ComfyUI UI работала нормально, но через API — стабильно 0 секунд.
    Эксперимент подтвердил: замена спикера на `mikhail_berlioz` с той же фразой "Пиво есть?"
    работала; замена обратно с голосом Берлиоза тоже работала. Проблема именно в комбинации
    "raspy" + API-вызов, не в тексте, не в позиции батча, не в содержимом workflow.
  - **Вывод:** Qwen3-TTS через ComfyUI API не умеет корректно синтезировать хрипоту (raspy).
    Через UI — выдаёт без хрипоты, через API — 0 секунд. Систематический глюк, не race condition.
  - **Debug:** workflow dump `wf_dump_*.json` подтвердил 100% идентичность реального и ручного workflow.

- **8/9 audio generation loop — retry timer race condition with GPU hub**
  (`backend/src/config/runtime-config.js`):
  - **Проблема:** `AUDIO_MERGE_RETRY_DELAY_MS: 15000` (15с между retry) × 5 попыток = 75с.
    При 9 чанках и 1 воркере (~10-15с на чанк ComfyUI TTS) GPU hub требовалось 90-135с
    для полной обработки. Retry исчерпывался до завершения всех чанков → `failStage`
    → `cancelActiveDispatch` очищал `animastor:running:{dispatch_id}` → все последующие
    результаты от воркеров получали **HTTP 409** → scene → PENDING → re-dispatch → ∞.
  - **Дополнительно:** `AUDIO_MERGE_RETRY_DEDUP_TTL_S: 30` был меньше нового retry delay,
    из-за чего dedup key протухал до срабатывания таймера и промежуточные чанки создавали
    конкурирующие retry-цепочки, ускоряя исчерпание budget.
  - **Фикс:** DELAY 15000→60000 (60с), DEDUP 30→120с, COUNTER 180→600с.
    Новый budget: 5 × 60с = 300с (5 минут) — покрывает 9 чанков × 10-15с = 90-135с.
  - Все инварианты соблюдены: 5×60с=300с < lease_audio 900с; counter 600с > 300с; dedup 120с >= 60с.
  - 571 тест проходит.
  - Подробный post-mortem: `docs/03-audit/AUDIO_8_9_RACE_CONDITION.md`

- **voices.json терял голоса персонажей при генерации второго окна vbook**
  (`backend/src/book/lazy-book/create.js`):
  - **Проблема:** `voices.json` перезаписывался целиком из `mergedCharacters`. `characters.json`
    хранит персонажей без поля `voice` (оно вырезается при сохранении — голоса живут только
    в `voices.json`). При загрузке старых персонажей с диска для второго окна `ch.voice`
    отсутствовал → они не попадали в новый `voices.json`. Оставался только narrator.
  - **Фикс:** `voices.json` — единственный source of truth. При записи: загружается существующий
    `voices.json` как база (спред), итерация только по `analysis.characters` (персонажи
    текущего окна). Старые голоса сохраняются из spread, новые/уточнённые — перезаписываются.
  - 571 тест проходит.

- **voices.json содержал только narrator после первой генерации — stepGenerateVoices пишет voice как строку, не как объект**
  (`backend/src/book/lazy-book/create.js`):
  - **Проблема:** `stepGenerateVoices` устанавливает `ch.voice = voices[ch.id].instruction` —
    где `instruction` это строка. Код сохранения проверял `ch.voice?.instruction`, но на строке
    это `undefined` → все персонажи пропускались, оставался только narrator.
  - **Фикс:** нормализация: `typeof ch.voice === 'string' ? ch.voice : ch.voice?.instruction`.
  - 571 тест проходит.

- **Race condition: чанки прилетали до WAITING_CHUNKS → completeChunk skip → retry exhaustion → цикл**
  (`backend/src/orchestration/scene-orchestrator.js`, `backend/src/services/audio-orchestrator.js`):
  - **Проблема:** `setWaitingChunks()` вызывался **после** `generateSceneAudio()` в `executeAudioDispatch`.
    При быстрых TTS (5-10s на чанк) GPU hub возвращал результаты быстрее, чем выполнялся переход
    GENERATING → WAITING_CHUNKS. `completeChunk` видел фазу GENERATING → early return (чанк на диске,
    но не обрабатывался). Из 9 чанков приходили только 3 → retry exhaustion → `failStage` →
    `cancelActiveDispatch` чистил GPU hub → воркеры для чанков 4-9 получали HTTP 409 →
    re-dispatch → бесконечный цикл.
  - **Фикс 1 — `scene-orchestrator.js`:** `setWaitingChunks` перенесён **до** `generateSceneAudio`.
  - **Фикс 2 — `scene-orchestrator.js`:** `already_ready` path fast-track: WAITING_CHUNKS→MERGING→DONE
    (все transitions валидны).
  - **Фикс 3 — `audio-orchestrator.js`:** Safety net: если `completeChunk` вызван на фазе GENERATING,
    самостоятельно перейти в WAITING_CHUNKS и продолжить. Локальная переменная `orchState`
    синхронизируется после Redis-перехода.
  - 571 тест проходит.

## [Unreleased] — 2026-07-16

### Removed

- **Dead code — 5 orphaned файлов + legacy scene-state функции полностью зачищены**
  (`backend/src/services/context-builder.js`, `backend/src/services/chat-store.js`,
  `backend/src/services/book-integrity.js`, `backend/src/runtime/feedback-recorder.js`,
  `backend/src/runtime/feedback-config.js`, `backend/src/state/scene-state.js`):
  - **5 orphaned файлов удалены:** `context-builder.js`, `chat-store.js`, `book-integrity.js`,
    `feedback-recorder.js`, `feedback-config.js` — не импортировались ни одним production-файлом.
  - **Legacy scene-state функции удалены из `scene-state.js`:** `getSceneState()`,
    `setSceneState()`, `setSceneStateWithBuildId()`, `transitionSceneState()`,
    `deriveAssetStatesFromLinear()`, `SCENE_STATE_KEY_PREFIX`.
  - **`SCENE_STATE_KEY_PREFIX`** удалён из `runtime-config.js` (был `animastor:scene-state`).
  - **17 файлов очищены** от self-referencing закомментированных `require()` строк.
  - **13 production-файлов** мигрированы с legacy scene-state на per-asset state.
  - **Lua-скрипт в `book-diff.cjs`** исправлен: KEYS сдвинуты (удалён sceneStateKey),
    `numKeys` с 4→3.
  - **Тесты:** `scene-state.test.js`, `asset-state.test.js`, `happy-path.test.js` — очищены.
  - **`runtime-persistence.js`:** удалён scan `animastor:scene-state:*`.
  - **`backend.cjs`:** удалён TTL cleanup для legacy scene-state ключей.
  - **Документация:** ARCHITECTURE.md, PROJECT_STRUCTURE.md, SYSTEM_OVERVIEW.md,
    SYSTEM_MAP.md, AGENTS.md — очищены от упоминаний удалённых файлов и функций.
  - 139 тестов проходят (все зелёные).

### Added

- **T7: Аудио-машина внутрь оркестра (R2/К1)**
  (`backend/src/services/audio-orchestrator.js`, `backend/src/services/task-handler.cjs`,
  `backend/src/orchestration/orchestrator.js`, `backend/src/orchestration/scene-orchestrator.js`,
  `backend/src/audio/generation.js`, `backend/src/runtime/reconciliation-engine.js`):
  - `completeChunk()` в audio-orchestrator.js — приём чанка, проверка комплектности,
    retry-логика, recovery позднего чанка FAILED→WAITING_CHUNKS, MERGING→DONE + `completeStage`.
  - `task-handler.cjs`: удалён мёртвый `triggerAudioMerge` (вся логика в completeChunk).
  - `orchestrator.setSceneGenerating()` — единый фасад для перехода в GENERATING.
  - `scene-orchestrator.js`: прямые `state.setAssetState(audio, PENDING/GENERATING)` →
    `orchestrator.setScenePending()` / `setSceneGenerating()`. Убран файловый сигнал
    (delete placeholder merged audio before TTS).
  - `checkAudioOrchInvariants()` в reconciliation-engine.js: проверка DONE⇔READY,
    FAILED⇒FAILED/PENDING, промежуточные⇒не READY. Вызывается из `reconcileScene()`.
  - `AUDIO_ORCHESTRATOR.md` обновлён с инвариантами и документацией completeChunk.
  - 574 теста проходят.

- **T8: Убрать linear state (R7 / К7)**
  (`backend/src/state/scene-state.js`, `backend/src/runtime/scene-window.js`,
  `backend/src/runtime/runtime-scheduler.js`, `backend/src/runtime/active-scenes-index.js`):
  - `syncLinearState` → no-op (возвращает derived state без записи в Redis).
  - Удалены 11 вызовов `syncLinearState` из orchestrator.js.
  - Удалены вызовы из book-diff, scene-restoration, window-generator, runtime-persistence, debug-routes.
  - reconciliation-engine.js: 4 orphan-check функции переведены на `getAssetStates()`.
  - scene-callbacks.js, scene-orchestrator.js: удалены/мигрированы чтения `getSceneState()`.
  - scene-window.js: `isWindowComplete` переведена на `getAssetStates()` (вместо чтения linear state поля).
  - runtime-scheduler.js: `attemptDispatch` больше не падает с `'no_state'` при отсутствии scene-state ключа.
  - active-scenes-index.js: `isGenerating/isPending/isTerminal` переведены на `getAssetStates()`.
  - tests/scope-slide.test.js: исправлен на проверку asset-state + добавлен `makeSceneReady()` helper.
  - 574 теста проходят.

### Removed

- **SceneState enum, syncLinearState, deriveLinearState — полная зачистка**
  (`backend/src/state/scene-state.js`, 10 production-файлов, 4 тестовых файла):
  - `SceneState` enum (20 констант: `AUDIO_PENDING`, `VIDEO_READY`, `FAILED` и т.д.) удалён.
  - `syncLinearState()` — больше не существует (был no-op с T8).
  - `deriveLinearState()` — больше не экспортируется (логика fallback встроена в `getAssetStates`).
  - `getSceneBuildId()` — удалён (build_id читается из manifest).
  - 10 production-файлов: `state.SceneState.*` → inline-строки ('audio_pending', 'video_ready' и т.д.).
  - runtime-config.js: удалена stale JSDoc typedef `SceneStateValue`.
  - runtime-scheduler.js: удалён deprecated `SceneState: null` из exports.
  - Тесты: scene-state.test.js, asset-state.test.js, scope-slide.test.js, book-diff-unit.test.js,
    happy-path.test.js — очищены от syncLinearState и SceneState.
  - Frontend: `SceneStatusResponse` уже использует per-asset поля `audio_ready`/`video_ready`/`image_ready`,
    бэкендовый `/api/v1/scene/.../status` определяет готовность по файлам — изменений не требуется.
  - 551 тест проходит.

- **T6: Единый reconciliation-контур (R4/К4)**
  (`backend/src/runtime/reconciliation-engine.js`, `backend/src/backend.cjs`,
  `backend/src/services/startup-recovery.js`, `backend/src/services/cleanup-service.cjs`):
  - Единый `reconcileCycle()` с 4 фазами: A (result/error recovery), B (lock cleanup),
    C (startup: version staleness, audio-orch, chunk recovery, session resume),
    D (full reconcile + auto-fix).
  - Распределённый CLEANUP_LOCK + RECOVERY_STARTED/RECOVERY_COMPLETED в journal.
  - `backend.cjs`: startup-recovery → reconcileCycle({startup: true}).
  - `startup-recovery.js`: retain для обратной совместимости.
  - `cleanup-service.cjs`: startCleanupInterval → no-op.
  - 574 теста проходят.

- **T5: Инвалидация статусов только через фасад (R8/К5)**
  (`backend/src/orchestration/orchestrator.js`, `backend/src/services/scene-asset-registry.js`,
  `backend/src/services/placeholder-audio.js`, `backend/src/services/task-handler.cjs`):
  - `markDirtyScene` теперь пишет PG `scene_assets.status='stale'` как side-effect.
  - `invalidateSceneAssets`, `markAssetStale`, `markPlaceholderStale` — переведены на вызов
    `orchestrator.markDirtyScene(redis, ...)` (сигнатуры изменены: добавлен `redis`).
  - `task-handler.cjs`: ручной `state.setAssetState(PENDING)` + очистка lease заменён на
    `orchestrator.failStage()`. `audioOrch.setFailed()` сохранён для отдельной phase-машины.
  - Создан `tests/mocks/redis-mock.js` — минимальный Redis mock для тестов фасада.
  - `STATE_WRITERS_MAP.md` обновлён: PG статусы пишутся через `completeStage` (ready),
    `markDirtyScene` (stale), `failStage` (failed).
  - 574 теста проходят.

- **T4: Команда `resetScenes` в фасаде оркестратора (R3/К3)**
  (`backend/src/orchestration/orchestrator.js`, `backend/src/routes/book/generation-routes.cjs`):
  - Единая команда `resetScenes()` в orchestrator.js, собирающая весь ритуал регенерации:
    force-dispatch, gen-scope, active-index, dispatch-lease, GPU hub queues (HTTP),
    stale PNG pre-delete, iu-progress/in-flight, markDirty, event-journal.
  - `/regenerate` роут сокращён: бизнес-логика (scope, diff, cover) остаётся,
    state management — через `resetScenes`. Force-dispatch и gen-scope убраны из route.
  - `cancel-generation`: переведён на HTTP `DELETE /queue/clear?book_id=` gpu-hub
    с fallback на прямой `clearGpuHubQueues`.
  - Новые события `SCENE_RESET`/`SCENE_RESET_COMPLETED` в event-journal.
  - 574 теста проходят.

## [Unreleased] — 2026-07-15

### Fixed

- **Agent bootstrap: агент больше не начинает сборку с offset 0 после потери windowData**
  (`backend/src/services/agent/bootstrap.js`, `backend/src/services/agent/pipeline-runner.js`):
  - **Проблема:** `bootstrapNextWindow()` использовал `windowData?.currentOffset || 0` для определения
    стартовой позиции следующего окна. Если `windowData` терялся (сброс сессии в БД, перезапись,
    race condition), `|| 0` бесшумно падал в offset 0 → агент начинал обработку с самого начала
    книги, создавая полные дубликаты уже существующих сцен с `source_start` от 0.
    Конкретный случай: сцена `sc-3e27f84a` в `ch-20df51b4.json` получила `source_start: 3318`,
    но реальный текст на этом offset — середина другого абзаца, не тот диалог, который в сцене.
    Сцены 7-9 — полные дубликаты сцен 0-3 с `source_start: 0, 631, 1242`.
  - **Фикс 1 — `getLastSourceEnd(bookId)`:** Новая функция читает `source_end` последней сцены
    из файлов глав на диске (единственный source of truth). Offset определяется по приоритету:
    диск > windowData из БД > throw. Никогда не падает в 0.
  - **Фикс 2 — guard против walk backwards:** Три проверки:
    (а) `windowStartOffset < currentOffset - 50` → throw (шаг назад),
    (б) `sceneConsumedOffset < lastSourceEnd` после pipeline → throw (повторная обработка),
    (в) `currentOffset <= 0` → throw (защита от fallback в 0).
  - **Фикс 3 — `getWindowText()` для window>0:** Если `startOffset` не передан → throw
    (раньше молча падал в 0). Добавлены guard: `startOffset < 100` для window>0,
    `computedActualStart << startOffset` — всё throw с описанием проблемы.
  - Все 550 тестов проходят.

- **Placeholder re-created after deletion — race condition в `startScene()`**
  (`backend/src/services/task-handler.cjs`):
  - **Проблема:** `startScene()` в `scene-window.js` запускает `ensurePlaceholderAudio()` через
    `setImmediate()` (fire-and-forget, non-blocking). Если `generateSceneAudio()` успевает удалить
    старый placeholder и отправить TTS до того, как `setImmediate` callback отработает, callback
    **создаёт новый placeholder MP3 уже после удаления**. Прибывающие TTS-чанки вызывают
    `triggerAudioMerge()`, который видит `fs.existsSync(merged.mp3) → true` (новый placeholder)
    и выходит ранним return, думая что merge уже выполнен. `completeStage()` вызывается в любом
    случае — аудио сцены помечается как готовое, но на диске остаётся 2-секундная тишина.
  - **Фикс 1 — placeholder detection в early-return:** при `fs.existsSync(mergedAudioPath)`
    проверяется, является ли файл реальным аудио (heuristic: размер > 32KB, если меньше —
    проверка PG через `placeholderAudio.hasRealAudio()`). Если это placeholder — continue
    к retry-логике, не exit early.
  - **Фикс 2 — completeStage только при успешном merge:** раньше `completeStage()` вызывался
    всегда, даже если `mergeSceneAudioChunks()` вернул null и fallback не применился. Теперь
    при неудачном merge функция возвращается без вызова `completeStage`, оставляя сцену
    в PENDING для retry/передиспатча.

- **Audio merge — per-chunk `padded_text` больше не обрезает все чанки**
  (`backend/src/services/task-handler.cjs`):
  - **Проблема:** `triggerAudioMerge()` проверял `chunk.padded_text` на **одном** чанке
    (последнем прилетевшем). Если последний чанк (например, пост-нарратив с коротким текстом)
    имел `padded_text=true`, `trimPaddedSceneAudio()` обрезала **все** чанки (narration +
    dialogue), отрезая ~45% каждого. Диалоговые чанки теряли вторую половину содержания.
  - **Корень:** при гибридной сцене (9 сегментов: нарратив + 7 диалогов + пост-нарратив)
    чанк 9 прилетает последним → `chunk.padded_text === true` → цикл режет все 9.
  - **Фикс:** `padded_text` проверяется для каждого чанка индивидуально через
    `deps.getChunk()`. Только чанки с реальным паддингом (< 40 символов, продублированный
    текст) получают trim. Обычные нарратив и диалоги остаются нетронутыми.
  - `generateSceneAudio` в `generation.js` и логика stale cache не затронуты.

- **Placeholder merged audio блокировал multi-chunk merge**
  (`backend/src/audio/generation.js`):
  - **Проблема:** после «Удалить Сториборд» + reopen + GENERATE, `recoverMissingPlaceholders()`
    создавал placeholder MP3 на диске. `generateSceneAudio()` обнаруживал placeholder и
    запускал TTS для 9 сегментов, но старый placeholder-файл не удалялся. Каждый прибывающий
    чанк вызывал `triggerAudioMerge()`, который видел `fs.existsSync(merged.mp3) → true`
    (старый placeholder) и выходил без merge. Multi-chunk merge никогда не стартовал.
  - **Фикс:** при обнаружении placeholder (`asset.status === 'placeholder'`) `generateSceneAudio()`
    удаляет старый merged placeholder-файл перед отправкой TTS. `triggerAudioMerge()` больше
    не находит его и нормально ждёт все чанки.

- **Per-chunk stale `padded_text` detection**
  (`backend/src/audio/generation.js`):
  - **Проблема:** cover-сцена sc-12a6ff03 с `expected_chunk_count=1` не перегенерировалась
    после изменения паддинга, потому что count-based stale check не срабатывал (count не
    изменился). Старый чанк с `padded_text=false` оставался, новый паддинг не применялся.
  - **Фикс:** в цикле обработки существующих чанков добавлена проверка
    `existing.padded_text !== expectPadded`. При несовпадении флага: удаление файла + Redis
    метаданных + создание свежих метаданных с `audio_status:'pending'`, затем fall-through
    к TTS. Все 522 теста проходят.

### Added

- **Тесты на паддинг и гибридные сегменты**
  (`backend/tests/audio-segments.test.js`, 49 тестов):
  - `padShortText` — граничные условия (< 40, ≥ 40, пунктуация).
  - `extractNarrationFromDialogueUnit` — Pattern A (post), Pattern B (pre), оба,
    pure dialogue, null, word-boundary guard (substring collision), мультиязык.
  - `buildSegments` narration — паддинг короткого текста, cover, chapter_intro.
  - `buildSegments` dialogue — гибрид pre/post/оба, fallback для substring collision,
    interleaving, typography skip, пустые юниты, паддинг short embedded narration.
  - `narratorVoice` — voices.narrator, bible fallback, voice override.

### Fixed

- **Гибридные сцены (narration + dialogue в одной scene) — narration юниты больше не игнорируются**

- **Гибридные сцены (narration + dialogue в одной scene) — narration юниты больше не игнорируются**
  (`backend/src/audio/segments.js`):
  - **Проблема:** `buildSegments()` для dialogue-сцен фильтровал только `type === 'dialogue'` юниты.
    Если AI создавал гибридную сцену с narration + dialogue юнитами (например, пейзажное описание,
    затем диалог), narration юниты бесшумно отбрасывались. Диалог генерировался, нарратив терялся →
    рассинхрон аудио с визуальным рядом.
  - **Фикс:** dialogue-ветка `buildSegments()` теперь итерируется по ВСЕМ юнитам сцены в порядке
    следования. Каждый юнит становится отдельным TTS-сегментом:
      - `type === 'dialogue'` → `segment_type: "dialogue"` → TTS workflow с character voices
      - `type === 'narration' | perception | description | action | transition | performance`
        → `segment_type: "narration"` → Narrator TTS workflow (голос диктора)
      - `type === 'typography'` → skip (не озвучивается)
  - Паддинг коротких narration-текстов (`padShortText`) и чанкинг длинных (`splitTextIntoChunks`)
    работают стандартно для narration-сегментов в гибридной сцене.
  - Вся audio генерация (`generateSceneAudio()`) уже поддерживает миксы — каждый сегмент
    проверяется по `segment.segment_type` и маршрутится на правильный TTS workflow.
    Изменение только в `buildSegments()`, остальной пайплайн не тронут.
  - 473/473 тестов проходят.

### Added

- **Диалоговые TTS: литературный `full_text`, TTS-скрипт из `units[].speaker`**
  (`backend/src/book/lazy-book/create.js`, `backend/src/audio/segments.js`,
  `backend/ai/examples/ch-319c798a.json`):
  - `audio.full_text` теперь хранится в **литературном формате** (`— Но ведь Иисуса не существовало!`).
    Ранее был формат скрипта (`bezdomny: текст`).
  - `buildSegments()` строит TTS-скрипт из `units[].speaker`: ищет юниты с `type='dialogue'` и `speaker`,
    собирает `speaker: текст`. Fallback на парсинг `audio.full_text` для обратной совместимости.
  - `ai/examples/ch-319c798a.json`: `full_text` диалоговой сцены переведён в литературный формат.
  - Все 473 теста проходят.

- **TODO doc** (`docs/07-agents-and-generators/DIALOGUE_TTS_PIPELINE.md`):
  - Документ-план с архитектурой, списком изменений и тестирования.

- **Выделенный AI-шаг генерации голосов персонажей** (`backend/src/services/agent-prompts.js`,
  `backend/src/services/agent/pipeline-steps.js`, `backend/src/services/agent/pipeline-runner.js`):
  - Добавлен `stepGenerateVoices()` — отдельный шаг в AI pipeline, вызываемый после character extraction
    и перед scene creation.
  - Новый системный промпт `voice_generation` с цепочкой приоритетов: explicit voice description →
    inference из appearance (возраст, пол, телосложение, конституция) → role/traits → default profile.
  - Голоса генерируются ТОЛЬКО для персонажей, у которых есть диалоговые реплики в тексте.
  - Narrator добавляется программно (не AI), стандартный шаблонный профиль.
  - В последующих окнах (subsequent windows) голоса НЕ перезаписываются — voice drift исключён.
  - При failure шага голоса не теряются (keep existing).
  - Все 473 теста проходят.

### Changed

- **Character extraction промпт очищен от voice-логики** (`backend/src/services/agent-prompts.js`):
  - Удалено поле `voice` из character extraction — это был dead code, так как voice уже перезаписывался
    отдельным шагом. Теперь character extraction отвечает только за: id, name, role, description, appearance, traits.
  - Single responsibility: character extraction → извлечение персонажей; voice generation → создание голосов.

### Removed

- **Fallback в `buildSegments()` для старых vbook** (`backend/src/audio/segments.js`):
  Убран мёртвый код, который парсил `audio.full_text` как TTS-скрипт при отсутствии `units[].speaker`.
  Теперь если dialogue-сцена не имеет юнитов со speaker — возвращается `[]` с warning в логах.
  Старых vbook с форматом скрипта в `full_text` не существует.

### Fixed

- **Два прогресс-бара после повторного открытия .txt** (`frontend/.../GenerateViewModel.kt`):
  - **Проблема:** при повторном открытии уже импортированной .txt книги показывалось два
    прогресс-бара по 10 секунд каждый: первый «100/100 100%» (VBook COMPLETED), второй
    «100%» зелёный (generic DoneRow). Если плеер уже играл — после завершения цикла
    `applyGenerationResults()` сбрасывал плеер в IDLE.
  - **Причина 1 — Race condition:** в dedup-пути `vbookProgress = ANALYZING` ставился
    *до* проверки `if (importRes.dedup)`. Распараллеленный поллер успевал увидеть ANALYZING,
    вызвать `checkVBookAgentStatus()` → агент неактивен → перевести в COMPLETED → VBook
    DoneRow на 10 секунд.
  - **Причина 2 — Stale worker state:** `_workerPermanentlyDone` и `workerCompletedAt`
    хранили данные от предыдущей сессии (если процесс Android жив). При вызове
    `computeWorkers(null, IDLE, ...)` workers пуст, но `_workerPermanentlyDone` не пуст →
    generic DoneRow ещё на 10 секунд.
  - **Фикс 1:** `shouldRefresh = panel != null` — рефреш только при наличии GPU-данных.
  - **Фикс 2:** `resetWorkerState()` + `vbookProgress = IDLE` в начале `importBookFromFile()`
    — чистит stale tracking данные при любом импорте.
  - **Фикс 3:** `vbookProgress = ANALYZING` и `startProgressStream()` перенесены в
    non-dedup ветку (после `return@launch` в dedup). Для dedup vbookProgress никогда
    не становится ANALYZING → поллер не может перевести в COMPLETED.

- **Сториборд возвращал пустые IU после DELETE /cache** (`backend/src/routes/generation-routes.cjs`):
  - **Корень:** в scene-based `/api/v1/scene/:bookId/:chapterId/:sceneId/storyboard` fallback на
    книжный JSON использовал shorthand `scene_id` в `ius.push({...})`, но такой переменной нет —
    параметр роута называется `sceneId` (camelCase). `ReferenceError` ловился внутренним catch,
    `ius` оставался пустым → API возвращал `ius: []`.
  - **Фикс:** `scene_id` → `scene_id: sceneId` (explicit key-value). Fallback теперь переписан на
    `book.findSceneRuntimeData()` + `book.collectSceneUnits()`.
  - **Дополнительно:** scene status endpoint читал `sc.scene_type` → исправлено на `sc.type || sc.scene_type`
    (в book.json поле называется `type`, не `scene_type`). Cover сцены теперь корректно возвращают
    `scene_type: "cover"` вместо `"narration"`.

- **Сториборд игнорировал PG-строки с null text после DELETE /cache** (`backend/src/routes/generation-routes.cjs`):
  - **Проблема:** после очистки кеша у сцены `sc-4bb4f750` в PG остались 3 строки с `text: null`
    (созданные старым кодом `scene_id` → ReferenceError, который не дал записать текст).
    Сториборд читал PG первой → находил 3 строки → возвращал `ius: [{text: null}, ...]`.
    Fallback на книжный JSON не вызывался, так как `pgRows.length > 0`.
  - **Фикс:** PG-строки используются только если `pgRows.some(r => r.text != null && r.text !== '')`.
    Если все строки имеют null/пустой текст — фоллбэк на book JSON, где есть реальные тексты юнитов.
  - `sc-9806baf1` работал потому что у него PG-строки имели реальный текст (has_text: true),
    а `sc-4bb4f750` — нет (has_text: false).

### Removed

- **Mёртвый код старой chunk-архитектуры** — полная зачистка (`frontend/.../GenerateViewModel.kt`,
  `frontend/.../PlaybackViewModel.kt`, `frontend/.../PlayFragment.kt`,
  `frontend/.../Repository.kt`, `frontend/.../BackendApi.kt`,
  `frontend/.../ChunkListResponse.kt`):
  - **`ChunkListResponse.kt`** (включая `ChunkPosition`) — удалён целиком. Больше не используется
    ни одним компонентом.
  - **`Repository.getAllChunks()` и `BackendApi.getAllChunks()`** — удалены. Фронт больше не ходит
    на `/api/v1/book/:id/chunks` за навигацией. Навигация строится из book JSON.
  - **`GenUiState.chunkIds`** — удалён из data class. Ни один UI-компонент не читал это поле;
    все `_uiState.update { it.copy(chunkIds = ...) }` убраны.
  - **`PlaybackViewModel.getCurrentChunkId()`** — удалён deprecated alias. Все вызовы заменены на
    `getCurrentSceneKey()`.
  - **`PlaybackViewModel.currentChunkIndex`** → переименован в `currentSceneIndex`.
  - **`PlaybackViewModel.chunkQueueSize`** → переименован в `sceneQueueSize`.
  - **Внутренние переменные** `pendingChunkAudio/Video/IuSequence` → `pendingScene*`,
    `chunkSeqCounter` → `sceneSeqCounter`, `lastProcessedChunkSequence` → `lastProcessedSceneSequence`.
  - **`emitChunk()`** → переименован в `emitScene()`.
  - **`importBookFromFile`** — оба пути (vbook dedup + txt new import) больше не вызывают
    `getAllChunks()` для навигации. Навигация строится из book JSON напрямую.
  - Бэкенд (`getAllChunks` в `redis-helpers.cjs` и 40+ references) **не тронут** — это внутренняя
    инфраструктура TTS пайплайна, прогресс-панели, кеша и восстановления.

### Added

- **Android cache invalidation on placeholder→ready transition**
  (`backend/src/routes/generation-routes.cjs`,
  `frontend/.../repository/ChunkResponse.kt`,
  `frontend/.../repository/Repository.kt`,
  `frontend/.../util/SimpleDiskCache.kt`):
  - **Backend**: `audio_status` добавлен в `/api/v1/chunk/:id` response. Позволяет Android
    отличать `placeholder` (тишина) от `ready` (реальное TTS-аудио).
  - **Android ChunkResponse**: добавлено поле `audio_status: String?`.
  - **Android SimpleDiskCache**: добавлен метод `remove(key, type)`.
  - **Android Repository.getChunk()**:
    - Metadata с `audio_status='placeholder'` **не кешируется** (нестабильна — заменится
      при генерации реального аудио).
    - При детекте перехода `placeholder→ready` инвалидируется audio cache (in-memory + disk)
      для chunk audio и scene audio. Следующий вызов `getChunkAudio()`/`getSceneAudio()`
      пойдёт в сеть и скачает свежее реальное аудио вместо кешированной тишины.
  - В паре с фиксом `expected_chunk_count` в `startScene()` решает проблему:
    «после генерации в локальном кеше остались плэйсхолдеры, аудио не обновилось».

- **Scene duration validation loop with targeted retries**
  (`backend/src/services/agent/pipeline-runner.js`,
  `backend/src/services/agent/pipeline-steps.js`,
  `backend/src/services/agent-prompts.js`):
  - **Программная валидация длительности** — после сплита сцен каждая сцена проверяется
    через `estimateSpeechDurationSec()` (существующий single source of truth, ~0.3s/word).
    Если estimated duration превышает `SCENE_MAX_SEC=30s`, запускается targeted retry.
  - **Цикл до 3 retry** (`MAX_DURATION_RETRIES=3`) — каждая попытка даёт агенту конкретную
    обратную связь: точная длительность каждой too-long сцены, hard limit, и опция
    (A) SHORTEN — сократить, или (B) SPLIT — разделить на две+ сцены.
  - **Retry exhaustion** — после исчерпания всех попыток логируется `console.error`
    с деталями, а не молчаливое принятие. Бесконечный цикл исключён.
  - **Усилен base prompt** — в начало промпта сцен добавлен заметный баннер
    `⚠️ DURATION LIMITS — HARD REQUIREMENTS` с hard limit 30s и target 20s.
  - **Исправлен баг** — в `pipeline-steps.js` не были импортированы `SCENE_TARGET_SEC`
    и `SCENE_MAX_SEC` (ReferenceError при duration retry).
  - `duration_retry_count` добавлен в лог `agent_window_coverage`.
  - Все 473 теста проходят.

### Changed

- **Playback queue и TTS pipeline развязаны** (`backend/src/routes/book/chunks-routes.cjs`,
  `backend/src/audio/generation.js`, `backend/src/services/task-handler.cjs`,
  `backend/src/helpers/redis-helpers.cjs`):
  - **Проблема:** `getAllChunks()` возвращал сегменты TTS-пайплайна (`_0002`, `_0003`) как
    отдельные треки для плеера. Длинные сцены (сплит на 3 части по 250 символов) игрались
    3 раза подряд, так как все чанки одной сцены вели к одному merged-аудиофайлу.
  - **Архитектура:** `animastor:chunks:` — внутренний сет для пайплайна (может содержать
    любое количество entry). `/api/v1/book/:bookId/chunks` — дедуплицирует ответ по
    `(chapter_id, scene_id)`, возвращая ровно 1 entry на сцену для плеера.
  - `progress-panel` использует `getAllChunks()` напрямую (все entry), показывая
    гранулярный прогресс 0/9, 1/9... по реальным сегментам TTS.
  - `getAllChunks()` улучшен: вторичная сортировка по `chunk_index` для одинаковых сцен.
  - **Результат:** плеер играет 5 сцен по JSON-порядку, прогресс показывает 0/9 → 9/9.

### Fixed

- **DELETE book и DELETE cache — полная очистка всех PG таблиц**
  (`backend/src/routes/book/core-routes.cjs`, `backend/src/routes/book/cache-routes.cjs`):
  - **Было:** один try/catch на 14 DELETE запросов. Если одна таблица не существовала
    (например, `scene_assets_state` — реальное имя `asset_states`), SQL ошибка прерывала
    весь блок, и **ни одна PG таблица не очищалась**.
  - **Стало:** каждый DELETE обёрнут в индивидуальный try/catch. Несуществующие таблицы
    просто логируют warning и не блокируют остальные.
  - Удалены несуществующие таблицы: `scene_assets_cache`, `scene_assets_state`
    (реальная: `asset_states`), `scene_images`, `scene_videos`.
  - Добавлены реальные пропущенные таблицы (25 шт.): `image_units`, `scenes`,
    `asset_states`, `asset_dependencies`, `generation_tasks`, `reconciliation_events`,
    `output_manifests`, `storyboard_elements`, `audio_layers`, `ai_chat_sessions`,
    `character_resolution_runs`, `character_window_candidates`, `sentence_resolutions`,
    `character_mentions`, `character_aliases` и другие.
  - `books` удаляется **последним** (его FK каскады на `book_snapshots`,
    `storyboard_elements`, `audio_layers`).
  - `agent_sessions` удаляется явно → каскад на `agent_steps`, `agent_conversations`,
    `agent_messages`.
  - `DELETE /cache` теперь тоже чистит все 24 таблицы (без `books` — книга сохраняется).

- **Cache clear теперь удаляет все PG-таблицы книги** (`backend/src/routes/book/cache-routes.cjs`):
  - `DELETE /api/v1/book/:bookId/cache` теперь удаляет все 13 PG-таблиц для книги (аналогично `DELETE /book`),
    включая `scene_assets`, `book_events`, `book_source`, `chat_messages`, `agent_sessions` и другие.
  - Ранее не удалялась таблица `scene_assets`, из-за чего после очистки кэша в PG оставался
    `status='ready'`, блокируя создание placeholder-аудио через `recoverMissingPlaceholders()`.
  - Это вызывало цепочку: Audio not ready → плеер играет одну сцену по кругу → Navigator крашится.

- **Плеер больше не зависает на одной сцене после перегенерации** (`frontend/.../PlaybackViewModel.kt`,
  `frontend/.../PlayFragment.kt`):
  - **`playNext()`** — при достижении конца очереди чанков теперь сбрасывает `currentIndex = 0` вместо
    того, чтобы оставлять index за границами массива. После этого пользователь может нажать Play
    и начать воспроизведение с начала.
  - **Play button handler** — добавлена проверка `currentChunkIndex >= chunkQueueSize`: если индекс
    вышел за границы очереди, вызывается `playSceneQueue()` (рестарт с начала) вместо
    `resumeFromCurrentScene()` (который пытался играть с невалидного индекса и сразу возвращал
    SCENE_READY, ничего не играя).
  - **`fetchSceneData()`** — если `audio_ready = true` но загрузка аудио вернула пустой массив,
    теперь выбрасывается исключение (с ретраем через `retryWithBackoff`), а не передаётся пустое
    аудио в `handleSilentChunk()`, который вызывал бесконечный цикл IU-изображений одной сцены.
    Ранее: скачанное пустое аудио → `handleSilentChunk` → `startSilentIuCycling` →
    `(currentIuIndex + 1) % ius.size` → вечное прокручивание IU одной сцены без вызова
    `onAudioCompleted()`. Теперь: пустое аудио при `audio_ready=true` → Exception → retry.

- **Audio merge — `expected_chunk_count` not updated for existing chunks** (`backend/src/audio/generation.js`):
  - `generateSceneAudio()` now always updates `expected_chunk_count` when refreshing existing chunk metadata.
    During import, chunk `_0001` was created with `expected_chunk_count: 1`, but `buildSegments()` may produce
    more segments. Without this update, `_0001` retained `expected_chunk_count=1`, causing `triggerAudioMerge`
    to merge prematurely (single chunk) instead of waiting for all chunks to arrive.
  - Added Redis asset state check in the `isReady` path: if audio state is `PENDING` (marked dirty for
    regeneration), `generateSceneAudio()` now regenerates even if the merged audio file exists on disk.
    Previously, Dirty regeneration was stuck because the old merged file made `isSceneAudioReady()` return true.
  - Both code paths (isReady and not-isReady) now consistently set `existing.expected_chunk_count`.

- **Audio merge retry exhaustion — re-dispatch missing chunks** (`backend/src/services/task-handler.cjs`):
  - When `triggerAudioMerge` exhausts `MAX_RETRIES=5`, it no longer silently gives up. Instead:
    1. Identifies which chunk indices are missing from disk.
    2. Clears GPU hub dedup keys (`animastor:job:`, `animastor:result-processed:`) for missing chunks.
    3. Resets missing chunk metadata to `audio: false, audio_status: 'pending'`.
    4. Clears dispatch lease, metadata, and completion markers for audio stage.
    5. Resets asset state to `PENDING` so the scheduler re-dispatches audio on the next tick.
  - On re-dispatch, `generateSceneAudio()` skips existing chunks on disk (cache hit) and only sends
    the missing chunks to ComfyUI, avoiding redundant TTS generation for already-completed segments.

- **DELETE /cache больше не удаляет book_source и chat-историю**
  (`backend/src/routes/book/cache-routes.cjs`):
  - Из списка PG-таблиц, очищаемых при DELETE /cache, убраны `book_source`, `book_snapshots`,
    `chat_messages`, `chat_sessions`, `book_events`. Эти таблицы содержат идентификационные
    данные книги (book_source для dedup), историю чатов пользователя и логи событий —
    они не являются сгенерированным кешем.
  - При повторном импорте того же `.txt` файла dedup теперь срабатывает корректно:
    находит существующую книгу в `book_source` и не запускает генерацию vbook заново.

- **«Удалить Сториборд» больше не закрывает книгу**
  (`frontend/.../SettingsFragment.kt`):
  - **Было:** кнопка «Удалить Сториборд с сервера» (`clearCacheButton`) вызывала
    `viewModel.clearBookCache()`, который обнулял `bookId` → Navigator показывал
    «Книга не загружена».
  - **Стало:** кнопка вызывает `viewModel.repository.clearBookCache(bookId)` напрямую,
    что очищает только сгенерированные ассеты на сервере (DELETE /cache), но **не закрывает
    книгу**. Navigator продолжает показывать структуру книги (главы, сцены).
  - `playbackViewModel.closeBook()` — сбрасывает плеер (аудио/видео/состояние).
  - `viewModel.resetWorkerState()` — сбрасывает tracking генерации.

## [Unreleased] — 2026-07-10

### Added

- **Book export/download backend endpoints** (`backend/src/routes/book/export-routes.cjs`):
  - `GET /api/v1/book/:bookId/export` — упаковка книги в ZIP: book JSON, audio, images, video.
  - `GET /api/v1/book/:bookId/download` — скачивание book.json напрямую.
  - Коммит: `d2d3a75`

- **Cinema-styled layer toggle chips for player controls** (`frontend/app/.../fragment_play.xml`,
  `frontend/app/.../layer_chip_*.xml`):
  - Переключатели слоёв (audio, image, video) в стиле cinema-панели.
  - Коммит: `6ae65a3`

### Fixed

- **Regenerate cleanup — только dirty-сцены** (`backend/src/routes/book/generation-routes.cjs`,
  `backend/src/runtime/runtime-scheduler.js`, `backend/src/runtime/dispatch-engine.js`):
  - `removeScenesFromActiveIndex()` — удаляет из active index только указанные сцены (SREM).
  - `clearLeasesForScenes()` — batch DELETE lease/meta/completed ключей для указанных сцен.
  - `clearGpuHubQueues()` — централизованная очистка GPU hub очередей и dedup-ключей.
  - Ранее `clearBookFromActiveIndex()` и `clearAllLeasesForBook()` удаляли **все** сцены книги,
    убивая параллельную генерацию других сцен в той же книге. Теперь очистка точечная.
  - Счётчики quota больше не сбрасываются при регенерации (force-dispatch сам корректирует).
  - Коммит: `89fb6c4`
  - См. также: `docs/02-orchestration/GPU_HUB_CLEANUP.md`

- **TTS chunk size reduced to 250 chars** (`backend/src/audio/audio-service.js`,
  `backend/src/audio/chunks.js`):
  - Уменьшен размер TTS-чанков с 500 до 250 символов для предотвращения
    обрезания (truncation) моделью Qwen.
  - Исправлен race condition при мерже аудио — добавлен retry-цикл.
  - Коммит: `c042a7b`

- **build_id now resolved from book manifest.json** (`backend/src/routes/generation-routes.cjs`,
  `backend/src/routes/debug-routes.cjs`):
  - Все read-эндпоинты (waveform, timings, audio) теперь читают build_id из
    `manifest.json` книги через `getEffectiveBuildId()` вместо хардкода `'default'`.
  - Коммиты: `1fbd0c8`, `c9f7df5`

- **AI <think> reasoning blocks stripped on backend** (`backend/src/routes/ai-routes.cjs`,
  `backend/src/helpers/utils.cjs`):
  - Теперь stripping происходит на бэкенде, а не на фронтенде, чтобы <think>-блоки
    не попадали в историю чата вообще.
  - Коммиты: `48a1954`, `c2f37e4`

- **Hardcoded Russian UI strings replaced with English** (`frontend/.../GenerateViewModel.kt`,
  `frontend/.../MainActivity.kt`):
  - Заменены хардкодные русские строки на английские в GenerateViewModel и MainActivity.
  - Изменён лейбл таба редактирования с множественного "Units/Модули" на единственное
    "Unit/Модуль".
  - Коммиты: `951c980`, `8b626fa`

### Documentation

- **GPU_HUB_CLEANUP.md** (`docs/02-orchestration/GPU_HUB_CLEANUP.md`):
  - Новая документация по очистке stale-задач GPU Hub при регенерации.
  - Описаны все 5 шагов очистки: dedup-ключи, очереди, running, result-кэш.
  - Описаны scene-specific функции `removeScenesFromActiveIndex` и `clearLeasesForScenes`.
  - Полный протокол регенерации и cancel-generation.

- **REGENERATION_SYSTEM.md updated** (`docs/02-orchestration/REGENERATION_SYSTEM.md`):
  - Добавлен раздел про scene-specific очистку.
  - Обновлён протокол POST /regenerate с новыми шагами 8–10.
  - Обновлён Redis Key Space.
  - Исправлен pre-existing issue в шаге очистки.

- **ARCHITECTURE.md updated** (`docs/01-overview/ARCHITECTURE.md`):
  - Упомянуты новые функции в Runtime Scheduler, Dispatch Engine, Generation Routes.
  - Ссылка на GPU_HUB_CLEANUP.md.

## [Unreleased] — 2026-07-09

### Fixed

- **IU timings теперь рассчитываются от реальной длительности аудио, а не от плэйсхолдера**
  (`backend/src/image/iu-processor.js`, `backend/src/orchestration/scene-callbacks.js`):
  - `getSceneDuration()` — новый приоритет: mp3-файл → scene_assets (ready) → image_units (stale) → scene_assets (placeholder).
    Раньше первым был `image_units.scene_duration_sec` (устаревшее значение от плэйсхолдера), из-за чего IU тайминги
    (start_ms/end_ms) были пропорциональны плэйсхолдеру (~0.3s/word), а не реальному TTS-аудио.
  - `handleAudioCompleted()` — при приходе реального аудио пересчитывает все IU тайминги пропорционально новой
    длительности, если Δ > 1s. Обновляет `scene_duration_sec`, `estimated_duration_sec`, `start_ms`, `end_ms`.
  - Все 473 теста проходят.
  - Решает проблему: «реальные IU имеют больший тайминг, чем расчётные; при ручной правке 3 юнитов остальные
    сдвигаются и не помещаются полностью».

- **build_id теперь всегда записывается в манифест при создании книги**
  (`backend/src/book/lazy-book/draft.js`):
  - `createDraftBook()` теперь добавляет `build_id: build_<bookId>` в манифест.
  - Раньше манифест не содержал build_id, и все роуты фоллбечились на `'default'`,
    из-за чего IU создавались под build_id='default' вместо реального билда.
  - Все 473 теста проходят.

### Chore

- **Очистка БД, Redis и диска** — удалены все остатки старых книг:
  - PostgreSQL: TRUNCATE всех 30 таблиц (данные, схема сохранена)
  - Redis: FLUSHALL
  - /data/books/ и /data/output/ очищены

## [Unreleased] — 2026-07-08

### Added

- **Storyboard Polish — continuity correction step** (`backend/src/services/agent-prompts.js`,
  `backend/src/services/agent/pipeline-steps.js`, `backend/src/services/agent/pipeline-runner.js`):
  Новый этап постобработки визуальных юнитов. После генерации всех IU для окна вызывается
  `stepPolishStoryboard` — AI в роли Storyboard Supervisor согласовывает последовательность
  кадров: правило 180°, прогрессия крупности планов, непрерывность позиционирования
  персонажей, отсутствие телепортаций. Меняет только `visual.prompt` и `visual.shot`.

- **Passport Reconciliation — Сверка паспортов** (`backend/src/services/agent-prompts.js`,
  `backend/src/services/agent/pipeline-steps.js`, `backend/src/services/agent/pipeline-runner.js`):
  Новый этап перед Storyboard Polish. AI удаляет семантические дубликаты описаний из
  `visual.prompt`, которые конфликтуют с автоматически инжектимыми паспортами персонажей
  (base_appearance, clothing_base и т.д.). Убирает «две шляпы» — повторяющиеся признаки.
  Step type `reconcile_passports` добавлен в check constraint БД.

- **scene.passport override mechanism** (`backend/src/image/prompt-builder.js`):
  `resolvePassport` теперь проверяет `scene?.passport?.[c.id]` с наивысшим приоритетом.
  Позволяет переопределить поля глобального паспорта (clothing_base, appearance и т.д.)
  на уровне конкретной сцены — для смены одежды, ранений, временных изменений.

### Changed

- **MAX_WINDOW_CHARS теперь вычисляется из MAX_SCENES_PER_CHUNK** (`agent-prompts.js`):
  `MAX_WINDOW_CHARS = 100 + MAX_SCENES_PER_CHUNK × 1300` вместо хардкода 4000.
  При изменении количества сцен на окно символьный бюджет подстраивается автоматически.

- **VBook progress — циклический индикатор** (`frontend/.../GenerateViewModel.kt`,
  `frontend/.../MainActivity.kt`): `WorkerUi.indeterminate` для VBook-этапов (ANALYZING,
  CREATING_SCENES). Скрывает x/y и z%, показывает циклический spinner.

- **locations.json больше не содержит visual_style и default_mood** (`lazy-book/create.js`):
  Убраны поля-пустышки, которые не несли смысловой нагрузки. `cinematic_space` оставлен
  (используется для fuzzy-матчинга в prompt-builder.js).

### Removed

- **voice из characters.json** (`ai/examples/characters.json`, `lazy-book/create.js`):
  Поле `voice` удалено из character-объектов при записи в `characters.json`.
  Голоса хранятся только в `voices.json`.

---

## [Unreleased] — 2026-07-07

### Changed

- **Scene title generation moved to enrichment step** (`backend/src/services/agent/pipeline-steps.js`):
  `stepEnrichScenes()` теперь отвечает за генерацию заголовков сцен (title).
  Убран конфликт между chapter-title и scene-title в промпте создания сцен.

- **Locations prompt — запрет создания локаций из персонажей** (`agent-prompts.js`):
  Добавлено явное правило: "Do NOT create locations for characters, people, groups,
  or their actions/descriptions". Запрещены лишние поля (visual_style, cinematic_space,
  default_mood) в locations prompt.

- **Visual prompt — AI больше не пишет location** (`agent-prompts.js`):
  Из guiding question убран `WHERE`. AI пишет только `character_id`; location
  inject-ится автоматически в `buildImagePrompt`.

- **Generic nouns — строгое правило** (`agent-prompts.js`):
  Добавлено: "STRICT RULE — ALWAYS write character_id, never generic noun".
  Если в Characters in scene есть character_id, AI обязан использовать exact ID,
  а не generic nouns ("the editor", "the bald man").

- **Визуальный промпт — запрет location в grounding** (`agent-prompts.js`):
  Grounding rule: "Do NOT name the scene's setting (city, street, park, room) —
  it is set by scene.location.id."

- **Hardcoded 3 заменён на MAX_SCENES_PER_CHUNK** (`pipeline-steps.js`):
  В repair-текстах возврата "at most 3" заменено на `at most ${MAX_SCENES_PER_CHUNK}`
  и "stop after scene 3" → "stop after scene ${MAX_SCENES_PER_CHUNK}".

### Fixed

- **Progress messages in chat** (`agent-routes.cjs`):
  `pollDuringBootstrap` теперь захватывает промежуточные стадии прогресса.
  Исправлен дубликат через `initialLastMsg`.

- **VBook progress messages in chat** (`agent-service.js`, `window-generator.cjs`):
  Первое окно показывает детальные стадии; последующие окна — минимальный summary.

- **Coverage comparison — нормализация кавычек/тире/пробелов** (`source-coverage.js`):
  Нормализует `\r\n`→`\n`, NBSP→space, кавычки и тире перед сравнением coverage.
  Добавлен `gap_preview` для отладки.

- **Debug `gap_preview` log removed** (`source-coverage.js`):
  Убран избыточный debug-лог.

---

## [Unreleased] — 2026-07-02

### Fixed

- **VBook progress uses actual generated-block counters** — backend SSE events now
  include `window_scene_index`, `window_total_scenes`, and `window_start_scene`.
  `/agent-status` exposes the same block metadata when it can be derived from
  `agent_sessions.window_data`. Android uses those exact counters first and treats
  `window_size` only as a legacy fallback cap. This fixes incorrect modulo-based
  progress after a previous block produced fewer than 3 scenes.

- **Generic scene titles from fallback splitter** (`backend/src/services/agent-service.js`,
  `backend/src/book/lazy-book/index.js`): `buildFallbackScenes()` no longer assigns
  `"Scene N"` titles — instead `extractSceneTitle()` extracts a meaningful title from
  the scene text (first sentence, ~8 words max). `createOrAppendScenes()` also detects
  and replaces generic AI-generated titles like `"Scene 1"` / `"Сцена 2"` with
  text-extracted titles. This fixes scenes 2–4 in the first VBook window showing
  placeholder names instead of descriptive Russian titles.

- **Backtick syntax error in agent-prompts.js** — unescaped `` `.` `` backtick
  literals inside a template literal (line 156) caused `SyntaxError`.

- **Scene splitting duration validation** — scenes are now validated against
  `SCENE_MAX_SEC=30s` (soft) and `SCENE_TARGET_SEC=20s` during the split,
  not only after persistence. Oversized scenes trigger one AI retry with
  duration feedback, then are accepted with a warning to avoid coverage gaps.

- **Scene coverage no longer forces full-buffer consumption** — the splitter now
  validates that generated scenes form a contiguous verbatim prefix of the
  1500-character buffer. Unused buffer tail is left for the next call instead of
  being skipped by advancing to the planned buffer end.

- **Deterministic fallback is sentence-aware** — `buildFallbackScenes()` now
  uses `splitIntoSentences()` to group whole sentences into ~20s scenes,
  falling back to paragraph-even split only when no sentence boundaries exist.
  The old fallback split by paragraphs regardless.

### Changed

- **Agent prompt (scenes):** Replaced `"EXACTLY 3 scenes"` with "up to 3 scenes"
  over the provided buffer. The prompt keeps the ~20s target and ~30s soft
  ceiling, but allows the agent to stop before consuming all buffered text.

- **Unified validation in runPipeline:** Coverage (hard) and duration (soft)
  validated in a single post-AI loop with one repair retry. Coverage is checked
  for the generated prefix; `currentOffset` advances from `next_offset` /
  last-scene coverage, not from `MAX_WINDOW_CHARS`.

- **Cross-window seam diagnostic:** `bootstrapNextWindow()` logs a warning if
  visible (non-header, non-whitespace) text exists between the previous
  window's covered end and the next window's narrative start.

### Added

- **`estimateSpeechDurationSec(text)`** — pure function in
  `placeholder-audio.js`, 0.3s/word, min 2s. Replaces inline word counting
  and is usable at scene-split time (no DB access).

- **`splitIntoSentences(text)`** — sentence tokenizer in `agent-service.js`
  that splits on `. ! ? …` with closing-quote consumption, plus paragraph
  breaks. Exported for testing.

- **Constants in agent-prompts.js:** `SCENE_TARGET_SEC=20`, `SCENE_MAX_SEC=30`,
  `SCENE_MIN_SEC=5`, `MAX_SCENES_PER_CHUNK=3`.

- **Unit tests** (`tests/scene-split.test.js`, 21 tests) for
  `estimateSpeechDurationSec`, `splitIntoSentences`, and
  `buildFallbackScenes`.

- **Audit script** (`scripts/audit-scenes.js`) — scans all books on disk,
  checks scene durations against targets and verifies source coverage
  continuity per chapter.

---

## [Unreleased] — 2026-07-01

### Fixed

- **Chapter title duplication (frontend)** — When `chapter_title` already contains
  `"Глава 1 — Name"`, frontend no longer prepends another `"Глава 1 — "` prefix.
  4 methods in AiAssistantFragment.kt (updateContextBar, addContextualPosition,
  addContextualWelcome, sendMessage), 2 in NavigateFragment.kt (updatePositionBar,
  rebuildStructure), 1 in EditFragment.kt (updatePositionLabel).

- **chapter_intro scene_title shortened** — Backend lazy-book/index.js:
  programmatic chapter_intro scene now uses short `"Глава 1"` as scene_title
  instead of full `"Глава 1 — НИКОГДА НЕ РАЗГОВАРИВАЙТЕ..."`.

### Changed

- **AI prompt: EXACTLY 3 scenes + ~65 word guideline** — agent-prompts.js
  scenes prompt: `"Split the text into EXACTLY 3 scenes"` with ~65 word limit
  (≈20s audio at Russian speech rate). Natural boundaries preferred over
  equal-length chunks. If a sentence ends slightly over ~65 words, finish it
  — do NOT cut mid-sentence.

- **Progress shows real scene count** — frontend GenerateViewModel.kt:
  `totalInWindow` tracks actual scene count per window (via `lastSceneWindowMax`)
  instead of hardcoded `windowSize = 3`. Shows accurate progress like 2/2 or 3/3.

### Removed

- **Programmatic scene splitting** — agent-service.js: removed while-loop that
  artificially split large scenes by paragraphs. AI now handles scene division
  via prompt instruction alone.

---

## [Unreleased] — 2026-07-05

### Removed

- **`unit.participants` from entire system** — LLM no longer generates `participants`
  for units. `coreference.js` (unit-level validation) and `applyScenePairParticipantFallback`
  removed. `inferCharactersFromPrompt` promoted from fallback to primary method for
  character passport injection — passports are now injected ONLY for characters mentioned
  in the unit's visual prompt text, never from `scene.participants`.
  
  Affected files:
  - `agent-prompts.js` — cleaned units/visuals prompts
  - `pipeline-steps.js` — removed unit.participants processing
  - `pipeline-runner.js` — removed coreference resolution step
  - `coreference.js` — reduced to stub
  - `visual-utils.js` — removed 2 unused functions
  - `prompt-builder.js` — `buildCharacters()` now uses `inferCharactersFromPrompt` only
  - `prompt-dependency-registry.js` — `sceneReferencesCharacter` scene-level only
  - `video-workflows.js` — removed unit.participants from storyboard
  - `book/lazy-book/parse.js`, `create.js` — removed unit.participants
  - `agent-service.js` — cleaned exports
  - Frontend `AiAssistantFragment.kt` — removed unit.participants display
  - Examples `ch-*.json` — removed unit-level participants
  - Tests updated (485 passing, 0 failing)

---

## [2026-06-27]

### Security

- **S.1 / Н.4: Секреты вынесены из git** (`docker-compose.yml`, `.env`, `.env.example`) —
  боевые `OPENROUTER_API_KEY` и пароль PG больше не хранятся в открытом виде в отслеживаемом
  файле; читаются из gitignored `.env` через `${VAR:?...}`-ссылки (fail-fast при отсутствии).
  ⚠️ Старые значения остаются в истории git с `380a777` — **требуется ротация**.
  Коммит: `6dca53a`

### Removed

- **D.3 / L1: Удалён мёртвый governance-кластер** — `src/api/runtime.js` (1758 строк, нигде
  не импортировался) + 16 debug-only модулей `runtime/`, шесть из которых делали `require()`
  на несуществующие файлы (потенциальные 500-е на debug-эндпоинтах). `runtime/`: 37 → 21 модуль.
  Живые `circuit-breaker`/`fairness-engine`/`retry-budget-manager` сохранены. Коммит: `311f44a`

### Changed

- **M5: Единый арбитр состояния** — все прямые `setAssetState` / `callback+markDispatchCompleted`
  заведены через Orchestrator-фасад (`completeStage`); P2 (task-handler), P4/P5/P6 (reconciliation,
  scene-restoration, startup-recovery). Linear-state (L1–L7) → производная `deriveLinearState`.
  Коммиты: `5d5e1a3`, `2807a38`, `3562778`…`cadad04`

- **M3: Диск — факт, не решение** — `restoreChunkStatusForScene`/`reconcileWindowStatuses` пишут
  `ready` только при актуальной PG-версии (version-gate); stale-файлы не отменяют force-regen.
  Коммиты: `91f104f`, `cc7d706`

### Added

- **O2: Prometheus-метрики** — quota utilisation, lease age, tick duration. Коммит: `40acaf4`

---

## [Unreleased] — 2026-06-26

### Fixed

#### Н.0–Н.9: Критические баги closed

- **Н.0: Happy path tests** (`backend/tests/happy-path.test.js`) — 30+ тестов на lease, quota, per-asset state, callbacks, scheduler.
  Коммит: `15978e6`

- **Н.1: Идемпотентность /gpu/task/result (C4)** (`backend/src/services/task-handler.cjs`) — SET NX dedup по ключу с build_id, TTL 3600s.
  Коммит: `d804a77`

- **Н.2: Один владелец release квоты (C1)** (`backend/src/runtime/dispatch-engine.js`) — удалены все releaseQuota из scene-callbacks, markDispatchCompleted — единственный владелец.
  Коммит: `4e007e2`

- **Н.3: Атомарные квоты (M2)** (`backend/src/runtime/dispatch-engine.js`) — acquireQuota на Lua EVAL: атомарные GET+check+INCR.
  Коммит: `636da04`

- **Н.4: Error-safe markDispatchCompleted** (`backend/src/services/task-handler.cjs`) — 6 callback+markDispatchCompleted пар в try/finally.
  Коммит: `fbb6493`

- **Н.5: PG status=ready (C2)** (`backend/src/orchestration/scene-callbacks.js`, `backend/src/storage/postgres/repositories/scene-assets-repo.js`) — markReady добавлен во все три completion-колбэка.
  Коммит: `cf0a48a`

- **Н.6: Атомарный per-asset RMW (M1)** (`backend/src/state/scene-state.js`) — JSON (GET+merge+SET) → Redis Hash (HSET/HGETALL).
  Коммит: `1a0867d`

- **Н.7: GENERATING per-asset при диспатче (§5.1)** (`backend/src/orchestration/scene-orchestrator.js`) — setAssetState(..., GENERATING) во всех execute*Dispatch.
  Коммит: `f0b81de`

- **Н.8: Развести два registry (C3)** (`backend/src/storage/asset-registry.js`, callers) — Redis registry функции переименованы с суффиксом `Redis`.
  Коммит: `5182455`

- **Н.9: Убрать dead MAX_CONCURRENT counters (M4)** (`backend/src/runtime/runtime-scheduler.js`) — удалены дублирующие quota функции и константы.
  Коммит: `0adc930`

### Fixed

- **AI chat errors & VBook progress polling** (`backend/src/routes/ai-routes.cjs`, `backend/src/services/ai-service.js`, `frontend/.../GenerateViewModel.kt`):
  - Fixed AI chat error handling and trigger endpoint.
  - Fixed VBook progress polling from frontend.
  - Fixed missing `gpuProgressDoneAt` reset after `clearVBookProgress`.

- **Trigger dedup & background loop** (`frontend/.../WindowTriggerManager.kt`, `frontend/.../MainActivity.kt`):
  - Fixed trigger deduplication to prevent duplicate window triggers.
  - Fixed background polling loop for VBook progress.
  - Fixed position label rendering in EditFragment.

- **AI JSON parse error — CoT think tags** (`backend/src/services/ai-service.js`):
  - Strip chain-of-thought XML tags (`<think>`, `<reasoning>`) from AI responses before JSON parsing.
  - Increased `maxTokens` from 2048 to 4096 for analysis steps.

- **VBook agent status polling** (`frontend/.../GenerateViewModel.kt`, `frontend/.../AiAssistantFragment.kt`):
  - Fixed `poll checkVBookAgentStatus` to work in the active VBook branch.
  - Fixed chapter numbering for special types (cover, prologue) in `AiAssistantFragment`.

### Chore

- **Dead code removal** (`backend/src/helpers/utils.cjs`): Removed unused `safeBuildPath` and `safeBuildPathAbsolute` functions (duplicated in `cleanup-service.cjs`).

---

## [2026-06-24]

### Fixed

- **Infinite window-trigger loop** (`frontend/.../WindowTriggerManager.kt`, `backend/src/services/agent-service.js`):
  - Frontend: removed `isLastChapterScene` condition that fired on every last scene of a chapter, not just window boundaries. Added 60s cooldown between triggers. Added one-shot guard per unit position.
  - Backend (`bootstrapNextWindow`): added dedup check — if the latest session is 'completed' or 'paused' with no remaining text/scenes, return `all_done`. Added offset dedup via DB query to prevent processing the same text offset twice.

- **Cover chapter ordering** (`backend/src/book/lazy-book/index.js`): `createOrAppendScenes()` no longer overwrites `chapters_order` with a simple `readdirSync().sort()`. Now scans chapter files for `type: 'cover'` and ensures the cover chapter stays at position 0.

- **`bootstrapNextWindow()` window_data lookup** (`backend/src/services/agent-service.js`): The function creates a *new* `agent_sessions` row for each window, which has null `window_data`. Now it queries the previous session's `window_data` (`SELECT ... WHERE window_data IS NOT NULL ORDER BY created_at DESC LIMIT 1`) to recover `currentOffset`, `all_characters`, and `all_locations`. Previously each new window restarted from offset 0, overwriting already-processed scenes.

- **CHECK constraint: `'paused'` status** (`backend/src/storage/postgres/schema.js`): Added `'paused'` to the `agent_sessions.status` CHECK constraint (`IN ('running','paused','completed','failed')`). A `runMigrations()` step drops and recreates the constraint on existing tables. Previously `updateSession()` with `status = 'paused'` failed atomically, preventing `progress_msg` from being saved — the chat showed only three dots instead of generation stages.

- **Null-preserving IU timing insert** (`backend/src/storage/postgres/repositories/iu-repo.js`): Changed `data.start_ms || 0` → `data.start_ms != null ? Number(data.start_ms) : null` so that null timings remain null in PostgreSQL instead of being stored as `0`. This fixed downstream checks that treat `0` as a valid timing value.

- **Timing persistence** (`backend/src/routes/generation-routes.cjs`):
  - **Storyboard endpoint**: After computing `estimated_duration_sec`, now also computes cumulative `start_ms`/`end_ms` boundaries and persists them to `image_units` immediately.
  - **GET /timings endpoint**: After computing timing boundaries in memory, persists them via `upsertIuTiming()` so subsequent calls don't recompute from scratch.

- **End-of-window trigger restored** (`frontend/app/src/main/java/com/example/animastor/ui/EditFragment.kt`): Recreated `checkEndOfWindowAndTrigger()` — detects the user selecting one of the last 3 units of the last scene in a window and calls `repository.triggerNextWindow()`. The function was previously removed during a refactor with a note that it was moved to `PlaybackViewModel`, but was never re-implemented there.

### Feat

- **Per-window reconnaissance** (`backend/src/services/agent-service.js`, `backend/src/book/lazy-book/parser.js`):
  - Characters and locations are now extracted and merged from each window, not just the first.
  - ALL-CAPS chapter headings detection without explicit `Глава` marker.
  - `injectChapterMarkers()` auto-inserts `[ГЛАВА: TITLE]` markers into source text.

- **Unified GPU+VBook progress panel** (`frontend/.../MainActivity.kt`, `frontend/.../GenerateViewModel.kt`):
  - VBook agent shown alongside GPU workers in the same progress panel.
  - Each worker type gets its own row (name + count + percent + progress bar).
  - Completed workers auto-hide after 10 seconds.

- **Global window trigger** (`frontend/.../WindowTriggerManager.kt`):
  - `WindowTriggerManager` observes `SharedPositionManager` from any screen.
  - Triggers next-window generation when user navigates to last 3 units of the last scene in a window.
  - 60s cooldown, dedup per window, one-shot per unit position.

### Chore

- **TTL 14400 for iu-progress** (`backend/src/.../iu-repo.js`): TTL increased from 3600 to 14400 seconds.
- **Remove shouldGenerateIUImage dead code**: Removed unused function that was already dead.
- **PATCH snapshot-based diff**: Updated diff algorithm to work with PATCH endpoint.
- **Update docs**: CHANGELOG.md, PROJECT_STRUCTURE.md.
# 2026-11-07 — Добавлена разведка слоя видео для оркестрации v2: `architecture/ORCHESTRATION_V2_RECON_VIDEO.md`.
