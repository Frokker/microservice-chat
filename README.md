# Документация проекта microservice-chat

`microservice-chat` — учебный проект по микросервисам на Go. Цель проекта — построить
распределённую систему чата на базе gRPC, состоящую из нескольких независимых сервисов:
сервиса аутентификации/авторизации, сервиса чата и CLI-клиента.

> ВАЖНО: на текущий момент репозиторий содержит только учебный шаблон сервиса `note`
> (пример на базе grpc-gateway), а не целевую архитектуру чата.
> Подробнее о расхождении между текущим состоянием и целью — см.
> [`docs/current-state.md`](./docs/current-state.md).

## Статус проекта

| Этап | Описание | Статус |
|------|----------|--------|
| Шаблон (template stage) | Пример `NoteV1` сервиса: gRPC + HTTP gateway, реализован только `Get` с моками | Текущее состояние |
| Целевая архитектура | Auth Service + Chat Service + Chat client (CLI) | Планируется |

## Содержание документации

| Документ | О чём |
|----------|-------|
| [`docs/architecture.md`](./docs/architecture.md) | Целевая архитектура: три компонента, их API и RPC-методы, паттерн auth interceptor, поток токенов (access/refresh, ротация через Cron), поток авторизации (`Access.Check`), диаграммы и схема межсервисного взаимодействия |
| [`docs/services.md`](./docs/services.md) | Разбор по сервисам: ответственность, proto-контракты, порты, зависимости, предлагаемая структура каталогов монорепозитория |
| [`docs/current-state.md`](./docs/current-state.md) | Честное описание текущего шаблона: что есть, что работает (`Get` с моками), чего нет, и roadmap по эволюции шаблона в систему чата |

## Краткий обзор целевой системы

Целевая система состоит из трёх компонентов:

1. **Auth Service** — gRPC-сервис пользователей, аутентификации и авторизации
   (User API, Auth API, Access API).
2. **Chat Service** — gRPC-сервис чата (Chat API: `CreateChat`, `ConnectChat`,
   `SendMessage`), каждый вызов проходит через auth interceptor, который обращается
   к Access API (`Check`).
3. **Chat client** — CLI-приложение конечного пользователя (команды `login`,
   `create chat`, `connect`), делает gRPC-вызовы, фоновым `Cron` ротирует токены,
   клиентский auth interceptor подкладывает access токен в исходящие запросы.

## Технологический стек (текущий)

- **Язык:** Go 1.20
- **RPC:** gRPC (`google.golang.org/grpc` v1.60.1)
- **REST gateway:** `grpc-gateway/v2` v2.19.0
- **Protobuf:** `google.golang.org/protobuf` v1.32.0
- **Кодогенерация:** `protoc` + плагины (`protoc-gen-go`, `protoc-gen-go-grpc`,
  `protoc-gen-grpc-gateway`), управляется через `Makefile`
- **Вспомогательные:** `gofakeit` (моки), `fatih/color` (цветной вывод),
  `pkg/errors`
