# Android ↔ Web Parity — канонический документ

> **Статус:** Current, канонический (2026-10-29). Единственный источник по
> паритету Android ↔ Web. Копии `ANDROID_WEB_PARITY.md` в репозиториях
> `animastor-android` и `animastor-web` — только ссылка сюда.
> **Эталон:** web (`animastor-web`: `frontends/app/src`, `packages/*/src`).
> **Состояние на 2026-10-29:** android `main` `2d23f49` (0.2.0, versionCode 2),
> web `main` `38c59ad`.
> **Состояние на 2026-10-31:** android `main` `209a179` (0.2.3, versionCode 5),
> web `main` `a64e444`.

Содержание: Правила паритета · Решения · Открытые GAP · Редактор V2 · Расхождения чата · Аудит
(чекпойнты 1–5) · История (карта 2026-08-21).

---

## Правила паритета

> Утверждено владельцем 2026-10-29. Сведены из сложившейся практики чекпойнтов
> 1–5 (2026-10-29); в AGENTS.md отдельных правил паритета нет.

0. **В той же задаче.** Видимое пользователю изменение в одном фронте в той же
   задаче либо реализуется во втором фронте, либо записывается здесь как GAP /
   WEB-ONLY / ANDROID-ONLY с причиной. Внутренние транспортные правки
   (HTTP-клиент, логирование) паритета не требуют, но в отчёте указывается,
   что UI не меняется.
1. **Эталон — описание поведения в docs; web — основная реализация.** При
   расхождении фронтов сначала решается, кто прав (запись в «Решения» или
   «Расхождения»), затем чинится неправый — в том числе web.
2. **Один контракт.** Те же эндпоинты, поля запросов/ответов, коды ошибок и их
   маппинг; никакого Android-специфичного API. Backend — единственный источник
   истины (после мутации состояние перечитывается, а не достраивается локально).
3. **Одинаковые ключи и тексты i18n** (`i18n.ts` ↔ `strings.xml`, en + ru) и
   одинаковая валидация. Логика — в чистых хелперах (без Android framework) с
   JVM-тестами на тех же фикстурах, что и web-тесты.
4. **Каждое расхождение имеет тег** (см. Legend в разделе «Аудит»): PARITY,
   ANDROID GAP (→ FIXED), ANDROID-ONLY, WEB-ONLY, BACKEND-ONLY, N/A.
5. **ANDROID-ONLY и WEB-ONLY — только решением**, записанным в «Решения» с
   датой и автором решения. Без записи расхождение считается GAP.
6. **Чекпойнт** = диапазон web-коммитов, затронувших `frontends/app/src` или
   `packages/*/src`; матрица «web-коммит → Android evidence (файл:строка) →
   статус»; полный отчёт в `/home/animastor/reports/ГГГГ-ММ-ДД/`. Новый
   чекпойнт добавляется сверху раздела «Аудит».
7. **GAP закрыт**, когда в таблице есть хэш Android-коммита, а
   `./gradlew testDebugUnitTest` (0 failed) и `apk-build.sh` прошли.
8. **Один документ.** Правки паритета вносятся только сюда (animastor-docs,
   ветка → merge в main); в репозиториях кода — ссылка.

---

## Решения

| Дата | Решение | Кто | Тег |
|---|---|---|---|
| 2026-12-19 | **Ручные границы юнитов в редакторе** (`05-frontend/PLAYER_STATE.md` «Тайминги юнитов», `05-frontend/VBOOK_V5_API.md` §4.4): перетаскивание маркера waveform не заходит за соседа и не делает юнит короче 200 мс (`clampUnitDrag`); отказ `PUT /timings` (400 / 409, `@animastor/player` 0.5.2) или сбой → тайминги перечитываются с сервера. Web `frontends/app/src/features/editor/hooks/timingDrag.ts` + `useTimeline` (ветка `fix/editor-timing-drag`; vitest 1112/1112, tsc OK). Android `TimingDrag.kt` + `EditFragment` (0.8.16 (53), та же ветка; `testDebugUnitTest` 651/0, `TimingDragTest` 6/6, `apk-build.sh release` OK). Плееры не менялись: смену только `?v=` сторибоарда уже ловят `queueSignature` / `queuePlaysDifferently` (тесты добавлены на обоих) | Задание владельца 19.12 (`reports/2026-12-19/apk-0.8.15-and-manual-timings.md`) | PARITY |
| 2026-12-19 | **Одни границы юнитов у плеера и редактора** (`05-frontend/PLAYER_STATE.md` «Тайминги юнитов», `05-frontend/VBOOK_V5_API.md` §4.4): сервер `@animastor/player` 0.5.1 — `/storyboard` = `/timings`, без `start_ms: null`; клиент — один список начал юнитов (`unitStarts`) для позиции → юнит (смена модуля, субтитры), «Старт» с модуля и гейта видео, отсутствующий `start_ms` не читается как 0. Web `playbackGate.unitStarts` / `unitIndexAt` (`@animastor/web-player` 0.3.2, ветка `fix/player-unit-boundaries`; vitest 133/133, tsc OK). Android `PlayerGate.unitStarts` / `unitIndexAt` (0.8.15 (52), та же ветка; `testDebugUnitTest` 644/0, `PlayerUnitTimingsTest` 6/6, `apk-build.sh release` OK, APK не выложен). Ошибка была на обоих фронтах одинаково (`?? 0` / `?: 0L`). Редакторы обоих фронтов читают `/timings` — не менялись | Задание владельца 19.12 (`reports/2026-12-19/player-subtitles-out-of-sync.md`) | PARITY |
| 2026-12-19 | **Плеер перечитывает очередь при повторном показе** (`05-frontend/PLAYER_STATE.md` «Повторный показ «Плеера»», `AUTO_VOICE_REFERENCE.md` §0.2a): экран «Плеер» снова открыт для той же книги → `GET /playback-queue`; порядок, версионные URL, длительность или черновик отличаются → мягкое обновление, как после генерации; не отличаются → ничего. Web `PlayPage` → `playbackStore.refreshQueueIfChanged` (`@animastor/web-player` 0.3.1, `9653c14`, ветка `fix/player-stale-queue`; vitest 127/127, tsc OK). Android `PlayFragment.onHiddenChanged(false)` → `PlaybackViewModel.refreshQueueIfChanged`, чистый `queuePlaysDifferently` (`779edef`, 0.8.14 (51), та же ветка; `testDebugUnitTest` 638/0, `PlayerQueueRefreshTest` 3/3). На Android ошибка не воспроизводилась (опрос генератора живёт при скрытой вкладке), правка — та же защита. Web-пакет публикует владелец, затем приложение переходит на 0.3.1 | Задание владельца 19.12 (`reports/2026-12-19/voice-pin-not-applied.md`) | PARITY |
| 2026-12-18 | **Референсы во всех книгах — экраны** (`IMAGE_REFERENCES.md` §2, §5.4, §8.1; `HERO_CARD.md` §6; `VBOOK_V5_API.md` §4.6, §5): настройки слоя «Изображение» больше не предлагают «По описанию / По референсам», остался режим «Качество / Черновик»; `GET layer-config` даёт фактический путь, `PUT` шлёт только `image_reference_mode`, `affected` — только режим. В настройках и Генераторе строка «Картинки рисуются по референсам героев» / «Картинки рисуются по описанию: нет подходящего GPU-сервера» (`image_path_reason`). В прогрессе строки «Изображения» — «По тексту: имя — причина» для всех `image_refs_text` (`clothes_empty`, `auto_failed`, `auto_exhausted`, `reference_broken`, неизвестная). В карусели `no_reference` — обычная картинка без приглушения, плашка «без референса» / «Модуль N · без референса», не «Устарело»; подсказка «Нарисован по описанию героя, без референса». Ручная серия без узла — 409 `no_reference_worker` с текстом «Нет подходящего GPU-сервера для референсов. Кадры рисуются по описанию.». Дополнение владельца 6–8: в карточке героя портрет, кандидаты портрета, реф одежды и его кандидаты увеличиваются окном поверх страницы (крестик, клик вне, Esc, «Назад» Android); пустой кандидат — «Создаётся» и три плавно растущие точки (при `prefers-reduced-motion` / `ANIMATOR_DURATION_SCALE = 0` без анимации); иконка Генератора пульсирует золотым во время серии из карточки (frontends отслеживают `command_id` по `GET /generate/progress`, backend не менялся). Общая фикстура `imageProfile.fixture.json` и тесты на обоих фронтах. Web `7fac6c2` (ветка `feat/image-refs-auto-ui`, vitest 1071/0, tsc OK); Android `742bbe7`, 0.8.10 (47), та же ветка (`testDebugUnitTest` 614/0, `./apk-build.sh release` OK). Не влито, не выложено | Задание владельца 18.12 | PARITY / GAP → FIXED |
| 2026-12-13 | **События «книгу изменили»** (`05-frontend/EDITOR_LAYOUT_V2.md` §6.3, `EDITOR_ENTITY_CRUD.md` «События книги», задача 13г): SSE `/events`, запасной опрос `/version` раз в 30 с, `X-Client-Id` во всех записях; чужое событие → книга перечитывается, черновик сверяется. Паузы и правила одинаковые: `bookEvents.ts` / `BookEvents.kt`, одинаковые случаи в тестах. Отличие по платформе: Android подписан, пока редактор на экране, и помнит версию между показами; web — пока редактор открыт. Web `3088633`, выложен с `d9abb5b`, android `bf24d80`, 0.8.6 (43), выложен | Задание владельца | PARITY |
| 2026-12-13 | **Web: планшет в альбомной и карусель** (`05-frontend/EDITOR_LAYOUT_V2.md` §7.1, §7.4, задача 7д): 900–1179px и ширина больше высоты — слева карусель, чипы, дорожка, справа быстрый блок; лента внизу, шторки как на телефоне. На Android в альбомной — лента слева и инспектор (§7.3): вид разный по заданиям. Карусель — три постоянных слота, без картинки 3:4; на Android — то же с 0.8.7 (44), android `96d841e` (задача 12б). Web `d9abb5b`, выложен | владелец 13.12 (задача) | раскладка — вид разный по решению; карусель — FIXED |
| 2026-12-13 | **Планшет в альбомной и сетка «Герои»** (`05-frontend/EDITOR_LAYOUT_V2.md` §7.3, `HERO_CARD.md` §2, задача 12): на Android лента слева, инспектор справа вместо шторки, быстрый блок развёрнут; поворот меняет раскладку, черновик цел. Порог — `smallestWidth` ≥ 600dp и ширина окна ≥ 800dp. Вместо холста с rail единиц — карусель. Плиток «Герои» в ряд — по ширине, портрет 3:4 в рамке. Android `936e4f4`, 0.8.5 (42), выложен; web не менялся | владелец 13.12 (задача); порог 800dp и карусель — при реализации | FIXED |
| 2026-12-13 | **`rev` / `if_rev` у сцены, страницы и локации** (`05-frontend/EDITOR_LAYOUT_V2.md` §6.3, `EDITOR_ENTITY_CRUD.md`, задача 13в): `PATCH` несёт `if_rev`, 409 → правки ждут, «Взять с сервера / Оставить моё» у первого изменённого поля и в списке правок; без `rev` в книге (старый backend) тела прежние. Web `2bc3268`, выложен, android `c108326`, 0.8.4 (41), выложен. Правила одинаковые: `draftStore.ts` / `DraftStore.kt` | Задание владельца | PARITY |
| 2026-12-13 | **Быстрый блок и дорожка, закрытие GAP** (`05-frontend/EDITOR_LAYOUT_V2.md` §2, §4, задача 11г): превью — две строки на любой ширине, текст модуля — три; «Готово» на обеих платформах; дорожка читается по сцене, а не по модулю. У модуля без `id` на Android — сообщение вместо полей, на web остаются поля только для чтения. Web `e1498ee`, android `465c9fe`, 0.8.3 (40), выложены | владелец 13.12 | FIXED (обе платформы); модуль без `id` — вид разный по решению |
| 2026-12-13 | **Доводка быстрого блока** (`05-frontend/EDITOR_LAYOUT_V2.md` §2, §4, §4.2, §6.6, задача 11в): чипы кадра под каруселью, рассказчика в них нет; раскрытая строка — только поле, «+ негатив» лишь в свёрнутом промпте; плашка `full_text` в одну строку; «…» без знака препинания перед ним. Портреты в сетке «Герои» на Android. Новые ключи строк — `full_text_manual_short`, `full_text_rebuild_short`. Web `e9c761c`, android `367d39d`, 0.8.2 (39), выложены | владелец 13.12 | FIXED (обе платформы) |
| 2026-12-13 | **Текст модуля и негатив — в быстром блоке** (`05-frontend/EDITOR_LAYOUT_V2.md` §4, §11 П2, задача 7г): `text` — первая строка над промптом (превью до 3 строк, предупреждение о ручном тексте озвучки под ней); `image.negative` — второе поле внутри раскрытого промпта («+ негатив» в свёрнутой строке); из шторки «Модуль» и инспектора десктопа оба поля убраны. Ключи черновика и тела запросов прежние. Web | владелец 13.12 | FIXED (Android `ff3db47`, 0.8.1 (38)) |
| 2026-12-13 | **Новая раскладка и автосохранение на Android** (`05-frontend/EDITOR_LAYOUT_V2.md`, задачи 10 и 11): лента кнопок, шторки, полноэкранные Книга, Герои, Локации, быстрый блок, чипы, свайп, `full_text`. Android `73cba44`, 0.8.0 (37), выложен. Тела запросов и правила те же, что на web `16fbf8b`. Отличия — `EDITOR_LAYOUT_V2.md` §12.3. | владелец 13.12 | E2–E5, E8–E10 закрыты; E6 (планшет) и E7 открыты |
| 2026-12-13 | **Автосохранение редактора и доводка раскладки** (`05-frontend/EDITOR_LAYOUT_V2.md` §2, §2.1, §6.2–§6.5, §7.1, задачи 14 web и 7б): кнопки «Сохранить» нет, черновик уходит по потере фокуса, смене единицы, закрытию шторки или экрана, уходу со страницы; поле с ошибкой или конфликтом ждёт, остальные уходят; значок состояния четырёх форм; строка «Озвучка ещё не сгенерирована»; свайп карусели, обводка текущей карточки. Тела запросов прежние. Web `16fbf8b`, выкачен. Android — закрыто 2026-12-13, 0.8.0 (37), строки E9 и E10 ниже. Новый ключ строк — `track_voice_missing`; изменены `draft_fix_first`, `full_text_save_first`. | владелец 13.12 | FIXED (Android 0.8.0) |
| 2026-12-13 | **Новая раскладка редактора** (`05-frontend/EDITOR_LAYOUT_V2.md` §2–§9, §12.2, задача 7): вкладок нет; лента кнопок, шторка на телефоне, инспектор на десктопе, быстрый блок, «⋮» карточки, глава — в «Главе». Web `28c48f4`, выкачен. Новый модуль и сцена встают после текущих (`after_unit_id`, `after_scene_id`). Android — закрыто 2026-12-13, 0.8.0 (37), строки E2–E6 ниже. Новые ключи строк — в `i18n.ts`: `rail_label`, `quick_*`, `shot_*`, `card_menu`, `structure_remove_*`, `track_voice`; `field_shot` (ru) теперь «план». | владелец 12.12 | FIXED (Android 0.8.0); планшет — задача 12 |
| 2026-12-12 | **Полноэкранные Книга, Герои, Локации** (`05-frontend/EDITOR_LAYOUT_V2.md` §3, §8): экран поверх редактора со своей «Назад», общей «Сохранить» и состоянием черновика; локации — список и карточка; `openHero(id)`. Web `0e7244a` (`app/historyLayers.ts`, `features/editor/bookScreen.ts`, `BookScreenLayer.tsx`). Android — закрыто 2026-12-13, 0.8.0 (37), строки E3 и E5 ниже. Новых ключей строк нет. | владелец 12.12 | FIXED (Android 0.8.0) |
| 2026-12-12 | **Ручная правка `audio.full_text`** (`05-frontend/EDITOR_LAYOUT_V2.md` §6.6): правка, добавление и удаление модуля её не затирают (backend, действует для обоих фронтов). Web `2a7df77` (`features/editor/FullTextNotice.tsx`): пометка и «Пересобрать из модулей» в «Аудио» и под `text` модуля, недоступна при несохранённых `text` / `audio.full_text` сцены. Android — закрыто 2026-12-13, 0.8.0 (37), строки E8 ниже. Ключи строк `full_text_*` Android берёт из `i18n.ts`. | владелец 12.12 | FIXED (Android 0.8.0) |
| 2026-12-12 | **Единый черновик редактора** (`05-frontend/EDITOR_LAYOUT_V2.md` §6, П3, П4): одно «Сохранить» на книгу, по запросу на цель только с изменёнными полями (глава, модуль, сцена, страница, локация, герой), черновик в `localStorage` по `book_id`, список несохранённого, выбор при расхождении с сервером. Web `a0d6725` (`features/editor/draftStore.ts`, `draftSave.ts`; `sceneSave.ts` теперь собирает тело по цели, а не по вкладке). Android `378dea0`, 0.7.5 (36): `ui/editor/` — `DraftStore.kt`, `DraftFields.kt`, `DraftSave.kt` (близнецы), `EditorViewModel.kt`, черновик в файле по `book_id`; те же ключи `draft_*`, те же случаи в тестах. Попутно исправлено расхождение: Android терял `null` в теле — очистка метаданных книги, «Без озвучки» и очистка паузы страницы до сервера не доходили. | владелец 12.12 | FIXED |
| 2026-12-12 | **Редактор V2** (`05-frontend/EDITOR_LAYOUT_V2.md`): вместо вкладок — лента кнопок; кадр → шторка / инспектор, вся книга → полный экран с «‹ Назад», кнопки книги видны и на страницах; быстрый блок; одна «Сохранить» и единый черновик; Android-планшет в альбомной — по схеме десктопа web. Отменяет «вместо вкладок — поля страницы» (`VBOOK_V5_API.md` §8). Код не написан; разрывы переходного периода — раздел «Редактор V2». | владелец 12.12 | решение, план |
| 2026-12-12 | **Сохранение редактора** (вкладки «Глава» / «Сцена» / «Аудио» / «Модуль», `PATCH /book/:id/scene/:ch/:sc`). Найденное расхождение: Android слал поля всех открытых вкладок вместе с `unit_id` — сервер писал поля сцены в юнит, правка «Сцены» и «Аудио» терялась; голос и текст сцены уходили как `voice` / `full_text` вместо `audio.*`. Общий дефект обоих фронтов: слались и неизменённые поля — повтор `text` пересобирал `audio.full_text` (ручная правка терялась), слои устаревали. Теперь одинаково: поля только активной вкладки и только изменённые; `unit_id` — только у «Модуля»; без изменений запрос не уходит; юнит без `id` не сохраняется. Чистые функции web `features/editor/sceneSave.ts` ↔ android `ui/SceneSave.kt`, одинаковые случаи в тестах. Web и android 0.7.4 (35) — `fix/editor-save-fix`. Вкладка «Локации» не менялась: оба фронта шлют все поля всех показанных локаций. Backend-контракт не менялся: запрет `unit_id` вместе с полями сцены — отдельная задача. Отчёт — `reports/2026-12-12/editor-save-fix.md`. | задание владельца 12.12 | GAP → FIXED |
| 2026-12-12 | Карточка героя: **устаревший референс** (`IMAGE_REFERENCES.md` §7.1, `05-frontend/HERO_CARD.md` §6): `stale` — картинка / плеер приглушены, «Внешность изменилась — референс устарел» / «Голос изменился — референс устарел», «Перегенерировать» вместо «Создать…», команды и закрепление доступны без «Снять»; загруженный — только предупреждение `reference_passport_changed`. Одинаковые ключи строк ru/en (`hero_stale_regenerate`, `hero_ref_passport_changed`, `hero_img_passport_changed`). Web — `feat/hero-reference-staleness`; android 0.7.3 (34), та же ветка. Отчёт — `reports/2026-12-12/hero-reference-staleness.md` | задание владельца 12.12 | PARITY |
| 2026-12-12 | Редактор: **вид карточки страницы** (`05-frontend/VBOOK_V5_API.md` §8, «Вид карточки»): без картинки — «бумажный» фон и `page.text` по центру (засечки, переносы строк, обрезка многоточием; у обложки первая строка крупнее), плашка «Не сгенерировано» остаётся; метка типа сверху слева у любой карточки страницы по `page_kind` («Обложка» / «Титул главы» / «Титул части» / «Эпиграф», неизвестный — «Страница»), ключи i18n `page_kind_*` ru/en; у юнита без картинки — первые строки `unit.text` тем же стилем. Web `EditPage.tsx` (`CardPaper` / `CardMissing`), Android `EditFragment` (`prevIuText` / `prevIuKind` и такие же для current/next), `EditorTape.kt` — `pageKind` и `text`. Android 0.7.1 (32) | задание владельца | PARITY |
| 2026-12-12 | Редактор: **страницы в карусели** (`05-frontend/VBOOK_V5_API.md` §8): лента из `playback_order`, страница — один элемент со своей картинкой; панель страницы вместо вкладок, на Android — вместо диалога (`PageEditorDialog` удалён); таймлайн — озвучка страницы без маркеров. Web `features/editor/editorTape.ts`, Android `ui/EditorTape.kt` (0.7.0 (31)). Rail и вопрос о несохранённой правке — только десктоп web | задание владельца | PARITY |
| 2026-12-12 | Карточка героя: **портреты обликов и кандидаты** (`IMAGE_REFERENCES.md` §9.5, `05-frontend/HERO_CARD.md` §6): полоса портретов, вердикты словами, закрепить / override с подтверждением / снять / удалить / «Создать заново», ручная серия с `client_action`, загрузка, опрос 3 с, тексты 409 / 401; одинаковые фикстуры, ключи строк и кроп 45 %. Web `9217ee0`, `f4e0799` (merge `7b42d1b`, vitest app 554/0); android 0.6.0 (30) `083cdaa`, `d1e6b8d` (merge `4f3ab4f`, `testDebugUnitTest` 467/0, `./apk-build.sh release` OK). Отчёт — `reports/2026-12-12/hero-portraits-release.md`. | задание владельца 12.12 | PARITY |
| 2026-12-10 | Плеер: **черновой просмотр** несгенерированного (`architecture/VBOOK_FORMAT_V5.md` решения 21 (поправка) и 23, `05-frontend/PLAYER_STATE.md` «Черновой просмотр», `VBOOK_V5_API.md` §4.1): очередь — `mode` `ready` / `preview` (`none` пропускается; без `mode` — по `playable`); сцена-черновик — тишина на таймере по юнитам сторибоарда, субтитры, «Не сгенерировано» на юните без картинки, переход дальше, без запроса аудио; страница-черновик — `preview_text` крупно на шторах на `preview_duration_sec`; метка «Черновик» сверху слева; подсказка «Генератор» — только без ready и preview; позиция черновика — начало юнита (`silentUnitAt` / `silentUnitStartMs`, одинаковые функции). Web `@animastor/web-player` 0.3.0 `3694f05` (vitest пакета 122/0, app 536/0); android 0.5.0 (29) `e53ee94` (`testDebugUnitTest` 455/0, `./apk-build.sh release` OK). Навигатор и генератор не менялись. Отчёт — `reports/2026-12-10/player-preview.md`. | задание владельца 10.12 | PARITY |
| 2026-12-09 | Плеер: подсказка и бейдж «Не сгенерировано» (`05-frontend/PLAYER_STATE.md` «Подсказка и бейдж «Не сгенерировано»»): играемых в `GET /playback-queue` нет → только подсказка «Генератор» в центре, без бейджа, статус «Не сгенерировано» один раз; играемые есть, текущий не сгенерирован → бейдж вверху сцены, статус — фаза. Чистые функции web `playOverlay.ts` ↔ android `PlayOverlay.kt`, одинаковые случаи и ключи строк. Web `@animastor/web-player` 0.2.1 `3b6e154` (merge `a37451e`, vitest пакета 106/0, app 536/0); android 0.4.1 (28) `66bd850` (merge `b0a658b`, `testDebugUnitTest` 444/0, `./apk-build.sh release` OK). Отчёт — `reports/2026-12-09/player-not-generated-overlay.md`. | задание владельца 09.12 | PARITY |
| 2026-12-12 | **История чата ИИ-ассистента** (`architecture/AI_ASSISTANT_HISTORY.md`): `GET /ai/sessions` — только непустые сессии, `updated_at DESC`, поле `preview` (первые ~40 символов первого сообщения); `mode` — последнего хода; no-store для списка и сообщений. Фронты не создают сессию при входе и по «+» (сервер — с первым сообщением), автооткрывают последнюю непустую, ошибка загрузки списка — не пустой список, «История чатов» перечитывает список при открытии, строка — время изменения + `preview`. Web `fix/assistant-chat-history`, Android `fix/assistant-chat-history` 0.7.2 (33), `@animastor/assistant` 0.7.1. | задание владельца 12.12 | PARITY |
| 2026-12-08 | **VBook 5, шаг 5b (Android)** — повтор web-шага 5 на контракте `05-frontend/VBOOK_V5_API.md`: очередь только `GET /playback-queue`, навигатор из `playback_order`, подписи/готовность/длительности/версии только с сервера, страницы (панель, обложка, титул), счётчики «сцены · страницы», без строк и задач `cover`. Android `feat/vbook-v5` `b482c03`..`dfcef0a`, 0.4.0 (27), `testDebugUnitTest` 435/0, `./apk-build.sh release` OK; смоук на тестовом стеке совпал с web (22 элемента `playback_order`, playable 0, шторы, те же `display_label`). Отчёт — `reports/2026-12-08/v5-step5-android.md`. | задание владельца 08.12 | PARITY |
| 2026-12-06 | Автореференс голоса, этап 1 (`AUTO_VOICE_REFERENCE.md` §0; `HERO_CARD.md` §2, §6): панель — «Готовим голоса: диктор, Иван» (`voices_preparing`) и «Пропущено сцен: N — голос не удалось создать» (`skipped_voice_auto_failed` / `skipped_voice_reference_broken`) у строки аудио; 409 `voice_reference_required` / `auto_exhausted` — свой текст по коду (диктор — «диктор»), без английского сообщения сервера (Android) и без ссылки на несуществующую вкладку «Голоса» (web); карточка — «создан автоматически» + «Заменить», «прослушайте» (`verdict: review`), «Создать заново» (`POST /voice/auto-reset`), «Перегенерировать N сцен» (`GET /voice/affected` → по нажатию `POST /generate` scenes + layers), кандидат «авто · серия S, кандидат N»; сетка — точка автоголоса (web — в углу плитки, Android — «●» под характеристиками; цвет тот же). Web `generateApi.ts` `voicesPreparingNames` / `voiceSkippedCount`, `commandErrors.ts` `auto_exhausted`, `heroModel.ts` `autoVoiceMark`, `HeroCard.tsx`; Android `GenerateApiV2` те же функции, `StartError.VoiceRequired`, `HeroCardLogic.autoVoiceMark` / `voiceBlock(auto, listen, broken)`, `HeroCardController.resetAuto` / `loadAffected` / `regenerateAffected`. Ключи i18n одинаковые. Web `b430a9c` (vitest 521/0), Android `2355443` 0.3.13 (26) (`testDebugUnitTest` 414/0). | задание владельца 06.12 (В10) | PARITY |
| 2026-12-06 | Референс голоса: вердикт policy 3 (`VOICE_REFERENCES.md` §5.6; `HERO_CARD.md` §6) — `review` (`verification: passed`): «Сделать референсом» остаётся, состояние «проверьте» и жёлтая строка «Проверьте: <причины>» (`verdict_warnings`: расхождение текста, секунды до первого / после последнего слова и лишние слова там, нет разметки); при `transcript_review` — и «Распознано: …»; `retry_needed` с `head_excess` / `tail_excess` — как непрошедший, секунды, без «Использовать всё равно»; `approved` = `passed`; без `verdict` — как раньше. Оба фронта в одной задаче: web `heroModel.ts` `isReviewCandidate` / `verdictNotes` / `secondsLabel`, `HeroCard.tsx` `VerdictNotes`; Android `HeroModel.kt` те же функции, `HeroCardLogic.verdictLine`, `HeroCardDialog` (banner `warn`; web — `.hero-ref__review`). Ключи i18n одинаковые (`hero_ref_cand_review`, `hero_ref_review`, `hero_ref_note_*`), тексты сверены тестами (web `HeroesPanel.test.tsx`, Android `HeroCardControllerTest`). Android 0.3.12 (25). | задание владельца 05.12 | PARITY |
| 2026-12-05 | Сцена без готового аудио (`05-frontend/PLAYER_STATE_MACHINE_DESIGN.md` §«Сцена без готового аудио»): `audio_ready:false` / сбой загрузки аудио — заглушка (тишина, юниты по `duration_ms` раскадровки с субтитрами, картинка или плейсхолдер), затем следующая сцена; ошибка — только если нет ни аудио, ни юнита с текстом/картинкой: сообщение 2 с и переход дальше. Play/Pause на беззвучной сцене — пауза, не перезапуск. Чистое решение — web `sceneFallback.ts` ↔ Android `PlayerSceneFallback.kt`, общие фикстуры. Web `@animastor/web-player` 0.1.1 (до публикации и закрепления в lock приложения прод-web не меняется), Android 0.3.11 (24) — ветки `fix/player-placeholder-fallback`. | владелец | PARITY |
| 2026-12-05 | Референс голоса: непрошедший кандидат (`VOICE_REFERENCES.md` §5.2, §5.4; `HERO_CARD.md` §6) — «Распознано: …» с подсветкой по `transcript_diff` (insert — выделено, delete — зачёркнуто) и «расхождение N % при пороге M %»; «Использовать всё равно» только при `overridable` → подтверждение → `POST /voice/reference {override: true}`; бейдж «подтверждён вручную» (`reference_verification_override`); «Закрепить» → «Сделать референсом»; подсказка в блоке без референса. Оба фронта в одной задаче: web `heroModel.ts` `canOverrideCandidate` / `transcriptSegments` / `cerPercent` / `showChooseHint`, `HeroCard.tsx` `HeardText`; Android `HeroModel.kt` те же функции, `HeroCardLogic.canOverride` / `showHeard` / `heardText`, `HeroCardDialog.confirmOverride` (AlertDialog; web — Modal). Тексты и ключи i18n одинаковые (`hero_ref_choose_hint`, `hero_ref_heard`, `hero_ref_cer`, `hero_ref_override*`, `hero_ref_diff_*` — на Android `hero_ref_diff_*` не используются: подсказки-title у слов нет). Фикстура — кандидат `cmxad53h70c08a02`. | задание владельца 05.12 | PARITY |
| 2026-12-05 | Сбой кандидата референса голоса (`VOICE_REFERENCES.md` §4.1): `GET …/heroes/:id/voice/candidates` — аддитивные поля `error_class` (у `failed`) и `retry {attempt, max_attempts, error_class, error, not_before}` (у `pending` после неудачной попытки); `pending` без задачи > 10 мин → `failed`. Оба фронта уже показывают `failed` с `error` и дают удалить и создать кандидатов заново; `error_class` и `retry` пока не читают — UI не меняется. Показ «повтор N из M» — обоими фронтами в одной задаче. | вывод задачи | BACKEND-ONLY |
| 2026-12-02 | Структура книги после bootstrap (`COMMAND_ONLY_GENERATION.md` §«Структура книги после bootstrap»): web держит копию `GET /book/:id` в `state/bookStructure.ts` и перечитывает её после bootstrap, записи, `/status`, инвалидации; `/book/:id` добавлен в no-store web и backend. Android: HTTP-кэша OkHttp нет, `Repository.getBook` всегда идёт в сеть, `NavigateFragment` перечитывает книгу в `onViewCreated` и по `playbackPrepared`, поэтому сценария нет. Путь в `PollRequests.kt` не добавлен (транспортная правка, правило 0); добавить, если появится `okhttp3.Cache`. UI не меняется. | вывод аудита | N/A |
| 2026-11-29 | Придуманные паспорта, этап 1 (`VBOOK_FORMAT_V4.md` §4b): флаг книги `imagined_passports` (default `true`) — аддитивное поле `GET/PUT /book/:id/layer-config`; `passport.provenance` в файле героя (и в ответах API героя как есть). Фронты их пока не читают и не показывают, UI не меняется; бейдж/«Перепридумать» — этап 2, обоими фронтами в одной задаче. | вывод задачи | BACKEND-ONLY |
| 2026-11-22 | Честный итог правки ассистента (`@animastor/assistant` 0.3.1, `ai-assistant-extraction.md` §13): текст ответа («⚠️ The book was NOT changed: …») формирует backend, фронты показывают его как есть; новое поле `edit_outcome` в `/ai/chat` и SSE `done` — аддитивное, фронтами пока не читается. UI не меняется. | вывод задачи | BACKEND-ONLY |
| 2026-10-29 | LLM Sharing **Phase 1 UI** — управление общими эндпоинтами (`/api/v1/ai-endpoints` + `/:id/share`, блок «Share this AI» в `/settings/local-ai`, web `882bda4`) — **только web**, на Android не планируется. | владелец | WEB-ONLY |
| 2026-10-29 | **AdminPage** (`/admin/system-ai`, kill-switch системного AI) — **только web**, на Android не планируется. | владелец | WEB-ONLY |
| 2026-10-29 | LLM Sharing **Phase 2** (consumer resolver) — серверный; Android получает эффект через `/ai/chat/stream`, клиентского API нет. | вывод аудита | BACKEND-ONLY |
| 2026-10-29 | LLM Sharing **Phase 3** (SSE-чат) — реализован на Android: `5a868ac`..`9d5a487` (в main, APK 0.2.0). | — | GAP → FIXED |
| 2026-09-02 | Срок шаринга воркера на Android — пресеты (1ч / 4ч / до остановки) вместо `datetime-local` (§10 worker-sharing-model-design). | — | ANDROID-ONLY |

---

## Открытые GAP

| Дата | Web | Android сейчас | Причина / как закрыть | Тег |
|---|---|---|---|---|
| 2026-12-18 | Панель «Надпись» страницы (`VBOOK_FORMAT_V5.md` §6.5, `VBOOK_V5_API.md` §3; `05-frontend/EDITOR_LAYOUT_V2.md` §4): в быстром блоке страницы после «Стиль» — шрифт (8), насыщенность, курсив, размер («Авто» или 0,02–0,2), зона (с подсказкой о перерисовке фона), выравнивание, цвет («Авто» или `#rrggbb`), эффект, «Сбросить надпись» (`text_layer: null`), режим текста «По профилю» / «Поверх» / «Моделью» (`text_rendering`). Каждая правка — сразу `PATCH /pages/:pageId` только с изменённым полем (`if_rev`), затем перечитывание книги и `image-states` (новый `?v=`); кнопки «Сохранить» нет, значения — только с сервера. `features/pages/PageTextLayer.tsx`, `pageTextLayer.ts`; web `c2855e9` | То же (`ui/editor/PageTextLayer.kt`, `PageTextLayerView.kt`, `DraftSaver.saveTextLayerNow`), те же ключи `page_text_*` (ru/en) и та же фикстура `pageTextLayer.fixture.json`; картинка — ревалидация по `ETag`. Android `fa5dba5`, 0.8.13 (50), release APK собран, не выложен | Ветки `feat/page-text-panel` (web, android, docs), не влиты — ревью владельца. Тесты: web `PageTextLayer.test.tsx` (vitest 1106/1106, `tsc` OK); Android `PageTextLayerTest` (`testDebugUnitTest` 635/0). С живым backend и на устройстве не проверено. Отчёт — `reports/2026-12-18/page-text-panel.md` | **FIXED** (обе платформы) |
| 2026-12-18 | Приглашение ко входу (`AUTH_IMPLEMENTATION.md` §4 «Приглашение ко входу»). **Было:** окно одно (`UserMenu` `dialogMode`), но `isLoginRequired` (`api/client.ts`) звал вход на любой 401 вне `/auth/`; фоновыми были только запросы с флагом `quiet` (`version` — `bookEvents.ts`, `image-states` — `useImageStates.ts`; поправка к записи 2026-12-18 «фоновых исключений нет»), опросы Генератора (`generate/progress`, `agent-status`, `layer-config`, `assets-state`) — нет; после «Отмена» следующий 401 опроса открывал окно снова. **Стало** (web `70c3990`, merge `081c21a`, выложен 18.12.2026): `isLoginRequired(path, status, method)` + `isBackgroundRequest` (тот же список GET, что Android), «не сейчас» (`state/loginPromptGate.ts`, `authStore.dismissedWithoutLogin` / `noteUserAction` — `/generate`, VBook, импорт, новая книга, экспорт/скачивание, разделы, кнопка аккаунта), пауза опроса Генератора при 401 (`state/pollLoginPause.ts`) и `gen_login_required` (ru/en, текст как в Android) | **FIXED** 0.8.12 (49), `140e65f` (merge `a5715fa`): одно окно (`SingleWindow`), «не сейчас» (`AuthStore.dismissedWithoutLogin` / `noteUserAction`), фоновые GET (`LoginRequiredInterceptor.isBackground`), пауза опроса (`PollLoginPause`), `gen_login_required` | Тесты: web `client.login-required.test.ts`, `state/authStore.autoPrompt.test.ts` (vitest 1100/1100); Android `LoginRequiredInterceptorTest`, `AuthStoreAutoPromptTest`, `SingleWindowTest`, `PollLoginPauseTest` (628/0). Отчёты — `reports/2026-12-18/android-auth-dialog-loop.md`, `web-auth-login-prompt.md` | **FIXED** (обе платформы) |
| 2026-12-18 | «Проверьте ступни» у рефа A (`check_feet`, `HERO_CARD.md` §6; backend `fix/image-refs-feet`): жёлтая строка «Проверьте ступни: подошвы у края кадра» у кандидата с `check_feet: true`, та же пометка и подсказка «Если ноги обрезаны, создайте новые варианты» у закреплённого рефа A; ru/en, общая фикстура `imageProfile.fixture.json` | То же (`HeroOutfitLogic`, `HeroCardLogic`, `HeroCardDialog`), те же ключи `hero_feet_note`, `hero_outfit_feet_hint` и та же фикстура. Без поля — ничего | Web `86a707c` (merge `3863020`), выложен 18.12.2026; Android `86a567d` (merge `d49526c`), 0.8.11 (48), APK выложен 18.12.2026 (`version.json` 0.8.11 (48), sha256 `fa0c382f…d40`), проверен на телефоне владельцем; полный `testDebugUnitTest` 617/0 | **FIXED** |
| 2026-12-17 | Профиль картинок книги (настройки слоя «Изображение»), блок «Одежда» (реф A), «Проверьте приметы», «Устарело картинок: N», «Готовим референсы», тексты 409 (`HERO_CARD.md` §6 «Экран рефа A»). Подпись строки Генератора берётся и из опроса прогресса | То же (`HeroOutfitLogic`, `ImageProfileController`), та же фикстура `imageProfile.fixture.json`. Отличия: «Одежда» рядом с портретом — от 840dp; облик правится в диалоге, поэтому подсказки «сначала сохраните облик» нет | Web `d34f819`, выложен 18.12.2026; Android `38c70fe`, 0.8.9 (46), APK собран, не выложен. С живым backend и на устройстве не проверено | **FIXED** |
| 2026-12-17 | Устаревшие кадры в редакторе: `GET /book/:id/image-states`, картинка приглушена, «Устарело» / «Модуль N · устарело», в зуме — только подпись; `&v=<version>` в адресе картинки (`05-frontend/EDITOR_LAYOUT_V2.md` §7.5, `hooks/useImageStates.ts`) | То же в карусели и зуме, картинки модулей — по версии (`ui/editor/ImageStates.kt`, `Repository.unitPicture`) | Web `7588226`, Android `2552cf2`, 0.8.8 (45), выложены. На устройстве не проверено | **FIXED** |
| 2026-12-13 | Карусель: три слота постоянной ширины, карточка без картинки — 3:4 и не шире слота; кнопка сворачивания — над карточками (`05-frontend/EDITOR_LAYOUT_V2.md` §7.1, web `d9abb5b`, `362475a`) | То же (`CarouselSizes` в `ui/editor/EditorLayout.kt`, `CarouselLayout`): на 1280×800 текущая без картинки — 240×320dp, была 480×320dp | Android `96d841e`, 0.8.7 (44), выложен (задача 12б). На устройстве не проверено | **FIXED** |
| 2026-12-13 | Законченная генерация и внешняя правка не обрывают идущий звук: дорожка перечитывается после остановки или при следующей смене модуля (`hooks/useTimeline.ts`) | То же при следующей смене модуля (`TrackLoads.stale`); после остановки сама не перечитывается | Web `d9abb5b` (задача 7д), отчёт `reports/2026-12-13/landscape-web.md` | **FIXED** |
| 2026-12-13 | Модуль без `id` в быстром блоке — промпт только для чтения (`quick/QuickBlock.tsx`) | То же (`EditFragment.buildContent`) | Web `d9abb5b` (задача 7д) | **FIXED** |
| 2026-12-13 | Дорожка редактора (`features/editor/hooks/useTimeline.ts`): внутри одной сцены волна и тайминги не перечитываются, звук не обрывается, двигается выделение. **Поправка:** до web `e1498ee` web тоже перечитывал дорожку на каждом модуле (`timelineEpoch` рос при любой смене позиции), прежняя запись была неверной | То же: `ui/editor/TrackLoads.kt`, `EditFragment.loadTimelineData` | Web `e1498ee`, android `465c9fe`, 0.8.3 (40) (задача 11г), отчёт `reports/2026-12-13/quick-gaps.md` | **FIXED** |
| 2026-12-13 | Модуль без `id`: в «Модуле» видны id, тип и поля только для чтения (`fields/UnitFields.tsx`) | Шторка «Модуль»: номер модуля и «У модуля нет id, поля недоступны» (`EditorLayout.unitSheetNote`) — так решено, см. «Решения» | Android `465c9fe`, 0.8.3 (40) (задача 11г) | **FIXED** |
| 2026-12-13 | Быстрый блок: превью полей — до двух строк на любой ширине, текст модуля — до трёх; в раскрытом поле «Готово» | То же: `EditorLayout.previewLines`, «Готово» в `QuickBlock.kt`; «Готово» и нажатие на название закрывают поле и прячут клавиатуру | Web `e1498ee`, android `465c9fe`, 0.8.3 (40) (задача 11г) | **FIXED** |
| 2026-12-13 | Сетка «Герои»: 2 плитки в ряд на телефоне, 4–6 на широком экране; портрет 3:4 в рамке, у «Только голос» рамка пунктирная (`HERO_CARD.md` §2) | То же: `HeroGrid`, `HeroFrameView` — 2 на телефоне, 5–8 на планшете | закрыт задачей 12, android `936e4f4`, 0.8.5 (42) | **FIXED** |
| 2026-12-13 | **Текст модуля и негатив — в быстром блоке** (`05-frontend/EDITOR_LAYOUT_V2.md` §4, §11 П2, задача 7г): `unit:…/text` — первая строка над промптом, превью до 3 строк, тап раскрывает поле, под ним предупреждение о ручном тексте озвучки; `image.negative` — второе поле («Негатив») внутри раскрытого `image.prompt`, в свёрнутой строке отметка «+ негатив»; в шторке «Модуль» и инспекторе этих полей нет. Ключи черновика и тела запросов не менялись | До 0.8.0 (37) — в шторке «Модуль». С 0.8.1 — как на web | Сделано 2026-12-13, задача 11б, android `ff3db47`, 0.8.1 (38) | **FIXED** |
| 2026-12-12 | Страницы в карусели редактора (`VBOOK_V5_API.md` §8): экран проверен в Chromium на фикстурах, включая карточки с картинкой и без, метки типа и неизвестный `kind` | Код и JVM-тесты есть (0.7.1 (32)), экран **на устройстве не проверен** | Пройти на устройстве: обложка → титул → сцена и обратно, зум, озвучка страницы, сохранение панели, удаление обложки, карточка без картинки и метка типа | **GAP** |
| 2026-12-12 | `hero_issues` `prompt_field_not_english` (`LANGUAGE_ARCHITECTURE.md` §8; `vbook-runtime` 0.11.1): жёлтая строка в карточке героя общим путём предупреждений (`heroWarnings` → `HeroCard.tsx`), текст backend на английском, без ключа i18n. Код не менялся, добавлен тест | То же: `HeroModel.heroWarnings` → баннер в `HeroCardDialog.kt`. Код не менялся, добавлен тест | Поведение одинаковое. Общий пробел обоих фронтов — английский текст, как у `passport_situational`: закрывать вместе, ключом i18n по `code` и `fields` | GAP (web и Android) |
| 2026-12-01 | `hero_issues` `passport_situational` (`VBOOK_FORMAT_V4.md` §4, §10.3; `vbook-runtime` 0.8.0): web показывает его в карточке героя общим путём предупреждений — `heroWarnings` (`features/heroes/heroModel.ts:495`) → `HeroCard.tsx:246` строка `w.message` — английский текст backend без ключа i18n; `findings` (фрагмент + вид) не разбираются. Код web не менялся | То же: `HeroModel.heroWarnings` (`HeroModel.kt:568`) → `HeroCardDialog.kt:200` баннер `it.message` — английский текст, `findings` не разбираются. Паритет поведения есть, вид одинаково сырой | Оба фронта: свой ключ i18n (`hero_passport_situational`, en + ru) и список фрагментов с видом (поза / место / предмет в руках / эмоция момента / рабочий атрибут) из `findings`, а не `message`; общая фикстура для `heroModel.test.ts` ↔ `HeroModelTest.kt`. Не чинилось в задаче backend (по заданию) | GAP (web и Android) |
| 2026-12-01 | **Ошибка окна VBook** (`COMMAND_ONLY_GENERATION.md` §«Ошибка окна VBook…»): `VBookStage` += `FAILED` (+ `errorMessage` / `errorCode` / `sessionId`); SSE `stage:'error'` и `/agent-status` `session_status:'failed'` → FAILED с причиной (COMPLETED — только `paused`/завершённая сессия); красная строка «VBook — ошибка окна» не исчезает сама: ↻ «Повторить это окно» (тот же вызов, что «Генерировать далее», только по нажатию), ✕ «Снять» (локально), следующая команда генерации тоже убирает; `ReasoningBudgetNotice` по `errorMessage`; `checkAndRestoreGenerationState` заполняет прогресс окна из `/agent-status` (идёт → ANALYZING/CREATING_SCENES, упало и не убрано → FAILED), `paused` — нет; `bootstrapInFlight` не даёт старой `failed`-сессии подменить свежий POST. Пакеты `@animastor/web-generator` 0.4.0, `-generator-vbook` 0.3.0, `-generator-sse` 0.2.0 (опубликованы 01.12); i18n `vbook_failed_row` / `vbook_failed_generic` / `vbook_failed_retry` en+ru — web `0795974` (`vbookProgress.test.ts`, `progressRows.test.ts`, `vbook.test.ts` 105 + 51/0; app vitest 473/0, `tsc --noEmit` OK) | То же: `VBookProgress` += `errorMessage` / `errorCode` / `sessionId`, `VBookStage.FAILED`; чистый хелпер `VBookFailures` (`failedProgress`, `isFailedAndDismissed` — те же фикстуры, `VBookFailuresTest` 4); `updateVBookProgress` / `checkVBookAgentStatus` / `pollVBookProgress` / reconcile после обрыва POST → FAILED без SUCCESS и без `applyGenerationResults`; SSE `stage:'error'` (новые поля `error_code` / `provider_source` в `ProgressEvent`) → FAILED; `GenerateFragment` — та же красная строка с ↻ (→ `startVBookGeneration`, 400 мс guard) и ✕ (→ `dismissVBookFailure`), текст `ReasoningSettings` при `reasoning_budget_exhausted`; `checkAndRestoreGenerationState` читает `/agent-status`; те же ключи `strings.xml` en+ru — android `33ac186`, 0.3.9 (22); `testDebugUnitTest` 383/0, `./apk-build.sh release` (lintVital) OK | Обоими фронтами в одной задаче (`reports/2026-12-01/vbook-failed-state.md`). Выкатка: пакеты web опубликованы 01.12, затем web-фронтенд и APK. **GAP backend:** `/agent-status` не отдаёт машинный код ошибки (только `progress_msg`), `error_code` есть только в SSE — UI определяет `reasoning_budget_exhausted` по тексту; аддитивное поле `/agent-status` — отдельная задача backend | PARITY |
| 2026-11-27 | **Generate API v2** (`ORCHESTRATION_V2.md` §11.1–11.2): команда — `POST /generate` `{scope, layers, mode, client_action_id}` (диалог масштаба слоя: «Сгенерировать недостающее» = `missing`, «Перегенерировать» = `all` + `window.confirm`, если область шире сцены; `client_action_id` = id нажатия; «всё уже готово» — тост `generate_nothing_missing`); ответ `{command_id, existing, summary}`, `build_id` не читается; стоп: ■ строки `{command_id}`, ■ раздела `{layer}`, «Стоп всё» `{}` через `POST /generate/stop`; прогресс — полл `GET /generate/progress` + SSE `/generate/stream` (агрегат §9 → `aggregateToPanel` → прежние строки). `features/generation/generateApi.ts` (+ `generateApi.test.ts`), `state/generateStore.ts` (`genProgress`, `runGenStream`), `pages/GeneratePage.tsx`, i18n `generate_mode_missing` / `generate_mode_all` / `generate_regenerate_confirm` / `generate_nothing_missing` (en+ru) — web `85976cf` (vitest 470/0, `tsc` OK, `vite build` OK) | То же: `repository/GenerateApiV2.kt` (`toGenerateScope`, `stopBody`, `stopSucceeded`, `aggregateToPanel`, `parseGenStreamEvent` — те же фикстуры, `GenerateApiV2Test`), `network/GenProgressStream.kt`, `GenerateViewModel` (`startGeneration` → `generate`, `cancelTask` → `generateStop`, `genProgress`), `GenerateFragment` (диалог с двумя кнопками через `AppDialogs.action(secondaryText…)`, подтверждение — диалог), те же ключи `strings.xml` en+ru; удалены мёртвые `resumeBootstrap`, `triggerNextWindow`, `getGenerationState`, `regenerateBook(new_book)` (+ `regenerateBookScoped`, `cancelGeneration`, `getProgressPanel`) и их модели — android `c433435`, 0.3.5 (18); `testDebugUnitTest` 378/0, `assembleDebug` + `lintVitalRelease` OK (release-подпись не собиралась — выкладки нет) | Обоими фронтами в одной задаче (`reports/2026-11-27/generate-api-v2.md`). Одинаковые ограничения обоих фронтов до задачи H (не расхождение фронтов, а неполнота API): события VBook/анализа (`type: vbook | analysis | import_complete`) по-прежнему из `/progress-stream`; стоп VBook и обложки — `cancel-worker` (не слои оркестрации, в `/generate/stop` не входят); строк `blocked` / `interrupted` в v2 нет (модель строк их ещё умеет рисовать). Подтверждение «Перегенерировать»: web — `window.confirm`, Android — `AppDialogs` (тот же текст и условие). Выкатка: сначала backend с `/generate*`, затем web и APK | PARITY |
| 2026-11-26 | Bootstrap идемпотентен (`BOOTSTRAP_IDEMPOTENCY.md`): `startVBookGeneration` (`@animastor/web-generator-vbook` 0.2.0) шлёт `POST /bootstrap` \| `/bootstrap-next-window` один раз — ни пакет, ни `postJsonLong` (`api/client.ts`, 15 мин, без `retryWithBackoff`) не повторяют; повторный старт, пока POST в полёте, игнорируется (`poll.isBootstrapInFlight`/`setBootstrapInFlight` → `VBookPollState.bootstrapInFlight`); 409 `bootstrap_in_progress` (`isBootstrapInProgressError`) → `pollVBookProgress`, не ошибка. Тест `test/bootstrap-idempotency.test.ts` 7 — web `0a1a974` (vitest 47/0, tsc OK). Привязка флага в `generateStore` — web `8af6079` (vitest 456/0), merge `368b27f` | То же: `GenerateViewModel.startVBookGeneration` — `@Volatile bootstrapInFlight`, проверка до `generationJob?.cancel()` (раньше повторный тап обрывал первый POST и слал второй), сброс в `finally` после POST; 409 → `BootstrapInProgressException` (`BootstrapConflict`, Gson) → `pollVBookProgress`; bootstrap / next-window / resume — через `RetrofitClient.bootstrapApi` (`retryOnConnectionFailure(false)`: OkHttp не пересылает POST после обрыва); `BootstrapResponse.already_bootstrapped`. `BootstrapIdempotencyTest` 7 — android `278022b`, 0.3.4 (17) `86eb49e`; `testDebugUnitTest` 368/0, `./apk-build.sh release` (lintVital) OK | Обоими фронтами в одной задаче (`reports/2026-11-26/bootstrap-idempotency.md`); UI не меняется. Серверная защита (lock, 409, no-op) — backend `573f5cc` | PARITY |
| 2026-11-24 | Отказ `/regenerate` до создания задачи (409 `layer_disabled`, 422 `book_has_no_text`, 409 `voice_reference_required`): `generateStore.startGeneration` → одна функция `settleRefusedStart` — флаги сессии как раньше, таймер, запущенный нажатием, возвращается к прежнему значению (не «0:00»), поток прогресса, открытый нажатием, закрывается (остаётся, если генерация уже шла). Общий путь ошибки (сеть, 429) не меняется: он не доказывает, что ничего не запущено. Тест `state/generateStore.refusal.test.ts` (web, stage171) | `GenerateViewModel.startGeneration` → чистый хелпер `GenerationStartArming` (`arm` до `_isRegenerating = true`, `settleRefused`) через `settleRefusedStart(armed)` в ветках `LayerDisabled` / `BookHasNoText`: то же правило, что на web; статус генерации (пульс вкладки) → `IDLE`, как на web (post171, android `4e6e9b0`); общий `onFailure` (сеть, 429) не меняется. **Post171, оба фронта:** если до нажатия генерация уже шла (`sessionWasRunning`), отказ не трогает её `isRegenerating` / `newGenerationPending` / статус — они возвращаются к значениям до нажатия, поток остаётся; без идущей генерации — как выше (IDLE, флаги false). Web `34a9bfa` (`ArmedStart.sessionWasRunning`, `statusBefore`, `newGenerationPendingBefore`; тест `generateStore.refusal.test.ts`), Android `dc56679` (`GenerationStartArming.arm` выставляет RUNNING и флаги после записи прежних; тест `GenerationStartArmingTest`). Тест `GenerationStartArmingTest` (поведение на фейковой сессии с правилами таймера ViewModel + source-guard'ы проводки) — android `0fcc69d`, 0.3.2 (15) | Найдено при правке web (stage171, `reports/2026-11-24/stage171-my-books-release.md`), закрыто обоими фронтами в той же задаче (решение владельца): web `d348145`, android `0fcc69d` | GAP → FIXED |
| 2026-11-24 | `/regenerate` на пустой книге — **422** `{ error: 'book_has_no_text', code: 'book_has_no_text', message }` (backend, 2026-11-22: задача больше не создаётся и не падает позже `no_jobs_generated`). Текст берётся **по коду**, не `message`: `classifyStartError` → `{ kind: 'book_has_no_text' }`, `generateStore` — ключ i18n `generate_book_has_no_text` (ru/en), оба места `/regenerate` (диалог масштаба, «Повторить» строки) показывают строку без обёртки `generate_start_failed`; неизвестный код — `message` с сервера (`ApiError.message` из `errorBodyMessage`). Затронуты `features/generation/commandErrors.ts` (+3 кейса в `commandErrors.test.ts`), `state/generateStore.ts`, `pages/GeneratePage.tsx`, `app/i18n.ts` — web `30b448b` (vitest 429/0, `tsc --noEmit` OK) | То же: `TaskStatusHelpers.classifyStartError` разбирает тело один раз — `422` + код из `code`/`error` → `StartError.BookHasNoText`, `Other` теперь берёт `message` из тела, если он есть (раньше в тосте был `HTTP 422`); `GenerateViewModel.GenerationResult.BookHasNoText`, `GenerateFragment.showGenerationResult` → `R.string.generate_book_has_no_text` (ru/en, те же ключи, что на web); `TaskStatusHelpersTest` +2 — android `e1d8bb4`, 0.3.1 (versionCode 14) `0da25e5`; `testDebugUnitTest` 342/0, `./apk-build.sh release` (lintVital) OK | Закрыто обоими фронтами в одной задаче (ветки `fix/regenerate-no-text-ui-main` от `main`, выкатка — stage170). Правило для обоих фронтов: известный код — текст из `i18n.ts` / `strings.xml`; неизвестный код — `message` с сервера. Отчёты: `reports/2026-11-24/frontend-book-has-no-text.md`, `reports/2026-11-24/stage170-frontend-release.md` | GAP → FIXED |
| 2026-11-22 | `/regenerate` → **422** `book_has_no_text` (`COMMAND_ONLY_GENERATION.md` §«Команды и отмены»): `classifyStartError` → `other`, на экране — `message` сервера как есть (английский текст, без ключа i18n). Код web не менялся | `classifyStartError` → `Other(e.message)` → «HTTP 422» без объяснения. Код не менялся | Backend-изменение задачи `assistant-edit-bug` (`reports/2026-11-22/assistant-edit-bug.md`); фронты в задачу не входили. Закрыть обоими фронтами: вид `book_has_no_text` в `classifyStartError` (`commandErrors.ts` ↔ `TaskStatusHelpers.kt`, те же фикстуры) и ключ i18n `generate_book_has_no_text` en+ru | **GAP** |
| 2026-11-18 | Решения владельца по шагу 5 (`VBOOK_FORMAT_V4.md` §12з, §13 В23, В25): профиль промптов (`PUT /connectors/profiles`, глобальный) меняет только админ платформы — `/settings/worker` показывает селектор только для чтения с подсказкой `connector_profile_admin_only`, `isAdminUser` по `/auth/me` `is_admin`; `reasoning_budget_exhausted` по провайдеру: личный — ссылка на `/settings/ai`, системный — «обратитесь к администратору», админу — ссылка на `/admin` (`features/ai/reasoning.tsx` `reasoningBudgetProvider`); тест `reasoningProvider.test.tsx` 9 — web `f171981` (vitest 426/0, tsc OK) | То же: `WorkerSettingsFragment` (селектор выключен, PUT не уходит), `AuthUser.is_admin` / `isAdmin()`; текст ошибки по провайдеру — `ui/ReasoningSettings.kt` (личный — нажатие открывает настройки провайдера); `ProfileAdminOnlyTest` 2, `ReasoningSettingsTest` 6 — android `9acddde`, `efa5d6d` | Обоими фронтами в одной задаче; ссылка на админку — только web (админки в Android нет) | PARITY |
| 2026-11-17 | **Сделано 18.11 (шаг 5, web `95117c7`):** «Отключить рассуждение модели» (`disable_thinking`) и `reasoning_effort` в `/settings/ai` и в админке (system AI), подсказка, когда включать; значения из метаданных провайдера уходят в `PUT` и в тест соединения; `reasoning_budget_exhausted` — понятный текст со ссылкой на `/settings/ai` (строки анализа, раздел VBook «Генератора», чат). `features/ai/reasoning.tsx`, i18n `reasoning_*`; тест `features/ai/reasoning.test.tsx` 6 | То же в личных настройках AI-провайдера (`ui/ReasoningSettings.kt`, `fragment_ai_provider_settings.xml`), текст ошибки по провайдеру — android `efa5d6d` (0.3.0, versionCode 13); `ReasoningSettingsTest` 6 | Шаг 6 (п.16 списка ниже). Админка — только web (решение 2026-10-29) | GAP → FIXED |
| 2026-11-12 | **Шаг 5 (18.11, web `feat/vbook-v4` `21d1f60`..`d5405ee`): карточка на контракте backend шага 4, блок референса голоса перенесён в карточку, `features/voices` и `api/behaviors` удалены, вкладка «Сцена» — `look_patch` и «Проблемы книги», книга 3.1 — «удалите и импортируйте заново»; vitest 417/0, tsc OK, vite build OK — список для Android ниже.** Исходно: карточка героя, VBook v4 (`05-frontend/HERO_CARD.md`, `VBOOK_FORMAT_V4.md` §8.2): вкладка «Герои» вместо «Персонажи» / «Голоса» / «Поведение» — сетка плиток и карточка (личность, внешность, голос с тембром / манерой и референсом, привычки с выключателями правил, референс-картинки, алиасы, заметки); **облики** (`HERO_CARD.md` §5a, `VBOOK_FORMAT_V4.md` §4a): раздел «Облики» карточки, назначение на главы и сцены, выбор облика участника во вкладке «Сцена», `scene.look_patch` вместо `scene.passport`; `BookData.heroes` / `hero_issues` / `behaviour`; состояние «формат книги не поддерживается» для книг 3.1. `features/heroes/*`, `pages/EditPage.tsx`, `api/{models,client}.ts`, i18n `hero_*`; тесты `heroModel.test.ts` 35, `heroLooks.test.ts` 19, `HeroesPanel.test.tsx` 29 — web `fb9f5cf`, ветка `feat/hero-card` (vitest 369/0, tsc OK) | Сделано шагом 6 (18.11, android `feat/vbook-v4` `c84998f`..`c0c26b3`, 0.3.0 (13)): вкладка «Герои», карточка, облики, «Сцена» с `look_patch`, книга 3.1 — 17 пунктов списка ниже; `HeroModel.kt` один в один с `heroModel.ts` (те же фикстуры); `testDebugUnitTest` 338/0. APK ≤ 0.2.10 с backend v4 книгу не разберёт; принудительного обновления нет (`VBOOK_FORMAT_V4.md` §13 В29) — 0.3.0 (13) выложен на сайт 19.11 | Спецификация — `HERO_CARD.md` §8 (`HeroModel.kt` один в один с `heroModel.ts`, те же фикстуры и ключи строк). Закрывается шагом 6 `VBOOK_FORMAT_V4.md` §12 **в том же релизе**, что backend и web (решение владельца 12.11: API, web и Android меняются вместе); до этого web-ветка не вливается и не выкатывается | GAP → FIXED |
| 2026-11-12 | Референсы голосов (`VOICE_REFERENCES.md` §8–9): блок во вкладке «Голоса» — статус референса, «Создать референсы голосов» (явный клик, `client_action.action_id`), кандидаты с плеером и транскриптом Whisper, «Выбрать и закрепить», «Загрузить свой файл» (правка `ref_text`), «Открепить», «Удалить», опрос 5 с; генератор показывает 409 `voice_reference_required`. `features/voices/*`, `voiceReferences.test.ts` 5, `commandErrors.test.ts` +1 — web `ccab07a` (vitest 292/0, tsc OK); `@animastor/web-editor` 0.2.0 (`timbre`/`manner`) — web `5ad7030` | Только редактирование `timbre`/`manner` (+ пометка «очищено автоматически») вместо `instruction` — android `2b7a794`; `testDebugUnitTest` 255/0, `apk-build.sh release` OK. Блока референсов и сообщения 409 нет | Объём задачи (решение владельца: «Android — та же функциональность или записанный GAP»). Закрыть: тот же блок по API §8 + `classifyStartError` для 409 | **GAP** |
| 2026-11-10 | Поведения, фаза 0 (`VBOOK_BEHAVIOUR.md` §2, §7): `GET /book` отдаёт `behaviors` плоской картой героев + `behavior_rules` (только чтение); вкладка «Поведение» читает записи через `api/behaviors.ts` `behaviorCharacterEntries` — служебные ключи `schema_version`/`rules`/`characters`/`defaults` не становятся карточками, сырой v2-документ разворачивается в `characters`; карточек правил нет. `EditPage.tsx` (вкладка, диалог добавления, diff сохранения), `api/models.ts` (`behavior_rules`, `BookBehaviorRule`); тест `api/behaviors.test.ts` 5 — web `33ffd88` (vitest 291/0, tsc OK) | То же: `repository/BehaviorEntries.kt` (`characterEntries`, те же фикстуры), `BookData.behaviors`/`behavior_rules` — сырой `JsonElement` (Gson на `Map<String, BehaviorEntry>` падал бы на `schema_version: 2`), `EditFragment` через `BookData.behaviorEntries()`; `BehaviorEntriesTest` 6 — android `d6c3ab5` (в main 13.11 как 0.2.10, versionCode 12); `testDebugUnitTest` 261/0, `./apk-build.sh release` OK | Обоими фронтами в одной задаче; UI не меняется. Решение владельца 10.11: на диске/в памяти v2, в API — плоская карта (старые APK ≤ 0.2.8 не ломаются). Ветки `feat/behaviour-p0` влиты в main 13.11, не выкачены | PARITY |
| 2026-11-07 | Генератор, прогресс не залипает (`COMMAND_ONLY_GENERATION.md` §«Прогресс Генератора не залипает», О1): опросные GET (`progress-panel`, `progress-stream`, `assets-state`, статусы книги и сцены, `agent-status`, `layer-config`, `worker/counts`, `/generate/*`) — `cache: 'no-store'` по умолчанию (`api/client.ts` `isNoStorePath`), таймаут 10 с на каждый запрос цикла, пауза 1,5 с прерывается на `visibilitychange → visible`, `pageshow` и SSE `generation_complete` / v2 `progress` с `command_id` (`state/panelRefresh.ts`, тап SSE в `generateStore.ts`); тесты `api/client.nostore.test.ts`, `state/panelRefresh.test.ts`, `GeneratePage.workerCounts.test.tsx` +2 — web `796f7c6` (vitest 286/0, tsc OK) | То же: `network/PollRequests.kt` (`isNoStorePath` — те же шаблоны и фикстуры, `sseEventRequestsPanelRefresh`, `POLL_REQUEST_TIMEOUT_MS`), `NoStoreInterceptor` в `RetrofitClient` (кэша OkHttp нет — закреплено тестом), `GenerateFragment`: `withTimeout` 10 с на панель и счётчики, `awaitNextPanelPoll` + `onResume`, `GenerateViewModel.requestPanelRefresh` (CONFLATED) из SSE, `ProgressEvent.command_id`; `PollRequestsTest` 5 — android `8ccddef` (0.2.8, versionCode 10); `testDebugUnitTest` 255/0 | Обоими фронтами в одной задаче; backend `Cache-Control: no-store` без ETag на тех же путях (stage167). Разбор `reports/2026-11-07/orch-v2-image-scene-run.md` О1. Выкатка web — `deploy-web.sh`, APK — `apk-build.sh release` + `deploy-apk.sh` | PARITY |
| 2026-11-05 | Генератор, счётчики воркеров (`COMMAND_ONLY_GENERATION.md` §«Счётчики воркеров на экране Генератора»): `GET /worker/counts` в цикле progress-panel (общий таймер и признак живости), `cache: 'no-store'`, немедленный запрос при открытии страницы и при `visibilitychange` → visible; `checkAndRestoreGenerationState` тоже с `no-store`. `GeneratePage.tsx`, `generateStore.ts`, `api/client.ts` (`getJson(path, { cache })`); тест `GeneratePage.workerCounts.test.tsx` 5 — web `cba222f` (vitest 252/0, tsc OK) | Проверено, правка не нужна: `GenerateFragment` — циклы счётчиков (5 с) и панели (1,5 с) в одном `lifecycleScope`, `while(true)` с перехватом ошибок; `RetrofitClient.httpClient` без `okhttp3.Cache` → каждый запрос идёт в сеть, замерзания из-за кэша быть не может | Задача L (`reports/2026-11-05/release-J.md` §6.6). Причина на web — ответы не доходили до сети, пока панель опрашивалась | PARITY |
| 2026-11-05 | Генератор, строка остановленной задачи (`COMMAND_ONLY_GENERATION.md` §«Строка остановленной задачи»): `interrupted`/`blocked`/`failed` — макет активной строки (название, ready/total, %, бар с текущим заполнением), статус «прервано» / «ожидает воркер» / «ошибка: …» вместо таймера, иконки ▶ «Продолжить» (`retryStoppedTask`, один `/regenerate`, `generator.retry_row`) и ■ «Снять» (`cancelTask` → `/cancel-worker {task_id}`, строка исчезает при `task_id` в `task_ids`); большая кнопка убрана; `aria-label`; защита 400 мс + в полёте. `GeneratePage.tsx` `StoppedRow`, `generateStore.ts` (`cancelTask` → boolean, `dismissedTaskIds`), i18n `task_status_*`/`task_dismiss*`; тесты `GeneratePage.commands.test.tsx` +11, `GeneratePage.stoppedRow.test.tsx` 7 (снимки DOM) — web `a9e67fd` (vitest 247/0, tsc OK) | То же: `GenerateFragment` (`bindStoppedRowButtons`, `onContinueStoppedRow` → `onRetryRow`, `onDismissStoppedRow` → `dismissStoppedTask`), `item_worker_progress.xml` (`workerContinueButton` 32dp ic_play, `workerRetryButton` удалён), `GeneratorCommands.StoppedRowGuard`/`dismissSucceeded`, `CancelWorkerResponse.task_ids`, strings en+ru те же ключи; `GeneratorButtonsTest` +4, `GeneratorCommandsTest` +5 — android `db9c7f2`; `testDebugUnitTest` 250/0, `./apk-build.sh release` OK | Решение владельца 05.11 (задача K), обоими фронтами в одной задаче. Требует backend `24e4207` (cancel-worker снимает остановленную задачу); со старым backend ■ даёт тост, строка остаётся. Выкатка web/APK — со следующим релизом | PARITY |
| 2026-11-04 | Все кнопки Генератора против защиты клика (`COMMAND_ONLY_GENERATION.md` §Правило, «Факт кода»): аудио/изображения/видео во всех масштабах и «Повторить»/«Продолжить» строк (failed/blocked/interrupted) — ровно один `/regenerate` с `client_action`; «Генерировать всё» и «Генерировать VBook» — один `/bootstrap(-next-window)`, ноль `/regenerate`; стопы — только `/cancel-worker` / `/cancel-generation`. `GeneratePage.commands.test.tsx` +8 кейсов — web `50dcdd8` (vitest 232/0, tsc OK) | То же: `GeneratorButtonsTest.kt` (8: тела команд + source-guard обработчиков `GenerateFragment`, `regenerateBookScoped` только за `mayStart`) — android `026713d`; `testDebugUnitTest` 241/0. Код не менялся | Только тесты, обоими фронтами в одной задаче (`reports/2026-11-04/integration-A-B-C.md` §6). «Всё» не ставит GPU-слои на обоих фронтах одинаково — решение владельца | PARITY (tests) |
| 2026-11-04 | Генератор: `/regenerate` только из обработчика клика (`COMMAND_ONLY_GENERATION.md` §«Уборка хаба при /regenerate», п. «Команда — только по клику»): `startGeneration(req, UserAction)` без действия клика отказывает (`no_user_action`, запроса нет); `client_action {kind:'user_click', source: generator.scope_dialog \| generator.retry_row, action_id, trusted}` в теле; «Запустить» диалога масштаба игнорирует нажатия первые 400 мс. App `generateStore.ts`, `GeneratePage.tsx`, `GeneratePage.commands.test.tsx` (happy-dom, 7 кейсов) — web `5f8379b` (vitest 224/0, `tsc --noEmit` OK) | То же: `GeneratorCommands.kt` (`userAction`/`mayStart`/`armed`/`scopeTargets`/`request`), `GenerateViewModel.startGeneration(req, action, …)`, `GenerateFragment` (диалог, «Повторить»), `RegenerateRequest.client_action`; `GeneratorCommandsTest.kt` (8 кейсов, те же сценарии) — android `8473182` (0.2.6, versionCode 8); `testDebugUnitTest` 233/0 | Закрыт обоими фронтами в одной задаче (`reports/2026-11-04/regenerate-sweep-fix.md`). Выкатка — `deploy-web.sh` / `deploy-apk.sh` после ревью владельца | GAP → FIXED |
| 2026-11-02 | GPU retry policy (`COMMAND_ONLY_GENERATION.md` §«Повтор после ошибки воркера», §«Отображение на фронтах»): строка `failed` — классифицированная причина `failureText` + «Повторить» (новая явная команда `retryCommandFor`), подпись сцены `failedSceneCaption` при scope ≠ `current_scene`; строка `retrying` остаётся active (спиннер) + отсчёт `retryLine` по часам клиента + причина последней ошибки. `@animastor/web-generator` 0.3.0 `taskStatus.ts` (vitest 99/0) — web `b95a5e8`; app `GeneratePage.tsx`, 8 ключей i18n en/ru — web `8f8d06f` (vitest 217/0, `tsc --noEmit` OK) | То же: `TaskStatusHelpers.kt` (`TaskRowState.FAILED`, `failureText`/`formatFailureText`/`retryLine`/`formatRetryCountdown`/`failedSceneCaption`, те же фикстуры в `TaskStatusHelpersTest.kt`), `GenerateFragment` (`workerRetryNote`/`workerCaption`), те же 8 ключей `strings.xml` en/ru — android `642e81d` (0.2.5, versionCode 7); `testDebugUnitTest` 225/0, `apk-build.sh release` OK | Закрыт обоими фронтами в одной задаче. Мерж web-app — после публикации `@animastor/web-generator@0.3.0` (владелец) и бампа зависимости app на `^0.3.0`; выкатка — `deploy-web.sh` / `deploy-apk.sh` после ревью | GAP → FIXED |
| 2026-11-02 | Переключатели слоёв: один `PUT /book/:id/layer-config` на действие пользователя — сериализация (не более одного PUT в полёте, тело всегда — актуальные флаги), схлопывание синхронных setters одного действия, `pending` блокирует чипы/кнопки генерации слоёв до подтверждения сервером; `reset` после GET не затирает несохранённый клик (E2E 02.11: 2–3 PUT на клик, `image=true` на 0.36 с). `features/generation/layerSync.ts` + `layerSync.test.ts` (6 кейсов), `state/generateStore.ts` `layerConfigSaving` | То же: `LayerConfigSync.kt` (те же фикстуры в `LayerConfigSyncTest.kt`, 6 кейсов), `GenerateViewModel.layerConfigSavingFlow`, `GenerateFragment` — android `2c09dbf` (0.2.4, versionCode 6); `testDebugUnitTest` 204/0, `apk-build.sh release` OK | Закрыт обоими фронтами в одной задаче. Web `edada68` (vitest 217/0, `tsc --noEmit` OK). Выкатка — `deploy-web.sh` / `deploy-apk.sh` после ревью | GAP → FIXED |
| 2026-10-31 | Stage 155 (`COMMAND_ONLY_GENERATION.md`): строки progress-panel по `state` — blocked «Нет воркера: <тип>» + «Повторить», interrupted «Прервано» + «Продолжить» (новая явная команда `/regenerate`, тот же тип и scope), cancelled «Отменено» без кнопок; 409 `layer_disabled` → «Включите слой «…», чтобы генерировать». Логика — `@animastor/web-generator` 0.2.0 `taskStatus.ts` + app `features/generation/commandErrors.ts` (web `e02646b`, `70a404b`) | То же: `TaskStatusHelpers.kt` (те же фикстуры в `TaskStatusHelpersTest`), `GenerateFragment` — android `7ef0754` (0.2.2, versionCode 4); `testDebugUnitTest` 197/0, `apk-build.sh release` OK | Закрыт обоими фронтами в одной задаче. Web в main `cdb7158` (app → `@animastor/web-generator` 0.2.0, опубликован владельцем). Отчёт: `reports/2026-10-31/fronts-command-statuses.md` | GAP → FIXED |
| 2026-10-30 | Шаг установки воркера — ОДНА команда `curl -fsSL "<url>" \| bash` (URL в кавычках), installer `0.2.4` (`bootstrapOneLiner()` в `setup-contract.js`, backend main). Legacy-нормализатор шагов удалён: на 0.2.4 `normalizeInstallSteps()`/`bootstrapOneLiner()` были no-op — `@animastor/web-workers` 0.2.0 (`a64e444`). Экран установки (оба фронта): копирование команды одной кнопкой, ключ скрыт/показ (`maskSecret`), «воркер · тип», статус из backend/hub. | То же: `WorkerSetupWizardFragment` рендерит `step.code` как есть + copy, `WorkerSetupHelpers.maskSecret` (JVM-тест на тех же фикстурах, что и web), строка «воркер · тип» и статус; текст `worker_setup_step_run_bootstrap_body` ru/en — «скопируйте команду целиком (одной строкой)…, итог ✓/✗». android `209a179` (0.2.3, versionCode 5), `testDebugUnitTest` 198/0 (база 197), `apk-build.sh release` OK. | Закрыт обоими фронтами в одной задаче: backend `e285141` (`@animastor/installer` ^0.2.4, тесты 3649/28/0), web app `5c595e6` (lock на `@animastor/web-workers` ^0.2.0). Остаётся выкатка образов/сайта и APK — по ОК владельца. Отчёт: `reports/2026-10-31/fronts-installer.md` | GAP → FIXED |

---

## Редактор V2 (2026-12-12) — переходный период

Контракт экрана — [`05-frontend/EDITOR_LAYOUT_V2.md`](../05-frontend/EDITOR_LAYOUT_V2.md), номера задач — там же, §12.
Web идёт первым, Android повторяет, поэтому между выпусками фронты **намеренно** различаются. На 2026-12-12
выпущены web-задачи 2 (E1, на Android закрыта 2026-12-13 — задача 9) и 5 (E3, E5), E8 на web выкачена 2026-12-12 (backend-образ `deploy-88ebcddd`, web `2a7df77`); раскладка (задача 7, строки E2–E6) на web
выкачена 2026-12-13, на Android — 2026-12-13 (задачи 10, 11, 12). Строка E7 ещё не действует. Строка становится **GAP** при выпуске web-задачи и
**FIXED** при выпуске Android-задачи (с хэшем, по правилу 7).

| # | Что | Web | Android | До закрытия на Android | Статус |
|---|---|---|---|---|---|
| E1 | Единый черновик, одна «Сохранить», правки переживают переход; список «Не сохранено: N», выбор «Взять с сервера / Оставить моё», вопрос при смене книги, локации — только diff | 2 — web `a0d6725` | 9 — android `378dea0`, 0.7.5 (36) | — | **FIXED** |
| E2 | Лента кнопок вместо вкладок, шторки, «⋮» | 4, 7 — web `28c48f4` | 10 — android `73cba44`, 0.8.0 (37) | — | **FIXED** |
| E3 | Кнопки книги на обложке и титулах | 5, 7 — web `28c48f4` (лента кнопок) | 10, 11 — android `73cba44`, 0.8.0 (37) | — | **FIXED** |
| E4 | Быстрый блок, выбор плана, чипы | 6, 7 — web `28c48f4` | 10, 11б — android `73cba44`, 0.8.0 (37); портреты в чипах, текст и негатив (7г) — `ff3db47`, 0.8.1 (38) | — | **FIXED** |
| E5 | Полноэкранные Герои, Локации, Книга, «Назад»; локации — список и карточка; общая «Сохранить» в шапке экрана | 5 — web `0e7244a` (`EDITOR_LAYOUT_V2.md` §8.1) | 11 — android `73cba44`, 0.8.0 (37) | — | **FIXED** |
| E6 | Десктопная раскладка / планшет в альбомной | 7 — web `28c48f4` | 12 — android `936e4f4`, 0.8.5 (42); вместо холста с rail единиц — карусель (`EDITOR_LAYOUT_V2.md` §7.3) | — | **FIXED** |
| E7 | Полоса дорожек | 8 | 10 | прежний таймлайн | ожидается |
| E8 | Предложение пересобрать `audio.full_text` (`full_text_in_sync`, `POST …/full-text/rebuild`) | 13а — web `2a7df77`, выкачена 2026-12-12 (`reports/2026-12-12/fulltext-deploy.md`) | 10 — android `73cba44`, 0.8.0 (37) | — | **FIXED** |
| E9 | Автосохранение вместо «Сохранить», значок состояния; поле с ошибкой или конфликтом не держит остальные | 14 — web `16fbf8b` | 10 — android `73cba44`, 0.8.0 (37) | «при потере связи» — по `ConnectivityManager`; вместо закрытия страницы — `onStop` | **FIXED** |
| E10 | Свайп карусели, обводка текущей карточки, времена под волной, строка «Озвучка ещё не сгенерирована», чипы в одну строку | 7б — web `16fbf8b` | 10 — android `73cba44`, 0.8.0 (37) | карусель телефона, включая карточку по пропорциям картинки (7в) | **FIXED** |

Постоянные различия платформ, не GAP: панели «Файл» и «Навигатор», Ctrl/Cmd+S и стрелки ←/→ — только десктоп web;
предупреждение браузера при закрытии вкладки — только web.

---

## VBook 5 — шаг 5 (web) → шаг 6 (Android)

Web — ветка `animastor-web` `feat/vbook-v5` (не влита, не выкачена; отчёт `reports/2026-12-08/v5-step5-web.md`).
Backend — `animastor-backend` `feat/vbook-v5` `7ba4545` (шаг 4c). Контракт — `05-frontend/VBOOK_V5_API.md` §1–§7,
формат — `VBOOK_FORMAT_V5.md` (решения 15, 19–22). Android делает **то же** по правилам 1–3: тот же контракт, те же
ключи строк, логика — в чистых хелперах с JVM-тестами на тех же фикстурах (фикстуры web — формы §2 / §4 API:
`packages/animastor-web-navigator/test/navigator.test.tsx`, `packages/animastor-web-player/test/playbackQueueV5.test.ts`,
`frontends/app/src/features/pages/PageCommands.test.tsx`, до 2026-12-13 — `PageEditor.test.tsx`).

**Главный принцип — тонкий клиент.** Порядок, подписи (`label`, `display_label`), готовность (`state`, `playable`),
длительности (`duration_sec`) и версии медиа (`?v=`) — только с сервера. Клиент ничего не нумерует, не переводит
подписи сервера, не выводит готовность по наличию файла и не собирает URL медиа сам.

| № | Экран | Что сделал web (файлы) | Что повторить в Android (шаг 6) | Статус |
|---|---|---|---|---|
| 1 | Модели и клиент | `api/models.ts`: `BookMeta.cover / structure.parts / layer_config`, `BookChapter` (`title`, `type`, `number_text`, `display_label`, `title_page`, `part_id`), `BookScene.display_label`, `BookPage`, `PlaybackOrderItem`, `PlaybackQueue`, v5 `AssetsStateResponse`; хелперы `playbackOrder`, `firstElementPosition`, `findPage`, `positionLabels`, `formatPositionLabel`, `PAGES_CHAPTER = '_pages'`. `api/vbookApi.ts`: `getPlaybackQueue`, `patchPage`, `addCover`, `deleteCover`, `rebuildTitlePage`. Удалены `scene_list`, `is_special`, `display_number`, `display_index`, `chapter_title`, `*_real`, `total_chunks`, `chunk_id`, `sceneRefs()` | `BookModels.kt`, `StoryboardResponse.kt`, `BackendApi.kt`: те же поля и методы; удалить `ChunkResponse.kt`, `GET /book/:id/cover`, `/chunk/*`, lazy-parse, `cover_iu_*` (`LayerConfig.kt`); обход `chapters[].scenes` для порядка — заменить на `playback_order` | FIXED — `b482c03` |
| 2 | Плеер | `@animastor/web-player` 0.2.0 (`packages/animastor-web-player/src/playbackStore.ts` `fetchQueue` / `loadQueue` / `fetchSceneAssets`, `models.ts` `queueRefs`, `mediaCache.ts`): очередь — только играемые элементы `GET /playback-queue` (`playable:false` пропускается, без тишины); сцена — аудио / сторибоард / видео по URL очереди, картинки юнитов — `image.url` сторибоарда (`state: ready`); страница — одна картинка на `duration_sec` + её аудио, `image: null` → шторы (`pageCurtains`); фон до старта — `background.image`, иначе шторы; кэш медиа — ключ полный URL с `?v=`, новая версия вытесняет старую; после события прогресса очередь перечитывается (мягкое обновление, позиция сохраняется); позиция — пара `gen_chapter_id` / `gen_scene_id` (страница — `_pages` / `page_id`), индекс — только запасной. `/status`, обложка-глава, `cover_*` удалены. Событие `playbackPrepared` называет только книгу | `PlaybackViewModel.kt`, `PlayerSceneFallback.kt`, `PlayFragment.kt`, `Repository.kt` (кэш): то же; хелпер `queueRefs` — чистая функция с JVM-тестом на фикстуре `queue` §4.1 | FIXED — `020e7d8` |
| 3 | Навигатор / сторибоард | `@animastor/web-navigator` 0.2.0 (`NavigatePage.tsx` `buildStructure`, `stateCaption`, `positionCaption`): строки по `playback_order` с `label`; страницы — свои строки (обложка и страницы части — верхний уровень, титул главы — внутри главы); главы — по `display_label` (у главы `body` заголовка нет); состояние строки — `state` очереди (`navigate_state_*`: устарело / не сгенерировано / нет файла / заглушка), несгенерированное видно; миниатюры юнитов — `image.url` сторибоарда по версионному URL; тап по странице → позиция `_pages` / `page_id` + переход | `NavigateFragment.kt` (+ адаптер дерева): то же; `buildStructure` — чистая функция с тестом на той же фикстуре | FIXED — `6752445` |
| 4 | Генератор | `@animastor/web-generator` 0.5.0: строка прогресса «сцены 3/12 · страницы 2/10» из `by_layer[layer].items` (`TaskLabels.itemsFormat`), подпись упавшего элемента — `label` из `playback_order` (`failedSceneCaption`), строк / типа `cover` нет; `@animastor/web-generator-config` 0.2.0: v5 `assets-state`; app: `features/generation/generateApi.ts` (`items`, `label` строки, `toGenerateScope` от позиции-страницы — «сцена» и «с текущей» — пара `_pages` / `page_id`, «глава» — глава страницы, у обложки нет), `assetsSummary.ts` (строка «что готово»), `generateStore.ts` (`layer_config` из `GET /book`, `409 book_not_registered` → текст `layer_config_not_registered`) | `GenerateViewModel.kt`, `GenerateFragment.kt`, `GenerateApiV2.kt`, `TaskStatusHelpers.kt`, `LayerConfig.kt`: то же; убрать `cancel-worker type: cover` и строки `cover` | FIXED — `0e21164` |
| 5 | Редактор | `features/pages/PageEditor.tsx`: панель страницы при позиции `_pages` — текст, текст для голоса, голос, стиль, промпт, `hold_seconds` (пусто или (0, 600]), «Без озвучки» (`audio: null`) → `PATCH /pages/:pageId` (только изменённые поля), «Устарело элементов: N» из `dirty_scenes`; `CoverControls` — «Добавить обложку» (название, автор) / «Открыть» / «Удалить обложку» с подтверждением, неполная `cleanup` показывается; `RebuildTitleButton` — «Пересобрать титул» с подтверждением. `pages/EditPage.tsx`: название главы — `title` (в `PATCH …/scene/:ch/:sc` поле `title`), `display_label` главы — только чтение | `EditFragment.kt`: те же поля, кнопки и подтверждения; `pageFieldsDiff` — чистая функция с тестом | FIXED — `7873a8f` |
| 6 | Импорт / файл | `state/fileStore.ts`: позиция после импорта / открытия — первый элемент `playback_order` (обычно обложка-страница); логика главы-обложки удалена. Сводки глав (`chapters_summary`) в web нет — показывать нечего | `Repository.kt` / импорт: то же; сводку импорта (если есть) — по `display_label`; удалить `GET /book/:id/cover` и `lazyParse*` | FIXED — `b482c03` |
| 7 | Ассистент / позиция | `pages/AiAssistantPage.tsx`, `GeneratePage.tsx`, `EditPage.tsx`: подпись позиции — `positionLabels` (страница — её `display_label`, сцена — `display_label` главы / сцены); `features/heroes/*` «где действует» — `display_label` | `AiAssistantFragment.kt`, `HeroCardDialog.kt`: то же | FIXED — `52ecf9b` |
| 8 | Строки | новые ключи ru/en: `navigate_state_*`, `progress_items_*`, `gen_assets_*`, `layer_config_not_registered`, `page_*`, `cover_*`, `title_page_*`; удалены `navigate_cover`, `navigate_prologue`, `navigate_chapter`, `navigate_scene`, `look_place_*`, `structure_chapter_option`, `progress_cover_generating`. Подписи сервера не переводятся (язык книги) | `strings.xml` (en + ru): те же ключи | FIXED — `7c3a62a` |

Android выполнил шаг 5b в одной задаче: `b482c03`..`dfcef0a` (0.4.0 (27)), `testDebugUnitTest` 435/0,
`./apk-build.sh release` OK, смоук на тестовом стеке совпал с web; отчёт — `reports/2026-12-08/v5-step5-android.md`.

Отличия платформ, допустимые как паритет: web держит медиа в Cache API (ключ — URL), android — на диске (ключ — URL);
у web десктопная раскладка навигатора (панель справа), у android — отдельная вкладка; поведение строк одинаковое.

---

## VBook v4 — шаг 5 (web) → шаг 6 (Android)

Web — ветка `animastor-web` `feat/vbook-v4` (не влита, не выкачена; отчёт `reports/2026-11-18/vbook-v4-step5.md`).
Android — ветка `animastor-android` `feat/vbook-v4`, 0.3.0 (13): `c84998f`, `8085e7e`, `efa5d6d`, `c0c26b3`, `9acddde` (не влита, APK не выложен;
отчёт `reports/2026-11-18/vbook-v4-step6.md`); `testDebugUnitTest` 340/0, `./apk-build.sh release` (lintVital) OK.
Отличия Android, принятые как паритет: аудио кандидата — кнопка «Прослушать» (web — встроенный плеер); правила —
переключатель в строке и диалог добавления с флажками эмоций; админка (системный провайдер) — только web.
Контракт — `VBOOK_FORMAT_V4.md` §12е, §12ж; `05-frontend/HERO_CARD.md` §6, §7, §10. Android делает **то же**
(`HERO_CARD.md` §8: `HeroModel.kt` один в один с `heroModel.ts`, те же фикстуры `heroFixtures.ts`, те же ключи строк).

| № | Что | Web (файл, функция) | Android (шаг 6) | Статус шага 6 (android `feat/vbook-v4`) |
|---|---|---|---|---|
| 1 | Вкладка «Герои» вместо «Персонажи» / «Голоса» / «Поведение»; модели `characters` / `voices` / `behaviors`, их диалоги и `PATCH/POST/DELETE /characters`, `/voices`, `/behaviors` удалены | `pages/EditPage.tsx`, `features/heroes/HeroesPanel.tsx`; `features/voices/*`, `api/behaviors.ts` — удалены | убрать три вкладки, `BehaviorEntries.kt`, модели и вызовы 3.1; сетка + карточка | **FIXED** — `fragment_edit.xml` (вкладка «Герои»), `ui/heroes/HeroesPanel.kt` + `HeroCardDialog.kt`; `BehaviorEntries.kt`, `CharDef`, `VoiceEntry`, маршруты `/characters`, `/voices`, `/behaviors` удалены (`HeroApiTest` «knows none of the removed routes») |
| 2 | Загрузка своего образца — команда: multipart `file`, `ref_text?`, `client_action` (JSON-строка `{kind: "user_click", source: "hero_card.voice_upload", action_id, trusted}`) | `heroApi.ts` `uploadVoiceCandidate(…, action)`, `userClick(e, …)` из события выбора файла | то же поле формы; без него backend — 400 `no_user_action` | **FIXED** — `HeroApi.uploadVoiceCandidate` (multipart `file`, `ref_text`, `client_action` JSON), действие строится в обработчике нажатия (`HeroCardLogic.clickAction`); `HeroApiTest` |
| 3 | Кандидаты: `status` `pending` / `ready` / `failed` (строка «создаётся… / не удалось: <error> / проверка пройдена / проверка не пройдена: <problems>»), опрос списка раз в **3 с**, пока `pending: true`; «Закрепить» — только `ready` + `verification: passed`; «Удалить» — кроме закреплённого и `pending` | `heroModel.ts` `candidateLine`, `canPinCandidate`, `canDeleteCandidate`; `HeroCard.tsx` `CANDIDATES_POLL_MS = 3000` | те же функции в `HeroModel.kt`, тот же интервал | **FIXED** — `HeroModel.candidateLine` / `canPinCandidate` / `canDeleteCandidate`, `HeroCardLogic.CANDIDATES_POLL_MS = 3000`, опрос только списка; `HeroModelTest`, `HeroCardControllerTest` |
| 4 | С закреплённым референсом «Создать кандидатов» и «Загрузить свой» не показываются (409 `reference_locked`), подсказка «сначала открепите» | `HeroCard.tsx` `VoiceReferenceBlock` | то же | **FIXED** — `HeroCardLogic.voiceBlock` (`showCommands = !pinned`, подсказка `hero_ref_pinned_hint`) |
| 5 | `voice.reference_outdated` → бейдж «Голос изменился — референс устарел» (до 12.12.2026 — «тембр изменён») в заголовке блока + подсказка (только `designed`) | `HeroCard.tsx`, i18n `hero_ref_outdated*` | то же | **FIXED** — бейдж «тембр изменён» + подсказка (`voiceBlock.outdated`: `voice.reference_outdated` или `reference_outdated` списка) |
| 6 | Битый файл без `hero_id` → `DELETE /book/:id/hero-files?file=<имя без "characters/">`; с `hero_id` → `DELETE /heroes/:id?broken=1` | `heroModel.ts` `brokenFileTarget`, `heroApi.ts` `deleteBrokenHeroFile` | то же | **FIXED** — `HeroModel.brokenFileTarget`, `HeroRepository.deleteHero(broken)` / `deleteBrokenHeroFile`; `HeroApiTest` |
| 7 | Ошибки `{error: <код>, message}`: показывать `message`; код — для ветвлений (`rev_conflict` → свой текст) | `api/client.ts` `errorBodyMessage` / `errorBodyCode`; `HeroCard.tsx` `errorText` | разбор тела ошибки в `BackendApi.kt` | **FIXED** — `HeroApiError` (`message` показывается, `error` / `code` — для ветвлений), `HeroCardLogic.errorText` (`rev_conflict`, `invalid_character` с обликами); ошибки маршрутов вне API героя — как раньше |
| 8 | `dirty_scenes` ответов героя / обликов → строка «Изменение затронуло сцен: N (слои) — они будут пересозданы при следующей генерации» | `heroModel.ts` `dirtySummary`, `HeroCard.tsx` `dirtyNotice` | то же | **FIXED** — `HeroModel.dirtySummary`, `HeroCardLogic.dirtyNotice` (строка `hero_dirty_scenes`) |
| 9 | `passport: null` у героя с обликами — сохранение заблокировано, подсказка «сначала удалите облики» (backend 400 `invalid_character`) | `heroModel.ts` `validateDraft` → `hero_err_passport_has_looks` | то же | **FIXED** — `HeroModel.validateDraft` → `hero_err_passport_has_looks`, сохранение не отправляется (`HeroCardControllerTest`) |
| 10 | `POST /heroes` → **201** `{hero_id, hero, rev}` — успех | `heroApi.ts` `createHero` | проверить, что 201 не считается ошибкой | **FIXED** — `Response<ResponseBody>`: 2xx (201 тоже) — успех; новый герой открывается по `hero_id` |
| 11 | `possible_duplicate` → жёлтая строка в карточке `hero_id`: «Возможно, это тот же герой, что «<имя of>».» + улики; `unknown_participant` → «Проблемы книги» вверху вкладки «Сцена» со ссылкой на каждую сцену | `heroModel.ts` `duplicateWarnings`, `unknownParticipants`; `features/heroes/BookProblems.tsx` | то же | **FIXED** — `duplicateWarnings` (жёлтая строка карточки), `unknownParticipants` → «Проблемы книги» вверху вкладки «Сцена» с кнопкой на каждую сцену (`EditFragment.buildBookProblems`) |
| 12 | `image-refs`, `GET /looks/:lookId/image` — 404 до шага 7; список кандидатов с 409 `book_without_build` / `book_not_v2` и 503 `orch_v2_disabled` — блок «недоступен», не ошибка | `HeroCard.tsx` `isUnavailable` | то же | **FIXED** — `HeroCardLogic.isUnavailable` (404/405/501, 409 `book_without_build` / `book_not_v2`, 503 `orch_v2_disabled`); референс-картинки: загрузка на 404 → «недоступны», список — текстом. **GAP (шаг 7):** превью, «сделать портретом», удаление картинки — маршрутов ещё нет. **2026-12-11** (IMAGE_REFERENCES этап 1, backend `feat/image-refs-stage1`, не выкачен): маршруты есть — web их уже вызывает; Android — только загрузку, превью / «сделать портретом» / удаление и `state: outdated` — GAP Android (этап 4 ADR). **2026-12-12: FIXED** — android `083cdaa`, `d1e6b8d` (0.6.0) |
| 13 | Вкладка «Сцена»: выбор облика участника (`POST /looks/assign`), разовая правка — `look_patch.<id>.<поле>` (`''` удаляет поле); `passport.*` сцены не отправлять (400 `legacy_field`) | `features/heroes/sceneLooks.ts` `lookPatchFields`; `EditPage.tsx` | то же; убрать блоки `scene.passport` | **FIXED** — выбор облика участника (`POST /looks/assign`, `EditFragment.buildSceneLooks`), правка — `SceneLooks.lookPatchFields` (`look_patch.<id>.<поле>`); `scene.passport` удалён из модели, `passport.*` не отправляется (`HeroLooksTest`) |
| 14 | Книга 3.1 (`409 unsupported_vbook_version`) — отдельное состояние «Формат книги не поддерживается… Удалите эту книгу и импортируйте исходный текст заново», без повторов | `features/heroes/BookProblems.tsx` `UnsupportedBook`, i18n `vbook_unsupported_*` | то же | **FIXED** — 409 `unsupported_vbook_version` у `GET /book` → состояние «удалите и импортируйте заново» (`EditFragment.showUnsupportedIfAny`, `HeroModel.unsupportedVbook`) |
| 15 | Генерация — только по нажатию: открытие сетки и карточки не вызывает ничего, кроме чтения списка кандидатов | тесты `HeroesPanel.test.tsx` («opening the grid calls no API at all», «opening a card only READS candidates») | тот же тест на `BackendApi` | **FIXED** — все запросы карточки идут через `HeroCardController`; тест: открытие — один GET кандидатов, сетка не вызывает API, `design` / `upload` — только из обработчиков нажатия (`HeroCardControllerTest`) |
| 16 | Настройки AI-провайдера: «Отключить рассуждение модели» + `reasoning_effort` (`null` = не отправлять) с подсказкой; `reasoning_budget_exhausted` — понятный текст со ссылкой на настройку | `features/ai/reasoning.tsx`; `SettingsPage.tsx`, `AdminPage.tsx` (админка — только web) | только личные настройки провайдера; те же ключи `reasoning_*` | **FIXED** — личные настройки AI-провайдера: переключатель + `reasoning_effort` с подсказками, в `PUT` и в тесте с `null` (`ReasoningSettings.kt`); текст ошибки по провайдеру (п.0c шага 6): личный — нажатие открывает настройки, системный — «обратитесь к администратору» |
| 17 | Аноним: backend больше не заводит гостя — 401 `login_required` на запись и на любой `/book/*` | без правок: окно входа на 401 уже есть (web `b437888`) | без правок: окно входа на 401 уже есть; проверить, что старый `animastor_gid` в `PersistentCookieJar` не мешает | **FIXED** — `PersistentCookieJar.withoutGuestCookie`: `animastor_gid` удаляется при старте, не сохраняется и не отправляется (`GuestCookieTest`); окно входа на 401 — как было |

---

## «Мои книги» (2026-11-22)

Web и Android в одной задаче (ветки `feat/my-books`, не влиты, не выкачены; отчёт `reports/2026-11-22/my-books.md`).
Поведение — `05-frontend/MY_BOOKS.md`. Один контракт: `GET /api/v1/books?limit=500`, `POST /book/:id/opened`,
`DELETE /book/:id/cache`, `DELETE /book/:id`. Одинаковые ключи строк `library_tab_*`, `my_books*`, `coming_soon`.
Чистая логика — web `features/myBooks/myBooksModel.ts` ↔ Android `repository/MyBooksModel.kt`, те же случаи в
тестах (`myBooksModel.test.ts` ↔ `MyBooksModelTest.kt`).

| № | Что | Web | Android | Статус |
|---|---|---|---|---|
| 1 | «Библиотека» — вкладки «Мои книги» / «Общая библиотека» (заглушка); iframe / WebView публичной страницы убраны | `pages/LibraryPage.tsx`, `/library?tab=mine\|public` | `LibraryFragment` + `TabLayout`, `LibraryTab` | PARITY |
| 2 | Один экран для всех ярлыков: «Файл» → «Библиотека», Настройки → «Мои книги», меню аккаунта → «Мои книги» | `router.openMyBooks()` / `libraryUrl()`; тест `myBooks.test.tsx` | `MainActivity.openLibrary` / `openMyBooks` — единственное место создания `LibraryFragment`; тест `MyBooksNavigationTest` | PARITY |
| 3 | Список: недавно открытые сверху; название, формат, дата, «Открыть», меню удаления; 3.1 — «устаревший формат», только «Удалить книгу»; пустой — «Создать книгу» / «Открыть файл»; аноним — подсказка войти | `features/myBooks/MyBooksTab.tsx` | `LibraryFragment.renderBooks` / `bookCard` / `renderEmpty` | PARITY |
| 4 | Подтверждение с названием книги, одно на список, экран 3.1 «Файла» и 3.1 редактора; действие над открытой книгой сбрасывает её на устройстве | `ConfirmBookAction.tsx`, `myBooksStore.runBookAction` | `MyBookActions.confirm` | PARITY |
| 5 | «Открыть» — поток deep link: книга → «Плеер» при наличии медиа, иначе «Генератор»; 409 — экран 3.1 на «Файле» | `myBooksStore.openFromLibrary` → `fileStore.openBookById` | `GenerateViewModel.openBookById` → `OpenResult` | PARITY |
| 6 | `POST /book/:id/opened` при открытии / импорте / создании (fire-and-forget); не при восстановлении сессии | `myBooksApi.markBookOpened` из `fileStore` | `Repository.markBookOpened` из `GenerateViewModel` | PARITY |
| 7 | Восстановление сессии не выбирает книгу 3.1 (первая поддерживаемая книга списка) | `fileStore.restoreBookSession` | `GenerateViewModel.restoreBookSession` | PARITY |
| 8 | Настройки: блок «Очистить» убран, пункт «Мои книги» | `SettingsPage.tsx` | `fragment_settings.xml` `myBooksButton` | PARITY |
| 9 | Пункт «Мои книги» в меню аккаунта — только у вошедшего | `UserMenu.tsx` | `AuthDialog.showAccountPanel` | PARITY |
| 10 | Прямая загрузка `/library?tab=…` на `app.animastor.org` | нужна правка nginx (`animastor-deploy` `feat/my-books`) | N/A (нет адресной строки) | WEB-ONLY |

Отличия, принятые как паритет: меню книги — `PopupMenu` (web — выпадающая панель); дата — системный формат
`DateUtils` (web — `toLocaleString`).

---

## Расхождения чата (AI chat stream, LLM Sharing Phase 3)

Источник: `/home/animastor/reports/2026-10-29/android-ai-chat-stream-fix.md` §5,
итоговый статус после android `9d5a487`. Web: `client.ts` `postChatStream`,
`AiAssistantPage.tsx` ~287–375 (`38c59ad`). Android: `AiChatSseClient.kt`,
`AiAssistantFragment.kt`.

| Поведение | Web | Android | Кто прав | Итоговый статус |
|---|---|---|---|---|
| SSE-кадр `event:error` | кадр запоминается, `resolveStreamOutcome` → failed даже после частичного текста; пузырь `failed`, текст по коду (`streamErrorKey`) — общая ветка с ошибкой HTTP/сети | пузырь `failed`, текст по коду (`streamErrorKey`) | Android (был баг web) | PARITY (web `609b8b1`) |
| Ошибка посреди стрима (сеть/HTTP) | `частичный ответ\n\nошибка`, failed | то же | — | PARITY (android `4960b1d`) |
| Текст для неизвестного кода ошибки | `tf('ai_error', message \|\| 'stream failed')` | `getString(ai_error, message ?: "stream failed")` | — | PARITY (android `9d5a487`) |
| assistant-ход в истории после ошибки/отмены | только если streamedText не пуст | то же | — | PARITY (android `9d5a487`) |
| Кадры после `done` | чтение продолжается, кадры обрабатываются | после терминального кадра чтение прекращается | Android строже | Принято; backend шлёт `done` последним |
| Разделитель кадров | `split('\n\n')` — кадры с CRLF не разделятся | `readUtf8Line` понимает `\n` и `\r\n` | Android (спецификация SSE) | Открыто: риск web только при CRLF от backend (не проверялось) |
| Пузырь до первого кадра | создаётся на meta/delta; ошибка до них — отдельное сообщение | плейсхолдер сразу; ошибка — в нём | — | Принято: визуально одинаково |
| Отмена без текста | пузыря нет → сообщение `ai_cancelled`; пустой пузырь остаётся пустым | текст пузыря = `ai_cancelled` | Android чуть лучше | Принято |
| EOF без `done` | streamedText / tool-results | `onDone(AiChatDone())` → та же приоритетность | — | PARITY |
| Доставка кадров | `fetch` + `ReadableStream`, инкрементально | инкрементально (`rb.source()`), клиент без BODY-логирования | — | PARITY (android `4960b1d`; до него OkHttp-логирование буферизовало тело до EOF) |
| Список сессий перед показом | перечитывается с сервера при открытии «Истории чатов» (было — из памяти страницы) | перечитывается с сервера | Web исправлен | PARITY (2026-12-12, `AI_ASSISTANT_HISTORY.md` §5) |
| Ошибка загрузки списка | текст ошибки в диалоге, ничего не создаётся | текст ошибки, ничего не создаётся | — | PARITY (2026-12-12) |
| Строка списка | дата/время изменения + `preview` первого сообщения, `mode` — запасной | то же (`AiSessionListHelpers.rowLabel`) | — | PARITY (2026-12-12) |

---

## Аудит паритета (чекпойнты 1–5)

Перенесено из `animastor-android/ANDROID_WEB_PARITY.md` (android `9d5a487`).
«this commit» в шапках чекпойнтов означает коммит в `animastor-android`.
Заголовок Checkpoint 4 восстановлен по копии из `animastor-web`.

> **Checkpoint 5:** 2026-10-29 · **Commits audited:** web `8169949`..`origin/main` touching `frontends/app/src` or `packages/*/src` (50 commits) / android → `audit/parity-checkpoint-5` · full report: /home/animastor/reports/2026-10-29/android-parity-audit.md
> **Checkpoint 4:** 2026-09-02 · **Commits audited:** web `5cb3b4b5`, `d48d1fd0`, `d0097df4`, `8bf3a13c` / android → this commit
> **Checkpoint 3:** 2026-08-31 · **Commits audited:** web `443559b8` .. `f661a922` / android → this commit
> **Checkpoint 2:** 2026-08-28 · **Commits audited:** web `25796bb` .. `101a802c` / android → this commit
> **Checkpoint 1:** 2026-08-24 · **Commits audited:** web `f81a807` .. `25796bb` / android `20e6df4`

---

### Checkpoint 5 (audit) — 2026-10-29 · web `8169949`..`origin/main`

Scope: all web commits after `8169949` (2026-09-02) touching `frontends/app/src` or `packages/*/src` — 85 commits total, 50 with changes in those paths. Clean refactors/tests/docs/package-only commits marked N/A. Full matrix and evidence: `/home/animastor/reports/2026-10-29/android-parity-audit.md`.

**Mandatory checks:**

| Web commit | Change (user-visible) | Android evidence | Status |
|---|---|---|---|
| `882bda4` feat(ai-sharing): Phase 1 control plane | «Share this AI» — `/ai-endpoints` CRUD + `/:id/share`, LocalAISection UI, i18n `share_ai_*` | Android: no `/ai-endpoints` in `BackendApi.kt`; no sharing UI in `LocalAiSettingsFragment` | **GAP** |
| `f2c9947` feat(ai-sharing): Phase 2 consumer resolver | Shared-AI pool in provider resolver chain (backend; user-visible effect in Phase 3) | Android client has no shared-pool calls | **GAP** |
| `5adf112` feat(ai-sharing): Phase 3 production SSE and UX | Chat via SSE `/ai/chat/stream`, source badge (Private/Shared/Cloud/System), stop button, streaming/cancelled/failed states | `AiAssistantFragment.kt` uses one-shot `POST /ai/chat`; no source badge, no stop button, no `ai_source_*`/`ai_state_*` strings | **GAP (partial)** — base chat PARITY, streaming UX missing |
| `1d30903` feat(ai-connector): Local AI Connector V1 Phase 6 — UI integration | `/settings/local-ai` screen: create connector, Online/Offline/Pending pill, Refresh Models, bind provider, test, rotate/revoke, one-time token modal | `LocalAiSettingsFragment.kt` (whole screen), `LocalAiHelpers.kt`, `ConnectorModels.kt`, `BackendApi.kt` `/ai-connector/*` — all calls present | **PARITY** |
| `4c04ee5` fix(ai-connector): correct stale connector online status | Online status from authoritative `live` flag, not stale PG `status` | `LocalAiHelpers.statusKey(status, live)` — `live` → Online; fragment lines 182-183, 311-313 | **PARITY** |
| `b68f2b8` test(ai-connector): Phase 7 hardening | LocalAISection hardening | Reflected in `LocalAiSettingsFragment` | **PARITY** |
| `4166cc9` feat(web): invalidation pipeline parity | Reactive UI after external book mutations: `book:<id>` invalidation bus, cache evict → re-fetch; AI Assistant patches (`patches_applied > 0`) | `ResourceInvalidations.kt` (EXTERNAL/LOCAL, `Keys.book`), `ResilientReloader.kt`, `AiAssistantFragment.kt:639` emits external invalidation | **PARITY** |
| `936580c` / `c39b69d` / `dfd191d` Character Behavior pass 1 + schema v2 + v2.1 | Manual Behavior editor + `behavior.json` keyed by character_id; baseline/quirks/reactions; `instruction` dropped | `EditFragment.kt:880-897` `showAddBehaviorDialog`; `Repository.createBehavior/patchBehavior/deleteBehavior`; `BookModels.kt:180-198` `BehaviorEntry`/`BehaviorReaction` (no `instruction`) | **PARITY** |
| `3609852` feat(ui): dim + disable future-feature assistant modes | Director/Import/Extract/Validate chips visible but dimmed + disabled (`soon`), never send a request | `AssistantMode.kt` — `soon = true` for 4 modes, `getById` falls back to Conversation, disabled chip | **PARITY** |
| `d0b672d` fix: AI chat reliability, mode/tool policy, session CRUD parity | PATCH/DELETE `/ai/sessions/:id` (rename/delete), 504 handling, honest no-result | `BackendApi.kt`: `updateSession` (PATCH), `deleteSession` (DELETE), `listSessions`, `createSession`, `getSessionMessages`; `Repository.kt:374-389` | **PARITY** |
| `38c59ad` feat(blank-book): send UI language in POST /book/blank | New blank book sends `{ language: resolveLanguage() }` instead of hardcoded `title: 'Новая книга'` | `Repository.kt:313` `createBlankBook(languageTag)` sends `mapOf("language" to resolveLanguage(languageTag))`; pure `resolveLanguage()` + JVM test (`RepositoryLanguageTest.kt`) | **FIXED** |
| `cc33ecc` feat(workers): compact rotate-key button + header cleanup | Rotate key button (icon + short label), removed duplicate card title | Android commit `3ec4008` (same change, `PrivateWorkersFragment.kt` +1 line) — already merged | **PARITY** |
| `AdminPage` (expected N/A) | System AI admin page (`/admin/system-ai` kill-switch) | No admin screen, no `/admin/*` endpoints on Android | **N/A (web-only)** |

**All other web commits after `8169949`** touching `frontends/app/src` or `packages/*/src` (file extraction, package audits, contour guards, player/worker/navigator extraction, post-split cleanup, docs): user-visible behavior unchanged → **N/A**. Exception `f64af5a` (removed deprecated `/worker-source`) — now only a test expectation; Android tests updated to `worker-bundle` (see "Fixed" below).

**Items 1–3 of this task marked FIXED:**
1. Gradle wrapper 8.12 generated (`gradle/wrapper/gradle-wrapper.jar`, `.properties`, `gradlew`, `gradlew.bat`) — `apk-build.sh` now passes through `./gradlew`.
2. `worker-source` → `worker-bundle` in `BetaSettingsHelpersTest.kt:163-164` and `WorkerSetupHelpersTest.kt:466` (code already on `worker-bundle` at `BetaSettingsHelpers.kt:150`); `/worker-source` remains test-only.
3. `POST /book/blank` sends UI language (`38c59ad`, above) — **FIXED**.

**Build:**
- APK builds: `./gradlew clean assembleDebug` → `BUILD SUCCESSFUL`. JDK 17, `$HOME/Android/Sdk`, license present — nothing missing, no `sudo` used.
- JVM tests `testDebugUnitTest`: **158 passed, 0 failed** (incl. new `RepositoryLanguageTest.kt`: ru/ru-RU/en/de → en).

**Reverse parity (Android has, web lacks):** on-device video disk cache (`SimpleDiskCache.kt`, `VideoCache.kt`), on-screen debug overlay (VID-CACHE/VID-LC, unit-switch timeline), `ConnectivityObserver` native network callbacks (web uses `navigator.onLine`), APK/intent/navigation specifics.

**Reverse API parity (web endpoints missing on Android):**
- `POST /ai/chat/stream` — SSE streamed chat (web `AiAssistantPage.tsx:288`)
- `POST/GET/PATCH/DELETE /ai-endpoints` + `/:id/share` — LLM Sharing Phase 1 (web `LocalAISection.tsx:398`)
- `GET/PUT/POST /admin/system-ai` + `/test` — AdminPage system-AI kill-switch (web `AdminPage.tsx`) — **N/A** (web-only admin).
- `POST /api/v1/private-worker/setup/plan` + `GET /api/v1/private-worker/setup/*` — private worker setup contract — **PARITY** at `BackendApi.kt:787-820` (was missing in Checkpoint 5 audit).

Everything else in the web API surface (`/book/*`, `/scene/*`, `/connectors/*`, `/workflows/*`, `/ai-connector/*`, `/auth/*`, `/worker/counts`, `/workers`, `/config`, `/settings/ai/*`) has an Android counterpart in `BackendApi.kt`/`Repository.kt`.


### Checkpoint 4 — Worker Sharing V2 (SH-2, web `5cb3b4b5`)

Web commits audited (Worker Sharing UX layer series):

| Web commit | Change | Android status |
|---|---|---|
| `5cb3b4b5` | Worker Sharing V2 UI (SH-2) — tabs, sharing modal, shared-with-me, community, kill-switch | **ANDROID GAP → FIXED** — full parity: kill-switch probe (GET /config → `features.share`, read ONCE, fail CLOSED), three tabs (My Workers / Shared with me / Community, `.seg` pattern), per-row access badge (Private/Public/Users) LEFT of the status pill, owner Sharing modal (off → public/users radio, staged recipients via exact-username lookup, expiry presets 1h/4h/until stopped, recipient add/remove on an active users policy, stop-with-confirm), "Shared with me" rows (§14.2 "Shared by X" reason + expiry + online pill, 90s window), Community = system-pool counts (D3 capacity indicator, empty state at 0) |
| `d48d1fd0` | SharingModal onStart stuck in loading — always settle busy flag | **PARITY** — every Android mutation settles `busy` in `finally` (same rule) |
| `d0097df4` / `8bf3a13c` | Private/Public access badge on the worker card + details dialog; lighter golden Private tint (#E4D0AC); Public = Waveform blue (#90CAF9) | **ANDROID GAP → FIXED** — `item_private_worker` gains the `workerAccess` badge; the details dialog renders the same access badge pair; `worker_badge_private_bg` (#E4D0AC) and `worker_badge_public_bg` (#90CAF9) match the web palette, dark `cinema_on_accent` text |
| `5cb3b4b5` (cont.) | `shareNotifications.ts` — session-only unread badge + state-derived notices + `onShareNotice` transport seam | **ANDROID GAP → FIXED** — `ui/ShareNotifications.kt` mirrors the helpers: `syncSharedWithMe` (initial sync seeds, no toasts; later syncs raise one notice per new worker_id), `markSharedSeen` (clears the unread badge on tab open), `onShareNotice` / `emitShareNotice` subscribe seam; the "Shared with me" tab label shows the unread count (`(N)`) inline, toasts render the localized «X поделился воркером "Y" с вами» on each new grant |
| `57b1e26c` | Physical worker union for UI counts (D3-safe) — `available_*` fields on `/worker/counts`; GeneratePage chips use the union with raw-sum fallback | **ANDROID GAP → FIXED** — `WorkerCounts` gains `available_audio/image/video` (+ `_active_*`); GenerateFragment audio/image/video chips use `available_* ?: system + private` (web parity, mixed-version robustness) |

**Backend contract (unchanged, shared with Web):** the flag-gated V2 surface —
`GET/POST/DELETE /api/v1/workers/:id/share`, `POST/DELETE
/api/v1/workers/:id/share/users`, `GET /api/v1/workers/shared-with-me`,
`GET /api/v1/users/lookup?username=`, kill-switch mirror in `GET /api/v1/config`
(`features.share`). No Android-specific API. The backend is the single source
of truth: every mutation re-reads the canonical owner/recipient view and
REPLACES local state (no cached grants, no fabricated expiry — §14.4 of
worker-sharing-model-design.md).

**Deliberate Android difference:** expiry uses PRESETS (1h / 4h / until
stopped) instead of the web's free `datetime-local` input — the exact preset
set §10 of the design document prescribes; everything else is 1:1.

#### §H: Files (checkpoint 4)

- `repository/PrivateWorkerModels.kt` — SH-2 wire models (SharePolicy, ShareGrant, ShareStateResponse, SharedWithMeWorker, AccessReason, LookupUser, request types)
- `repository/AppConfig.kt` — `features.share` kill-switch mirror
- `repository/BackendApi.kt` — 7 share endpoints (incl. DELETE-with-body via `@HTTP`)
- `repository/WorkerCounts.kt` — `available_*` fields (web parity `57b1e26c`)
- `ui/WorkerSharingHelpers.kt` (NEW) — pure helpers: mode derivation, expiry re-check, sharedBy label, status window, username validation, duplicate check, D7 row eligibility, expiry presets/format, state diff, error mapping (no Android framework calls)
- `ui/ShareNotifications.kt` (NEW) — share-notification adapter (web parity `shareNotifications.ts`): `syncSharedWithMe` + `markSharedSeen` (session-only badge), `onShareNotice` / `emitShareNotice` transport seam
- `ui/PrivateWorkersFragment.kt` — tabs (with inline `(N)` unread badge on "Shared with me"), per-row badge + Sharing button, Sharing modal (off/public/users views, stop confirmation), SharedWithMe + Community rendering, kill-switch probe, toast renderer for state-derived notices
- `ui/GenerateFragment.kt` — audio/image/video chips use `available_* ?: system + private` (web parity `57b1e26c`, mixed-version robustness)
- `res/layout/fragment_private_workers.xml` — segmented share tabs (GONE when the flag is off)
- `res/layout/item_private_worker.xml` — access badge + Sharing button
- `res/values/strings.xml`, `res/values-ru/strings.xml` — en/ru strings (web i18n `share_*` parity)
- `test/.../WorkerSharingHelpersTest.kt` (NEW) — 17 JVM tests mirroring `sharing.test.ts` fixtures
- `test/.../ShareNotificationsTest.kt` (NEW) — 8 JVM tests mirroring `shareNotifications.test.ts` fixtures

### Checkpoint 3 — Parallel AI Analysis (Milestone #2, web `f661a922`)

Web commits audited (Milestone #2 frontend wiring series):

| Web commit | Change | Android status |
|---|---|---|
| `443559b8` | AI Analysis Mode settings (sequential/parallel) + Max Parallel Tasks 1..8 | **ANDROID GAP → FIXED** — VBook settings gains a segmented mode control + parallelism spinner (instant-apply, partial PUT, same defaults; native project `.seg__btn` pattern, no Web UI copy) |
| `6c6274c6` | LayerConfig model + analysisMode/analysisParallelism signals | **ANDROID GAP → FIXED** — `LayerConfigResponse/Update` extended; `GenerateViewModel.loadLayerConfig()` loads both fields from the same GET `/book/:id/layer-config` (single round-trip, no new endpoint) |
| `c7bc1fa0` | `vbookAnalysisProgress` signal + SSE routing for `analysis` events | **ANDROID GAP → FIXED** — `AnalysisProgress` state machine (`ui/AnalysisProgress.kt`, pure JVM) + `ProgressStream` accepts `type:"analysis"`; routing in `GenerateViewModel` mirrors `handleProgressEvent` (additive; legacy `vbook`/`generation_complete`/`import_complete` branches untouched) |
| `dab31e3c` | AnalysisProgressPanel (per-task rows + overall row + status icons) | **ANDROID GAP → FIXED** — native panel (`view_analysis_panel.xml` + task/overall row layouts) rendered below the VBook worker rows in `GenerateFragment`; glyph/✓ ● ○ ✗ vocabulary, indeterminate running bar, frozen terminal timers, inline failed-row error |
| `3acdc5d0` | Panel wired into the VBook WorkerSection | **ANDROID GAP → FIXED** — panel attaches to `vbookProgressList` in all three render paths (Rows / DoneRow / Hidden), nothing in sequential mode |
| `d5f9c70a` | Cancellation / reset hooks | **ANDROID GAP → FIXED** — `clearVBookProgress()` resets the analysis state in lockstep; explicit resets in `cancelGeneration()`, `cancelTask("vbook")`, `startVBookGeneration()`, `importBookFromFile()`, `createBlankBook()`; `closeBook()` wipes `GenUiState` |
| `ba2b3366` | 19-test analysis state machine suite | **ANDROID GAP → FIXED** — `AnalysisProgressTest` (21 JVM tests, same scenarios: pure transition, failure isolation, counters never trusted, out-of-order SSE, timer freeze, mode coercion, sequential no-op) |
| `afb088ec` | docs(agent) frontend wiring | **PARITY** — this checkpoint |
| `f661a922` | test fix | n/a |

**Backend contract (unchanged, shared with Web):** SSE `type:"analysis"`
`{ task, status, completed_tasks, failed_tasks, total_tasks, duration_ms, error }`
+ vbook heartbeat `{ stage:"analysis_parallel", analysis_completed, analysis_failed,
analysis_total, analysis_mode }`; layer-config `analysis_mode` (sequential|parallel,
default sequential) + `analysis_parallelism` (1..8, default 3) via the existing
GET/PUT `/book/:id/layer-config`. No Android-specific API, no second SSE channel.

**Key invariants preserved:** per-task row statuses are the single source of
truth (orchestrator counters are advisory); failed tasks count as done for the
overall bar but stay surfaced as failures; heartbeat counters ratchet with max;
reset is reserved for cancel / new run / book close (failure isolation never
clears the state); sequential mode renders nothing new.

#### §G: Files (checkpoint 3)

- `ui/AnalysisProgress.kt` (NEW) — pure state machine (unit-testable, no Android imports)
- `ui/GenerateViewModel.kt` — analysisMode/analysisParallelism, SSE routing, reset hooks, GenUiState.analysisProgress
- `ui/GenerateFragment.kt` — panel rendering + 500ms timer refs
- `ui/VBookSettingsFragment.kt` — AI Analysis Mode card (mode seg + parallelism spinner)
- `network/ProgressStream.kt` — ProgressEvent analysis fields + `analysis` type pass-through
- `repository/LayerConfig.kt` — analysis_mode / analysis_parallelism
- `res/layout/view_analysis_panel.xml`, `item_analysis_task_row.xml`, `item_analysis_overall_row.xml` (NEW)
- `res/layout/fragment_vbook_settings.xml` — new settings card
- `res/values/strings.xml`, `res/values-ru/strings.xml` — en/ru strings (web i18n parity)

### Checkpoint 2 — Private Worker Setup Contract (Phase 3 / 3.1)

Web commits audited since checkpoint 1 (all commits touching `frontends/app`):

| Web commit | Change | Android status |
|---|---|---|
| `9b5861d0` | Worker visibility isolation (private workers ≠ global counts) | **PARITY** for counts model + settings rows (done in the same commit); **ANDROID GAP → FIXED** for Generate screen section totals (§B) |
| `32c55a37` | Web UI aligned with Android button layout | **PARITY** (web moved toward Android; no Android work) |
| `c51f33f2` | Web Setup Center (Setup Contract wizard, extended statuses, details modal) — "Android untouched" | **ANDROID GAP → FIXED** (§C) |
| `7e102997` | Phase 3.1 completion — mode/platform gating, bundle-based existing flow | **ANDROID GAP → FIXED** (§C) |
| `1aa63707` | Settings sections reorder (AI provider, private workers, VBook, content generation) | **ANDROID GAP → FIXED** (§D) |
| `8117efc3` | Permanent delete (purge) for revoked workers + single status badge + Details button | **ANDROID GAP → FIXED** (§E) |
| `661eb0ec` | ru localization 'worker' → «воркер» | **ANDROID GAP → FIXED** (§F) |
| `aee8e78a` | ru 'VBook Agents' → «Агенты VBook» | **ANDROID GAP → FIXED** (§F) |

Backend-only commits after checkpoint 1 (installer phases 1–3.4, TTL stale-lease,
ghost-GENERATING fixes, CPU-only installer + uninstaller `101a802c`, etc.) change
no client contract beyond what the Setup Contract already projects — both clients
consume them through the same endpoints. **BACKEND-ONLY.**

#### §B: Generate screen section totals include own private workers

**Problem:** Web `GeneratePage.sectionState` (9b5861d0) computes each section
total/active as system/shared pool + the caller's OWN private workers
(`c[type] + c.private_${type}`). Android's `GenerateFragment` polling loop used
the global fields only — a user's own private worker did not light up their
Generate screen.

**Fix:** `GenerateFragment.updateSectionHeader` calls now pass
`counts.X + counts.private_X` / `counts.active_X + counts.private_active_X`
for audio/image/video (vbook has no private variant). Same buckets, same
isolation: foreign private workers are in neither bucket.

**Files:** `ui/GenerateFragment.kt`

#### §C: Private Worker Setup Center (Setup Contract)

**Problem:** Web got the full Setup Center (c51f33f2 + 7e102997): a wizard
`profile → mode → platform → create → install` driven entirely by the unified
Setup Contract API (`/api/v1/private-worker/setup/*`), extended worker statuses,
a details modal with capabilities, and a capability-gated uninstall action.
Android still had the Phase-3 name+type dialog with the legacy single-file
instructions.

**Fix (Android-native UX, equivalent behavior/states/constraints):**

| Contract surface | Android implementation |
|---|---|
| `GET setup/profiles` | `BackendApi.setupProfiles()` + `SetupProfile` model; wizard step 1 cards (one per worker type, recommended profile, disk budget, draft badge) |
| `GET setup/methods` | `BackendApi.setupMethods()` + `SetupMethod`/`SetupArtifactInfo` models; platform options + mode gating |
| `GET setup/artifacts` | `BackendApi.setupArtifacts()` (contract parity; the wizard uses `methods` like the web) |
| `GET setup/workflows` | `BackendApi.setupWorkflows()`; install step lists baselines with download (ACTION_VIEW) or honest "unavailable" |
| `GET setup/instructions` | `BackendApi.setupInstructions()`; install step renders API-driven steps (localized title/body via step-id mapping, commands/checksums VERBATIM from the API) |
| `GET setup/workers/:id` | `BackendApi.setupWorkerStatus()` + `SetupWorkerDetail`; Details dialog with extended status + capabilities |
| `POST setup/plan` | `BackendApi.setupPlan()` + models (contract parity; preview-only — the web UI also does not render it) |
| worker create/setup | Wizard step 4 creates via `POST /workers` (type derived from the selected profile); one-time key disclosed in step 5 |
| installation plan | preview-only endpoint wired (no UI — same as web) |
| capabilities/status | Details dialog: extended model `NOT_CONFIGURED/INSTALLING/CONNECTING/ONLINE/OFFLINE/ERROR/REVOKED`, GPU/VRAM/profiles/workflows only when reported; empty state otherwise; unknown statuses degrade to offline |
| unavailable/blocked states | Modes/platforms never actionable without real artifacts: `linuxModeAvailability` + `platformOptions` state keys (ready / existing-only / no-installer / soon / unavailable); installer-down shows honest hints, never fake links |
| version/URL/SHA | All from the contract (`resolveArtifactUrl` against `BuildConfig.BASE_URL` — web parity: `location.origin`); null URL ⇒ no button |
| managed/existing/shared/isolated | Wizard offers managed/existing exactly when the artifacts allow (web parity); shared/isolated remain backend/CLI modes (the web wizard also does not offer them) |
| legacy single-file flow | Kept ONLY as compatibility fallback when `setup/instructions` fails (web parity: `LegacyInstructions`) |

**Pure logic:** `ui/WorkerSetupHelpers.kt` mirrors `workerSetup.ts` helpers 1:1
(resolveArtifactUrl, groupProfilesByType, platformOptions, platformSelectable,
linuxModeAvailability, pickMethod, setupStatusKey/Tone, wizard state machine,
stepTitle/BodyKey, formatDiskBudget, bundleIsPrimaryArtifact).

**Security invariants kept:** the Worker Key is a ONE-TIME disclosure in
transient fragment state; never persisted (prefs/files/instance-state bundle),
never in a URL, never logged; dropped on wizard close/`onDestroyView`.

**Files:** `repository/WorkerSetupModels.kt` (new), `ui/WorkerSetupHelpers.kt`
(new), `ui/WorkerSetupWizardFragment.kt` (new), `repository/BackendApi.kt`,
`ui/PrivateWorkersFragment.kt`, `res/values*/strings.xml` (~80 new strings EN+RU).

#### §D: Settings sections order

Web (1aa63707): AI provider → private workers → VBook → content generation.
Android `fragment_settings.xml` reordered to match (was VBook → generation →
private → AI provider). Click handlers unchanged (view-id bound).

#### §E: Purge + single status badge + Details

Web (8117efc3): revoked workers get a permanent **Delete**
(`DELETE /workers/:id/purge` — backend hard-deletes row + auth mirror +
heartbeat + hub registry; active workers 409), the duplicate 'Revoked' text
label was removed (badge only), and every worker got a **Details** button.

**Fix:** Android row now shows Details (all workers) + Rotate/Revoke (active)
or Details + Delete (revoked, confirm dialog → purge → toast). The
`revokedLabel` view and `worker_revoked_label` string are removed — the status
pill is the single badge. `BackendApi.purgeWorker()` added.

#### §F: ru localization

values-ru aligned with web ru dictionary: `worker_settings_workers_title`
'Workers' → «Воркеры»; `generate_section_*` → «Воркеры аудио/изображений/видео»;
`generate_section_vbook` → «Агенты VBook». New Setup Center strings added with
the «воркер» wording from the start. EN dictionary unchanged (web parity).

---

### Legend

| Tag | Meaning |
|---|---|
| **PARITY** | Already identical — same contract, same API, same behavior |
| **ANDROID GAP** | Android was behind; fixed in this work |
| **ANDROID-ONLY** | Acceptable native deviation; documented and intentional |
| **BACKEND-ONLY** | Contract lives entirely server-side; clients are thin |
| **WEB-ONLY** | Web-only feature by owner decision (see «Решения»); not planned on Android |

---

### 1. Authentication / Identity

| Area | Status | Detail |
|---|---|---|
| Login endpoint | **PARITY** | `POST /api/v1/auth/login` — both clients, cookie-based session |
| Register endpoint | **PARITY** | `POST /api/v1/auth/register` — backend reads guest cookie to convert workspace in-place |
| Logout endpoint | **PARITY** | `POST /api/v1/auth/logout` — idempotent; both clients clear cookies + state |
| Identity resolution | **PARITY** | `GET /auth/me` — both clients mirror; server is source of truth via HttpOnly cookies |
| Guest → authenticated | **PARITY** | Backend converts guest workspace in-place on register (reads guest cookie). Android sends cookies via `PersistentCookieJar` — no client gap |
| Authenticated → guest | **ANDROID GAP → FIXED** | See §A below |
| Token storage | **ANDROID-ONLY** | Web: browser HttpOnly cookies (no JS access). Android: `PersistentCookieJar` in SharedPreferences `animastor_settings:animastor_cookies`. Same contract — both are cookie-driven, neither stores tokens in JS/memory |

#### §A: Authenticated → guest transition (logout book isolation)

**Problem:** On logout, Android kept `bookId`/`buildId` in SharedPreferences. In pre-auth mode `checkBookAccess` allows all books, so the previous user's book persisted in the guest context — a cross-user leak.

**Web fix (f81a807):** `stashBookSessionForUser(userId)` moves live session → per-user stash key `animastor:currentBook:user:<userId>`, then clears the live key + signals.

**Android fix:** `BookSessionStore` (new, pure, testable) mirrors the web contract:
- `stashForUser(userId)`: moves live `bookId`/`buildId` → `currentBook:user:<userId>` stash, clears live.
- `restoreStashedForUser(userId)`: re-attaches stash to live if live is empty (never clobbers).
- `GenerateViewModel.stashBookSessionForUser()` + `restoreStashedBookSessionForUser()` delegate to the store and reset in-memory state.
- `MainActivity.handleAuthTransition(before)` detects logout vs login and calls the appropriate method.

**Files changed:**
- `repository/BookSessionStore.kt` — new
- `ui/GenerateViewModel.kt` — stash/restore integration, init from store
- `ui/MainActivity.kt` — transition handler

---

### 2. Book Ownership / Workspace

| Area | Status | Detail |
|---|---|---|
| Workspace ownership guard | **BACKEND-ONLY** | `requireBookAccess` → `checkBookAccess` — server-side, cookie-driven. Clients are thin |
| Anonymous can't see owned books | **BACKEND-ONLY** | `GET /api/v1/books` filters: anonymous sees only unowned; user/guest sees workspace-scoped |
| Cross-workspace guard | **BACKEND-ONLY** | `importBookAllowed` blocks bundle re-import of a foreign workspace's book |
| Guest can't open user's book | **PARITY** | Backend returns 403; both clients display error. Book session isolation (§A) prevents the stale session from reaching the server in the first place |

---

### 3. TXT Import

| Area | Status | Detail |
|---|---|---|
| Import endpoint | **PARITY** | `POST /api/v1/book/import` — multipart, field `file` |
| Original filename preserved | **PARITY** | Android: `FileFragment` → `getFileName(uri)` → temp file in cacheDir with original name → `Repository.importBook()` uses `file.name`. Backend: `m.import_meta.original_filename = req.file.originalname`. Web: `postMultipart('/book/import', file, 'file', file.name)` |
| Hash-based dedup | **BACKEND-ONLY** | SHA-256 of decoded UTF-8 text, registered in `book_source` PG table + disk fallback scan |
| identity + TXT → owned book | **BACKEND-ONLY** | `resolveOwnedTxtDedup(req, ...)` scoped to caller's workspace. Unowned candidates from other workspaces are never returned |
| Same TXT, different users → different books | **BACKEND-ONLY** | Dedup is workspace-scoped; candidates from other workspaces are skipped |
| Guest repeat import → same guest book | **BACKEND-ONLY** | Guest's workspace owns the book; dedup returns it |
| Opens returned `book_id` | **PARITY** | Android: `GenerateViewModel.kt:747-749` — `persistBookId(importRes.book_id)`. Web: `loadBook(bId, ...)`. Neither creates a different book |

---

### 4. Current Book Session

| Area | Status | Detail |
|---|---|---|
| Live session key | **PARITY** | Web: `animastor:currentBook` → `{id, build}`. Android: `bookId`/`buildId` in SharedPreferences `"animastor"` — same contract, different serialization |
| Stash key format | **PARITY** | Web: `animastor:currentBook:user:<userId>`. Android: `currentBook:user:<userId>` + `:build` suffix — equivalent scoped-by-user contract |
| On logout | **ANDROID GAP → FIXED** | Web (f81a807): stash + clear. Android (fixed): `BookSessionStore.stashForUser(userId)` + `clearLive()` |
| On login | **ANDROID GAP → FIXED** | Web (2d34c94): `restoreStashedBookSessionForUser(userId)`. Android (fixed): `BookSessionStore.restoreStashedForUser(userId)` + in-memory sync |
| On logout: book not deleted | **PARITY** | Both: stash moves the session pointer; DB ownership untouched |
| On login: same user gets book back | **PARITY** | Both: stash re-attached; `restoreBookSession()` validates and warms the player |
| restoreBookSession on boot | **PARITY** | Both: read persisted session → validate `GET /book/{id}/status` → fallback `GET /books` → warm player |
| restoreBookSession validates | **ANDROID-ONLY** | Android optimistically retains on IOException (offline resilience). Web: any failure → null → fallback. Acceptable Android-only deviation; cross-user risk eliminated by stash-on-logout |
| Per-user stash in tests | **ANDROID GAP → FIXED** | New `BookSessionStoreTest.kt` (14 tests) mirrors web `auth-book-session.test.ts` (9 tests) plus ownership scenarios |

---

### 5. API Endpoint Comparison

| Web endpoint | Android endpoint | Same request | Same response handling |
|---|---|---|---|
| `GET /api/v1/auth/me` | `GET /api/v1/auth/me` | ✓ | ✓ — `AuthStore.state` mirrors `authMe` signal |
| `POST /api/v1/auth/login` | `POST /api/v1/auth/login` | ✓ body: `{username, password}` | ✓ — session cookie set by server |
| `POST /api/v1/auth/register` | `POST /api/v1/auth/register` | ✓ body: `{username, password, email?}` | ✓ |
| `POST /api/v1/auth/logout` | `POST /api/v1/auth/logout` | ✓ | ✓ — both clear cookies + state |
| `POST /api/v1/book/import` | `POST /api/v1/book/import` | ✓ multipart `file` | ✓ — opens returned `book_id` |
| `GET /api/v1/books` | `GET /api/v1/books` | ✓ | ✓ — fallback in `restoreBookSession` |
| `GET /api/v1/book/{id}/status` | `GET /api/v1/book/{id}/status` | ✓ | ✓ — validation gate |
| `GET /api/v1/book/{id}` | `GET /api/v1/book/{id}` | ✓ | ✓ — warm player |
| `POST /api/v1/book/{id}/bootstrap` | `POST /api/v1/book/{id}/bootstrap` | ✓ | ✓ |
| `POST /api/v1/book/{id}/bootstrap-next-window` | `POST /api/v1/book/{id}/bootstrap-next-window` | ✓ | ✓ |
| `GET /api/v1/book/{id}/agent-status` | `GET /api/v1/book/{id}/agent-status` | ✓ | ✓ |
| `POST /api/v1/book/{id}/regenerate` | `POST /api/v1/book/{id}/regenerate` | ✓ | ✓ |
| `PUT /api/v1/book/{id}/layer-config` | `PUT /api/v1/book/{id}/layer-config` | ✓ | ✓ |
| `GET /api/v1/worker/counts` | `GET /api/v1/worker/counts` | ✓ | ✓ — incl. `private_*` fields; Generate totals = system + own private (§B) |
| SSE `progress-stream` | SSE `progress-stream` | ✓ | ✓ — OkHttp SSE vs fetch SSE |
| `GET /api/v1/private-worker/setup/profiles` | `GET /api/v1/private-worker/setup/profiles` | ✓ | ✓ — wizard step 1 (§C) |
| `GET /api/v1/private-worker/setup/methods` | `GET /api/v1/private-worker/setup/methods` | ✓ | ✓ — mode/platform gating + uninstall capability |
| `GET /api/v1/private-worker/setup/artifacts` | `GET /api/v1/private-worker/setup/artifacts` | ✓ | ✓ — contract parity |
| `GET /api/v1/private-worker/setup/workflows` | `GET /api/v1/private-worker/setup/workflows` | ✓ | ✓ — install step baselines |
| `GET /api/v1/private-worker/setup/instructions` | `GET /api/v1/private-worker/setup/instructions` | ✓ | ✓ — legacy fallback on failure |
| `GET /api/v1/private-worker/setup/workers/:id` | `GET /api/v1/private-worker/setup/workers/:id` | ✓ | ✓ — Details dialog |
| `POST /api/v1/private-worker/setup/plan` | `POST /api/v1/private-worker/setup/plan` | ✓ | ✓ — preview-only, no UI (same as web) |
| `DELETE /api/v1/workers/:id/purge` | `DELETE /api/v1/workers/:id/purge` | ✓ | ✓ — revoked-only permanent delete (§E) |
| `GET /api/v1/workers/:id/share` | `GET /api/v1/workers/:id/share` | ✓ | ✓ — owner view, expiry re-checked (§H) |
| `POST /api/v1/workers/:id/share` | `POST /api/v1/workers/:id/share` | ✓ body: `{scope, users?, expires_at?}` | ✓ — public/users scope; recipients resolved server-side |
| `DELETE /api/v1/workers/:id/share` | `DELETE /api/v1/workers/:id/share` | ✓ | ✓ — stop (users-policy lane drained server-side, D6) |
| `POST /api/v1/workers/:id/share/users` | `POST /api/v1/workers/:id/share/users` | ✓ body: `{users:[…]}` | ✓ — add recipients to an active users policy |
| `DELETE /api/v1/workers/:id/share/users` | `DELETE /api/v1/workers/:id/share/users` | ✓ body: `{username}` | ✓ — revoke one recipient (DELETE with body) |
| `GET /api/v1/workers/shared-with-me` | `GET /api/v1/workers/shared-with-me` | ✓ | ✓ — §14.2 standing list + access reason |
| `GET /api/v1/users/lookup?username=` | `GET /api/v1/users/lookup?username=` | ✓ | ✓ — exact match; 404 → "not found" state |
| `GET /api/v1/config` | `GET /api/v1/config` | ✓ | ✓ — `features.share` kill-switch mirror (fail CLOSED) |

---

### 6. Persistent State Comparison

| Web localStorage key | Android SharedPreferences | Notes |
|---|---|---|
| `animastor:currentBook` → `{id, build}` | `"animastor"` → `bookId`, `buildId` | Same live session, different serialization |
| `animastor:currentBook:user:<userId>` | `"animastor"` → `currentBook:user:<userId>`, `:build` | Stash: web = JSON blob, Android = two keys. Equivalent isolation |
| (none — auth is HttpOnly cookies) | `"animastor_settings"` → `animastor_cookies` | Both are cookie-driven; Android persists the cookie jar for cold restart |
| `animastor:theme` (if any) | `"animastor_settings"` → `theme` | UI preference, no security implication |
| `animastor:language` (if any) | `"animastor_settings"` → `language` | UI preference |

---

### 7. Intentional Android-Only Differences

| Area | Difference | Justification |
|---|---|---|
| Cookie persistence | `PersistentCookieJar` in SharedPreferences vs browser native | Android has no browser cookie jar; this is the standard native approach |
| File picker | SAF `ActivityResultContracts.OpenDocument` vs `<input type="file">` | Standard Android file access |
| Library view | ~~WebView loading `app.animastor.org/library`~~ — с 2026-11-22 нативный экран с вкладками «Мои книги» / «Общая библиотека» (раздел «Мои книги» выше) | Закрыто: WebView и его отдельная сессия больше не используются |
| Offline resilience | `restoreBookSession` keeps book on IOException | Android-specific: mobile networks are less reliable. Cross-user risk eliminated by stash-on-logout |
| Playback position | In-memory only (`SharedPositionManager`) | Position is not persisted to SharedPreferences; same as web (in-memory signals). Acceptable for both |
| Process recreation | Book session survives via SharedPreferences + init{} re-read | Equivalent to web localStorage restore on page reload |
| Filename test | `FileFragment.getFileName()` + temp copy uses original name | Verified intact; uses `OpenableColumns.DISPLAY_NAME` — Android-native approach to SAF filename resolution |
| Setup Center UX | Full-screen step wizard fragment vs web modal wizard | Native Android navigation; behavior/states/constraints are equivalent (same contract, same gating, same one-time key lifecycle) |
| Artifact downloads | `ACTION_VIEW` intent (browser/manager) vs `<a download>` | Native Android approach to downloading served artifacts |
| Wizard rotation | Selections survive config change; a lost install step degrades to step 1 (the one-time key is never saved) | Matches the web reload semantic; persisting the key would violate the one-time disclosure invariant |

---

### 8. Fixed Gaps (ANDROID GAP → FIXED)

| Gap | Root cause | Fix | File(s) |
|---|---|---|---|
| Logout leaks book to guest | `bookId`/`buildId` prefs survive logout; pre-auth `checkBookAccess` allows all | `BookSessionStore.stashForUser()` + `clearLive()` on logout; `handleAuthTransition()` in MainActivity | `BookSessionStore.kt`, `GenerateViewModel.kt`, `MainActivity.kt` |
| Login doesn't restore user's book | No per-user stash mechanism | `BookSessionStore.restoreStashedForUser()` on login | `BookSessionStore.kt`, `GenerateViewModel.kt`, `MainActivity.kt` |
| In-memory session not cleared on logout | ViewModel's `bookId`/`buildId` vars survive logout | `stashBookSessionForUser()` resets in-memory + UI phase | `GenerateViewModel.kt` |
| restoreBookSession stale on login | Reads only in-memory; stash writes prefs | Re-reads from store when in-memory is blank | `GenerateViewModel.kt` |
| No regression tests for session isolation | Missing Android equivalent of `auth-book-session.test.ts` | `BookSessionStoreTest.kt` (14 tests) | `BookSessionStoreTest.kt` |

---

### 9. Backend Notes (not mixed with Android parity)

| Observation | Impact |
|---|---|
| Identity-scoped TXT dedup lives entirely in `resolveOwnedTxtDedup()` | Clients don't need dedup logic — they just open the returned `book_id` |
| `checkBookAccess` pre-auth allows all books | This is by design for backwards compatibility. The book LIST (`GET /books`) filters by workspace; individual book access stays permissive for deep-link/restore compatibility |
| Guest workspace TTL expiration → 410 | Both clients receive the 410 and can display an expiry message. Android's `AuthState.identity == "guest"` + `workspace.status == "expired"` handles this |
| No backend gaps discovered | Backend provides the needed contract for all scenarios |

---

### 10. Tests

| Suite | Count | Status |
|---|---|---|
| `BookSessionStoreTest` | 14 | All passing |
| `PlayerGateTest` | 16 | All passing |
| `BetaSettingsHelpersTest` | 15 | All passing |
| `WorkerSetupHelpersTest` (checkpoint 2) | 31 | All passing |
| `AnalysisProgressTest` (checkpoint 3) | 21 | All passing |
| `WorkerSharingHelpersTest` (NEW — checkpoint 4) | 17 | All passing |
| `ShareNotificationsTest` (NEW — checkpoint 4) | 8 | All passing |
| `ResourceInvalidationsTest` (pre-existing) | 6 | All passing |
| `ResilientReloaderTest` (pre-existing) | 8 | All passing |
| **Android unit tests total** | **136** | **All passing** |
| Web vitest | 136 (web suite at `f661a922`) | Untouched in checkpoint 3 |
| Android compileDebugKotlin | — | BUILD SUCCESSFUL |
| Android assembleDebug | — | BUILD SUCCESSFUL (`app-debug.apk`) |

`WorkerSetupHelpersTest` mirrors `frontends/app/src/features/workers/workerSetup.test.ts`
(same fixtures/assertions): profile grouping, platform options & states,
capability independence (installer down + bundle served), mode gating,
artifact URL resolution (no fake links), wizard state machine (no credential
field), extended status mapping (unknown → offline), bundle-primary rule,
instruction step i18n mapping, disk budget formatting, legacy fallback intact.

---

## История: карта паритета 2026-08-21 (Android ↔ Web Frontend Parity Map)

> Status: audited 2026-08-21 against `master` (`d302c45`).
> Web frontend (`frontends/app`) is the primary implementation.

### 1. Divergence point

Last commit that touched **both** frontends (Android approximately at parity):

```
630d5cc  2026-08-20  feat(guest): Android auth parity + provisioning hardening + guest MVP tests
```

That commit brought Android to parity with the Authentication MVP
(`fedf3d6`: /auth/register|login|logout|me, HttpOnly session cookie, guest
workspaces) — Android got `AuthStore`, `AuthDialog`, `PersistentCookieJar`.

#### Web-only commits AFTER the divergence point

| Commit | Date | Subject | Class |
|--------|------|---------|-------|
| `1da0e1f` | 08-20 | workspace-scoped AI providers (`/api/v1/settings/ai/*` + `/settings/ai` UI) | **A** — missing Android functionality |
| `c15ec1e` | 08-21 | private worker management (`GET /workers/:id`, derived ONLINE/OFFLINE/REVOKED, `/settings/private-workers` UI) | **A** |
| `c012690` | 08-21 | frontend `provider_type` selector (openrouter / openai-compatible / custom) + status pill | **A** |
| `695cdb9` | 08-21 | private worker onboarding (5-step setup contract, `GET /gpu/worker-source`, OFFLINE troubleshooting) | **A** |
| `61e1d76` | 08-21 | system AI kill switch + admin foundation (`/api/v1/admin/*`, `AdminPage` on **admin.animastor.in**) | **C** — intentional platform-specific |

Why `61e1d76` is class C: the Admin surface is deliberately a separate host
(`admin.animastor.in`) guarded twice — nginx Basic Auth AND backend
`requireAdmin` (role=admin / allowlist). The Android app points at
`app.animastor.in` and serves end users, not operators; admin control is not
part of the Experimental Beta user loop (§4 of
`docs/04-planning/EXPERIMENTAL_BETA_VERSION.md`). No Android action required.

No class B (outdated Android) or D (obsolete web) items were found: everything
before `630d5cc` was built as explicit web↔Android parity work (see commit
messages "web parity", "both frontends").

### 2. Shared backend contract check (Phase 3)

The divergence is **purely frontend**: all post-divergence backend endpoints
exist, are workspace-scoped via the session cookie, and need no changes:

- `GET|PUT|DELETE /api/v1/settings/ai/provider`, `POST /api/v1/settings/ai/test`
  (`backend/src/routes/settings-ai-routes.cjs`) — identity = user OR guest,
  workspace id always server-resolved from `req.workspace`.
- `POST|GET /api/v1/workers`, `GET /api/v1/workers/:id`,
  `POST /api/v1/workers/:id/rotate`, `DELETE /api/v1/workers/:id`
  (`backend/src/routes/worker-routes.cjs`) — **registered users only** (guests
  get 401/403 by design), one-time token disclosure on create/rotate.
- AI resolution (`resolveAIForWorkspace`) happens server-side in chat/parser/
  generation — clients send no provider info, so Android chat/import/generation
  automatically benefit once a workspace provider is configured.

Android already sends the session/guest cookies on every request
(`PersistentCookieJar` + Retrofit), so **no backend or contract fix is
required** — Checkpoint B of the parity task is skipped as "not required".

### 3. Parity matrix

Legend — Diff: A missing on Android · B outdated on Android · C intentional
platform difference · — at parity. Priority: P0 Experimental Beta loop ·
P1 important user functionality · P2 secondary UX · P3 cosmetic.

| Feature | Web status | Android status | Diff | Required action | Priority |
|---|---|---|---|---|---|
| Authentication (register/login/logout, /auth/me) | ✓ `authStore.ts` + `UserMenu` | ✓ `AuthStore.kt` + `AuthDialog.kt` (630d5cc) | — | none | — |
| Guest identity + provisioning | ✓ | ✓ (630d5cc) | — | none | — |
| Workspace display | UserMenu dropdown: username + Personal workspace | AuthDialog panel: same content | C | none (dropdown vs dialog = platform convention) | — |
| Workspace selection/switching | not implemented (server-resolved, single personal workspace) | same | — | none (future stage on both) | — |
| Settings — general (theme/language/server/cache/delete vbook) | ✓ GeneralSection | ✓ SettingsFragment | — | none | — |
| Settings — VBook (scenes per pass) | ✓ /settings/vbook | ✓ VBookSettingsFragment | — | none | — |
| Settings — generation (profiles/timeout/workflow/worker counts) | ✓ /settings/worker | ✓ WorkerSettingsFragment | — | none | — |
| **User AI provider config** (endpoint/key/model, save/test/delete) | ✓ /settings/ai (AIProviderSection) | ✗ absent | **A** | add Retrofit endpoints + AI-provider settings screen | **P0** |
| **provider_type selector** (openrouter/openai-compatible/custom) + status/last-tested pill | ✓ (c012690) | ✗ absent | **A** | part of the AI-provider screen | **P0** |
| **Private worker management** (list/add/rotate/revoke, status ONLINE/OFFLINE/REVOKED, one-time credential disclosure) | ✓ /settings/private-workers | ✗ absent | **A** | add Retrofit endpoints + private-workers screen | **P0** |
| **Worker onboarding** (5-step setup contract, env block, download/run commands, OFFLINE troubleshooting) | ✓ (695cdb9) | ✗ absent | **A** | part of the private-workers screen (disclosure dialog) | **P0** |
| System/fallback AI settings + kill switch (admin) | ✓ AdminPage on admin.animastor.in | ✗ absent | **C** | none — separate admin host (Basic Auth + requireAdmin), not a user-app feature | — |
| Chat (AI assistant) | ✓ AiAssistantPage | ✓ AiAssistantFragment | — | none — provider resolution is server-side | — |
| Book / TXT import | ✓ FilePage | ✓ FileFragment | — | none | — |
| Agent book parsing (bootstrap/lazy-parse/agent-status) | ✓ | ✓ | — | none | — |
| Generation (progress, scope, cancel) | ✓ GeneratePage | ✓ GenerateFragment | — | none | — |
| Workers availability counts | ✓ | ✓ | — | none | — |
| Profiles (connector profiles) | ✓ | ✓ | — | none | — |
| Editor (chapters/scenes/units, characters/locations/voices) | ✓ EditPage | ✓ EditFragment | — | none | — |
| Imagination units | ✓ | ✓ | — | none | — |
| Player (reveal gate, unit seek, state machine) | ✓ PlayPage | ✓ PlayFragment + PlayerGate | — | none | — |
| Generator navigation/status on mode bar | ✓ | ✓ | — | none | — |
| Library | ✓ /library?tab=mine\|public (с 2026-11-22) | ✓ LibraryFragment (вкладки) | C | none | — |
| Workflows manager | ✓ | ✓ | — | none | — |
| Developer view | ✓ /dev | ✓ DeveloperViewFragment | — | none | — |
| API contracts (/api/v1, cookie auth) | ✓ | ✓ same endpoints via Retrofit | — | none | — |

### 4. Implementation plan

#### P0 — Experimental Beta parity (this change)

The Beta loop (§4): register → workspace → **configure personal AI provider**
→ **connect private worker** → import TXT → AI parses → generate → play.
Android is missing exactly the two bolded steps' management UIs.

1. `BackendApi.kt` — add endpoints (same contracts as web `client.ts` calls):
   - `GET/PUT/DELETE /api/v1/settings/ai/provider`, `POST /api/v1/settings/ai/test`
   - `GET/POST /api/v1/workers`, `POST /api/v1/workers/{id}/rotate`,
     `DELETE /api/v1/workers/{id}`
2. Models: `AiProviderModels.kt`, `PrivateWorkerModels.kt` (mirror web
   `aiProviders.ts` / `privateWorkers.ts` shapes; never carry plaintext keys
   back from the server — meta only).
3. `AiProviderSettingsFragment` — provider_type spinner (OpenRouter autofill),
   endpoint, one-time API key entry (cleared after save, never persisted),
   model, Save / Test connection / Delete, status + last-tested pill.
4. `PrivateWorkersFragment` — list (name, status, type, last seen), Add dialog
   (name + type), Rotate/Revoke confirmations, one-time credential disclosure
   dialog with the 5-step setup contract + copyable env block, OFFLINE
   troubleshooting hints. Token lives only in dialog memory, cleared on close.
5. `SettingsFragment` — two new nav rows (web parity: `worker_mgmt_title`,
   `ai_provider_title`) in the existing nav-row card.
6. Strings (en + ru) mirroring web i18n keys.
7. Pure-helper JUnit tests (validation, token shape) — same convention as
   `PlayerGateTest.kt` / web `privateWorkers.test.ts`.

**Status: implemented** (Checkpoint C). Files: `AiProviderModels.kt`,
`PrivateWorkerModels.kt`, `BackendApi.kt` (+8 endpoints),
`BetaSettingsHelpers.kt` (pure, JVM-tested — `BetaSettingsHelpersTest.kt`,
15 tests), `AiProviderSettingsFragment` + `fragment_ai_provider_settings.xml`,
`PrivateWorkersFragment` + `fragment_private_workers.xml` +
`item_private_worker.xml`, `SettingsFragment` nav rows, en+ru strings.
Verified: `assembleDebug` green; live contract smoke test against the running
stack (register → GET/PUT/DELETE settings/ai/provider → POST settings/ai/test
→ workers create/rotate/revoke) — all response shapes match the Kotlin models.

Security invariants to keep (identical to web):
- API key / worker token are ONE-TIME entries; never written to
  SharedPreferences, files, logs or URLs; cleared from view state after use.
- Worker management requires a registered user; guests get 401 — the Android
  screen surfaces the localized error, no guest workaround.

#### P1 — important missing user functionality

None identified. All user-facing capabilities before the divergence point are
at parity; everything after it is covered by P0 (plus the intentional admin
exception).

#### P2 — secondary UX parity

- Worker detail refresh-on-resume (web re-reads list after test/rotate;
  Android does the same in P0; pull-to-refresh would be an extra).
- Admin surface — only ever if operators start using Android (class C today).

#### P3 — cosmetic

None worth tracking while P0 is open (per task rules).
