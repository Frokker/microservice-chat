# Целевая архитектура microservice-chat

Документ описывает **целевую** архитектуру системы чата. Это план развития проекта;
в текущем коде реализован только учебный шаблон `note` (см.
[`current-state.md`](./current-state.md)).

Система состоит из трёх компонентов:

1. **Auth Service** — сервис пользователей, аутентификации и авторизации.
2. **Chat Service** — сервис чата.
3. **Chat client** — CLI-приложение конечного пользователя.

Все три общаются по gRPC.

---

## Общая схема

```mermaid
flowchart TB
    subgraph Client["Chat client (CLI)"]
        CLI["CLI Commands\nlogin / create chat / connect"]
        GRPC["grpc calls"]
        CRON["Cron\n(перевыпуск токенов)"]
        CINT["auth interceptor\n(client-side)\nподкладывает access токен"]
        CLI --> GRPC
        CRON --> GRPC
        GRPC --> CINT
    end

    subgraph Auth["Auth Service (gRPC)"]
        AUTHAPI["Auth API\nLogin / GetAccessToken / GetRefreshToken"]
        USERAPI["User API\nCreate / Get / GetList / Update / Delete"]
        ACCESSAPI["Access API\nCheck"]
    end

    subgraph Chat["Chat Service (gRPC)"]
        SINT["auth interceptor\n(server-side)"]
        CHATAPI["Chat API\nCreateChat / ConnectChat / SendMessage"]
        SINT --> CHATAPI
    end

    CINT -- "Login\n(аутентификация)" --> AUTHAPI
    CINT -- "GetAccessToken\n(перевыпуск access)" --> AUTHAPI
    CINT -- "GetRefreshToken\n(перевыпуск refresh)" --> AUTHAPI

    CINT -- "CreateChat / ConnectChat / SendMessage\n(+ access токен)" --> SINT
    SINT -- "Check\n(проверка токена и доступа)" --> ACCESSAPI
```

ASCII-вариант той же схемы:

```
 +-----------------------------------------------------+
 |                  Chat client (CLI)                  |
 |                                                     |
 |  CLI Commands         Cron (перевыпуск токенов)     |
 |  login/create/connect        |                      |
 |        \                     /                       |
 |         \                   /                        |
 |          v                 v                         |
 |              grpc calls                              |
 |                  |                                   |
 |          auth interceptor (client-side)             |
 |          подкладывает access токен                   |
 +------------------|----------------------------------+
          |         |                       |
   Login  | GetAccessToken /        CreateChat /
 (аутент) | GetRefreshToken         ConnectChat /
          |  (перевыпуск)           SendMessage
          v         v                       v
 +-------------------------+       +-------------------------+
 |     Auth Service        |       |      Chat Service       |
 |                         |       |                         |
 |  Auth API               |       |  auth interceptor       |
 |   Login                 |       |   (server-side)         |
 |   GetAccessToken        |       |        |                |
 |   GetRefreshToken       |       |        v                |
 |                         |       |  Chat API               |
 |  User API               |       |   CreateChat            |
 |   Create/Get/GetList/   |       |   ConnectChat           |
 |   Update/Delete         |       |   SendMessage           |
 |                         |       |                         |
 |  Access API   <---------+-------+--- Check                |
 |   Check                 | (проверка access токена и       |
 |                         |  доступа к ручке у пользователя)|
 +-------------------------+       +-------------------------+
```

---

## 1. Auth Service

gRPC-сервис, отвечающий за пользователей, аутентификацию и авторизацию.
Логически разделён на три API.

### User API — CRUD над пользователями

| RPC | Назначение |
|-----|------------|
| `Create`  | Создание пользователя |
| `Get`     | Получение пользователя по идентификатору |
| `GetList` | Получение списка пользователей (с пагинацией) |
| `Update`  | Обновление пользователя |
| `Delete`  | Удаление пользователя |

### Auth API — аутентификация и токены

| RPC | Назначение |
|-----|------------|
| `Login`           | Аутентификация пользователя; в ответ выдаётся refresh токен |
| `GetAccessToken`  | Перевыпуск access токена (по действующему refresh токену) |
| `GetRefreshToken` | Перевыпуск refresh токена |

### Access API — проверки авторизации

| RPC | Назначение |
|-----|------------|
| `Check` | Проверка access токена и доступа к конкретной ручке у пользователя. Вызывается другими сервисами (например, Chat Service), а не напрямую пользователем |

---

## 2. Chat Service

gRPC-сервис чата. Содержит **Chat API** и серверный **auth interceptor**.

### Chat API

| RPC | Назначение |
|-----|------------|
| `CreateChat`  | Создание нового чата |
| `ConnectChat` | Подключение к существующему чату (streaming) |
| `SendMessage` | Отправка сообщений в чат |

### Серверный auth interceptor

Каждый вызов Chat Service проходит через **auth interceptor**, который перед тем, как
запрос дойдёт до Chat API, обращается к Access API (`Check`) сервиса Auth и проверяет,
что:

1. access токен валиден;
2. у пользователя есть доступ к запрашиваемой ручке.

Только при успешной проверке запрос передаётся в Chat API.

---

## 3. Chat client (CLI)

Приложение, которое запускает конечный пользователь.

### Компоненты

- **CLI Commands** — пользовательские команды: `login`, `create chat`, `connect`.
- **grpc calls** — gRPC-вызовы к Auth Service (`Login`, `GetAccessToken`) и к Chat
  Service (`CreateChat`, `ConnectChat`, `SendMessage`).
- **Cron** — фоновая задача, периодически перевыпускающая access/refresh токены.
- **auth interceptor (client-side)** — подкладывает access токен в исходящие запросы.

---

## Поток токенов (access / refresh)

```mermaid
sequenceDiagram
    actor User
    participant CLI as Chat client
    participant Cron as Cron (client)
    participant Auth as Auth Service (Auth API)

    User->>CLI: login (логин/пароль)
    CLI->>Auth: Login
    Auth-->>CLI: refresh токен

    Note over Cron,Auth: фоновая ротация токенов
    Cron->>Auth: GetAccessToken (по refresh токену)
    Auth-->>Cron: access токен
    Cron->>Auth: GetRefreshToken
    Auth-->>Cron: новый refresh токен
```

Логика жизненного цикла токенов:

1. **Аутентификация.** Клиент вызывает `Login` → получает refresh токен.
2. **Перевыпуск access токена.** Клиент (через `Cron`) вызывает `GetAccessToken`,
   получает короткоживущий access токен. Этот токен затем подкладывается клиентским
   auth interceptor в каждый запрос.
3. **Перевыпуск refresh токена.** Клиент (через `Cron`) вызывает `GetRefreshToken`
   для ротации долгоживущего refresh токена.

Идея разделения: access токен короткоживущий и используется для каждого запроса,
refresh токен долгоживущий и нужен только для перевыпуска access токена.

---

## Поток авторизации (Access API Check)

```mermaid
sequenceDiagram
    actor User
    participant CLI as Chat client
    participant CINT as auth interceptor (client)
    participant SINT as auth interceptor (Chat, server)
    participant Access as Auth Service (Access API)
    participant Chat as Chat API

    User->>CLI: create chat / connect / send message
    CLI->>CINT: вызов Chat Service
    CINT->>SINT: gRPC-запрос + access токен (в metadata)
    SINT->>Access: Check (access токен + имя ручки)
    Access-->>SINT: разрешено / запрещено
    alt доступ разрешён
        SINT->>Chat: передать запрос в Chat API
        Chat-->>CLI: результат
    else доступ запрещён
        SINT-->>CLI: ошибка авторизации
    end
```

Шаги:

1. Пользователь вызывает команду CLI (`create chat`, `connect`, отправка сообщения).
2. Клиентский auth interceptor подкладывает access токен в metadata gRPC-запроса.
3. Серверный auth interceptor Chat Service перехватывает запрос и вызывает Access API
   `Check`, передавая access токен и идентификатор ручки.
4. Access API проверяет валидность токена и наличие доступа у пользователя.
5. Если доступ разрешён — запрос передаётся в Chat API; иначе возвращается ошибка
   авторизации.

---

## Межсервисное взаимодействие

| Источник | Назначение | Вызов | Когда |
|----------|------------|-------|-------|
| Chat client | Auth Service / Auth API | `Login` | Аутентификация пользователя |
| Chat client (Cron) | Auth Service / Auth API | `GetAccessToken` | Перевыпуск access токена |
| Chat client (Cron) | Auth Service / Auth API | `GetRefreshToken` | Перевыпуск refresh токена |
| Chat client | Chat Service / Chat API | `CreateChat` | Создание чата |
| Chat client | Chat Service / Chat API | `ConnectChat` | Подключение к чату (streaming) |
| Chat client | Chat Service / Chat API | `SendMessage` | Отправка сообщения |
| Chat Service (auth interceptor) | Auth Service / Access API | `Check` | Авторизация каждого входящего запроса Chat Service |

Ключевые архитектурные принципы:

- **Auth Service — единая точка истины** по пользователям, токенам и правам доступа.
- **Chat Service не доверяет клиенту напрямую**: авторизация делегируется Auth Service
  через серверный interceptor (паттерн "вынесенная авторизация").
- **Interceptor-паттерн на обеих сторонах**: клиент добавляет токен, сервер проверяет
  токен. Это снимает с бизнес-логики (Chat API) задачу аутентификации/авторизации.
- **Ротация токенов фоном (Cron)**: пользователь не замечает истечения access токена,
  пока действителен refresh токен.
