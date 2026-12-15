# ServerPanel API

Полное описание HTTP- и WebSocket-API панели управления серверами Minecraft.
Документ рассчитан на реализацию веб-интерфейса на любом стеке: здесь перечислены
все маршруты, авторизация, права, форматы запросов и ответов, ограничения и коды ошибок.

Версия панели: **1.0.0**.

---

## Содержание

1. [Общие сведения](#1-общие-сведения)
2. [Аутентификация и сессии](#2-аутентификация-и-сессии)
3. [Ошибки](#3-ошибки)
4. [Права доступа](#4-права-доступа)
5. [HTTP API](#5-http-api)
6. [WebSocket API](#6-websocket-api)
7. [Ограничения и валидация](#7-ограничения-и-валидация)
8. [Справочник DTO](#8-справочник-dto)
9. [Конфигурация, влияющая на API](#9-конфигурация-влияющая-на-api)
10. [Рекомендации по реализации фронтенда](#10-рекомендации-по-реализации-фронтенда)

---

## 1. Общие сведения

- Базовый адрес: `http://<host>:<port>` (по умолчанию порт `8080`, задаётся `PORT`).
- Формат данных: JSON UTF-8. Исключения: скачивание файлов, бэкапов, логотипа,
  аватара и ресурспака — бинарный поток; загрузка файлов — `multipart/form-data`.
- Имена полей — `camelCase`.
- Идентификаторы — строки UUID (`"3f1c..."`).
- Все временные метки — целые числа, миллисекунды с Unix epoch (UTC).
- Размеры — целые числа в байтах; объём памяти сервера — в мегабайтах.
- HTTP-ответы (DTO) сериализуются с `encodeDefaults = true` и `explicitNulls = false`:
  поля со значением `null` в ответах **отсутствуют**, поля с значениями по умолчанию
  присутствуют. Неизвестные поля в запросах игнорируются.
- Включено сжатие ответов (`Content-Encoding: gzip`/`deflate` при поддержке клиента).
- Общие заголовки ответа: `X-Engine: ServerPanel`, `X-Content-Type-Options: nosniff`,
  `Referrer-Policy: same-origin`.
- CORS по умолчанию **выключен**. Для frontend на другом origin задайте
  `PANEL_CORS_ORIGINS` — список полных origin через запятую, например
  `https://app.example.com,http://localhost:5173`. Разрешённые origin получают
  preflight (`OPTIONS`) и обычные ответы с `Access-Control-Allow-Credentials: true`.
  Не используйте `*` в production: при wildcard credentials отключаются, а проверки
  cookie-запросов и WebSocket (`Origin`) требуют явного origin.
  Для cookie между сайтами дополнительно нужны `PANEL_COOKIE_SAMESITE=None` и
  `PANEL_SECURE_COOKIES=true` (HTTPS).

### 1.1. Статусные коды

| Код | Когда используется |
| --- | --- |
| `200 OK` | Успешный запрос. |
| `204 No Content` | `GET /favicon.ico`. |
| `400 Bad Request` | Ошибка валидации, некорректный JSON или тело запроса. |
| `401 Unauthorized` | Нет/просрочена сессия, неверный логин или пароль. |
| `403 Forbidden` | Нет прав, заблокированная учётная запись, cross-origin, требуется смена пароля. |
| `404 Not Found` | Объект не найден; также скрытие существования сервера/пользователя при отсутствии прав. |
| `409 Conflict` | Конфликт состояния: занятый порт, лимит серверов, сервер не запущен, дубликат имени, rate limit. |
| `500 Internal Server Error` | Непредвиденная ошибка. |
| `502 Bad Gateway` | Ошибка внешнего источника (Paper/Purpur/Mojang/Fabric/Modrinth). |
| `504 Gateway Timeout` | Истекло время ожидания операции. |

Неизвестный маршрут возвращает стандартный `404` Ktor (тело может быть не в формате `ApiError`).

---

## 2. Аутентификация и сессии

### 2.1. Способы передачи сессии

Поддерживаются два равнозначных способа:

1. **Cookie** `panel_session` — устанавливается при `POST /api/auth/login` и
   `POST /api/auth/register`.
   - `HttpOnly`, `Path=/`, `SameSite` из `PANEL_COOKIE_SAMESITE` (по умолчанию `Lax`).
   - `Secure` — если включён `PANEL_SECURE_COOKIES=true`.
   - `Max-Age` — срок сессии в секундах (`PANEL_SESSION_DAYS`, по умолчанию 14 дней).
   - Для запросов с другого домена: `PANEL_COOKIE_SAMESITE=None` и
     `PANEL_SECURE_COOKIES=true`, а origin frontend должен быть в `PANEL_CORS_ORIGINS`.
2. **Заголовок** `Authorization: Bearer <token>` — тот же opaque-токен, что и в cookie.

Токен — 32 случайных байта в Base64URL без padding. В базе хранится только его
SHA-256-хеш. Токен нельзя получить повторно; при потере нужен новый вход.

Для WebSocket, где браузер не позволяет задать заголовок, токен можно передать
query-параметром `?token=<token>` (см. раздел 6).

### 2.2. Проверка Origin (CSRF)

Для запросов с cookie панель проверяет `Origin`:

- проверка выполняется только для методов, отличных от `GET`, `HEAD`, `OPTIONS`;
- если заголовка `Origin` нет — запрос разрешается;
- `Origin: null` запрещён;
- origin должен совпадать с заголовком `Host` (same-origin) либо входить в
  явный список `PANEL_CORS_ORIGINS`.

При несовпадении или недопустимом `Origin` — `403 forbidden` (сообщение вида
`Cross-origin запрос заблокирован`).
`POST /api/auth/login`, `POST /api/auth/register` и `POST /api/auth/logout`
всегда проверяют переданный `Origin`, не дожидаясь наличия cookie.
Запросы с `Authorization: Bearer` этой проверкой не блокируются.
WebSocket-рукопожатия (`/api/live`, `/api/servers/{id}/console`) проверяют
`Origin` по тем же правилам; соединение с чужого origin закрывается с кодом `1008`.

### 2.3. Обязательная смена временного пароля

У пользователя есть флаг `mustChangePassword`.

- При первом запуске создаётся администратор (`admin` / `admin` по умолчанию) с
  `mustChangePassword = true`.
- Сброс пароля администратором и смена пароля через `PATCH /api/users/{id}` тоже
  устанавливают `mustChangePassword = true`.
- Пока флаг установлен, все защищённые маршруты отвечают:
  `403` `{"error":"password_change_required","message":"Сначала смените временный пароль"}`.
- Исключения: `GET /api/auth/me` и `PATCH /api/auth/password`.
- WebSocket-соединения закрываются с кодом `1008` и причиной `Password change required`.

### 2.3.1. Режим технического обслуживания

Администратор может включить режим обслуживания (`maintenanceMode`) в настройках
пользователей. Пока режим включён:

- Пользователи без роли `ADMIN` получают на всех защищённых маршрутах
  `503` `{"error":"maintenance","message":"Панель на техническом обслуживании"}`.
- Исключение — `GET /api/auth/me`: оно возвращает `MeDto` с `maintenanceMode=true`,
  чтобы интерфейс мог показать экран «Техническое обновление».
- WebSocket-соединения закрываются с кодом `1008` и причиной `Maintenance`.
- Администраторы сохраняют полный доступ.

После успешной смены пароля флаг снимается, а все остальные сессии пользователя
инвалидируются (текущая сохраняется).

### 2.4. Ограничения попыток

Ограничители хранятся в памяти процесса:

| Операция | Лимит | Ключ |
| --- | --- | --- |
| Вход | 12 попыток за 5 минут | `IP + ":" + username.toLowerCase()` |
| Регистрация | 6 попыток за 1 час | IP |

При превышении — `409 conflict` с просьбой подождать. Неудачный вход также
записывается в аудит (`AUTH_LOGIN_FAILED`), заблокированный пользователь — `AUTH_LOGIN_BLOCKED`.

### 2.5. Срок жизни и инвалидация сессий

- Срок по умолчанию — 14 дней (`PANEL_SESSION_DAYS`, допустимо 1–365).
- `lastSeenAt` обновляется не чаще раза в минуту.
- Сессии удаляются при: выходе, истечении срока, смене собственного пароля
  (кроме текущей), сбросе пароля другим пользователем, изменении роли,
  глобальных прав или блокировке пользователя.
- Заблокированный пользователь (`enabled=false`) не проходит аутентификацию,
  даже если сессия ещё существует.

### 2.6. Первый администратор и регистрация

- Если таблица пользователей пуста, создаётся администратор:
  логин `PANEL_ADMIN_USERNAME` (по умолчанию `admin`), пароль `PANEL_ADMIN_PASSWORD`
  (по умолчанию `admin`), роль `ADMIN`, все глобальные права, `mustChangePassword=true`.
- Самостоятельная регистрация управляется `PANEL_ALLOW_REGISTRATION` (по умолчанию `true`),
  а также переключателем в разделе «Настройки → Пользователи»; значение из интерфейса
  имеет приоритет над переменной окружения.
- Новый зарегистрированный пользователь получает роль `USER` и глобальные права из
  `PANEL_NEW_USER_PERMISSIONS` (по умолчанию пусто: пользователь не видит серверы,
  не может их создавать и не может выполнять действия). Права новых пользователей
  настраиваются в разделе «Настройки → Пользователи».
- `mustChangePassword` при регистрации — `false`.

---

## 3. Ошибки

Формат тела ошибки:

```json
{
  "error": "validation",
  "message": "Название сервера: от 2 до 40 символов"
}
```

`message` может отсутствовать в JSON (если он `null`). Поле `error` — машиночитаемый код.

| `error` | HTTP | Причина |
| --- | --- | --- |
| `validation` | 400 | Нарушены правила валидации. |
| `bad_request` | 400 | Некорректный JSON, тело или обязательный параметр. |
| `unauthorized` | 401 | Нет сессии/токена или он недействителен. |
| `forbidden` | 403 | Недостаточно прав, Origin, отключённая регистрация, неверный текущий пароль. |
| `password_change_required` | 403 | Требуется смена временного пароля. |
| `not_found` | 404 | Объект не найден; также скрытие существования. |
| `conflict` | 409 | Конфликт состояния или превышен лимит попыток. |
| `upstream` | 502 | Ошибка внешнего API/загрузки. |
| `timeout` | 504 | Истекло время ожидания. |
| `internal` | 500 | Внутренняя ошибка. |

Важно: при отсутствии права `VIEW` на сервер или пользователь панель может вернуть
`404 not_found` вместо `403`, чтобы не раскрывать существование объекта
(`hideExistence`).

---

## 4. Права доступа

### 4.1. Роли

| Роль | Поведение |
| --- | --- |
| `ADMIN` | Полный доступ ко всем серверам, пользователям, настройкам и аудиту. Проверки прав обходятся. |
| `USER` | Доступ определяется глобальными правами и участием в серверах. |

### 4.2. Глобальные права (`GlobalPermission`)

| Код | Название | Описание | Опасное | Неявно даёт |
| --- | --- | --- | --- | --- |
| `SERVERS_VIEW_ALL` | Просмотр всех серверов | Видеть все серверы панели. |  | — |
| `SERVERS_CREATE` | Создание серверов | Создавать новые серверы для себя. |  | — |
| `SERVERS_DELETE_ALL` | Удаление любых серверов | Удалять любые серверы с файлами. | да | `SERVERS_VIEW_ALL` |
| `SERVERS_POWER_ALL` | Питание всех серверов | Запуск, остановка, kill. |  | `SERVERS_VIEW_ALL` |
| `SERVERS_CONSOLE_ALL` | Консоль всех серверов | Чтение консоли и команды. |  | `SERVERS_VIEW_ALL` |
| `SERVERS_FILES_ALL` | Файлы всех серверов | Просмотр и изменение файлов. | да | `SERVERS_VIEW_ALL` |
| `SERVERS_SFTP_ALL` | SFTP всех серверов | Доступ к файлам по SFTP. | да | `SERVERS_VIEW_ALL` |
| `SERVERS_SETTINGS_ALL` | Настройки всех серверов | Параметры и переустановка. |  | `SERVERS_VIEW_ALL` |
| `SERVERS_MEMBERS_ALL` | Участники всех серверов | Управление доступом. |  | `SERVERS_VIEW_ALL` |
| `SERVERS_COMMAND_EDIT` | Изменение команды запуска | Свои JVM/серверные аргументы. | да | `SERVERS_SETTINGS_ALL`, `SERVERS_VIEW_ALL` |
| `USERS_VIEW` | Просмотр пользователей | Список пользователей. |  | — |
| `USERS_CREATE` | Создание пользователей | Новые учётные записи. |  | `USERS_VIEW` |
| `USERS_EDIT` | Редактирование пользователей | Профиль, статус, роль. |  | `USERS_VIEW` |
| `USERS_DELETE` | Удаление пользователей | Удаление учётных записей. | да | `USERS_VIEW` |
| `USERS_PASSWORD_RESET` | Сброс паролей | Новый пароль другим. | да | `USERS_VIEW` |
| `USERS_PERMISSIONS_MANAGE` | Управление глобальными правами | Выдача/отбор глобальных прав. | да | `USERS_VIEW` |
| `USERS_GRANTS_MANAGE` | Выдача точечных прав | Доступ к отдельным учётным записям. | да | `USERS_VIEW` |
| `AUDIT_VIEW` | Журнал действий | Просмотр аудита. |  | — |
| `PANEL_SETTINGS_VIEW` | Просмотр настроек панели | Раздел настроек панели и конфигурация. |  | — |
| `PANEL_SETTINGS_MANAGE` | Управление настройками панели | Брендинг, Docker, SFTP, RCON, Java, сеть. | да | `PANEL_SETTINGS_VIEW` |
| `PANEL_UPDATES_VIEW` | Просмотр обновлений | История версий и статус обновлений. |  | — |
| `PANEL_UPDATES_MANAGE` | Управление обновлениями | Запуск обновления панели. | да | `PANEL_UPDATES_VIEW` |

Права замыкаются транзитивно по `implies`. В ответах `UserDto.permissions` и в
проверках используется уже замкнутое множество.

### 4.3. Серверные права (`ServerPermission`)

| Код | Название | Неявно даёт | Глобальное право-источник |
| --- | --- | --- | --- |
| `VIEW` | Просмотр | — | `SERVERS_VIEW_ALL` |
| `CONSOLE_READ` | Чтение консоли | `VIEW` | `SERVERS_CONSOLE_ALL` |
| `CONSOLE_WRITE` | Команды в консоли | `CONSOLE_READ`, `VIEW` | `SERVERS_CONSOLE_ALL` |
| `FILES_READ` | Чтение файлов | `VIEW` | `SERVERS_FILES_ALL` |
| `FILES_WRITE` | Изменение файлов | `FILES_READ`, `VIEW` | `SERVERS_FILES_ALL` |
| `POWER_START` | Запуск | `VIEW` | `SERVERS_POWER_ALL` |
| `POWER_STOP` | Остановка | `VIEW` | `SERVERS_POWER_ALL` |
| `POWER_KILL` | Принудительная остановка | `VIEW` | `SERVERS_POWER_ALL` |
| `SETTINGS_READ` | Просмотр настроек | `VIEW` | `SERVERS_SETTINGS_ALL` |
| `SETTINGS_WRITE` | Изменение настроек | `SETTINGS_READ`, `VIEW` | `SERVERS_SETTINGS_ALL` |
| `MEMBERS_VIEW` | Просмотр доступа | `VIEW` | `SERVERS_MEMBERS_ALL` |
| `MEMBERS_MANAGE` | Управление доступом | `MEMBERS_VIEW`, `VIEW` | `SERVERS_MEMBERS_ALL` |
| `PLAYERS_VIEW` | Просмотр игроков | `VIEW` | `SERVERS_CONSOLE_ALL` |
| `PLAYERS_MANAGE` | Управление игроками | `PLAYERS_VIEW`, `CONSOLE_READ`, `VIEW` | `SERVERS_CONSOLE_ALL` |
| `BACKUPS_VIEW` | Просмотр резервных копий | `VIEW` | `SERVERS_FILES_ALL` |
| `BACKUPS_CREATE` | Создание резервных копий | `BACKUPS_VIEW`, `FILES_READ`, `VIEW` | `SERVERS_FILES_ALL` |
| `BACKUPS_RESTORE` | Восстановление | `BACKUPS_VIEW`, `BACKUPS_CREATE`, `VIEW` | `SERVERS_FILES_ALL` |
| `BACKUPS_DELETE` | Удаление копий | `BACKUPS_VIEW`, `VIEW` | `SERVERS_FILES_ALL` |
| `SFTP` | SFTP | `VIEW` | `SERVERS_SFTP_ALL` |
| `DELETE` | Удаление сервера | `VIEW` | `SERVERS_DELETE_ALL` |

### 4.4. Права на пользователя (`UserTargetPermission`)

| Код | Название | Неявно даёт | Глобальное право-источник |
| --- | --- | --- | --- |
| `VIEW` | Просмотр | — | `USERS_VIEW` |
| `EDIT` | Редактирование | `VIEW` | `USERS_EDIT` |
| `DELETE` | Удаление | `VIEW` | `USERS_DELETE` |
| `PASSWORD_RESET` | Сброс пароля | `VIEW` | `USERS_PASSWORD_RESET` |

Точечные права выдаются парой «кто может управлять → кем может управлять»
(`grantee → target`).

### 4.5. Эффективные права на сервер

1. `ADMIN` или владелец сервера получают **все** `ServerPermission`.
2. Иначе берётся объединение:
   - серверных прав, вытекающих из глобальных прав пользователя;
   - явных прав участника сервера.
3. К объединению применяется замыкание по `implies`.
4. Если в результате нет `VIEW`, сервер считается невидимым (`404 not_found`).

Ограничения при управлении участниками:

- нельзя изменить владельца;
- нельзя изменить участника, у которого есть права, отсутствующие у действующего пользователя;
- нельзя выдать права, которых нет у действующего пользователя;
- администраторы уже имеют полный доступ, их нельзя добавлять участниками.

### 4.6. Пресеты

Серверные (`GET /api/meta/catalog → serverPresets`):

| Код | Название | Состав |
| --- | --- | --- |
| `VIEWER` | Наблюдатель | `VIEW` |
| `OPERATOR` | Оператор | просмотр, консоль, запуск/остановка, файлы только на чтение, просмотр участников, игроки |
| `MANAGER` | Менеджер | всё, кроме удаления сервера и принудительного завершения |
| `FULL` | Полный доступ | все серверные права |

Глобальные (`globalPresets`):

| Код | Название | Состав |
| --- | --- | --- |
| `USER` | Пользователь | без глобальных прав |
| `HELPER` | Хелпер | `SERVERS_VIEW_ALL`, `SERVERS_CONSOLE_ALL`, `USERS_VIEW` |
| `MODERATOR` | Модератор | `SERVERS_VIEW_ALL`, `SERVERS_CONSOLE_ALL`, `SERVERS_POWER_ALL`, `SERVERS_FILES_ALL`, `SERVERS_SETTINGS_ALL`, `SERVERS_MEMBERS_ALL`, `USERS_VIEW`, `USERS_EDIT`, `AUDIT_VIEW` |
| `ADMINISTRATOR` | Администратор | все глобальные права |

---

## 5. HTTP API

Обозначения:

- **Auth** — требуется аутентификация.
- **Право** — минимальное требуемое право.
- `→` — тело успешного ответа.
- `{}` — тело запроса JSON.

### 5.1. Публичные маршруты

| Метод | Путь | Ответ | Примечания |
| --- | --- | --- | --- |
| `GET` | `/api/health` | `HealthDto` | Проверка живости. |
| `GET` | `/api/meta` | `PublicConfigDto` | Публичная конфигурация, `Cache-Control: no-store`. |
| `GET` | `/api/auth/config` | `PublicConfigDto` | То же для экрана входа. |
| `GET` | `/branding/logo` | изображение | Логотип панели; `404`, если не загружен; `Cache-Control: public, max-age=300`. |
| `GET` | `/avatars/{serverId}` | изображение | Аватар сервера; `404`, если нет; `Cache-Control: public, max-age=60`. |
| `GET` | `/resourcepacks/{serverId}/{fileName}` | ZIP | Ресурспак; имя должно совпадать с сохранённым; `Cache-Control: public, max-age=3600`. |
| `GET` | `/` | текст | Идентификация backend (`ServerPanel API <version>`); HTML/CSS/JS не раздаются. |
| `GET` | `/favicon.ico` | `404` | Backend не обслуживает статику; иконку отдаёт frontend. |
| `GET` | `/robots.txt` | `404` | Backend не обслуживает статику; файл отдаёт frontend. |

`PublicConfigDto`:

```json
{
  "registrationEnabled": true,
  "panelVersion": "1.0.0",
  "panelName": "ServerPanel",
  "logoUrl": "/branding/logo?v=1730000000000"
}
```

`logoUrl` может отсутствовать.

---

### 5.2. Аутентификация

#### `POST /api/auth/register`

Регистрация. Проверяет `Origin`. Требует включённой регистрации.

Запрос:

```json
{ "username": "player", "password": "secret123" }
```

Успех: `200`, `MeDto`, устанавливает cookie `panel_session`.

Ошибки:

- `403 forbidden` — регистрация отключена;
- `409 conflict` — имя занято или превышен лимит регистрации;
- `400 validation` — неверный логин/пароль.

#### `POST /api/auth/login`

Запрос:

```json
{ "username": "admin", "password": "admin" }
```

Успех: `200`, `MeDto`, cookie `panel_session`. Если `user.mustChangePassword=true`,
фронтенд обязан показать экран смены пароля.

Ошибки:

- `401 unauthorized` — неверная пара логин/пароль;
- `403 forbidden` — учётная запись заблокирована;
- `409 conflict` — слишком много попыток.

#### `POST /api/auth/logout`

Удаляет текущую сессию и очищает cookie. Аутентификация не обязательна.

Успех: `200` `{ "ok": true }`.

#### `GET /api/auth/me`

Требует сессию. Разрешён при `mustChangePassword=true`.

Успех: `200`, `MeDto`.

`MeDto`:

```json
{
  "user": {
    "id": "uuid",
    "username": "admin",
    "displayName": "Администратор",
    "role": "ADMIN",
    "permissions": ["SERVERS_CREATE", "..."],
    "enabled": true,
    "mustChangePassword": false,
    "createdAt": 1730000000000,
    "lastLoginAt": 1730000000000,
    "serverCount": 3
  },
  "isAdmin": true,
  "registrationEnabled": true,
  "canCreateServer": true,
  "canViewUsers": true,
  "canViewAudit": true,
  "canManageGlobalPermissions": true,
  "canIssueGrants": true,
  "canViewPanelSettings": true,
  "canManagePanelSettings": true,
  "canViewUpdates": true,
  "canManageUpdates": true,
  "panelVersion": "1.0.0",
  "panelName": "ServerPanel",
  "logoUrl": "/branding/logo?v=1730000000000",
  "maintenanceMode": false
}
```

`maintenanceMode=true` означает, что включён режим технического обслуживания:
не-администраторам интерфейс показывает экран «Техническое обновление». Само
`GET /api/auth/me` при этом остаётся доступным.

`canCreateServer`, `canViewUsers`, `canViewAudit`, `canManageGlobalPermissions`,
`canIssueGrants`, `canViewPanelSettings`, `canManagePanelSettings`, `canViewUpdates`,
`canManageUpdates` — вычисленные флаги с учётом неявных прав.

#### `PATCH /api/auth/profile`

Требует сессию; при `mustChangePassword=true` запрещён.

Запрос (все поля необязательны):

```json
{
  "username": "newname",
  "displayName": "Новое имя",
  "currentPassword": "old",
  "newPassword": "new-secret"
}
```

- `username` — 3–32 символа `[A-Za-z0-9_.-]`, должен быть уникален.
- `displayName` — 2–64 символа, управляющие символы запрещены; пустая строка сбрасывает в `null`.
- Если передан `newPassword`, обязателен корректный `currentPassword`;
  новый пароль — 8–72 символа и не должен совпадать с текущим. Прочие сессии
  пользователя при этом инвалидируются.

Успех: `200`, `MeDto`.

#### `PATCH /api/auth/password`

Разрешён при `mustChangePassword=true`. Основной способ снять блокировку.

Запрос:

```json
{ "currentPassword": "admin", "newPassword": "new-secret" }
```

`currentPassword` фактически обязателен, хотя в DTO допускает `null`.
Новый пароль — 8–72 символа, не совпадает с текущим.

Успех: `200`, `MeDto` (уже с `mustChangePassword=false`).
Все прочие сессии пользователя инвалидируются.

Ошибки: `403 forbidden` — неверный текущий пароль; `400 validation` — слабый/совпадающий пароль.

---

### 5.3. Метаданные, система, аудит

#### `GET /api/meta/catalog`

Auth. Возвращает каталог прав и пресетов.

`→ CatalogDto`:

```json
{
  "global": [{ "name": "SERVERS_VIEW_ALL", "label": "...", "description": "...", "dangerous": false }],
  "server": [{ "name": "VIEW", "label": "...", "description": "...", "dangerous": false }],
  "userTarget": [{ "name": "VIEW", "label": "...", "description": "...", "dangerous": false }],
  "serverPresets": [{ "name": "OPERATOR", "label": "Оператор", "description": "...", "permissions": ["..."] }],
  "globalPresets": [{ "name": "HELPER", "label": "Хелпер", "description": "...", "permissions": ["..."] }]
}
```

#### `GET /api/cores`

Auth. Список поддерживаемых ядер.

`→ CoreInfoDto[]`:

```json
[
  {
    "id": "PAPER",
    "name": "Paper",
    "description": "Высокопроизводительное ядро...",
    "plugins": true,
    "mods": false,
    "datapacks": true,
    "accent": "#f59e0b"
  }
]
```

Порядок: `PAPER`, `PURPUR`, `SPIGOT`, `BUKKIT`, `PUFFERFISH`, `MOHIST`, `BANNER`,
`MAGMA`, `YOUER`, `SILKARD`, `FABRIC`, `VANILLA`.

#### `GET /api/cores/{core}/versions`

Auth. `core` — любое ядро из `GET /api/cores` (без учёта регистра), например
`PAPER`, `SPIGOT`, `PUFFERFISH`, `MOHIST`, `MAGMA`, `FABRIC` или `VANILLA`.

`→ VersionOptionDto[]`, отсортировано от новых к старым; кэш 10 минут:

```json
[
  { "id": "1.21.8", "label": "1.21.8", "stable": true, "latest": true },
  { "id": "1.21.7", "label": "1.21.7", "stable": true, "latest": false }
]
```

`latest=true` — самая новая стабильная версия в списке.

Ошибки: `404 not_found` — неизвестное ядро; `502 upstream` — внешний источник недоступен.

#### `GET /api/versions`

Auth. Требует право `PANEL_UPDATES_VIEW`. Проверяет релизы панели на GitHub (`nldever/mpanel`) и возвращает историю
версий. Результат кэшируется на 10 минут; ошибки — на 2 минуты, чтобы не
расходовать лимит GitHub. Необязательный `?force=1` сбрасывает кэш, но не чаще
одного раза в 30 секунд.

`→ VersionStatusDto`:

```json
{
  "currentVersion": "0.0.2",
  "latestVersion": "0.0.5",
  "latestUrl": "https://github.com/nldever/mpanel/releases/tag/0.0.5",
  "latestPublishedAt": "2026-12-12T01:02:12Z",
  "updateAvailable": true,
  "behindCount": 3,
  "severity": "warning",
  "message": "Версия 0.0.2 отстаёт от последнего релиза. Доступно обновлений: 3. ...",
  "releases": [
    {
      "tag": "0.0.5",
      "name": "ServerPanel v0.0.5",
      "url": "https://github.com/nldever/mpanel/releases/tag/0.0.5",
      "publishedAt": "2026-12-12T01:02:12Z",
      "notes": "",
      "prerelease": false,
      "current": false,
      "latest": true,
      "newer": true,
      "assetName": "ServerPanel-linux-0.0.5.tar.gz",
      "assetUrl": "https://github.com/nldever/mpanel/releases/download/0.0.5/ServerPanel-linux-0.0.5.tar.gz",
      "assetSize": 49183976,
      "assets": [
        {
          "name": "ServerPanel-linux-0.0.5.tar.gz",
          "url": "https://github.com/nldever/mpanel/releases/download/0.0.5/ServerPanel-linux-0.0.5.tar.gz",
          "size": 49183976
        }
      ]
    }
  ],
  "checkedAt": 1765500000000
}
```

`newer=true` — релиз новее установленной версии. `assetName`/`assetUrl`/`assetSize`
дублируют первый ассет для совместимости, полный список — в `assets`.

`severity`:

- `ok` — установлена последняя версия;
- `update` — доступно обновление (отставание 1–2 релиза);
- `warning` — отставание 3–4 релиза, использование сервиса скоро станет невозможным;
- `critical` — отставание 5 и более релизов, использование сервиса невозможно;
- `unknown` — GitHub недоступен или версия не сравнима (dev-сборка).

Если GitHub недоступен, возвращается `severity=unknown`, пустой список релизов
и поле `error`, а не `5xx`.

#### `GET /api/versions/update`

Auth. Требует право `PANEL_UPDATES_VIEW`. Текущее состояние автоматического обновления. Читает статус, который
записывает привилегированный агент установщика.

`→ VersionUpdateStatusDto`:

```json
{
  "state": "installing",
  "message": "Устанавливаем обновление 0.0.5…",
  "targetVersion": "0.0.5",
  "startedAt": 1765500000000,
  "updatedAt": 1765500012000,
  "running": true,
  "canUpdate": true,
  "supported": true
}
```

`state`: `idle`, `queued`, `downloading`, `installing`, `done`, `failed`.

`supported=false` означает, что панель установлена без агента автообновления
(например, обновлением вручную или старой версией установщика).

#### `POST /api/versions/update`

Auth + право `PANEL_UPDATES_MANAGE`. Запускает автоматическое обновление до последнего
релиза GitHub. Панель скачивает архив, передаёт запрос root-агенту (Linux)
или задаче планировщика `ServerPanelUpdate` (Windows). Установщик сам делает
резервную копию, обновляет файлы и перезапускает службы.

`→ VersionUpdateStatusDto` (состояние `queued`). Если обновление уже идёт,
возвращается его текущее состояние.

Ошибки: `409 conflict` — установлена последняя версия; `400 validation` —
автообновление не настроено или GitHub недоступен.

#### `GET /api/system`

Auth. Требует право `PANEL_SETTINGS_VIEW`. Подробная информация о панели и хосте.

`→ SystemInfoDto`:

```json
{
  "version": "1.0.0",
  "os": "Windows 11 10.0",
  "arch": "amd64",
  "javaVersion": "21.0.5",
  "javaVendor": "Oracle Corporation",
  "javaCommand": "java",
  "javaAvailable": true,
  "javaOutput": "openjdk version ...",
  "processors": 8,
  "totalMemory": 17179869184,
  "freeMemory": 8589934592,
  "dataDir": "D:\\panel\\data",
  "databaseSize": 1048576,
  "diskFree": 107374182400,
  "diskTotal": 536870912000,
  "uptimeMs": 3600000,
  "serverCount": 4,
  "runningServers": 2,
  "userCount": 3,
  "defaultAdminPassword": false,
  "javaRuntimes": [ /* JavaRuntimeDto[] */ ],
  "panelSettings": { /* PanelSettingsDto */ },
  "supportsLinuxFirewall": false
}
```

`defaultAdminPassword=true` означает, что в конфигурации всё ещё `admin`/`admin`.

#### Caddy

`GET /api/system/caddy` требует право `PANEL_SETTINGS_VIEW`, а `PATCH` и `reload` —
право `PANEL_SETTINGS_MANAGE`.

`GET /api/system/caddy` → `CaddyStatusDto`.

`PATCH /api/system/caddy` — запрос `CaddyConfigureRequest`:

```json
{
  "enabled": true,
  "domain": "panel.example.com",
  "https": true,
  "email": "admin@example.com",
  "apiDomain": "api.example.com",
  "apply": true
}
```

- `domain` — обязательное строковое поле запроса. При `enabled=true` не может быть
  пустым; можно передавать с `http://`/`https://` и путём — панель нормализует
  значение до хоста. При `enabled=false` допускается пустая строка.
- `email` необязателен, но если указан — должен содержать `@` и быть не длиннее 200 символов.
- `apiDomain` необязателен: отдельный домен для `/api/*` и `/healthz`. Пустая строка
  убирает отдельный домен API.
- `apply=false` — только записать `Caddyfile`.
- `apply=true` — проверить конфигурацию и перезагрузить/запустить Caddy.

Панель записывает Caddyfile в том же формате, что и установщик: интерфейс
проксируется на `PANEL_FRONTEND_PORT`, а `/api/*`, `/healthz` и WebSocket — на
порт backend. Блок обрамляется маркерами `# BEGIN ServerPanel (managed by install.sh)`
и `# END ServerPanel (managed by install.sh)`, поэтому установщик может заменить
его при обновлении.

`→ CaddyStatusDto`.

`POST /api/system/caddy/reload` — проверить и применить существующий `Caddyfile`.
`→ CaddyStatusDto`.

Ошибки: `400 validation` — нет домена, некорректный e-mail, Caddy не установлен,
Caddy отклонил конфигурацию.

`CaddyStatusDto`:

```json
{
  "installed": true,
  "version": "v2.11.9",
  "running": true,
  "enabled": true,
  "configured": true,
  "domain": "panel.example.com",
  "https": true,
  "email": "admin@example.com",
  "caddyfile": "D:\\panel\\data\\Caddyfile",
  "panelPort": 8080,
  "frontendPort": 5173,
  "apiDomain": "api.example.com"
}
```

#### Docker, SFTPGo и миграция

Все маршруты ниже доступны **только роли `ADMIN`**.

`GET /api/system/docker` → `DockerStatusDto`. Проверяет Docker Engine по
`PANEL_DOCKER_HOST` (Unix-сокет или TCP loopback) и возвращает версию, количество
управляемых контейнеров и ошибку подключения. Поле `state` различает состояния:

- `AVAILABLE` — демон отвечает;
- `DISABLED` — Docker отключён конфигурацией (зарезервировано; устаревшее
  `PANEL_RUNTIME_MODE=process` теперь читается как `docker`);
- `NOT_INSTALLED` — Docker CLI/Engine не найден;
- `DAEMON_STOPPED` — Docker установлен, но демон не запущен;
- `PERMISSION_DENIED` — нет прав на Docker Socket;
- `UNREACHABLE` — endpoint недоступен по другой причине.

`message`, `hint`, `platform`, `cliInstalled` и `installOffered` предназначены для
понятного отображения в интерфейсе и не требуют разбора `error`.

`GET /api/system/docker/containers` → `DockerContainerDto[]`. Список контейнеров с
меткой `serverpanel.managed=true`.

`GET /api/system/docker/images` → `DockerImageDto[]`. Проверка шаблона
`PANEL_DOCKER_IMAGE_TEMPLATE` для Java 8, 11, 17, 21 и 25: итоговая ссылка,
корректность, список проблем и наличие образа (`present`, `null` если Docker
недоступен).

`DockerImageDto`:

```json
{
  "javaMajor": 21,
  "tag": "21-jre",
  "image": "eclipse-temurin:21-jre",
  "valid": true,
  "problems": [],
  "present": false
}
```

`GET /api/system/docker/install` → `DockerInstallProposalDto`. Пошаговый план установки
Docker для текущей платформы. `executed=false`: панель не запускает установщик.

`POST /api/system/docker/install` — запрос `DockerInstallConfirmRequest`:

```json
{ "confirm": true, "acceptRisk": true }
```

Явное подтверждение администратора. Возвращает тот же план с `confirmed=true` и
`executed=false`, записывает событие `DOCKER_INSTALL_CONFIRMED` в журнал аудита.
При `confirm=false` или `acceptRisk=false` возвращается `400`. Если Docker уже
установлен или доступен, возвращается `400` с подсказкой запустить демон вместо
повторной установки.

`GET /api/system/sftpgo` → `SftpGoStatusDto`. Режим SFTP, доступность SFTPGo REST API,
host/port для клиентов и число управляемых учётных записей.

`POST /api/system/sftpgo/sync` → `SftpGoSyncDto`. Полная идемпотентная синхронизация:
создаёт/обновляет учётные записи для пар «пользователь + сервер с правом SFTP» и
удаляет устаревшие записи, созданные панелью.

`GET /api/system/migration` → `MigrationStatusDto`. Доступность Docker, число серверов
в режимах `PROCESS`/`DOCKER` и последний запуск миграции.

`GET /api/system/migration/runs?limit=20` → `MigrationRunDto[]`.

`GET /api/system/migration/runs/{id}` → `MigrationRunDto`; `404`, если запуск не найден.

`POST /api/system/migration` — запрос `MigrationRunRequest`:

```json
{
  "serverIds": [],
  "createBackup": true,
  "startAfterMigration": true,
  "force": false
}
```

Пустой `serverIds` означает все серверы в режиме `PROCESS`. Перед миграцией снимается
ZIP-копия, затем создаётся контейнер на том же bind mount. Ошибка одного сервера не
прерывает остальные; при сбое выполняется откат этого сервера.

`POST /api/system/migration/rollback` — запрос `MigrationRunRequest` (используется
`serverIds`). Останавливает и удаляет контейнеры; файлы серверов сохраняются, серверы
остаются в Docker-режиме. Локальный Java-процесс не запускается.

`DockerStatusDto`:

```json
{
  "enabled": true,
  "available": true,
  "host": "unix:///var/run/docker.sock",
  "version": "27.3.1",
  "apiVersion": "1.47",
  "containers": 3,
  "error": null,
  "mode": "AUTO",
  "imageTemplate": "eclipse-temurin:{java}",
  "cpus": 2.0,
  "pidsLimit": 512,
  "readOnlyRootFs": true,
  "uid": 1000,
  "gid": 1000,
  "state": "AVAILABLE",
  "message": "Docker Engine доступен по unix:///var/run/docker.sock.",
  "hint": null,
  "platform": "linux",
  "cliInstalled": true,
  "installOffered": false,
  "imageTemplateValid": true,
  "imageTemplateError": null,
  "resolvedImages": {
    "8": "eclipse-temurin:8-jre",
    "11": "eclipse-temurin:11-jre",
    "17": "eclipse-temurin:17-jre",
    "21": "eclipse-temurin:21-jre",
    "25": "eclipse-temurin:25-jre"
  }
}
```

`DockerInstallProposalDto`:

```json
{
  "state": "NOT_INSTALLED",
  "available": false,
  "platform": "windows",
  "confirmed": true,
  "executed": false,
  "summary": "Установите Docker Desktop и включите TCP-endpoint для панели.",
  "steps": ["…"],
  "commands": ["docker version", "docker info"],
  "links": ["https://docs.docker.com/desktop/setup/install/windows-install/"],
  "warnings": ["…"]
}
```

`SftpGoStatusDto`:

```json
{
  "mode": "SFTPGO",
  "builtinRunning": false,
  "sftpgoAvailable": true,
  "url": "http://127.0.0.1:8081",
  "host": "panel.example.com",
  "port": 2022,
  "managedUsers": 4,
  "lastError": null
}
```

`MigrationRunDto`:

```json
{
  "id": "…",
  "startedAt": 1730000000000,
  "finishedAt": 1730000012000,
  "status": "COMPLETED",
  "createdBy": "…",
  "summary": "Успешно: 3, пропущено: 0, ошибок: 0",
  "entries": [
    {
      "serverId": "…",
      "serverName": "Survival",
      "status": "SUCCESS",
      "message": "Мигрирован и запущен",
      "backupFile": "before-docker-Survival-….zip",
      "containerId": "…",
      "updatedAt": 1730000010000
    }
  ]
}
```

#### `GET /api/java/runtimes`

Auth. Необязательный query-параметр `version` — версия Minecraft, для которой нужно
отметить рекомендуемый рантайм.

`→ JavaRuntimeDto[]`:

```json
[
  {
    "path": "C:\\Program Files\\Java\\jdk-21\\bin\\java.exe",
    "version": "21.0.5",
    "major": 21,
    "vendor": "Oracle",
    "recommended": true
  }
]
```

`recommended=true` только для рантайма, соответствующего `MinecraftVersions.preferredJavaMajor(version)`.

#### `GET /api/audit`

Auth + `AUDIT_VIEW`.

Query:

| Параметр | Тип | По умолчанию | Ограничения |
| --- | --- | --- | --- |
| `page` | int | `1` | минимум 1 |
| `pageSize` | int | `30` | 5–100 |
| `query` | string | — | поиск по `actorName`, `action`, `details`, `targetId` |

`→ AuditPageDto`:

```json
{
  "items": [
    {
      "id": 42,
      "actorId": "uuid",
      "actorName": "admin",
      "action": "SERVER_START",
      "targetType": "server",
      "targetId": "uuid",
      "details": "My server",
      "ip": "127.0.0.1",
      "createdAt": 1730000000000
    }
  ],
  "total": 100,
  "page": 1,
  "pageSize": 30
}
```

Сортировка: новые сверху.

---

### 5.4. Пользователи

#### `GET /api/users`

Auth + `USERS_VIEW`.

Query `query` — необязательная подстрока имени (без учёта регистра).

`→ UserDto[]` (до 100 записей, сортировка по имени).

#### `GET /api/users/lookup?query=...`

Auth (без отдельного права). Используется для поиска пользователя при добавлении
участника сервера.

`→ UserLookupDto[]` (до 8 записей; пустой `query` → пустой массив):

```json
[{ "id": "uuid", "username": "player", "role": "USER" }]
```

#### `GET /api/users/{id}`

Auth + политика `VIEW`: администратор, сам пользователь, `USERS_VIEW`
или точечное право `VIEW` на этого пользователя.

`→ UserDto`.

#### `GET /api/users/{id}/access`

Та же проверка `VIEW`, что и выше.

`→ UserAccessDto`:

```json
{
  "granted": [
    { "targetId": "uuid", "targetName": "player", "targetRole": "USER", "permissions": ["VIEW", "EDIT"] }
  ],
  "grantedBy": [
    { "targetId": "uuid", "targetName": "admin", "targetRole": "ADMIN", "permissions": ["VIEW"] }
  ]
}
```

- `granted` — кем может управлять пользователь `{id}`; `targetId` — управляемый пользователь.
- `grantedBy` — кто может управлять пользователем `{id}`; `targetId` — управляющий пользователь.

#### `PUT /api/users/{id}/access/{targetId}`

Auth + `USERS_GRANTS_MANAGE` (или `ADMIN`).

- `{id}` — grantee (кому выдаём права);
- `{targetId}` — target (на кого выдаём).

Запрос:

```json
{ "permissions": ["VIEW", "EDIT"] }
```

Пустой массив удаляет грант. Неизвестные коды игнорируются.

`→ UserAccessDto` для grantee.

Ограничения: grantee не может быть администратором; нельзя выдать права на самого
себя (grantee = target); не-администратор не может управлять администратором или
выдать права/оставить уже имеющиеся, которых нет у него самого.

#### `DELETE /api/users/{id}/access/{targetId}`

То же, что `PUT` с пустым набором. `→ UserAccessDto`.

#### `POST /api/users`

Auth + `USERS_CREATE` (или `ADMIN`).

Запрос `CreateUserRequest`:

```json
{
  "username": "player",
  "password": "secret123",
  "displayName": "Игрок",
  "role": "USER",
  "permissions": ["SERVERS_CREATE"],
  "enabled": true
}
```

- `role`: `ADMIN` или `USER`; некорректное значение тихо превращается в `USER`.
- `permissions`: неизвестные коды игнорируются, применяется замыкание.
- Создавать администратора может только администратор.
- Не-администратор с `USERS_PERMISSIONS_MANAGE` может выдать только свои права.
- `mustChangePassword` у созданного пользователя — `false`.

`→ UserDto`.

Ошибки: `400 validation`, `409 conflict` (имя занято), `403 forbidden`.

#### `PATCH /api/users/{id}`

Auth + политика для каждого изменяемого поля (`EDIT` / `PASSWORD_RESET`).

Запрос `UpdateUserRequest` (все поля необязательны):

```json
{
  "username": "newname",
  "displayName": "Новое имя",
  "password": "new-secret",
  "role": "USER",
  "permissions": ["SERVERS_CREATE"],
  "enabled": false
}
```

Поведение:

- Меняются только переданные поля.
- `password` устанавливает `mustChangePassword=true` и удаляет все сессии пользователя.
- Смена `role`, `permissions` или `enabled=false` также удаляет сессии.
- Нельзя менять собственные глобальные права, блокировать себя, разжаловать/удалить
  последнего администратора.
- `role` с некорректным значением превращается в `USER`.

`→ UserDto` (актуальное состояние).

#### `DELETE /api/users/{id}`

Auth + политика `DELETE` (или `ADMIN`).

Нельзя удалить себя, последнего администратора и пользователя, владеющего серверами.
Удаляются сессии, гранты и участия в серверах.

`→ { "ok": true }`.

#### `POST /api/users/{id}/password`

Auth + политика `PASSWORD_RESET`.

Запрос:

```json
{ "newPassword": "new-secret" }
```

Устанавливает пароль, `mustChangePassword=true`, удаляет все сессии пользователя.

`→ { "ok": true }`.

---

### 5.5. Серверы

#### `GET /api/servers`

Auth. Возвращает только серверы, где у пользователя есть `VIEW`.

`→ ServerSummaryDto[]`, сортировка по `createdAt` по убыванию.

#### `GET /api/servers/suggest-port`

Auth. Подбирает свободный игровой порт (диапазоны `25565–25999`, затем `26000–30000`).

`→ { "port": 25565 }`.

Ошибка: `409 conflict`, если свободных портов нет.

#### `GET /api/servers/cpu`

Auth. Лимиты ресурсов для формы создания сервера. Вместе с CPU возвращает
объём ОЗУ хоста, чтобы ограничить `memoryMaxMb`.

`→ CpuAvailabilityDto`:

```json
{
  "availableCpus": 4,
  "minimumCpus": 0.1,
  "defaultCpus": 1,
  "source": "system",
  "dockerAvailable": false,
  "error": null,
  "totalMemoryMb": 16384,
  "freeMemoryMb": 9216,
  "maxMemoryMb": 16384
}
```

#### `POST /api/servers`

Auth + `SERVERS_CREATE` (администратору не требуется). Для не-администратора
действует лимит `PANEL_MAX_SERVERS_PER_USER` (по умолчанию 10).

Запрос `CreateServerRequest`:

```json
{
  "name": "My server",
  "core": "PAPER",
  "version": "1.21.8",
  "javaVersion": 21,
  "memoryMinMb": 512,
  "memoryMaxMb": 2048,
  "port": 25565,
  "motd": "Minecraft server",
  "maxPlayers": 20,
  "difficulty": "normal",
  "gamemode": "survival",
  "onlineMode": true,
  "pvp": true,
  "viewDistance": 10,
  "simulationDistance": 8,
  "autoStart": false,
  "eulaAccepted": true,
  "jvmArgs": null,
  "serverArgs": null,
  "managementEnabled": false,
  "managementPort": null,
  "managementSecret": null,
  "nodeId": null
}
```

Обязательные по смыслу: `name`, `core`, `version`, `eulaAccepted=true`.
Остальные поля имеют значения по умолчанию, указанные в DTO.

Правила:

- `name` — 2–40 символов, пробелы схлопываются.
- `core` — `PAPER`, `PURPUR`, `SPIGOT`, `BUKKIT`, `PUFFERFISH`, `MOHIST`, `BANNER`,
  `MAGMA`, `YOUER`, `SILKARD`, `FABRIC` или `VANILLA`.
- `version` — `[0-9A-Za-z._+-]{1,32}`.
- `javaVersion` — 8–64 и не ниже требуемой для версии Minecraft; по умолчанию — требуемая.
- `memoryMinMb`/`memoryMaxMb` — минимум 256, максимум не больше объёма ОЗУ
  на сервере (его возвращает `GET /api/servers/cpu` в `maxMemoryMb`), минимум ≤ максимум.
- `port` — 1–65535; если не указан, подбирается автоматически; занятый порт → `409`.
- `motd` — до 120 символов, без переводов строк.
- `maxPlayers` — 1–1000.
- `difficulty` — `peaceful`, `easy`, `normal`, `hard`.
- `gamemode` — `survival`, `creative`, `adventure`, `spectator`.
- `viewDistance`/`simulationDistance` — 3–32.
- `jvmArgs`/`serverArgs` — до 2000 символов, без переводов строк; для их изменения
  не-администратору нужно `SERVERS_COMMAND_EDIT`.
- `managementEnabled` применяется только для версий с поддержкой Management API
  (Minecraft 1.21.9+ или 26+); иначе тихо выключается.
- `managementSecret`, если задан, — ровно 40 латинских букв/цифр; иначе генерируется.
- `managementPort` — 1024–65535, не совпадает с игровым.
- `nodeId` — необязательный UUID ноды из `GET /api/nodes`. Если задан, сервер
  создаётся на удалённой ноде через Node Agent (нода должна быть в сети;
  некорректный UUID → `400 validation`, несуществующая нода → `404`, нода не в
  сети → `502 upstream`). Для удалённых серверов доступны Management API,
  SFTP, резервные копии и ресурспаки: значения из запроса синхронизируются с
  агентом. Лимиты ОЗУ и CPU по умолчанию для формы берутся из карточки ноды
  (`defaultMemoryMb`/`defaultCpuLimit`), затем из её метрик и `systemInfo`.
  Указанный `port` проверяется на занятость среди серверов этой ноды; если
  `port` не указан, агент подбирает свободный порт на ноде.
  `GET /api/servers/suggest-port` по-прежнему подбирает порт для локального
  хоста панели. Подробнее — в разделе 5.12.

Успех: `200`, `ServerDetailDto` (статус установки — `PENDING`, установка запускается
асинхронно; для удалённого сервера `create` синхронно вызывает агента и возвращает
уже созданный сервер).

Ошибки: `400 validation`, `403 forbidden`, `409 conflict`, `502 upstream`.

#### `GET /api/servers/{id}`

Auth + `VIEW`.

`→ ServerDetailDto`. Поле `managementSecret` возвращается только при наличии
`SETTINGS_WRITE`.

#### `PATCH /api/servers/{id}`

Auth + `SETTINGS_WRITE`.

Запрос `UpdateServerRequest` — все поля необязательны:

```json
{
  "name": "New name",
  "memoryMinMb": 512,
  "memoryMaxMb": 4096,
  "port": 25566,
  "javaPath": "C:\\Java\\bin\\java.exe",
  "javaVersion": 21,
  "sftpEnabled": true,
  "tpsMsptEnabled": false,
  "jvmArgs": "-XX:+UseG1GC",
  "serverArgs": "",
  "motd": "Hello",
  "maxPlayers": 30,
  "difficulty": "hard",
  "gamemode": "creative",
  "onlineMode": true,
  "pvp": false,
  "viewDistance": 12,
  "simulationDistance": 10,
  "autoStart": true,
  "managementEnabled": false,
  "managementPort": null,
  "managementSecret": null,
  "resourcePackEnabled": false,
  "resourcePackRequired": false,
  "resourcePackUrl": null
}
```

Особенности:

- Порт можно менять только при остановленном сервере (`409`, если запущен).
- `javaPath` — до 512 символов, без переводов строк; пустая строка → `null`.
- `jvmArgs`/`serverArgs` требуют `SERVERS_COMMAND_EDIT` (кроме администратора).
- `managementEnabled=true` для неподдерживаемой версии → `400 validation`.
- `managementSecret`: пустая строка означает «сгенерировать новый».
- `resourcePackUrl` должен начинаться с `http://` или `https://`, до 760 символов.
- Если `resourcePackEnabled=true`, URL/файл ресурспака должен уже существовать.
- При выключении ресурспака `resourcePackRequired` принудительно становится `false`.
- `tpsMsptEnabled` управляет сбором TPS/MSPT (по умолчанию выключено; показатели
  берутся из снимка `plugins/ServerPanelAgent/stats.txt`, который пишет служебный
  плагин, поэтому команды в консоль сервера не отправляются).

`→ ServerDetailDto`.

#### `DELETE /api/servers/{id}`

Auth + `DELETE`.

Останавливает сервер (до 12 секунд), удаляет резервные копии, аватар, каталог сервера
и записи в БД.

`→ { "ok": true }`.

#### `POST /api/servers/{id}/power`

Auth. Требуемые права зависят от действия.

Запрос:

```json
{ "action": "start" }
```

| `action` | Права | Поведение |
| --- | --- | --- |
| `start` | `POWER_START` | Проверяет EULA и статус `READY`; запускает асинхронно. |
| `stop` | `POWER_STOP` | Отправляет `stop`; через 30 секунд принудительно завершает. |
| `kill` | `POWER_KILL` | Немедленно `destroyForcibly`. |
| `restart` | `POWER_STOP` + `POWER_START` | Останавливает, ждёт и запускает заново. |

`→ StateDto`:

```json
{ "state": "STARTING" }
```

Для `start` всегда возвращается `STARTING`, для остальных — текущее состояние.

Ошибки: `400 validation` (неизвестное действие), `409 conflict` (уже запущен,
не установлен, нет EULA, нет `server.jar`).

#### `POST /api/servers/{id}/command`

Auth + `CONSOLE_WRITE`.

Запрос:

```json
{ "command": "say hello" }
```

Команда обрезается, не пустая, до 512 символов, без `\n`/`\r`.
Сервер должен быть запущен, иначе `409 conflict`.

`→ { "ok": true }`.

#### `POST /api/servers/{id}/reinstall`

Auth + `SETTINGS_WRITE`.

Останавливает сервер (до 20 секунд), запускает асинхронную переустановку
(скачивание jar и базовых файлов). Мир не удаляется.

`→ ServerDetailDto` с состоянием `STOPPED` и актуальным статусом установки
(`PENDING` или уже `INSTALLING`).

#### `GET /api/servers/{id}/stats`

Auth + `VIEW`.

`→ RuntimeStatsDto`:

```json
{
  "state": "RUNNING",
  "cpuPercent": 12.3,
  "memoryBytes": 734003200,
  "uptimeMs": 3600000,
  "players": { "online": 3, "max": 20, "motd": "Hello", "version": "Paper 1.21.8" },
  "diskBytes": 157286400,
  "sampledAt": 1730000000000
}
```

CPU — процент от всех доступных процессоров. `lastExitCode` присутствует только
после завершения сервера. `tps`/`mspt` присутствуют только если включён
`tpsMsptEnabled`, ядро поддерживает плагины и сервер запущен. Значения берутся
из файла, который раз в несколько секунд обновляет `ServerPanelAgent`; console-
команды не используются. На Paper/Purpur/Pufferfish TPS и MSPT точные, на
Spigot/CraftBukkit TPS измеряется планировщиком, а MSPT — только при просадках.
Поля со значением `null` в ответе отсутствуют.

#### `GET /api/servers/{id}/docker`

Auth + `VIEW`.

`→ DockerServerInspectDto` — фактическое состояние контейнера и проверка bind mount
через Docker Inspect:

```json
{
  "container": {
    "id": "9f...",
    "name": "serverpanel-9f...",
    "serverId": "9f...",
    "image": "eclipse-temurin:21-jre",
    "running": true,
    "status": "running"
  },
  "mountCheck": {
    "ok": true,
    "expectedSource": "D:\\panel\\data\\servers\\9f...",
    "expectedTarget": "/minecraft",
    "mounts": [
      {
        "type": "bind",
        "source": "D:\\panel\\data\\servers\\9f...",
        "destination": "/minecraft",
        "readOnly": false
      }
    ],
    "problems": []
  }
}
```

Если контейнера нет, оба поля равны `null`. `problems` содержит причины, по которым
монтирование не соответствует ожидаемому (чужой каталог, read-only, не bind, доступ к
каталогу другого сервера, `Privileged=true`).

#### `GET /api/servers/{id}/logs?lines=500`

Auth + `CONSOLE_READ`.

`lines` — целое, по умолчанию 500, ограничивается диапазоном 10–2000.

`→ ServerLogDto`:

```json
{
  "lines": [
    { "seq": 120, "line": "[12:00:00] [Server thread/INFO]: Done" }
  ],
  "state": "RUNNING"
}
```

`seq` — монотонный номер строки в кольцевом буфере.

#### Участники сервера

`GET /api/servers/{id}/members` — Auth + `MEMBERS_VIEW` → `MemberDto[]`.

Владелец всегда первым, с полным набором прав и `isOwner=true`.

`PUT /api/servers/{id}/members/{userId}` — Auth + `MEMBERS_MANAGE`.

Запрос:

```json
{ "permissions": ["VIEW", "CONSOLE_READ", "POWER_START"] }
```

Пустой массив удаляет участника. Неизвестные коды игнорируются. Нельзя менять
собственный доступ (кроме владельца). Возвращает актуальный список `MemberDto[]`.

`DELETE /api/servers/{id}/members/{userId}` — Auth + `MEMBERS_MANAGE` →
`MemberDto[]`.

Ошибки: `403 forbidden` (нельзя менять владельца, администратора, выдать больше
прав, чем есть у вас), `404 not_found`.

---

### 5.6. Файлы сервера

Все пути — относительные от корня каталога сервера. Абсолютные пути не
поддерживаются: ведущий `/` отбрасывается, и путь трактуется от корня. Выход за
пределы корня (включая символические ссылки у существующих целей) запрещён.

Права:

- чтение/скачивание/список — `FILES_READ`;
- запись/загрузка/создание/переименование/удаление — `FILES_WRITE`.

#### `GET /api/servers/{id}/files?path=...`

`path` необязателен; пустой — корень.

`→ FileListDto`:

```json
{
  "path": "plugins",
  "parent": "",
  "entries": [
    {
      "name": "config.yml",
      "path": "plugins/config.yml",
      "directory": false,
      "size": 1234,
      "modified": 1730000000000,
      "editable": true
    }
  ]
}
```

Сортировка: каталоги сверху, затем по имени без учёта регистра.

`editable=true`, если файл не каталог, размер ≤ 2 МБ и расширение входит в список
редактируемых (или это `eula.txt`).

#### `GET /api/servers/{id}/files/read?path=...`

`path` обязателен.

`→ FileContentDto`:

```json
{
  "path": "server.properties",
  "content": "motd=Hello\n",
  "size": 12,
  "truncated": false
}
```

- Читается не более 2 МБ; `truncated=true`, если файл больше.
- Если в первых 8192 байтах есть NUL-байт, файл считается бинарным → `400 validation`.

#### `GET /api/servers/{id}/files/download?path=...`

`path` обязателен. Отдаёт файл с `Content-Disposition: attachment;
filename*=UTF-8''<url-encoded>`.

Ошибки: `404 not_found` — файл не найден; `400 validation` — путь не указан.

#### `PUT /api/servers/{id}/files/write`

Запрос:

```json
{ "path": "server.properties", "content": "motd=Hello\n" }
```

Содержимое в UTF-8, не более 5 МБ. Если файл — каталог → `400`.

`→ { "ok": true }`.

#### `POST /api/servers/{id}/files/mkdir`

```json
{ "path": "plugins", "name": "MyPlugin" }
```

`path` — родительский каталог, `name` — новое имя (без `/`, `\`, NUL, до 120 символов).

`→ { "ok": true }`.

#### `POST /api/servers/{id}/files/rename`

```json
{ "path": "plugins/config.yml", "newName": "config-old.yml" }
```

Нельзя переименовать корень. Если целевой файл уже существует → `409 conflict`.

`→ { "ok": true }`.

#### `POST /api/servers/{id}/files/upload?path=...`

`multipart/form-data`, один или несколько file-part. `path` — целевой каталог
(пустой — корень). Имя берётся из `filename` file-part и проверяется
(без `/`, `\`, NUL, до 120 символов).

`→ { "ok": true }`. Ошибка `400 validation`, если файл не передан, имя недопустимо
или размер превышает `PANEL_MAX_UPLOAD_MB` (по умолчанию 512 МБ).

> Файл читается потоково и сразу пишется во временный файл рядом с целевым,
> поэтому большой архив не загружается целиком в память JVM. При превышении
> лимита загрузка прерывается, а временный файл удаляется.

#### `DELETE /api/servers/{id}/files`

Тело запроса:

```json
{ "path": "plugins/old.jar" }
```

Удаляет файл или каталог рекурсивно. Корень удалить нельзя.

`→ { "ok": true }`.

---

### 5.7. Плагины, моды и датапаки (Modrinth)

Каталог зависит от ядра:

| Ядро | Тип | Каталог |
| --- | --- | --- |
| `PAPER`, `PURPUR`, `SPIGOT`, `BUKKIT`, `PUFFERFISH` | плагины | `plugins` |
| `MOHIST`, `BANNER`, `MAGMA`, `YOUER`, `SILKARD` | плагины | `plugins` |
| `FABRIC` | моды | `mods` |
| `VANILLA` | датапаки | `<level-name>/datapacks` |

Права: поиск/просмотр/список — `FILES_READ`; установка/удаление — `FILES_WRITE`.

#### `GET /api/servers/{id}/plugins/search?query=&offset=0&limit=20`

`limit` ограничивается 1–40; `offset` ≥ 0.

`→ PluginSearchDto`:

```json
{
  "hits": [
    {
      "projectId": "abc",
      "slug": "some-plugin",
      "title": "Some Plugin",
      "description": "...",
      "author": "author",
      "iconUrl": "https://...",
      "downloads": 12345,
      "categories": ["management"],
      "projectType": "plugin"
    }
  ],
  "totalHits": 100,
  "offset": 0,
  "limit": 20,
  "kind": "plugin",
  "loader": "paper"
}
```

#### `GET /api/servers/{id}/plugins/project/{projectId}`

`→ ProjectDto` со списком совместимых версий `versions: PluginVersionDto[]`.

#### `GET /api/servers/{id}/plugins/installed`

`→ InstalledPluginsDto`:

```json
{
  "directory": "plugins",
  "items": [{ "fileName": "Plugin.jar", "size": 123456, "modified": 1730000000000 }],
  "supported": true
}
```

Для ядра без поддержки (`supported=false`) список пуст.

#### `POST /api/servers/{id}/plugins/install`

Запрос:

```json
{ "projectId": "abc", "versionId": null, "withDependencies": true }
```

- `versionId` необязателен; при `null` ставится самая новая совместимая версия.
- Обязательные зависимости ставятся рекурсивно, глубина до 4, защита от циклов.
- Максимальный размер одного файла — 250 МБ.
- Для неподдерживаемого ядра — `409 conflict`.

`→ DownloadResultDto`:

```json
{ "fileName": "Plugin.jar", "path": "plugins/Plugin.jar", "dependenciesInstalled": 1 }
```

#### `DELETE /api/servers/{id}/plugins`

Запрос:

```json
{ "path": "plugins/Plugin.jar" }
```

Используется только последний сегмент пути. `→ InstalledPluginsDto`.

---

### 5.8. Игроки

Информация об онлайне берётся **только через Minecraft Query** (UDP, тот же порт,
`enable-query=true`). RCON не используется. Белый список, операторы и баны читаются
из `whitelist.json`, `ops.json`, `banned-players.json` в каталоге сервера.

#### `GET /api/servers/{id}/players`

Auth + `PLAYERS_VIEW`.

`→ OnlinePlayersDto`:

```json
{
  "online": 2,
  "max": 20,
  "names": ["Steve", "Alex"],
  "source": "query",
  "whitelist": ["Steve"],
  "players": [
    {
      "name": "Steve",
      "uuid": "uuid",
      "online": true,
      "whitelisted": true,
      "banned": false,
      "op": false
    }
  ],
  "banned": [],
  "operators": []
}
```

- `source` — `query` или `offline`.
- Если сервер остановлен, `online=0`, но списки whitelist/ops/banned всё равно читаются.
- `max` — из Query, иначе из настроек сервера.

#### `POST /api/servers/{id}/players/action`

Auth + `PLAYERS_MANAGE`. Сервер должен быть запущен.

Запрос:

```json
{ "action": "kick", "player": "Steve", "reason": "AFK" }
```

Поддерживаемые `action`:

| Значение | Команда |
| --- | --- |
| `kick` | `kick <player> [reason]` |
| `ban` | `ban <player> [reason]` |
| `pardon`, `unban` | `pardon <player>` |
| `op` | `op <player>` |
| `deop` | `deop <player>` |
| `whitelist_add`, `whitelist-add` | `whitelist add <player>` |
| `whitelist_remove`, `whitelist-remove` | `whitelist remove <player>` |
| `whitelist_on` | `whitelist on` |
| `whitelist_off` | `whitelist off` |

`player` — `[A-Za-z0-9_.-]{1,16}`. `reason` — до 120 символов, без переводов строк;
кавычки заменяются на апострофы.

`→ PlayerActionResultDto`:

```json
{
  "ok": true,
  "output": "Kicked Steve",
  "players": { /* OnlinePlayersDto */ }
}
```

Ошибки: `400 validation` (неизвестное действие/имя), `409 conflict` (сервер не запущен).

---

### 5.9. Резервные копии

Архив создаётся без отправки команд в консоль. В ZIP не попадают
`session.lock`, `panel-process.json`, `server.jar.download` и файлы, оканчивающиеся
на `.restore-tmp`. Недоступные файлы пропускаются.

Для серверов на удалённой ноде все операции с резервными копиями выполняет
агент: архивы хранятся в `servers/<id>/backups` на ноде, скачивание идёт через
панель по RPC-фрагментам (до 4 МБ на запрос), плановое копирование выполняет
сам агент по расписанию из настроек сервера. Панель не создаёт локальные копии
для таких серверов.

#### `GET /api/servers/{id}/backups`

Auth + `BACKUPS_VIEW`.

`→ BackupDto[]`, сортировка новые сверху:

```json
[
  {
    "id": "uuid",
    "name": "Перед обновлением",
    "fileName": "2026-01-01_12-00-00_abcd1234.zip",
    "size": 10485760,
    "note": "note",
    "createdBy": "uuid",
    "createdAt": 1730000000000
  }
]
```

#### `POST /api/servers/{id}/backups`

Auth + `BACKUPS_CREATE`.

Запрос:

```json
{ "name": "Перед обновлением", "note": "комментарий" }
```

`name` необязателен (по умолчанию `Резервная копия <дата>`), очищается от
`\r\n\t`, до 90 символов. `note` — до 255 символов.

`→ BackupDto`.

#### `GET /api/servers/{id}/backups/{backupId}/download`

Auth + `BACKUPS_VIEW`. Отдаёт ZIP с `Content-Disposition: attachment`.

#### `POST /api/servers/{id}/backups/{backupId}/restore`

Auth + `BACKUPS_RESTORE`.

Останавливает сервер (до 30 секунд), очищает каталог сервера, распаковывает архив
и заново записывает актуальные `server.properties` (порты, Query, ресурспак).

`→ { "ok": true }`.

#### `DELETE /api/servers/{id}/backups/{backupId}`

Auth + `BACKUPS_DELETE`. Удаляет ZIP и запись.

`→ { "ok": true }`.

---

### 5.10. Настройки панели, брендинг, аватар, ресурспак

`GET /api/settings` требует право `PANEL_SETTINGS_VIEW`; изменения (`PATCH`, загрузка
и удаление логотипа) — право `PANEL_SETTINGS_MANAGE`.

#### `GET /api/settings`

`→ PanelSettingsDto`:

```json
{
  "panelName": "ServerPanel",
  "logoUrl": "/branding/logo?v=1730000000000",
  "autoOpenPorts": false,
  "publicUrl": "https://panel.example.com",
  "sftpEnabled": true,
  "sftpMode": "SFTPGO",
  "sftpPort": 2022,
  "allowRegistration": true,
  "maintenanceMode": false,
  "defaultNewUserPermissions": [],
  "disabledUserPermissions": []
}
```

`portTool` — обнаруженный инструмент фаервола Linux (`ufw`, `firewall-cmd`, `nft`,
`iptables`); при отсутствии поле не возвращается.

#### `PATCH /api/settings`

Запрос `UpdatePanelSettingsRequest` (все поля необязательны):

```json
{
  "panelName": "My Panel",
  "autoOpenPorts": true,
  "publicUrl": "https://panel.example.com"
}
```

- `panelName` — 2–48 символов, без управляющих символов.
- `publicUrl` — `http://` или `https://`, до 300 символов; пустая строка сбрасывает.
- `sftpEnabled` — глобальное включение SFTP. Применяется сразу: встроенный сервер
  запускается или останавливается без перезапуска панели.
- `sftpMode` — `SFTPGO` или `BUILTIN`. Режим также применяется сразу и имеет приоритет
  над `PANEL_SFTP_MODE`.
- `allowRegistration` — включить самостоятельную регистрацию; значение из интерфейса
  имеет приоритет над `PANEL_ALLOW_REGISTRATION`.
- `maintenanceMode` — включить режим технического обслуживания. Пока он включён,
  все защищённые маршруты для не-администраторов отвечают `503 maintenance`, а
  интерфейс показывает экран «Техническое обновление».
- `disabledUserPermissions` — глобальные действия, недоступные всем не-администраторам.
  Отключение базового права автоматически отключает зависимые от него действия.
- `defaultNewUserPermissions` — глобальные права новых пользователей. Пустой список
  (по умолчанию) означает, что новый пользователь не видит серверы, не может их
  создавать и не может выполнять действия.

`→ PanelSettingsDto`.

#### `POST /api/settings/logo`

`multipart/form-data`, один файл. PNG/JPEG/GIF/WebP, до 2 МБ.

`→ PanelSettingsDto`.

#### `DELETE /api/settings/logo`

Удаляет логотип. `→ { "ok": true }`.

#### `POST /api/servers/{id}/avatar`

Auth + `SETTINGS_WRITE`. `multipart/form-data`, PNG/JPEG/GIF/WebP, до 4 МБ.

`→ ServerDetailDto`.

#### `DELETE /api/servers/{id}/avatar`

Auth + `SETTINGS_WRITE`. `→ ServerDetailDto`.

#### `POST /api/servers/{id}/resource-pack`

Auth + `SETTINGS_WRITE`. `multipart/form-data`.

Требования:

- ZIP-архив (расширение `.zip` и сигнатура `PK`);
- размер до 200 МБ;
- вычисляется SHA-1;
- файл сохраняется как `resource-packs/<sha1>.zip`;
- ресурспак автоматически включается, URL формируется как
  `<publicBase>/resourcepacks/<serverId>/<sha1>.zip`;
- `publicBase` берётся из `publicUrl`, иначе из `X-Forwarded-Proto` + `Host`.

`→ ServerDetailDto`.

#### `DELETE /api/servers/{id}/resource-pack`

Auth + `SETTINGS_WRITE`. Удаляет файл и выключает ресурспак.

`→ ServerDetailDto`.

---

### 5.11. SFTP

По умолчанию SFTP обслуживает SFTPGo. Панель создаёт отдельную учётную запись
SFTPGo для каждой пары «пользователь + сервер»; логин имеет вид
`username.<префикс-id-сервера>`:

- `username` — логин панели;
- пароль — пароль панели (в SFTPGo передаётся bcrypt-хэш панели);
- `<префикс-id-сервера>` — первые 12 символов UUID сервера без дефисов;
- если у пользователя доступен ровно один сервер с правом `SFTP` и включённым SFTP,
  суффикс можно не указывать;
- если доступно несколько таких серверов, суффикс обязателен.

Встроенный SFTP-сервер (Apache MINA SSHD) оставлен как резервный режим
`PANEL_SFTP_MODE=builtin`. Он использует те же правила логина.

Доступ разрешён, когда:

- SFTP включён глобально (`PANEL_SFTP_ENABLED=true`, SFTPGo доступен или запущен
  встроенный сервер);
- SFTP включён для конкретного сервера;
- у пользователя есть серверное право `SFTP`;
- учётная запись активна.

Запись разрешена только при наличии `FILES_WRITE`; иначе файловая система
открывается в режиме «только чтение».

Для серверов на удалённой ноде SFTP обслуживает сам агент (Apache MINA SSHD,
порт `sftpPort` из `agent.json`, по умолчанию 2222). Логин — UUID сервера,
пароль — `sftpPassword` сервера из панели; корень сессии —
`servers/<id>/data`. В `SftpInfoDto` для таких серверов `mode = "AGENT"`,
`host` — адрес ноды, `password` — сохранённый пароль.

#### `GET /api/servers/{id}/sftp`

Auth + `SFTP`.

`→ SftpInfoDto`:

```json
{
  "enabled": true,
  "host": "panel.example.com",
  "port": 2022,
  "username": "admin.3f1c2d4e5f6a",
  "writable": true,
  "serverEnabled": true,
  "serverAvailable": true,
  "canToggle": true,
  "mode": "SFTPGO"
}
```

`note` объясняет, почему доступ выключен (SFTP отключён глобально, SFTPGo
недоступен, SFTP выключен для сервера).

#### `POST /api/servers/{id}/sftp`

Auth + `SFTP`. Дополнительно сервис проверяет `SETTINGS_WRITE` (только такие
пользователи видят `canToggle=true`).

Запрос:

```json
{ "enabled": true }
```

`→ SftpInfoDto`.

---

### 5.12. Ноды (Node Agent)

Удалённые ноды — отдельные Linux-машины, на которых запущена служба
`serverpanel-agent`. Агент сам подключается к панели по `wss://` (WebSocket
`/api/agent/ws`), сообщает метрики и выполняет команды по управлению
Minecraft-серверами в Docker. Сценарий подключения описан в [`NODES.md`](NODES.md).

Все маршруты `/api/nodes` доступны **только администратору** (`user.role=ADMIN`).
Для остальных пользователей возвращается `403 forbidden` с сообщением
«Управление нодами доступно только администраторам». Обычные права панели
(`GlobalPermission`) на управление нодами не распространяются: токен ноды даёт
полный контроль над машиной.

| Метод | Путь | Тело запроса | Ответ | Аудит |
| --- | --- | --- | --- | --- |
| `GET` | `/api/nodes` | — | `NodeDto[]` | — |
| `GET` | `/api/nodes/{id}` | — | `NodeDto` | — |
| `POST` | `/api/nodes` | `CreateNodeRequest` | `NodeCreatedDto` | `NODE_CREATE` |
| `PATCH` | `/api/nodes/{id}` | `UpdateNodeRequest` | `NodeDto` | `NODE_UPDATE` |
| `POST` | `/api/nodes/{id}/token` | — | `NodeTokenDto` | `NODE_TOKEN_ROTATE` |
| `POST` | `/api/nodes/{id}/restart` | — | `SimpleOk` | `NODE_RESTART` |
| `POST` | `/api/nodes/{id}/update` | — | `NodeAgentUpdateResultDto` | `NODE_AGENT_UPDATE` |
| `POST` | `/api/nodes/update` | — | `NodesAgentUpdateDto` | `NODE_AGENT_UPDATE` (для каждой обновлённой ноды) |
| `DELETE` | `/api/nodes/{id}` | — | `SimpleOk` | `NODE_DELETE` |

Во всех маршрутах `{id}` — UUID ноды; некорректный UUID или неизвестная нода
дают `404 not_found`. Целевой объект в журнале аудита — `node` с UUID ноды.

`POST /api/nodes/{id}/restart` отправляет агенту команду `agent.restart`:
агент отвечает и корректно завершает процесс, после чего systemd
(`Restart=always`) поднимает службу снова. Нода на несколько секунд
переходит в `OFFLINE` и возвращается в `ONLINE` после переподключения.
Если нода не в сети — `502 upstream`.

`POST /api/nodes/{id}/update` отправляет агенту команду `agent.update` с
версией и ссылкой на последний релиз `nldever/mpanel_node`. Агент создаёт
запрос на обновление, а привилегированная служба ноды скачивает архив,
заменяет JAR и перезапускает агент. Ответ `NodeAgentUpdateResultDto` содержит
`ok`, `skipped` и `message`; ошибки отдельных нод возвращаются в теле ответа,
а не как HTTP-ошибка (кроме `404` для неизвестной ноды).

`POST /api/nodes/update` обновляет агенты всех нод по одному релизу:
подключённые ноды получают команду, отключённые и уже актуальные пропускаются.
Ответ `NodesAgentUpdateDto` содержит `targetVersion`, `total`, `updated`,
`failed`, `skipped` и `results[]`. Если GitHub недоступен и нет кэша релиза,
возвращается `502 upstream`.

#### `GET /api/nodes`

Admin. Возвращает список всех нод. Поле `serverCount` содержит число серверов
панели, привязанных к ноде; `status` вычисляется по состоянию WebSocket-канала:

- `ONLINE` — агент подключён прямо сейчас (`connected=true`);
- `OFFLINE` — агент подключался ранее (`lastSeenAt != null`), но сейчас отключён;
- `NEVER_CONNECTED` — нода создана, но агент ещё ни разу не подключался.

`systemInfo` и `metrics` приходят от агента в сообщениях `hello` и `heartbeat`
(см. раздел 6.3 и DTO в 8.9); до первого подключения они равны `null`.

`GET /api/nodes` дополнительно сверяет версию агента с последним релизом
`nldever/mpanel_node` (ответ GitHub кэшируется на 10 минут). В ответе:
`latestAgentVersion` — последняя известная версия, `agentUpdateAvailable` —
`true`, если обновление доступно, `false`, если установлена последняя версия,
и `null`, если версию проверить не удалось. Если GitHub недоступен, список нод
всё равно возвращается (используется кэш или `null`).

Адрес ноды для подключения игроков: `address` = `domain`, иначе `ip`, иначе
последний IP, с которого подключался агент (`lastIp`). Поля переадресации:
`redirectEnabled` — флаг из настроек, `redirectActive` — есть ли активные
слушатели, `redirectPorts` — реально проксируемые порты, `redirectError` —
причина, по которой часть портов не удалось занять.

#### `GET /api/nodes/{id}`

Admin. Возвращает `NodeDto` одной ноды.

#### `POST /api/nodes`

Admin. Создаёт запись ноды и выпускает одноразовый токен агента.

Запрос `CreateNodeRequest`:

```json
{
  "name": "eu-west-1",
  "description": "Серверы для игроков из Европы",
  "domain": "node1.example.com",
  "ip": "203.0.113.10",
  "redirectEnabled": true
}
```

`domain` и `ip` необязательны, но нужен хотя бы один из них — иначе адрес
ноды определится по IP подключения агента. Если в `domain` передан IP-литерал,
он сохраняется в `ip`. `redirectEnabled` включает переадресацию портов
серверов ноды на домен панели.

Ответ `NodeCreatedDto` (токен возвращается только в этом ответе):

```json
{
  "node": { /* NodeDto */ },
  "token": "spn_...",
  "tokenOnce": true
}
```

Токен имеет вид `spn_` + 32 случайных символа. В базе панели хранится только
его SHA-256; восстановить токен повторно нельзя — при утере выпустите новый
через `POST /api/nodes/{id}/token`. Имя ноды уникально без учёта регистра.

Ошибки: `400 validation`, `403 forbidden`, `409 conflict` (имя уже занято).

#### `PATCH /api/nodes/{id}`

Admin. Меняет имя, описание, домен, IP и флаг переадресации. Все поля
необязательны; `null` означает «не менять», пустая строка — очистить:

```json
{
  "name": "eu-west-2",
  "description": "",
  "domain": "node2.example.com",
  "ip": "",
  "redirectEnabled": true
}
```

Если поле отсутствует или равно `null`, оно не меняется. Пустая строка в
`description` очищает описание (сохраняется `null`); пустое или слишком короткое
имя недопустимо (минимум 2 символа). Смена имени на уже занятое → `409 conflict`.

Поля `defaultMemoryMb` (0–1 048 576 МБ) и `defaultCpuLimit` (0–1024) задают
значения по умолчанию для новых серверов на этой ноде; `0` означает «брать из
метрик и `systemInfo` ноды».

`→ NodeDto`.

#### `POST /api/nodes/{id}/token`

Admin. Выпускает новый токен и немедленно отзывает старый. Тело запроса не
требуется. Ответ сопровождается заголовком `Cache-Control: no-store`:

`→ NodeTokenDto`:

```json
{
  "nodeId": "0b8e4d0e-7d1a-4a5d-9d6f-3a2b1c0d9e8f",
  "node": { /* NodeDto */ },
  "token": "spn_...",
  "tokenOnce": true
}
```

Активное соединение агента закрывается кодом WebSocket `4001` с причиной
`token rotated`; после обновления `token` в `agent.json` и перезапуска службы
агент подключится снова. Новый токен, как и при создании, показывается один раз.

#### `DELETE /api/nodes/{id}`

Admin. Удаляет ноду из панели. Если к ноде привязан хотя бы один сервер
(`serverCount > 0`), возвращается `409 conflict`: сначала удалите или
перенесите серверы. Активное соединение агента закрывается кодом `4001`
с причиной `node deleted`.

Удаляется только запись панели: файлы серверов, контейнеры и сама служба
`serverpanel-agent` на машине не затрагиваются. Для полного удаления агента
используйте `uninstall.sh` на ноде (см. [`NODES.md`](NODES.md)).

`→ SimpleOk` (`{"ok": true}`).

#### Ограничения серверов на удалённых нодах

Сервер с `nodeId != null` полностью обслуживается через агента. Поддерживаются:
создание, изменение поддерживаемых настроек, удаление, переустановка,
запуск/остановка/перезапуск/kill, чтение логов и статистики, консольные команды
(через RCON агента), файловый менеджер. Не поддерживаются (панель возвращает
`400`/`409`):

- Management API (`managementEnabled=true` при создании → `400`);
- SFTP (`POST /api/servers/{id}/sftp` → `400`);
- резервные копии (создание и восстановление → `400`);
- ресурспаки и часть настроек сервера (`sftpEnabled`, `tpsMsptEnabled`,
  `javaPath`, `javaVersion`, `whitelist`, `autoRestart`, `restartDelaySec`,
  `shutdownWhenEmpty`, `shutdownAfterMin`, `backup*`, `management*`,
  `resourcePack*`) — при попытке изменить их через `PATCH` возвращается `400`;
- игроки (`GET /api/servers/{id}/players`, профиль и действия → `400`);
- Docker-инспекция (`GET /api/servers/{id}/docker` → `400`);
- изменение ядра, версии, порта и Java на существующем сервере (если новое
  значение отличается; `PATCH` → `400`);
- встроенный каталог плагинов/модов (Modrinth) не предназначен для удалённых
  серверов — загружайте плагины и моды через файловый менеджер.

При создании сервера на ноде проверяются: подключённость ноды, лимиты панели
(общие лимиты ОЗУ/CPU, лимит серверов пользователя), занятость порта в базе
панели для этой ноды и на самой ноде (`port_conflict`), лимит `maxServers`
агента, объём ОЗУ хоста, а также корректность параметров на стороне агента.
RCON включается по умолчанию (если так настроено в панели); агент сам
подбирает свободный порт RCON и пароль, а панель сохраняет их у себя.

---

## 6. WebSocket API

WebSocket-сервер:

- ping каждые 20 секунд, таймаут 25 секунд;
- максимальный размер фрейма — 4 МБ;
- клиентские фреймы должны быть текстовыми (JSON; для консоли также допустима
  обычная текстовая команда);
- при ошибке авторизации соединение закрывается с кодом `1008` (`VIOLATED_POLICY`);
- при некорректном UUID сервера — код `1003` (`CANNOT_ACCEPT`);
- при `mustChangePassword=true` — код `1008`, причина `Password change required`.

### 6.1. `GET /api/live`

Единый канал дашборда или конкретного сервера.

Query-параметры:

| Параметр | Обязателен | Описание |
| --- | --- | --- |
| `token` | нет | Токен сессии, если cookie недоступна. |
| `server` | нет | UUID сервера. Без него — режим дашборда. |

Авторизация: cookie `panel_session` или `token`. Требуется право `VIEW` на сервер,
если указан `server`.

После подключения сервер сразу отправляет:

```json
{ "type": "ready", "serverId": "uuid-or-null", "ts": 1730000000000 }
```

Далее:

**Режим дашборда** (без `server`), каждые 3 секунды:

```json
{
  "type": "dashboard",
  "servers": [ /* ServerSummaryDto[] */ ],
  "ts": 1730000000000
}
```

**Режим сервера**, каждые 2 секунды:

```json
{
  "type": "server",
  "server": { /* ServerDetailDto */ },
  "players": { /* OnlinePlayersDto, может отсутствовать */ },
  "backups": [ /* BackupDto[] */ ],
  "ts": 1730000000000
}
```

Игроки обновляются через тик (примерно раз в 4 секунды), остальное — каждый тик.

При ошибке получения данных:

```json
{ "type": "error", "message": "Не удалось получить данные" }
```

Клиент может отправить текстовый фрейм, содержащий `"ping"` (например,
`{"type":"ping"}`); сервер ответит `{"type":"pong","ts":...}`.

### 6.2. `GET /api/servers/{id}/console`

Живая консоль сервера.

Авторизация: cookie или `?token=`. Требуется `CONSOLE_READ`.
`canWrite` вычисляется по `CONSOLE_WRITE`.

Сразу после подключения:

```json
{
  "type": "init",
  "state": "RUNNING",
  "serverId": "uuid",
  "canWrite": true,
  "lines": [
    { "seq": 1, "line": "[Panel] Запуск сервера..." }
  ]
}
```

`lines` — до 600 последних строк из кольцевого буфера.

Далее сервер присылает события:

```json
{ "type": "log", "seq": 42, "line": "[12:00:00] [Server thread/INFO]: Done" }
```

```json
{ "type": "state", "state": "STOPPED", "exitCode": 0 }
```

```json
{
  "type": "stats",
  "state": "RUNNING",
  "cpuPercent": 12.3,
  "memoryBytes": 734003200,
  "uptimeMs": 3600000,
  "diskBytes": 157286400,
  "players": {
    "online": 3,
    "max": 20,
    "motd": "Hello",
    "version": "Paper 1.21.8"
  }
}
```

Клиент отправляет команды двумя способами:

- обычный текст: `say hello`;
- JSON: `{"type":"command","command":"say hello"}`.

Также поддерживается `{"type":"ping"}` → `{"type":"pong"}`.

Ограничения:

- если нет `CONSOLE_WRITE`, на команду придёт
  `{"type":"error","message":"Нет права отправлять команды"}`;
- команда валидируется так же, как в HTTP: не пустая, до 512 символов, без переводов строк;
- при ошибке отправки придёт `{"type":"error","message":"..."}`.

### 6.3. `GET /api/agent/ws` (Node Agent)

Служебный WebSocket-канал ServerPanel Node Agent. Он не использует сессию
пользователя: аутентификация выполняется по заголовкам WebSocket-рукопожатия:

| Заголовок | Значение |
| --- | --- |
| `X-Agent-Node` | UUID ноды |
| `X-Agent-Token` | токен ноды, выданный при создании или ротации (`spn_...`) |

Токен сверяется с сохранённым SHA-256 за постоянное время. При неверном UUID
или токене панель закрывает соединение кодом `1008` (`VIOLATED_POLICY`) с
причиной `Unauthorized`. Другие причины закрытия:

| Код | Причина | Когда |
| --- | --- | --- |
| `1008` | `Unauthorized` | Неизвестная нода, неверный/пустой токен |
| `4001` | `token rotated` | Токен ноды перевыпущен |
| `4001` | `node deleted` | Нода удалена из панели |
| `4001` | `replaced by new connection` | Подключился новый агент с тем же `nodeId` (старое соединение вытесняется) |
| `4002` | `unsupported protocol version` | В `hello` указан `protocolVersion != 1` |
| `1001` | `panel shutdown` | Панель завершает работу |

Формат сообщений — JSON-конверт:

```json
{ "type": "hello", "id": null, "payload": { } }
```

`id` используется для сопоставления команд и ответов; у `hello`, `heartbeat`,
`event`, `ping`/`pong` он может отсутствовать или быть `null`.

**Агент → панель:**

- `hello` — отправляется сразу после подключения:
  `nodeId`, `agentVersion`, `protocolVersion` (сейчас `1`), `ts`,
  `system` (характеристики хоста: `hostname`, `osName`, `osVersion`, `arch`,
  `cpuCores`, `memoryTotalBytes`, `diskTotalBytes`, `diskFreeBytes`,
  `uptimeSeconds`, `javaVersion`, `agentVersion`, `protocolVersion`, `dataDir`,
  `dockerAvailable`, `dockerVersion`, `supportedCores`, `supportedJava`),
  `capabilities` (массив имён возможностей) и `limits`
  (`maxUploadBytes`, `maxFileReadBytes`, `maxFileWriteBytes`, `maxLogLines`,
  `maxServers`). Панель сохраняет `lastSeenAt`, `agentVersion`,
  `protocolVersion`, `systemInfo` и `limits` (в частности, лимит загрузки
  файлов).
- `heartbeat` — периодически (`heartbeatSeconds`, по умолчанию 15 с):
  `ts` и `metrics` (CPU, RAM, swap, диск, сеть, load average, uptime; полный
  набор полей — в 8.9). Панель обновляет `lastSeenAt`, `metrics` и `metricsAt`.
- `event` — `{ "event": "server.state", "serverId": "<uuid>", "state": "RUNNING" | "STOPPED", "ts": ... }`.
  Панель обновляет `lastStartedAt`/`lastStoppedAt` только для сервера этой ноды.
- `result` — ответ на команду панели с тем же `id`: `{ "ok": true, "data": ... }`
  или `{ "ok": false, "error": { "code": "...", "message": "...", "details": {...} } }`.
- `pong` — ответ на прикладной `ping` панели (`{ "type": "pong", "id": ..., "payload": { "ts": ... } }`).
  Входящий `ping` агент также принимает и отвечает `pong`.

**Панель → агент:**

- `command` — `{ "command": "<имя>", ...параметры }` в `payload`; `id` команды
  случайный UUID строки. Таймаут ответа по умолчанию 60 с (создание,
  переустановка и жизненный цикл — до 300 с, удаление — 120 с, список серверов —
  8 с). Панель также отправляет прикладной `ping` каждые 20 с; агент отвечает
  `pong` и разрывает «мёртвое» соединение, если не получал данных дольше
  `max(45 с, heartbeatSeconds × 3)`, после чего переподключается с
  экспоненциальной задержкой (`reconnectMinSeconds`…`reconnectMaxSeconds`).

**Команды агента (фиксированный allowlist):**

| Команда | Назначение |
| --- | --- |
| `system.info` | Характеристики хоста и Docker |
| `servers.list`, `servers.get`, `servers.stats` | Список, состояние и статистика серверов |
| `servers.create`, `servers.update`, `servers.reinstall` | Создание, изменение и переустановка |
| `servers.start`, `servers.stop`, `servers.restart`, `servers.kill` | Управление питанием |
| `servers.delete` | Удаление сервера и его файлов на ноде |
| `servers.logs` | Последние строки логов контейнера |
| `servers.rcon` | Отправка консольной команды через RCON |
| `files.list`, `files.read`, `files.download` | Чтение файлов |
| `files.write`, `files.upload`, `files.mkdir`, `files.delete`, `files.rename` | Изменение файлов |
| `plugins.install` | Скачивание файла плагина/датапака на ноду |
| `agent.restart` | Корректный перезапуск службы агента (systemd) |
| `agent.update` | Запрос обновления агента до последнего релиза |

Загрузка файла через `files.upload` ограничена минимальным из трёх значений:
настройка панели `PANEL_MAX_UPLOAD_MB`, `limits.maxUploadBytes` из `hello`
агента и жёсткий предел WebSocket-передачи 8 МБ.

**Коды ошибок агента** (поле `error.code` в `result`): `validation`,
`not_found`, `conflict`, `port_conflict`, `server_running`, `eula_required`,
`not_installed`, `limit_exceeded`, `disk_limit`, `rcon_disabled`,
`rcon_auth_failed`, `rcon_error`, `rcon_timeout`, `rcon_unavailable`,
`path_forbidden`, `forbidden`, `file_too_large`, `binary_file`, `docker_unavailable`,
`docker_error`, `docker_pull_failed`, `install_failed`, `version_not_found`,
`unsupported_core`, `upstream`, `storage_error`, `io_error`, `config_error`,
`shutting_down`, `unknown_command`, `unknown_type`, `unsupported`, `internal`.
Панель отображает их в HTTP-ошибки так: `validation`, `file_too_large`,
`binary_file` → `400 validation`; `not_found` → `404 not_found`; `conflict`,
`port_conflict`, `server_running`, `eula_required`, `not_installed`,
`limit_exceeded`, `disk_limit`, `rcon_disabled`, `path_forbidden` →
`409 conflict`; `forbidden` → `403 forbidden`; остальные коды → `502 upstream`
с текстом `Агент: <message>`.

---

## 7. Ограничения и валидация

### 7.1. Пользователи и аутентификация

| Поле | Правило |
| --- | --- |
| `username` | 3–32 символа, `[A-Za-z0-9_.-]`, уникален без учёта регистра |
| `password` | 8–72 символа |
| `displayName` | 2–64 символа, пробелы схлопываются, управляющие символы запрещены |
| `role` | `ADMIN` / `USER`; неизвестное значение → `USER` |
| `newPassword` | 8–72 символа, не совпадает с текущим |

### 7.2. Серверы

| Поле | Правило |
| --- | --- |
| `name` | 2–40 символов |
| `version` | `[0-9A-Za-z._+-]{1,32}` |
| `memoryMinMb`, `memoryMaxMb` | 256–65536, min ≤ max |
| `port` | 1–65535 |
| `managementPort` | 1024–65535, не равен игровому |
| `managementSecret` | ровно 40 `[A-Za-z0-9]` |
| `motd` | ≤ 120 символов, без `\n` |
| `maxPlayers` | 1–1000 |
| `viewDistance`, `simulationDistance` | 3–32 |
| `jvmArgs`, `serverArgs` | ≤ 2000 символов, без `\n`/`\r` |
| `javaPath` | ≤ 512 символов, без `\n`/`\r` |
| `resourcePackUrl` | `http://`/`https://`, ≤ 760 символов |
| `command` | ≤ 512 символов, не пустая, без `\n`/`\r` |
| `player` | `[A-Za-z0-9_.-]{1,16}` |
| `reason` | ≤ 120 символов, без `\n`/`\r` |

Требуемая Java по версии Minecraft:

| Версия | Минимум Java | Рекомендуется |
| --- | --- | --- |
| 1.16 и старше | 8 | 8 |
| 1.17 | 16 | 17 |
| 1.18–1.20.4 | 17 | 17 |
| 1.20.5–1.21.x | 21 | 21 |
| 26.1+ | 25 | 25 |

Management API поддерживается начиная с Minecraft 1.21.9 и во всех версиях 26+.

### 7.3. Файлы

| Операция | Ограничение |
| --- | --- |
| Список | без ограничения количества |
| Чтение | 2 МБ; бинарные файлы запрещены |
| Запись | 5 МБ |
| Загрузка через API | ≤ `PANEL_MAX_UPLOAD_MB` (по умолчанию 512 МБ), потоково во временный файл |
| Имя файла/каталога | ≤ 120 символов, без `/`, `\`, NUL, не `.`/`..` |
| Редактируемые расширения | `txt`, `properties`, `yml`, `yaml`, `json`, `json5`, `toml`, `conf`, `cfg`, `ini`, `log`, `sh`, `bat`, `cmd`, `md`, `csv`, `xml`, `html`, `css`, `js`, `ts`, `mcmeta`, `mcfunction`, `snbt`, `lang`, `secret`, `env`, `gitignore`; плюс `eula.txt` |

### 7.4. Брендинг и ресурспаки

| Объект | Ограничение |
| --- | --- |
| Логотип | ≤ 2 МБ, PNG/JPEG/GIF/WebP |
| Аватар | ≤ 4 МБ, PNG/JPEG/GIF/WebP |
| Ресурспак | ZIP, ≤ 200 МБ |
| Один файл плагина/мода | ≤ 250 МБ |
| Зависимости | глубина ≤ 4 |

### 7.5. Прочее

- Аудит: `page ≥ 1`, `pageSize` 5–100.
- Поиск пользователей: до 100 результатов.
- Lookup пользователей: до 8 (максимум 20 при прямом вызове сервиса).
- Поиск плагинов: `limit` 1–40, `offset ≥ 0`.
- Логи: 10–2000 строк.

### 7.6. Ноды (Node Agent)

| Поле / объект | Правило |
| --- | --- |
| `name` ноды | 2–64 символа после `trim` и схлопывания пробелов; управляющие символы запрещены; уникально без учёта регистра |
| `description` ноды | до 255 символов; пустое значение сохраняется как `null`; управляющие символы кроме `\n` и `\t` запрещены |
| `domain` ноды | необязателен; нормализуется (lowercase, убираются схема, путь, порт и точка в конце); должен состоять из DNS-меток; IP-литерал сохраняется в `ip` |
| `ip` ноды | необязателен; только IPv4 или IPv6; пустое значение `null`; если домен и IP не заданы, адрес берётся из IP подключения агента (`lastIp`) |
| `redirectEnabled` ноды | включает TCP/UDP-переадресацию портов серверов ноды с домена панели; занятые порты попадают в `redirectError` |
| Токен ноды | `spn_` + 32 случайных символа; в панели хранится только SHA-256; показывается один раз |
| `nodeId` при создании сервера | UUID существующей подключённой ноды (`ONLINE`); иначе `404`/`502` |
| `DELETE /api/nodes/{id}` | запрещено (`409`), пока к ноде привязаны серверы |
| Удалённый сервер, ОЗУ | 256–1 048 576 МБ на стороне панели; агент дополнительно проверяет объём ОЗУ хоста (`validation`) |
| Удалённый сервер, CPU | 0.1–1024; по умолчанию из `defaultCpuLimit`/метрик ноды, иначе `1.0` |
| Удалённый сервер, `diskLimitMb` | `0` (без лимита) или 64–1 048 576 МБ |
| Удалённый сервер, `managementEnabled` | разрешён для Minecraft 1.21.9+; агент пишет `management-server-*` и публикует порт |
| Удалённый сервер, лимит серверов | `maxServers` агента (по умолчанию 100) → `409 limit_exceeded`; плюс лимит пользователя `PANEL_MAX_SERVERS_PER_USER` |
| Загрузка файлов на ноду | ≤ min(`PANEL_MAX_UPLOAD_MB`, `limits.maxUploadBytes`, 8 МБ) |
| Протокол агента | `protocolVersion = 1`; при несовпадении соединение закрывается кодом `4002` |

---

## 8. Справочник DTO

Ниже — TypeScript-подобные описания. `?` означает необязательное поле/`null`,
которое может отсутствовать в JSON.

### 8.1. Общие

```ts
interface HealthDto {
  status: string;
  version: string;
}

interface SimpleOk {
  ok: boolean; // всегда true
}

interface StateDto {
  state: "STOPPED" | "STARTING" | "RUNNING" | "STOPPING" | "UNKNOWN";
}

interface ApiError {
  error: string;
  message?: string;
}

interface PublicConfigDto {
  registrationEnabled: boolean;
  panelVersion: string;
  panelName: string;
  logoUrl?: string;
}

interface MeDto {
  user: UserDto;
  isAdmin: boolean;
  registrationEnabled: boolean;
  canCreateServer: boolean;
  canViewUsers: boolean;
  canViewAudit: boolean;
  canManageGlobalPermissions: boolean;
  canIssueGrants: boolean;
  canViewPanelSettings: boolean;
  canManagePanelSettings: boolean;
  canViewUpdates: boolean;
  canManageUpdates: boolean;
  panelVersion: string;
  panelName: string;
  logoUrl?: string;
  maintenanceMode: boolean;
}
```

### 8.2. Пользователи и права

```ts
interface UserDto {
  id: string;
  username: string;
  displayName?: string;
  role: "ADMIN" | "USER";
  permissions: string[];
  enabled: boolean;
  mustChangePassword: boolean;
  createdAt: number;
  lastLoginAt?: number;
  serverCount: number;
}

interface UserLookupDto {
  id: string;
  username: string;
  displayName?: string;
  role: "ADMIN" | "USER";
}

interface MemberDto {
  userId: string;
  username: string;
  displayName?: string;
  role: string;
  permissions: string[];
  isOwner: boolean;
  createdAt?: number;
}

interface GrantDto {
  targetId: string;
  targetName: string;
  targetRole: string;
  permissions: string[];
}

interface UserAccessDto {
  granted: GrantDto[];
  grantedBy: GrantDto[];
}

interface PermissionInfoDto {
  name: string;
  label: string;
  description: string;
  dangerous: boolean;
}

interface PresetDto {
  name: string;
  label: string;
  description: string;
  permissions: string[];
}

interface CatalogDto {
  global: PermissionInfoDto[];
  server: PermissionInfoDto[];
  userTarget: PermissionInfoDto[];
  serverPresets: PresetDto[];
  globalPresets: PresetDto[];
}

interface AuditEntryDto {
  id: number;
  actorId?: string;
  actorName: string;
  action: string;
  targetType?: string;
  targetId?: string;
  details?: string;
  ip?: string;
  createdAt: number;
}

interface AuditPageDto {
  items: AuditEntryDto[];
  total: number;
  page: number;
  pageSize: number;
}
```

### 8.3. Серверы

```ts
type ServerCore =
  "PAPER" | "PURPUR" | "SPIGOT" | "BUKKIT" | "PUFFERFISH" | "MOHIST" | "BANNER" |
  "MAGMA" | "YOUER" | "SILKARD" | "FABRIC" | "VANILLA";type InstallStatus = "PENDING" | "INSTALLING" | "READY" | "FAILED";
type ServerState = "STOPPED" | "STARTING" | "RUNNING" | "STOPPING" | "UNKNOWN";

interface CoreInfoDto {
  id: ServerCore;
  name: string;
  description: string;
  plugins: boolean;
  mods: boolean;
  datapacks: boolean;
  accent: string;
}

interface VersionOptionDto {
  id: string;
  label: string;
  stable: boolean;
  latest: boolean;
}

interface PlayersDto {
  online: number;
  max: number;
  motd?: string;
  version?: string;
  latencyMs?: number;
}

interface RuntimeStatsDto {
  state: string;
  cpuPercent: number;
  memoryBytes: number;
  memoryLimitBytes: number;
  uptimeMs: number;
  players?: PlayersDto;
  diskBytes: number;
  lastExitCode?: number;
  tps?: number;
  mspt?: number;
  networkRxBytes: number;
  networkTxBytes: number;
  blockReadBytes: number;
  blockWriteBytes: number;
  source: "process" | "docker";
  containerState?: string;
  restartCount?: number;
  sampledAt: number;
}

interface ServerSummaryDto {
  id: string;
  name: string;
  ownerId: string;
  ownerName: string;
  core: string;
  coreName: string;
  version: string;
  port: number;
  memoryMinMb: number;
  memoryMaxMb: number;
  motd: string;
  maxPlayers: number;
  autoStart: boolean;
  installStatus: string;
  installMessage?: string;
  state: string;
  createdAt: number;
  updatedAt: number;
  permissions: string[];
  cpuPercent: number;
  memoryBytes: number;
  diskBytes: number;
  uptimeMs: number;
  players?: PlayersDto;
  isOwner: boolean;
  avatarUrl?: string;
  tps?: number;
  mspt?: number;
  javaVersion?: number;
  requiredJavaMajor: number;
  sftpEnabled: boolean;
  runtime: string;
  containerStatus?: string;
  memoryLimitBytes: number;
  networkRxBytes: number;
  networkTxBytes: number;
  nodeId?: string | null;
  nodeName?: string | null;
  nodeStatus?: "ONLINE" | "OFFLINE" | "NEVER_CONNECTED" | null;
  nodeAddress?: string | null;
  nodeRedirect: boolean;
  remote: boolean;
}

interface ServerDetailDto {
  id: string;
  name: string;
  ownerId: string;
  ownerName: string;
  core: string;
  coreName: string;
  coreAccent: string;
  version: string;
  port: number;
  memoryMinMb: number;
  memoryMaxMb: number;
  javaPath?: string;
  javaVersion?: number;
  requiredJavaMajor: number;
  sftpEnabled: boolean;
  tpsMsptEnabled: boolean;
  jvmArgs: string;
  serverArgs: string;
  motd: string;
  maxPlayers: number;
  difficulty: string;
  gamemode: string;
  onlineMode: boolean;
  pvp: boolean;
  viewDistance: number;
  simulationDistance: number;
  autoStart: boolean;
  eulaAccepted: boolean;
  installStatus: string;
  installMessage?: string;
  createdAt: number;
  updatedAt: number;
  directory: string;
  permissions: string[];
  isOwner: boolean;
  state: string;
  stats?: RuntimeStatsDto;
  avatarUrl?: string;
  managementEnabled: boolean;
  managementPort?: number;
  managementSecret?: string; // только при SETTINGS_WRITE
  supportsManagement: boolean;
  resourcePackEnabled: boolean;
  resourcePackRequired: boolean;
  resourcePackUrl?: string;
  resourcePackSha1?: string;
  resourcePackFileName?: string;
  runtime: string;
  containerId?: string;
  migrationState?: string;
  migrationMessage?: string;
  nodeId?: string | null;
  nodeName?: string | null;
  nodeStatus?: "ONLINE" | "OFFLINE" | "NEVER_CONNECTED" | null;
  nodeAddress?: string | null;
  nodeRedirect: boolean;
  remote: boolean;
}

interface CreateServerRequest {
  name: string;
  core: string;
  version: string;
  description?: string;
  mainJar?: string;
  javaVersion?: number;
  memoryMinMb?: number;
  memoryMaxMb?: number;
  cpuLimit?: number;
  diskLimitMb?: number;
  port?: number;
  motd?: string;
  maxPlayers?: number;
  difficulty?: string;
  gamemode?: string;
  onlineMode?: boolean;
  pvp?: boolean;
  viewDistance?: number;
  simulationDistance?: number;
  autoStart?: boolean;
  eulaAccepted?: boolean;
  jvmArgs?: string;
  serverArgs?: string;
  managementEnabled?: boolean;
  managementPort?: number;
  managementSecret?: string;
  nodeId?: string | null;
}

interface UpdateServerRequest {
  name?: string;
  memoryMinMb?: number;
  memoryMaxMb?: number;
  port?: number;
  javaPath?: string;
  javaVersion?: number;
  sftpEnabled?: boolean;
  tpsMsptEnabled?: boolean;
  jvmArgs?: string;
  serverArgs?: string;
  motd?: string;
  maxPlayers?: number;
  difficulty?: string;
  gamemode?: string;
  onlineMode?: boolean;
  pvp?: boolean;
  viewDistance?: number;
  simulationDistance?: number;
  autoStart?: boolean;
  managementEnabled?: boolean;
  managementPort?: number;
  managementSecret?: string;
  resourcePackEnabled?: boolean;
  resourcePackRequired?: boolean;
  resourcePackUrl?: string;
}

interface ServerLogDto {
  lines: ConsoleLineDto[];
  state: string;
}

interface ConsoleLineDto {
  seq: number;
  line: string;
}
```

### 8.4. Файлы

```ts
interface FileEntryDto {
  name: string;
  path: string;
  directory: boolean;
  size: number;
  modified: number;
  editable: boolean;
}

interface FileListDto {
  path: string;
  parent?: string;
  entries: FileEntryDto[];
}

interface FileContentDto {
  path: string;
  content: string;
  size: number;
  truncated: boolean;
}

interface FileWriteRequest {
  path: string;
  content: string;
}

interface MkdirRequest {
  path: string;
  name: string;
}

interface RenameRequest {
  path: string;
  newName: string;
}

interface DeleteFileRequest {
  path: string;
}
```

### 8.5. Плагины

```ts
interface PluginHitDto {
  projectId: string;
  slug: string;
  title: string;
  description: string;
  author: string;
  iconUrl?: string;
  downloads: number;
  categories: string[];
  projectType: string;
}

interface PluginSearchDto {
  hits: PluginHitDto[];
  totalHits: number;
  offset: number;
  limit: number;
  kind: string;
  loader: string;
}

interface PluginVersionDto {
  id: string;
  name: string;
  versionNumber: string;
  gameVersions: string[];
  loaders: string[];
  downloads: number;
  fileName: string;
  downloadUrl: string;
  datePublished?: string;
}

interface ProjectDto {
  id: string;
  slug: string;
  title: string;
  description: string;
  iconUrl?: string;
  author: string;
  downloads: number;
  versions: PluginVersionDto[];
}

interface InstallPluginRequest {
  projectId: string;
  versionId?: string;
  withDependencies?: boolean;
}

interface InstalledPluginDto {
  fileName: string;
  size: number;
  modified: number;
}

interface InstalledPluginsDto {
  directory: string;
  items: InstalledPluginDto[];
  supported: boolean;
}

interface DownloadResultDto {
  fileName: string;
  path: string;
  dependenciesInstalled: number;
}
```

> Примечание: поле `withDependencies` присутствует в DTO, но текущая реализация
> всегда устанавливает обязательные зависимости. Передавайте `true` для совместимости.

### 8.6. Игроки

```ts
interface PlayerEntryDto {
  name: string;
  uuid?: string;
  online: boolean;
  whitelisted: boolean;
  banned: boolean;
  op: boolean;
  banReason?: string;
}

interface OnlinePlayersDto {
  online: number;
  max: number;
  names: string[];
  source: string; // "query" | "offline"
  whitelist: string[];
  players: PlayerEntryDto[];
  banned: string[];
  operators: string[];
}

interface PlayerActionRequest {
  action: string;
  player: string;
  reason?: string;
}

interface PlayerActionResultDto {
  ok: boolean;
  output?: string;
  players?: OnlinePlayersDto;
}
```

### 8.7. Резервные копии, ресурспаки, SFTP

```ts
interface BackupDto {
  id: string;
  name: string;
  fileName: string;
  size: number;
  note?: string;
  createdBy?: string;
  createdAt: number;
}

interface CreateBackupRequest {
  name?: string;
  note?: string;
}

interface ResourcePackDto {
  enabled: boolean;
  required: boolean;
  url?: string;
  sha1?: string;
  fileName?: string;
}

interface SftpInfoDto {
  enabled: boolean;
  host: string;
  port: number;
  username: string;
  writable: boolean;
  note?: string;
  serverEnabled: boolean;
  serverAvailable: boolean;
  canToggle: boolean;
  mode: "BUILTIN" | "SFTPGO";
}

interface SftpToggleRequest {
  enabled: boolean;
}
```

### 8.8. Система и настройки

```ts
interface JavaRuntimeDto {
  path: string;
  version: string;
  major: number;
  vendor: string;
  recommended: boolean;
}

interface PanelSettingsDto {
  panelName: string;
  logoUrl?: string;
  autoOpenPorts: boolean;
  publicUrl?: string;
  sftpEnabled: boolean;
  sftpMode: "SFTPGO" | "BUILTIN";
  sftpPort: number;
  portTool?: string;
  allowRegistration: boolean;
  maintenanceMode: boolean;
  defaultNewUserPermissions: string[];
  disabledUserPermissions: string[];
}

interface UpdatePanelSettingsRequest {
  panelName?: string;
  autoOpenPorts?: boolean;
  publicUrl?: string;
  allowRegistration?: boolean;
  maintenanceMode?: boolean;
  defaultNewUserPermissions?: string[];
  disabledUserPermissions?: string[];
}

interface SystemInfoDto {
  version: string;
  os: string;
  arch: string;
  javaVersion: string;
  javaVendor: string;
  javaCommand: string;
  javaAvailable: boolean;
  javaOutput?: string;
  processors: number;
  totalMemory: number;
  freeMemory: number;
  dataDir: string;
  databaseSize: number;
  diskFree: number;
  diskTotal: number;
  uptimeMs: number;
  serverCount: number;
  runningServers: number;
  userCount: number;
  defaultAdminPassword: boolean;
  javaRuntimes: JavaRuntimeDto[];
  panelSettings?: PanelSettingsDto;
  supportsLinuxFirewall: boolean;
}

interface CaddyStatusDto {
  installed: boolean;
  version?: string;
  running: boolean;
  enabled: boolean;
  configured: boolean;
  domain?: string;
  https: boolean;
  email?: string;
  caddyfile: string;
  panelPort: number;
  frontendPort: number;
  apiDomain?: string;
  message?: string;
}

interface CaddyConfigureRequest {
  enabled?: boolean; // по умолчанию true
  domain: string;    // обязателен всегда
  https?: boolean;   // по умолчанию true
  email?: string;
  apiDomain?: string;
  apply?: boolean;   // по умолчанию true
}

interface DockerStatusDto {
  enabled: boolean;
  available: boolean;
  host: string;
  version?: string;
  apiVersion?: string;
  containers: number;
  error?: string;
  mode: "PROCESS" | "DOCKER" | "AUTO";
  imageTemplate: string;
  cpus: number;
  pidsLimit: number;
  readOnlyRootFs: boolean;
  uid?: number;
  gid?: number;
  state: "AVAILABLE" | "DISABLED" | "NOT_INSTALLED" | "DAEMON_STOPPED" | "PERMISSION_DENIED" | "UNREACHABLE";
  message?: string;
  hint?: string;
  platform: string;
  cliInstalled: boolean;
  installOffered: boolean;
  imageTemplateValid: boolean;
  imageTemplateError?: string;
  resolvedImages: Record<string, string>;
}

interface DockerContainerDto {
  id: string;
  name: string;
  serverId?: string;
  image: string;
  running: boolean;
  status: string;
  exitCode?: number;
  startedAt?: number;
}

interface DockerMountDto {
  type: string;
  source?: string;
  destination: string;
  readOnly: boolean;
}

interface DockerMountCheckDto {
  ok: boolean;
  expectedSource: string;
  expectedTarget: string;
  mounts: DockerMountDto[];
  problems: string[];
}

interface DockerServerInspectDto {
  container?: DockerContainerDto;
  mountCheck?: DockerMountCheckDto;
}

interface DockerImageDto {
  javaMajor: number;
  tag: string;
  image: string;
  valid: boolean;
  problems: string[];
  present?: boolean;
}

interface SftpGoStatusDto {
  mode: "BUILTIN" | "SFTPGO";
  builtinRunning: boolean;
  sftpgoAvailable: boolean;
  url?: string;
  host?: string;
  port: number;
  managedUsers: number;
  lastError?: string;
}

interface SftpGoSyncDto {
  created: number;
  updated: number;
  deleted: number;
  skipped: number;
  errors: string[];
}

interface MigrationRunRequest {
  serverIds: string[];
  createBackup: boolean;
  startAfterMigration: boolean;
  force: boolean;
}

interface MigrationEntryDto {
  serverId: string;
  serverName: string;
  status: string;
  message?: string;
  backupFile?: string;
  containerId?: string;
  updatedAt: number;
}

interface MigrationRunDto {
  id: string;
  startedAt: number;
  finishedAt?: number;
  status: string;
  createdBy?: string;
  summary?: string;
  entries: MigrationEntryDto[];
}

interface MigrationStatusDto {
  dockerAvailable: boolean;
  totalServers: number;
  dockerServers: number;
  processServers: number;
  lastRun?: MigrationRunDto;
}
```

### 8.9. Ноды (Node Agent)

```ts
type NodeStatus = "ONLINE" | "OFFLINE" | "NEVER_CONNECTED";

interface NodeSystemInfoDto {
  hostname: string;
  osName: string;
  osVersion: string;
  arch: string;
  cpuCores: number;
  memoryTotalBytes: number;
  diskTotalBytes: number;
  diskFreeBytes: number;
  uptimeSeconds: number;
  javaVersion: string;
  agentVersion: string;
  protocolVersion: number;
  dataDir: string;
  dockerAvailable: boolean;
  dockerVersion?: string | null;
  supportedCores: string[];
  supportedJava: number[];
}

interface NodeMetricsDto {
  ts: number;
  cpuPercent?: number | null;
  cpuCores: number;
  load1: number;
  load5: number;
  load15: number;
  memoryTotalBytes: number;
  memoryUsedBytes: number;
  memoryAvailableBytes: number;
  swapTotalBytes: number;
  swapUsedBytes: number;
  diskTotalBytes: number;
  diskUsedBytes: number;
  diskFreeBytes: number;
  networkRxBytes: number;
  networkTxBytes: number;
  networkRxRateBps: number;
  networkTxRateBps: number;
  uptimeSeconds: number;
}

interface NodeDto {
  id: string;
  name: string;
  description?: string | null;
  domain?: string | null;
  ip?: string | null;
  lastIp?: string | null;
  address?: string | null;
  redirectEnabled: boolean;
  defaultMemoryMb: number;
  defaultCpuLimit: number;
  redirectActive: boolean;
  redirectPorts: number[];
  redirectError?: string | null;
  status: NodeStatus;
  connected: boolean;
  createdAt: number;
  updatedAt: number;
  lastSeenAt?: number | null;
  agentVersion?: string | null;
  protocolVersion?: number | null;
  /** Последняя версия агента, известная панели (последний релиз GitHub). */
  latestAgentVersion?: string | null;
  /** true — доступно обновление; false — установлена последняя версия; null — неизвестно. */
  agentUpdateAvailable?: boolean | null;
  systemInfo?: NodeSystemInfoDto | null;
  metrics?: NodeMetricsDto | null;
  metricsAt?: number | null;
  serverCount: number;
}

interface CreateNodeRequest {
  name: string;
  description?: string | null;
  domain?: string | null;
  ip?: string | null;
  redirectEnabled?: boolean;
  /** ОЗУ по умолчанию для новых серверов, МБ; 0 — из метрик ноды. */
  defaultMemoryMb?: number;
  /** CPU по умолчанию; 0 — из числа ядер ноды. */
  defaultCpuLimit?: number;
}

interface UpdateNodeRequest {
  name?: string | null;
  description?: string | null;
  domain?: string | null;
  ip?: string | null;
  redirectEnabled?: boolean | null;
  defaultMemoryMb?: number | null;
  defaultCpuLimit?: number | null;
}

interface NodeCreatedDto {
  node: NodeDto;
  token: string;
  tokenOnce: boolean; // всегда true
}

interface NodeTokenDto {
  nodeId: string;
  node: NodeDto;
  token: string;
  tokenOnce: boolean; // всегда true
}

interface NodeAgentUpdateResultDto {
  nodeId: string;
  name: string;
  ok: boolean;
  skipped: boolean;
  message: string;
}

interface NodesAgentUpdateDto {
  targetVersion?: string | null;
  total: number;
  updated: number;
  failed: number;
  skipped: number;
  results: NodeAgentUpdateResultDto[];
}

// Сообщения WebSocket /api/agent/ws
interface AgentEnvelope {
  type: string;
  id?: string | null;
  payload?: Record<string, unknown> | null;
}

interface AgentHelloPayload {
  nodeId: string;
  agentVersion: string;
  protocolVersion: number; // 1
  ts: number;
  system: NodeSystemInfoDto;
  capabilities: string[];
  limits: {
    maxUploadBytes: number;
    maxFileReadBytes: number;
    maxFileWriteBytes: number;
    maxLogLines: number;
    maxServers: number;
  };
}

interface AgentResultPayload {
  ok: boolean;
  data?: unknown;
  error?: {
    code: string;
    message: string;
    details?: Record<string, string>;
  };
}
```

---

## 9. Конфигурация, влияющая на API

Переменные окружения (или значения `application.yaml`):

| Переменная | По умолчанию | Влияние |
| --- | --- | --- |
| `PORT` | `8080` | Порт HTTP-сервера. |
| `PANEL_HOST` | `0.0.0.0` | Адрес прослушивания. |
| `PANEL_DATA_DIR` | `./data` | Каталог данных, БД, брендинга, бэкапов, Caddyfile. |
| `PANEL_SERVERS_DIR` | `<data>/servers` | Каталоги серверов. |
| `PANEL_ADMIN_USERNAME` | `admin` | Логин первого администратора. |
| `PANEL_ADMIN_PASSWORD` | `admin` | Пароль первого администратора. |
| `PANEL_SESSION_DAYS` | `14` | Срок сессии, 1–365 дней. |
| `PANEL_JAVA` | `java` | Команда Java по умолчанию. |
| `PANEL_SECURE_COOKIES` | `false` | Флаг `Secure` у cookie; обязателен при `SameSite=None`. |
| `PANEL_COOKIE_SAMESITE` | `Lax` | `Lax`, `Strict` или `None` для cookie сессии. |
| `PANEL_MAX_UPLOAD_MB` | `512` | Максимальный размер одного файла сервера, 1–4096 МБ. |
| `PANEL_ALLOW_REGISTRATION` | `true` | Доступность `POST /api/auth/register`. |
| `PANEL_NEW_USER_PERMISSIONS` | — | Глобальные права новых пользователей. По умолчанию пусто. |
| `PANEL_MAX_SERVERS_PER_USER` | `10` | Лимит серверов для не-администраторов, 1–100. |
| `PANEL_USER_AGENT` | `ServerPanel/1.0 ...` | User-Agent для внешних запросов. |
| `PANEL_SFTP_ENABLED` | `true` | Глобальное включение SFTP. |
| `PANEL_SFTP_PORT` | `2222` | Порт встроенного SFTP (резервный режим), 1–65535. |
| `PANEL_PUBLIC_URL` | — | Публичный адрес для ссылок на ресурспаки и SFTP-host. |
| `PANEL_FRONTEND_PORT` | `5173` | Порт интерфейса, на который Caddy проксирует запросы. |
| `PANEL_FRONTEND_SCRIPT` | `dev` | npm-скрипт интерфейса; используется в комментарии Caddyfile. |
| `PANEL_CADDY` | `caddy` | Команда/путь к Caddy. |
| `PANEL_RUNTIME_MODE` | `auto` | `auto` или `docker`; устаревшее `process` читается как `docker`, локальный запуск Minecraft отсутствует. |
| `PANEL_DOCKER_HOST` | платформа | Docker Engine: Unix-сокет или TCP loopback. |
| `PANEL_DOCKER_IMAGE_TEMPLATE` | `eclipse-temurin:{java}` | Шаблон образа; `{java}` — полный тег (`21-jre`), `{javaMajor}` — только версия (`21`). |
| `PANEL_DOCKER_CPUS` | `2.0` | Лимит CPU на контейнер. |
| `PANEL_DOCKER_PIDS_LIMIT` | `512` | Лимит процессов в контейнере. |
| `PANEL_DOCKER_READONLY_ROOTFS` | `true` | Read-only rootfs. |
| `PANEL_DOCKER_UID` / `PANEL_DOCKER_GID` | `-1` | UID/GID внутри контейнера. |
| `PANEL_DOCKER_ALLOW_REMOTE` | `false` | Разрешить Docker TCP не на loopback. |
| `PANEL_SFTP_MODE` | `sftpgo` | `sftpgo` (по умолчанию) или `builtin`. |
| `PANEL_SFTPGO_URL` | `http://127.0.0.1:8081` | REST API SFTPGo. |
| `PANEL_SFTPGO_ADMIN_USER` | `admin` | Администратор SFTPGo. |
| `PANEL_SFTPGO_ADMIN_PASSWORD` | — | Пароль администратора SFTPGo. |
| `PANEL_SFTPGO_PORT` | `2022` | Порт SFTP, показываемый клиентам. |
| `PANEL_SFTPGO_PUBLIC_HOST` | — | Внешний host SFTP. |
| `PANEL_SFTPGO_HOME_BASE` | `<serversDir>` | Каталог серверов в представлении SFTPGo. |
| `PANEL_SFTPGO_SYNC_ON_STARTUP` | `true` | Синхронизация учётных записей при старте. |
| `PANEL_CORS_ORIGINS` | — | Разрешённые origin frontend через запятую (`https://app.example.com`). |

Настройки `panelName`, `publicUrl`, `autoOpenPorts`, `caddy*` также хранятся в БД
и меняются через API; значение из БД имеет приоритет над `PANEL_PUBLIC_URL`.

---

## 10. Рекомендации по реализации фронтенда

1. **Origin.** Backend не раздаёт HTML/CSS/JS. SPA размещается отдельно и обращается
   к API либо с того же хоста через reverse proxy (`/api`, `/avatars`, `/branding`,
   `/resourcepacks` → backend), либо с другого origin. Во втором случае перечислите
   origin frontend в `PANEL_CORS_ORIGINS`, включите `PANEL_COOKIE_SAMESITE=None`
   и `PANEL_SECURE_COOKIES=true` (нужен HTTPS). Запросы выполняйте с
   `credentials: "include"`.
2. **Cookie или Bearer.** Для браузера проще cookie: используйте `credentials: "include"`
   (fetch) или `withCredentials` (axios). Для не-браузерных клиентов — `Authorization: Bearer`.
3. **Старт приложения.** Вызовите `GET /api/auth/me`.
   - `401` → экран входа;
   - `user.mustChangePassword=true` → экран обязательной смены пароля;
   - иначе — основной интерфейс.
4. **Обработка ошибок.** Всегда проверяйте `error`:
   - `401` → сбросить состояние и показать вход;
   - `password_change_required` → экран смены пароля;
   - `not_found` на сервере/пользователе может означать отсутствие прав, а не удаление.
5. **Живые данные.** Для дашборда и страницы сервера используйте `/api/live`,
   для консоли — `/api/servers/{id}/console`. HTTP-эндпоинты `/stats` и `/logs`
   остаются как fallback и для первоначальной загрузки.
6. **WebSocket-токен.** Если cookie недоступна (например, нестандартный клиент),
   передавайте `?token=<session-token>`. Не логируйте токен.
7. **Скачивание файлов.** Навигация браузера на `/files/download` отправит cookie
   автоматически. Если используете Bearer, скачивайте через `fetch` и создавайте
   `Blob`/`URL.createObjectURL`.
8. **DELETE с телом.** Удаление файлов и плагинов требует JSON-тела в `DELETE`.
   Убедитесь, что HTTP-клиент его отправляет.
9. **Multipart.** Для загрузки файла используйте поле `file` (имя поля не проверяется),
   а каталог передавайте query-параметром `path`. Для логотипа/аватара/ресурспака —
   один file-part.
10. **Установка сервера асинхронна.** После `POST /api/servers` и `POST /reinstall`
    опрашивайте `GET /api/servers/{id}` или `/api/live` до `installStatus=READY|FAILED`.
    `installMessage` содержит человекочитаемый прогресс/ошибку.
11. **Смена пароля.** Используйте `PATCH /api/auth/password` с `currentPassword`
    и `newPassword`. После успеха обновите `me` и перейдите в интерфейс.
12. **Права в UI.** Скрывайте действия по `permissions` сервера и флагам `MeDto`;
    сервер всё равно проверит права и вернёт `403`/`404`.
13. **TPS/MSPT.** По умолчанию выключены. Если `tpsMsptEnabled=false`, поля `tps`/`mspt`
    в ответах отсутствуют. Предупредите пользователя, что для сбора нужен
    `ServerPanelAgent` (устанавливается автоматически для ядер с плагинами).
14. **SFTP.** Показывайте `note`, если доступ выключен. Логин формируйте как
    `username.<serverId.slice(0,12)>`; кнопку включения показывайте только при `canToggle`.

### 10.1. Минимальный пример на JavaScript

```js
const base = ''; // '' — тот же origin, либо 'https://api.example.com' при CORS

async function api(path, options = {}) {
  const isForm = options.body instanceof FormData;
  const headers = isForm
    ? (options.headers || {})
    : { 'Content-Type': 'application/json', ...(options.headers || {}) };
  const response = await fetch(base + path, {
    credentials: 'include',
    ...options,
    headers,
  });
  if (!response.ok) {
    const error = await response.json().catch(() => ({ error: 'internal' }));
    throw Object.assign(new Error(error.message || error.error), error);
  }
  return response.status === 204 ? null : response.json();
}

// Вход
const me = await api('/api/auth/login', {
  method: 'POST',
  body: JSON.stringify({ username: 'admin', password: 'admin' }),
});

if (me.user.mustChangePassword) {
  await api('/api/auth/password', {
    method: 'PATCH',
    body: JSON.stringify({ currentPassword: 'admin', newPassword: 'new-secret' }),
  });
}

// Создание сервера
const server = await api('/api/servers', {
  method: 'POST',
  body: JSON.stringify({
    name: 'Test',
    core: 'PAPER',
    version: '1.21.8',
    memoryMinMb: 512,
    memoryMaxMb: 2048,
    eulaAccepted: true,
  }),
});

// Живой канал дашборда
const wsBase = base ? base.replace(/^http/, 'ws') : `${location.protocol === 'https:' ? 'wss' : 'ws'}://${location.host}`;
const live = new WebSocket(`${wsBase}/api/live`);
live.onmessage = (event) => {
  const message = JSON.parse(event.data);
  if (message.type === 'dashboard') renderServers(message.servers);
};

// Консоль сервера
const consoleSocket = new WebSocket(
  `ws://${location.host}/api/servers/${server.id}/console`,
);
consoleSocket.onmessage = (event) => {
  const message = JSON.parse(event.data);
  if (message.type === 'log') appendLine(message.line);
};
consoleSocket.onopen = () => {
  consoleSocket.send(JSON.stringify({ type: 'command', command: 'list' }));
};
```

При использовании HTTPS используйте `wss://`. Для Bearer-аутентификации добавьте
заголовок `Authorization` в `api()`; для WebSocket передайте `?token=<token>`.

