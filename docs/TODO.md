# Подробный TODO по написанию кода
## Проект: Data-Driven Microservices Platform

> Цель: последовательно написать код платформы с сервисами **Menu**, **Order**, **Recommendation**, **Analytics** в стиле **hexagonal architecture**, с **gRPC** для синхронных вызовов и **broker-backed event backbone** для асинхронных событий.

---

## 0. Правило выполнения

На каждом шаге сначала фиксируй:
1. **что является business logic**,
2. **что является port/interface**,
3. **что является adapter implementation**.

Если код use case напрямую импортирует HTTP, gRPC, broker client, ORM или SQL — это почти наверняка нарушение hexagonal boundaries.

---

## 1. Подготовить корень проекта

### TODO 1.1 — создать верхнеуровневую структуру

```text
project-root/
├── proto/
├── contracts/
│   └── events/
├── services/
│   ├── menu-service/
│   ├── order-service/
│   ├── recommendation-service/
│   └── analytics-service/
├── infrastructure/
│   └── docker/
├── docker-compose.yml
└── README.md
```

### TODO 1.2 — зафиксировать единые правила

Создай в `README.md`:
- назначение каждого сервиса;
- какие данные кому принадлежат;
- какие gRPC-контракты существуют;
- какие события публикуются и кем потребляются.

---

## 2. Зафиксировать контракты до написания бизнес-логики

### TODO 2.1 — написать `proto/menu.proto`

Нужно определить:
- `GetMenuItem`
- `CheckAvailability`
- `ListMenu`

### TODO 2.2 — написать `proto/orders.proto`

Нужно определить:
- `GetOrder`
- при желании `CreateOrder`, если command path тоже хочешь вести через gRPC

### TODO 2.3 — написать `proto/recommendations.proto`

Нужно определить:
- `GetRecommendations`

### TODO 2.4 — зафиксировать схемы событий

Создай в `contracts/events/`:
- `order_created.json`
- `order_confirmed.json`
- `order_rejected.json`
- `menu_item_updated.json`
- `stock_adjusted.json`

Для каждого события зафиксируй поля:
- `eventId`
- `eventType`
- `occurredAt`
- `payload`
- `correlationId`

---

## 3. Сделать единый шаблон hexagonal service

### TODO 3.1 — создать шаблон структуры сервиса

Для каждого сервиса создай такую структуру:

```text
src/
├── domain/
│   ├── entities/
│   ├── value_objects/
│   ├── events/
│   └── services/
├── application/
│   ├── ports/
│   │   ├── inbound/
│   │   └── outbound/
│   ├── dto/
│   └── use_cases/
├── adapters/
│   ├── inbound/
│   │   ├── grpc/
│   │   ├── http/
│   │   └── messaging/
│   └── outbound/
│       ├── persistence/
│       ├── grpc/
│       └── messaging/
└── main.py
```

### TODO 3.2 — создать `main.py` как composition root

`main.py` должен:
- создать реализации репозиториев;
- создать gRPC clients;
- создать publisher/consumer adapters;
- передать их в use cases;
- поднять transport layer.

---

## 4. Реализовать Menu Service

### TODO 4.1 — domain layer

Создай:
- `MenuItem` entity
- `Price` value object
- `Availability` value object или простую модель состояния

Проверь инварианты:
- цена > 0
- stock >= 0
- inactive item не должен возвращаться как available

### TODO 4.2 — application ports

#### Inbound ports
- `GetMenuItemUseCase`
- `CheckAvailabilityUseCase`
- `ListMenuUseCase`

#### Outbound ports
- `MenuRepositoryPort`
- `EventPublisherPort` (если сервис публикует menu updates)

### TODO 4.3 — use cases

Реализуй:
- `get_menu_item.py`
- `check_availability.py`
- `list_menu.py`

Use case должен работать только через `MenuRepositoryPort`.

### TODO 4.4 — persistence adapter

Сначала сделай простой вариант:
- in-memory repository

Потом, если нужно:
- SQL/Postgres repository

### TODO 4.5 — gRPC inbound adapter

Реализуй gRPC server:
- получает proto request;
- преобразует в application DTO;
- вызывает use case;
- возвращает proto response.

### TODO 4.6 — optional event publishing

Если меняешь меню или stock, публикуй:
- `MenuItemUpdated`
- `StockAdjusted`

---

## 5. Реализовать Order Service

### TODO 5.1 — domain layer

Создай:
- `Order` aggregate root
- `OrderLine`
- `OrderStatus`
- доменные события:
  - `OrderCreated`
  - `OrderConfirmed`
  - `OrderRejected`

Зафиксируй правила:
- заказ не может быть пустым;
- quantity > 0;
- статусные переходы валидны;
- total считается внутри домена или application layer по строгому правилу.

### TODO 5.2 — application ports

#### Inbound ports
- `CreateOrderUseCase`
- `GetOrderUseCase`

#### Outbound ports
- `OrderRepositoryPort`
- `MenuQueryPort`
- `EventPublisherPort`
- `OutboxRepositoryPort` (если делаешь outbox pattern)

### TODO 5.3 — use case `CreateOrder`

Алгоритм:
1. принять command;
2. провалидировать структуру входа;
3. для каждой позиции вызвать `MenuQueryPort.check_availability(...)`;
4. получить item data;
5. собрать `Order` aggregate;
6. сохранить заказ;
7. сохранить domain events в outbox или опубликовать;
8. вернуть result DTO.

### TODO 5.4 — repository adapter

Начни с:
- in-memory repository

Затем можешь перейти на:
- SQL/Postgres repository

### TODO 5.5 — outbound gRPC adapter к Menu Service

Создай adapter, который реализует `MenuQueryPort`.

Он должен:
- открыть канал к `menu-service`;
- вызвать `CheckAvailability` и `GetMenuItem`;
- преобразовать proto response в application DTO.

### TODO 5.6 — event publishing adapter

Реализуй `EventPublisherPort` через broker client.

### TODO 5.7 — inbound adapter

Подними либо:
- HTTP controller для команд (`POST /orders`)
- и/или gRPC server для query path

---

## 6. Реализовать Recommendation Service

### TODO 6.1 — определить простую стратегию рекомендаций

Для первой версии достаточно:
- popularity-based ranking;
- recent confirmed orders influence score;
- unavailable items отфильтровываются.

### TODO 6.2 — domain layer

Создай:
- `RecommendationScore`
- `RecommendationResult`
- `PopularityTable` или аналогичную модель

### TODO 6.3 — application ports

#### Inbound ports
- `GetRecommendationsUseCase`
- `ApplyOrderConfirmedEventUseCase`
- `ApplyMenuUpdateEventUseCase`

#### Outbound ports
- `RecommendationStorePort`
- `MenuReadPort` или `MenuQueryPort`

### TODO 6.4 — messaging inbound adapters

Создай consumers для:
- `OrderConfirmed`
- `MenuItemUpdated`
- `StockAdjusted`

### TODO 6.5 — query adapter

Сделай gRPC server для:
- `GetRecommendations(customer_id, limit)`

---

## 7. Реализовать Analytics Service

### TODO 7.1 — определить минимальные метрики

Сначала реализуй:
- total orders
- confirmed orders
- rejected orders
- total revenue
- top items

### TODO 7.2 — domain/application

Сделай модели и use cases для:
- применения order events;
- обновления aggregate projections;
- получения snapshot metrics.

### TODO 7.3 — messaging inbound adapters

Создай consumers для:
- `OrderCreated`
- `OrderConfirmed`
- `OrderRejected`
- при желании `StockAdjusted`

### TODO 7.4 — outbound persistence adapter

Сделай read-model store:
- in-memory для first pass
- затем Postgres/SQLite/materialized tables по желанию

### TODO 7.5 — query endpoint

Сделай один из вариантов:
- `GET /metrics`
- или gRPC `GetAnalyticsSnapshot`

---

## 8. Реализовать broker integration

### TODO 8.1 — выбрать брокер

Для учебного проекта начни с RabbitMQ.

### TODO 8.2 — создать messaging ports

В сервисах, которые публикуют события:
- `EventPublisherPort`

В сервисах, которые потребляют:
- consumer adapters в `adapters/inbound/messaging/`

### TODO 8.3 — определить routing strategy

Нужно решить:
- exchange/topic names;
- routing keys;
- queue names по сервисам.

Пример:
- exchange: `domain-events`
- routing keys:
  - `orders.created`
  - `orders.confirmed`
  - `orders.rejected`
  - `menu.updated`
  - `menu.stock.adjusted`

### TODO 8.4 — реализовать publisher

Publisher должен:
- сериализовать доменное событие в event envelope;
- добавлять `correlationId`;
- публиковать в broker.

### TODO 8.5 — реализовать consumers

Consumer должен:
- читать сообщение;
- десериализовать envelope;
- вызвать application use case;
- подтверждать обработку только после успеха.

---

## 9. Реализовать outbox pattern в Order Service

### TODO 9.1 — создать outbox model

Поле минимум:
- id
- aggregate_id
- event_type
- payload
- created_at
- published_at

### TODO 9.2 — сохранять заказ и outbox в одной транзакции

Если делаешь SQL-версию, сохраняй:
- order
- outbox rows

в одной транзакции.

### TODO 9.3 — создать outbox relay

Отдельный процесс или background worker должен:
- читать unpublished events;
- публиковать их в broker;
- помечать как published.

---

## 10. Реализовать fault tolerance

### TODO 10.1 — таймауты на gRPC

В outbound adapter к Menu Service задай timeout/deadline.

### TODO 10.2 — controlled failure path

Если Menu Service недоступен:
- не зависай бесконечно;
- верни controlled error;
- не создавай подтверждённый заказ без availability check.

### TODO 10.3 — idempotency в consumers

Analytics и Recommendation должны уметь безопасно переживать повторную доставку событий.

### TODO 10.4 — retry policy

Разреши retry только там, где операция идемпотентна или безопасна.

---

## 11. Добавить observability

### TODO 11.1 — health endpoints

У каждого сервиса сделай:
- `/health`
- или grpc health check

### TODO 11.2 — structured logs

В каждом сервисе логируй:
- service name
- correlation id
- event type / method
- success/failure

### TODO 11.3 — базовые метрики

Минимум логически подготовь counters/timers:
- `orders_created_total`
- `menu_check_availability_latency`
- `events_published_total`
- `events_consumed_total`

---

## 12. Написать Dockerfile для каждого сервиса

### TODO 12.1 — создать `requirements.txt`

Для каждого сервиса зафиксируй зависимости отдельно.

### TODO 12.2 — написать Dockerfile

Минимальный шаблон:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "src/main.py"]
```

### TODO 12.3 — убедиться, что proto/generated files копируются корректно

Если генерируешь codegen заранее, проверь, что контейнер его видит.

---

## 13. Написать `docker-compose.yml`

### TODO 13.1 — описать сервисы

Минимально включи:
- menu-service
- order-service
- recommendation-service
- analytics-service
- broker

### TODO 13.2 — прописать зависимости

Используй `depends_on`, но помни: он управляет стартом, а не гарантирует готовность.

### TODO 13.3 — добавить порты

Примерно:
- menu-service: `50051`
- order-service: `50052`
- recommendation-service: `50053`
- analytics-service: `8084`
- broker: `5672`, `15672`

### TODO 13.4 — добавить env vars

Передай:
- broker host
- grpc target hosts
- db connection strings
- service names

---

## 14. Реализовать runtime validation

### TODO 14.1 — старт стека

```bash
docker compose up --build
```

### TODO 14.2 — проверить Menu Service

- `ListMenu`
- `GetMenuItem`
- `CheckAvailability`

### TODO 14.3 — проверить Order Service

- отправить sample order;
- убедиться, что order сохраняется;
- проверить ответ use case.

### TODO 14.4 — проверить события

- убедиться, что `OrderCreated` / `OrderConfirmed` ушли в broker;
- проверить consumer logs.

### TODO 14.5 — проверить Analytics

- после order event агрегаты должны обновиться.

### TODO 14.6 — проверить Recommendation

- после тех же событий ranking или top items должны измениться.

### TODO 14.7 — проверить health и logs

- все сервисы отвечают на `/health`;
- в логах есть correlation ids.

---

## 15. Финальная self-check перед сдачей

### Архитектура
- [ ] каждый сервис соответствует bounded context
- [ ] нет shared database
- [ ] use cases не зависят от transport/client libraries
- [ ] adapters отделены от application core

### Контракты
- [ ] proto определены и стабильны
- [ ] event envelope одинаков во всех сервисах
- [ ] event types и routing keys согласованы

### Надёжность
- [ ] есть timeouts
- [ ] есть health endpoints
- [ ] consumers идемпотентны
- [ ] есть план на outbox или уже есть реализация

### Платформа
- [ ] docker compose поднимает все контейнеры
- [ ] sync gRPC path работает
- [ ] async event path работает
- [ ] analytics и recommendations действительно driven by events

---

## 16. Рекомендуемый порядок кодинга по дням / сессиям

### Сессия 1
- контракты (`proto`, event schemas)
- hexagonal skeleton всех сервисов
- Menu Service first pass

### Сессия 2
- Order Service first pass
- gRPC integration с Menu Service
- базовый publisher

### Сессия 3
- broker integration
- Analytics consumer
- Recommendation consumer

### Сессия 4
- observability
- outbox / retries / idempotency
- docker compose и full validation

---

## 17. Короткий принцип проверки каждого нового файла

Перед тем как оставить новый файл в проекте, проверь:

1. Это **domain**, **application port/use case** или **adapter**?
2. Если это use case, знает ли он слишком много про инфраструктуру?
3. Если это adapter, не утащил ли он в себя business rules?
4. Если это consumer/server/controller, делает ли он только перевод transport → use case?

Если ответы плохие — исправляй сразу.
