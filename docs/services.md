# Сервисы microservice-chat

Документ описывает целевые сервисы по отдельности: ответственность, proto-контракты,
порты, зависимости. В конце — предлагаемая структура каталогов монорепозитория.

> Все proto-контракты ниже — **предложение** (proposed). В текущем коде их ещё нет,
> есть только шаблон `note` (см. [`current-state.md`](./current-state.md)). Поля и
> сигнатуры приведены как разумная отправная точка и будут уточняться при реализации.

---

## Auth Service

### Ответственность

- Хранение и управление пользователями (CRUD).
- Аутентификация пользователей (логин/пароль → токены).
- Выпуск и ротация access/refresh токенов.
- Авторизация: проверка access токена и прав доступа к конкретной ручке.

### Зависимости

- Хранилище пользователей (например, PostgreSQL) — *proposed*.
- Хранилище/секрет для подписи токенов (JWT secret или пара ключей) — *proposed*.
- Библиотека gRPC.

### Порт

- gRPC: **`:50051`** — *proposed* (тот же порт, что использует текущий шаблон;
  при поднятии нескольких сервисов одновременно потребуется развести порты,
  например Auth — `:50051`, Chat — `:50052`).

### Предлагаемый proto-контракт

Рекомендуется разнести API по трём proto-пакетам (или трём сервисам внутри одного
пакета): `user_v1`, `auth_v1`, `access_v1`.

```protobuf
// user_v1 — CRUD над пользователями
service UserV1 {
  rpc Create  (CreateRequest)  returns (CreateResponse);
  rpc Get     (GetRequest)     returns (GetResponse);
  rpc GetList (GetListRequest) returns (GetListResponse);
  rpc Update  (UpdateRequest)  returns (google.protobuf.Empty);
  rpc Delete  (DeleteRequest)  returns (google.protobuf.Empty);
}

message UserInfo {
  string name  = 1;
  string email = 2;
  string role  = 3; // например: USER / ADMIN
}

message User {
  int64  id   = 1;
  UserInfo info = 2;
  google.protobuf.Timestamp created_at = 3;
  google.protobuf.Timestamp updated_at = 4;
}
```

```protobuf
// auth_v1 — аутентификация и токены
service AuthV1 {
  rpc Login           (LoginRequest)           returns (LoginResponse);
  rpc GetAccessToken  (GetAccessTokenRequest)  returns (GetAccessTokenResponse);
  rpc GetRefreshToken (GetRefreshTokenRequest) returns (GetRefreshTokenResponse);
}

message LoginRequest {
  string username = 1;
  string password = 2;
}
message LoginResponse {
  string refresh_token = 1;
}

message GetAccessTokenRequest  { string refresh_token = 1; }
message GetAccessTokenResponse { string access_token  = 1; }

message GetRefreshTokenRequest  { string refresh_token = 1; }
message GetRefreshTokenResponse { string refresh_token = 1; }
```

```protobuf
// access_v1 — проверка авторизации (для других сервисов)
service AccessV1 {
  // Check проверяет access токен (берётся из metadata) и доступ
  // пользователя к указанной ручке (endpoint_address).
  rpc Check (CheckRequest) returns (google.protobuf.Empty);
}

message CheckRequest {
  string endpoint_address = 1; // например: "/chat_v1.ChatV1/SendMessage"
}
```

---

## Chat Service

### Ответственность

- Создание чатов.
- Подключение к чатам (streaming-канал доставки сообщений).
- Приём и рассылка сообщений.
- Делегирование авторизации Auth Service через серверный auth interceptor.

### Зависимости

- **Auth Service / Access API** — для авторизации каждого запроса (`Check`).
- Хранилище чатов и сообщений (например, PostgreSQL) — *proposed*.
- Библиотека gRPC.

### Порт

- gRPC: **`:50052`** — *proposed* (чтобы не конфликтовать с Auth Service).

### Предлагаемый proto-контракт

```protobuf
// chat_v1
service ChatV1 {
  rpc CreateChat  (CreateChatRequest)  returns (CreateChatResponse);
  // ConnectChat — серверный стрим: клиент получает поток сообщений чата
  rpc ConnectChat (ConnectChatRequest) returns (stream Message);
  rpc SendMessage (SendMessageRequest) returns (google.protobuf.Empty);
}

message CreateChatRequest {
  repeated int64 usernames = 1; // участники чата
}
message CreateChatResponse {
  int64 id = 1; // идентификатор созданного чата
}

message ConnectChatRequest {
  int64  chat_id  = 1;
  string username = 2;
}

message SendMessageRequest {
  int64  chat_id = 1;
  string from    = 2;
  string text    = 3;
  google.protobuf.Timestamp timestamp = 4;
}

message Message {
  string from = 1;
  string text = 2;
  google.protobuf.Timestamp timestamp = 3;
}
```

### Серверный auth interceptor

- Реализуется как gRPC `UnaryServerInterceptor` (и `StreamServerInterceptor` для
  `ConnectChat`).
- Извлекает access токен из metadata, вызывает `AccessV1.Check`, при ошибке возвращает
  `codes.Unauthenticated` / `codes.PermissionDenied`.

---

## Chat client (CLI)

### Ответственность

- Предоставление пользовательских команд (`login`, `create chat`, `connect`).
- gRPC-вызовы к Auth Service и Chat Service.
- Фоновая ротация токенов (`Cron`).
- Подкладывание access токена в исходящие запросы (клиентский interceptor).

### Зависимости

- **Auth Service** — `Login`, `GetAccessToken`, `GetRefreshToken`.
- **Chat Service** — `CreateChat`, `ConnectChat`, `SendMessage`.
- Библиотека CLI (например, `spf13/cobra`) — *proposed*.
- Планировщик/тикер для `Cron` (`time.Ticker` или `robfig/cron`) — *proposed*.

### Порт

- Не слушает порт (клиент). Только исходящие gRPC-соединения к `:50051` (Auth)
  и `:50052` (Chat).

### Компоненты

| Компонент | Роль |
|-----------|------|
| CLI Commands | `login`, `create chat`, `connect` |
| grpc calls | Вызовы к Auth/Chat сервисам |
| Cron | Периодический перевыпуск access/refresh токенов |
| auth interceptor (client-side) | Добавляет access токен в metadata запросов |

---

## Предлагаемая структура каталогов (proposed)

Текущий репозиторий — single-service шаблон. Для трёх сервисов предлагается монорепо
со стандартной для Go раскладкой. Вариант с разделением по сервисам:

```
microservice-chat/
├── api/                      # proto-контракты (источник истины)
│   ├── user_v1/user.proto
│   ├── auth_v1/auth.proto
│   ├── access_v1/access.proto
│   └── chat_v1/chat.proto
├── pkg/                      # сгенерированный код (импортируется сервисами и клиентом)
│   ├── user_v1/
│   ├── auth_v1/
│   ├── access_v1/
│   └── chat_v1/
├── cmd/                      # точки входа (main-пакеты)
│   ├── auth_server/main.go
│   ├── chat_server/main.go
│   └── chat_client/main.go
├── internal/                # бизнес-логика, недоступная для импорта извне
│   ├── auth/
│   │   ├── service/         # реализация User/Auth/Access API
│   │   ├── repository/      # доступ к хранилищу пользователей/токенов
│   │   └── tokens/          # выпуск/проверка JWT
│   ├── chat/
│   │   ├── service/         # реализация Chat API
│   │   ├── repository/      # хранилище чатов и сообщений
│   │   └── interceptor/     # server-side auth interceptor (→ Access.Check)
│   └── client/
│       ├── command/         # CLI-команды (login/create/connect)
│       ├── cron/            # фоновая ротация токенов
│       └── interceptor/     # client-side auth interceptor
├── Makefile                 # install-deps, generate-*, vendor-proto
└── docs/
```

Альтернативный вариант — раздельные модули по сервисам (`auth/`, `chat/`,
`chat-client/`), каждый со своим `go.mod`. Это сложнее на ранней стадии учебного
проекта, поэтому рекомендуется начать с единого модуля и раскладки `cmd/ + internal/
+ api/ + pkg/`, как выше.

### Замечание про module path

Текущий `go.mod` объявляет модуль
`github.com/olezhek28/go-grpc-gateway-example`. При переходе к чату его стоит
переименовать (например, в `github.com/<owner>/microservice-chat`) и обновить
`go_package` во всех proto-файлах и импорты в коде.
