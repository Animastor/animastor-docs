# История чата ИИ-ассистента

> **Статус:** Current (2026-12-12). Нормативный документ по хранению, списку и
> восстановлению сессий чата. Паритет фронтов — `ANDROID_WEB_PARITY.md`.
> Разведка — `/home/animastor/reports/2026-12-12/assistant-chat-history-and-prompt-lang-recon.md` §1.7–1.8.
> Отчёт задачи — `/home/animastor/reports/2026-12-12/assistant-chat-history-fix.md`.

## 1. Где хранится

Только PostgreSQL, таблица `ai_chat_sessions` (`backend/src/storage/postgres/schema.js`).
Вся история — один массив `messages` (jsonb), отдельной таблицы сообщений нет.
Доступ — `backend/src/storage/postgres/repositories/chat-session-repo.js`; пакет
`@animastor/assistant` знает только контракт (`session-repo-contract.cjs`).

Сессии не удаляются этой задачей. Пустая сессия (0 сообщений) остаётся в БД, но
в список не попадает. Чистка старых пустых строк — отдельная задача с разрешением
на запись в прод-БД.

## 2. Когда появляется сессия

Сессию создаёт сервер с первым сообщением: `POST /ai/chat` и
`POST /ai/chat/stream` (`packages/animastor-assistant/src/assistant-routes.cjs`,
ветка без `session_id`). Клиент получает `session_id` в SSE-кадре `meta`/`done`
(web) или `meta`/`done` (Android).

Клиент **не** вызывает `POST /ai/sessions` при входе на страницу и по кнопке «+».
Сессия, созданная до первого сообщения, давала пустую строку в истории и
сбивала автооткрытие.

`POST /ai/sessions` остаётся для явного создания (совместимость API), но
фронты им не пользуются.

## 3. GET /ai/sessions

`GET /api/v1/ai/sessions?book_id=<id>` — метаданные, без сообщений.

| Поле | Значение |
|---|---|
| `id`, `book_id`, `topic_id`, `title` | как в таблице |
| `mode` | режим **последнего хода** (`conversation`, `edit`, …) |
| `message_count` | число сообщений |
| `preview` | первые 40 символов первого сообщения пользователя (`''`, если нет) |
| `created_at`, `updated_at` | epoch, мс |

Правила:

- только сессии с `message_count > 0`;
- порядок `updated_at DESC, created_at DESC` — сверху чат, в котором только что
  говорили;
- ошибка БД отдаёт `{ sessions: [] }` (как раньше), но клиент ошибку сети и пустой
  список различает.

`GET /api/v1/ai/sessions/:id/messages` — вся история сессии (`messages`), без
фильтров.

`mode` обновляется при каждом сохранении хода: успех, неудача и таймаут передают
режим в `setMessages(id, messages, updatedAt, mode)`. `mode = null` оставляет
прежний.

## 4. no-store

Оба пути входят в `NO_STORE_PATHS` (`backend/src/middleware/no-store.js`),
`NO_STORE_GET_PATHS` (`animastor-web` `frontends/app/src/api/client.ts`) и
`PollRequests.kt` (Android): `Cache-Control: no-store`, без ETag, никогда 304.

Причина: устаревший пустой список из кэша браузера или прокси открывал пустой
чат, и клиент создавал новую пустую сессию (прод 12.12.2026).

## 5. Поведение фронтов (паритет)

| Поведение | Web | Android |
|---|---|---|
| Сессия при входе и по «+» | не создаётся | не создаётся |
| Автооткрытие | первая строка серверного списка (последняя непустая) | то же |
| Пустой серверный список | приветствие, без записи в БД | то же |
| «История чатов» | список перечитывается с сервера при каждом открытии | то же |
| Ошибка загрузки списка | текст ошибки в чате/диалоге | текст ошибки в чате, ничего не создаётся |
| Ошибка загрузки сообщений | сообщение об ошибке в чате | сообщение об ошибке в чате |
| Строка списка | дата/время изменения + `preview`, `mode` — запасной текст | то же |
| `mode` при открытии | применяется из сессии (`'chat'` → Conversation) | `AssistantMode.getById` |
| Удаление сессии | `DELETE /ai/sessions/:id`, затем первая оставшаяся | то же |

## 6. Тесты

- Backend: `tests/no-store-headers.test.js` (пути `/ai/sessions`),
  `tests/chat-session-list.test.js` (порядок, скрытие пустых, `preview`, `mode`).
- Web: `api/client.nostore.test.ts` (пути `/ai/sessions`, `/ai/sessions/:id/messages`).
- Android (JVM): `AiSessionListHelpersTest` (ошибка сети ≠ пустой список, строка
  списка), `PollRequestsTest` (пути `/ai/sessions`).

## 7. Не входит в задачу

- Удаление пустых сессий из БД.
- Серверная генерация `title` сессии из первого сообщения (`preview` — только для
  строки списка).
- Язык полей для моделей — отдельная задача (проблема 2 разведки).
