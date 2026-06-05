# Текущее состояние проекта

Этот документ честно описывает, что есть в репозитории **сегодня**, и насколько это
отличается от целевой архитектуры чата (см. [`architecture.md`](./architecture.md)).

## Краткий итог

Репозиторий сейчас — это **учебный шаблон сервиса `note`** (пример из курса olezhek28
по grpc-gateway). Архитектуры чата (Auth / Chat / Client) в коде **нет**. Из бизнес-
логики реализован только один метод — `Get`, и тот возвращает случайные моки.

## Что есть в репозитории

Полный список файлов:

```
microservice-chat/
├── .gitignore
├── README.md                     # содержит одно слово: "Microservices"
├── Makefile                      # install-deps, generate, generate-note-api, vendor-proto
├── go.mod                        # module github.com/olezhek28/go-grpc-gateway-example, Go 1.20
├── go.sum
├── api/
│   └── note_v1/
│       └── note.proto            # сервис NoteV1 (Create/Get/List/Update/Delete)
├── pkg/
│   └── note_v1/
│       ├── note.pb.go            # сгенерированные сообщения
│       ├── note_grpc.pb.go       # сгенерированный gRPC-код
│       └── note.pb.gw.go         # сгенерированный grpc-gateway (REST)
└── cmd/
    ├── grpc_server/main.go       # gRPC :50051 + HTTP gateway :8080
    └── grpc_client/main.go       # клиент, вызывает Get для noteID=12
```

### proto-контракт `note_v1`

`api/note_v1/note.proto` описывает сервис `NoteV1` с пятью RPC и REST-аннотациями
(`google.api.http`) для grpc-gateway:

| RPC | HTTP | Назначение |
|-----|------|------------|
| `Create` | `POST /note/v1` | Создать заметку |
| `Get`    | `GET /note/v1` | Получить заметку по `id` |
| `List`   | `GET /note/v1/list` | Список заметок (limit/offset) |
| `Update` | `PATCH /note/v1` | Обновить заметку (использует wrappers для опциональных полей) |
| `Delete` | `DELETE /note/v1` | Удалить заметку |

Сообщения: `NoteInfo`, `Note`, `UpdateNoteInfo`, а также пары request/response для
каждого метода.

### Сервер — `cmd/grpc_server/main.go`

- Поднимает gRPC-сервер на `localhost:50051` и HTTP gateway на `localhost:8080`
  (оба в горутинах, синхронизация через `sync.WaitGroup`).
- Включает gRPC reflection (`reflection.Register`) и `insecure` креды (без TLS).
- Регистрирует `NoteV1` и embed-ит `UnimplementedNoteV1Server`.

### Клиент — `cmd/grpc_client/main.go`

- Подключается к `localhost:50051` (insecure).
- Вызывает `Get` для `noteID = 12` с таймаутом 1 секунда.
- Печатает результат через `fatih/color`.

### Makefile

- `install-deps` — ставит плагины `protoc` в `./bin`
  (`protoc-gen-go` v1.28.1, `protoc-gen-go-grpc` v1.2,
  `protoc-gen-grpc-gateway` v2.15.2).
- `generate` / `generate-note-api` — генерация кода в `pkg/note_v1` из
  `api/note_v1/note.proto`.
- `vendor-proto` — клонирует `googleapis` в `vendor.protogen/google/api` (нужно для
  `google/api/annotations.proto`).

> Примечание: цели Makefile используют синтаксис для shell (`mkdir -p`, `if [ ! -d ]`,
> `git clone`) и `protoc`. На Windows их нужно запускать в bash/WSL/Git Bash либо
> адаптировать; сам `protoc` должен быть установлен отдельно (Makefile ставит только
> плагины-генераторы).

## Что работает

- Сборка и запуск сервера: gRPC на `:50051` + REST на `:8080`.
- Метод **`Get`** — единственный реализованный. Возвращает **моки** через `gofakeit`
  (название «пива» вместо заголовка, IPv4 вместо текста и т.п.), реального хранилища
  нет.
- Метод `Get` доступен как по gRPC, так и по HTTP (`GET /note/v1?id=...`) через gateway.

## Что НЕ реализовано

- `Create`, `List`, `Update`, `Delete` — наследуются от `UnimplementedNoteV1Server` и
  вернут `codes.Unimplemented`.
- Нет хранилища данных (БД, in-memory) — всё на моках.
- Нет аутентификации/авторизации, нет TLS (`insecure`).
- Нет тестов.
- Нет ничего из целевой архитектуры чата.

## Разрыв между текущим состоянием и целью

| Аспект | Сейчас (note-шаблон) | Цель (chat) |
|--------|----------------------|-------------|
| Сервисы | Один (`NoteV1`) | Три (Auth, Chat, Client) |
| Домен | Заметки | Пользователи, чаты, сообщения |
| API | 5 RPC (CRUD заметок) | User API + Auth API + Access API + Chat API |
| Аутентификация | Нет | `Login`, access/refresh токены, ротация через Cron |
| Авторизация | Нет | Серверный interceptor → Access API `Check` |
| Streaming | Нет | `ConnectChat` (server stream) |
| Клиент | Демо-скрипт (один `Get`) | CLI с командами + Cron + interceptor |
| Хранилище | Моки (gofakeit) | Реальное хранилище (PostgreSQL и т.п.) |
| Транспорт | gRPC + REST gateway | gRPC (gateway для чата опционален) |
| module path | `olezhek28/go-grpc-gateway-example` | переименовать в проектный |

## Roadmap: от шаблона к чату

Конкретные шаги для эволюции шаблона в систему чата. Шаблон `note` полезно оставить
как референс по паттернам генерации и запуска, удалить его можно на шаге 8.

1. **Переименовать модуль.** Сменить module path в `go.mod` на проектный
   (например, `github.com/<owner>/microservice-chat`), обновить импорты.
2. **Описать proto Auth Service.** Добавить `api/user_v1`, `api/auth_v1`,
   `api/access_v1` (контракты — см. [`services.md`](./services.md)). Добавить
   соответствующие цели в Makefile (`generate-user-api` и т.д.), сгенерировать код
   в `pkg/`.
3. **Реализовать Auth Service.** User API (CRUD), хранилище пользователей, выпуск
   и проверка токенов (JWT), Auth API (`Login`, `GetAccessToken`, `GetRefreshToken`),
   Access API (`Check`). Поднять как `cmd/auth_server`.
4. **Описать proto Chat Service** (`api/chat_v1`) и сгенерировать код.
5. **Реализовать Chat Service.** Chat API (`CreateChat`, `ConnectChat` со стримом,
   `SendMessage`) + серверный auth interceptor, вызывающий `AccessV1.Check`. Поднять
   как `cmd/chat_server` на отдельном порту (`:50052`).
6. **Реализовать Chat client (CLI).** Команды `login` / `create chat` / `connect`,
   клиентский auth interceptor (подкладывает access токен), `Cron` для ротации токенов.
   Точка входа `cmd/chat_client`.
7. **Завести структуру `internal/`** для бизнес-логики каждого компонента
   (раскладка — см. [`services.md`](./services.md)).
8. **Убрать шаблон `note`** (`api/note_v1`, `pkg/note_v1`, `cmd/grpc_server`,
   `cmd/grpc_client`) и связанные цели Makefile, когда он перестанет быть нужен как
   референс.
9. **Сквозные улучшения (по мере зрелости):** TLS вместо `insecure`, реальная БД,
   миграции, конфигурация через env/файлы, логирование, тесты, docker-compose для
   локального поднятия Auth + Chat.
