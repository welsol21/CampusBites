# Data-Driven Microservices Platform
## Detailed Methodological Guide for Designing and Implementing a Hexagonal, gRPC-Based, Event-Driven Project

> **Project theme**  
> A data-driven microservices platform built with **hexagonal architecture**, **gRPC communication**, and an **event-driven backbone**. The platform contains independent services for **menus**, **orders**, **recommendations**, and **analytics**.

---

## Table of Contents

1. [Purpose of this guide](#1-purpose-of-this-guide)
2. [What the project must demonstrate](#2-what-the-project-must-demonstrate)
3. [How this guide aligns with module materials](#3-how-this-guide-aligns-with-module-materials)
4. [Target platform overview](#4-target-platform-overview)
5. [Core architectural decisions](#5-core-architectural-decisions)
6. [Bounded contexts and service decomposition](#6-bounded-contexts-and-service-decomposition)
7. [System-wide visual architecture](#7-system-wide-visual-architecture)
8. [Hexagonal architecture inside each service](#8-hexagonal-architecture-inside-each-service)
9. [Detailed service responsibilities](#9-detailed-service-responsibilities)
10. [Data ownership and persistence boundaries](#10-data-ownership-and-persistence-boundaries)
11. [gRPC contracts](#11-grpc-contracts)
12. [Event-driven backbone and event schemas](#12-event-driven-backbone-and-event-schemas)
13. [End-to-end execution flows](#13-end-to-end-execution-flows)
14. [Fault tolerance and resilience strategy](#14-fault-tolerance-and-resilience-strategy)
15. [Observability and runtime management](#15-observability-and-runtime-management)
16. [Recommended folder structure](#16-recommended-folder-structure)
17. [Step-by-step implementation methodology](#17-step-by-step-implementation-methodology)
18. [Detailed coding guidance by service](#18-detailed-coding-guidance-by-service)
19. [Dockerfiles and containerisation](#19-dockerfiles-and-containerisation)
20. [Docker Compose orchestration](#20-docker-compose-orchestration)
21. [Testing strategy](#21-testing-strategy)
22. [Runtime validation checklist](#22-runtime-validation-checklist)
23. [Common mistakes and how to avoid them](#23-common-mistakes-and-how-to-avoid-them)
24. [Suggested delivery and documentation structure](#24-suggested-delivery-and-documentation-structure)
25. [Appendix A: full blueprint snippets](#25-appendix-a-full-blueprint-snippets)
26. [Appendix B: topic-to-module-material map](#26-appendix-b-topic-to-module-material-map)

---

## 1. Purpose of this guide

This guide explains **how to design and implement** a university-quality microservices project that is explicitly:

- **data-driven**,
- **decomposed by bounded contexts**,
- **implemented in hexagonal architecture** inside each service,
- **connected synchronously by gRPC**, and
- **integrated asynchronously by an event-driven backbone**.

The guide is written as a **methodological blueprint**, not merely as a code dump. Its aim is to help you:

1. understand the architectural reasoning;
2. write the code in a controlled sequence;
3. avoid common design mistakes;
4. produce a project that can be explained convincingly in an academic setting.

---

## 2. What the project must demonstrate

A good submission should demonstrate the following qualities.

### 2.1 Architectural qualities

- Clear **service decomposition** by business capability.
- Explicit **domain isolation**.
- Correct use of **hexagonal architecture** inside each service.
- Clear separation of **synchronous** and **asynchronous** communication.
- Avoidance of a shared business database.

### 2.2 Engineering qualities

- Well-defined **gRPC contracts** using `.proto` files.
- Explicit **event schemas** and event consumers.
- Independent **Dockerfiles** per service.
- A working **Docker Compose** topology.
- Basic **health checks**, structured logs, and runtime observability.

### 2.3 Data-driven qualities

- Orders and menu changes produce **domain events**.
- Analytics and recommendations derive value from those events.
- Downstream services build or update **read models** and projections.

---

## 3. How this guide aligns with module materials

This guide is deliberately aligned with the uploaded lecture and lab material.

### 3.1 Introduction to Microservices

The introductory lecture emphasizes:

- **single responsibility**,
- **smart endpoints, dumb pipes**,
- simple synchronous communication such as **RPC/gRPC** and **REST**,
- asynchronous communication using **message queues**, and
- the danger of business logic bleeding across layers, motivating **hexagonal architecture**.

See: `SOFT8026 - 01 - Introduction to Microservices.pdf`. In particular, the lecture discusses microservices as **decoupled and cohesive**, introduces **out-of-process contracts**, and explicitly references **hexagonal architecture** as a response to business logic leaking across layers. See the lecture sections/slides titled **“Hexagonal Architecture”**, **“Interfaces”**, **“Microservices”**, and **“Hexagonal Architecture with Microservices”**. fileciteturn1file0

### 3.2 The Systems Architect

The architect lecture emphasizes:

- focus on the **bigger picture**,
- worry about **what happens between the boxes**,
- find a balance between autonomy and standards,
- include **health monitoring**, protection, and service resilience.

See: `SOFT8026 – 02 - The Architect.pdf`, especially the sections **“What to worry about”**, **“Smart endpoints, dumb pipes”**, **“Finding a balance”**, and **“Health Monitoring”**. fileciteturn1file1

### 3.3 Hexagonal architecture reference

The uploaded hexagonal material supports the central idea that business logic must be protected from infrastructure and transport concerns. See `Hexagonal.pdf`. fileciteturn1file2

### 3.4 Lab 1

The lab introduces:

- **Docker** basics,
- containerising simple services,
- **gRPC** quickstart and `.proto` thinking,
- the idea that gRPC contracts are language-agnostic and useful for project work.

See: `SOFT8026 - Tutorial 01.pdf` / `SOFT8026 - Tutorial 01.docx`, especially **Part 1 Installing Docker and Running some Containers**, **Part 2 – Getting started with gRPC**, **More Python-gRPC Basics**, and the concluding note that Docker and gRPC support language-agnostic microservice architectures. fileciteturn1file3

---

## 4. Target platform overview

We will target the following logical platform:

- **Menu Service**: owns menu items, categories, prices, availability, and stock.
- **Order Service**: owns customer orders, order lines, and order state transitions.
- **Recommendation Service**: consumes events and builds recommendation/read models.
- **Analytics Service**: consumes events and builds metrics, aggregates, and trends.
- **Broker**: carries domain events asynchronously.
- **gRPC contracts**: provide request/response communication between services.

### 4.1 Why this project is strong academically

It is academically strong because it demonstrates several advanced distributed systems concerns in one coherent project:

- bounded contexts;
- internal clean architecture;
- runtime orchestration;
- event-driven data flows;
- observable and resilient service behaviour.

---

## 5. Core architectural decisions

### 5.1 Decision 1: decompose by business capability

Services must reflect **business capabilities**, not technical layers.

Correct decomposition:

- Menu
- Orders
- Recommendations
- Analytics

Incorrect decomposition:

- Controller Service
- Repository Service
- Database Service

### 5.2 Decision 2: use gRPC for synchronous calls

Use gRPC when:

- a response is needed immediately;
- a strong typed contract is beneficial;
- service-to-service internal communication is preferred over public REST.

Typical examples:

- `Order Service -> Menu Service: CheckAvailability`
- `Client or Gateway -> Recommendation Service: GetRecommendations`

### 5.3 Decision 3: use events for asynchronous propagation

Use an event-driven backbone when:

- downstream services should not block the user flow;
- multiple consumers need to react independently;
- analytics and projections should update asynchronously.

Typical examples:

- `OrderCreated`
- `OrderConfirmed`
- `MenuItemUpdated`
- `StockAdjusted`

### 5.4 Decision 4: use hexagonal architecture inside each service

Every service must isolate:

- business logic;
- use cases;
- inbound transports;
- outbound integrations.

This is the key mechanism that prevents business logic from becoming tangled with frameworks and infrastructure.

---

## 6. Bounded contexts and service decomposition

### 6.1 Menu bounded context

**Owns:**

- menu items,
- categories,
- prices,
- active/inactive state,
- stock and availability.

**Typical domain rules:**

- price must be positive;
- stock cannot be negative;
- unavailable items should not be recommended.

### 6.2 Order bounded context

**Owns:**

- orders,
- order lines,
- statuses,
- timestamps,
- event publishing around order lifecycle.

**Typical domain rules:**

- an order must contain at least one line;
- quantity must be positive;
- invalid state transitions must be rejected.

### 6.3 Recommendation bounded context

**Owns:**

- recommendation scores,
- popularity-based rankings,
- user or segment-level recommendation snapshots.

**Typical domain rules:**

- unavailable items should be filtered out;
- scoring must be deterministic and reproducible.

### 6.4 Analytics bounded context

**Owns:**

- order counts,
- revenue totals,
- top items,
- trend windows,
- event-driven projections.

**Typical domain rules:**

- repeated delivery of the same event must not corrupt aggregates;
- time-window logic must be consistent.

---

## 7. System-wide visual architecture

### 7.1 Context map

```mermaid
flowchart LR
    Client[Client / Gateway] -->|gRPC or HTTP| OrderSvc[Order Service]
    Client -->|gRPC or HTTP| RecSvc[Recommendation Service]

    OrderSvc -->|gRPC CheckAvailability| MenuSvc[Menu Service]

    OrderSvc -->|publishes OrderCreated / OrderConfirmed| Broker[(Event Broker)]
    MenuSvc -->|publishes MenuItemUpdated / StockAdjusted| Broker

    Broker -->|consume events| AnalyticsSvc[Analytics Service]
    Broker -->|consume events| RecSvc
```

### 7.2 Service autonomy diagram

```mermaid
flowchart TB
    subgraph MenuBC[Menu Bounded Context]
        MenuDB[(Menu DB)]
        MenuSvc[Menu Service]
        MenuSvc --- MenuDB
    end

    subgraph OrderBC[Order Bounded Context]
        OrderDB[(Order DB)]
        OrderSvc[Order Service]
        Outbox[(Outbox)]
        OrderSvc --- OrderDB
        OrderSvc --- Outbox
    end

    subgraph RecBC[Recommendation Bounded Context]
        RecDB[(Recommendation DB)]
        RecSvc[Recommendation Service]
        RecSvc --- RecDB
    end

    subgraph AnalyticsBC[Analytics Bounded Context]
        AnalyticsDB[(Analytics DB)]
        AnalyticsSvc[Analytics Service]
        AnalyticsSvc --- AnalyticsDB
    end
```

### 7.3 Hexagonal service sketch

```mermaid
flowchart LR
    Inbound[gRPC / HTTP / Event Consumer]
    UseCases[Application Use Cases]
    Domain[Domain Model]
    Outbound[Repository / gRPC Client / Event Publisher]

    Inbound --> UseCases
    UseCases --> Domain
    UseCases --> Outbound
```

---

## 8. Hexagonal architecture inside each service

Each service must be built around the same internal pattern.

### 8.1 The four main zones

1. **Domain**  
   Entities, value objects, invariants, domain services, domain events.

2. **Application**  
   Use cases and ports.

3. **Inbound adapters**  
   gRPC server, HTTP controller, event consumer.

4. **Outbound adapters**  
   Repository implementation, message publisher, gRPC client, cache, external APIs.

### 8.2 Dependency direction

Dependencies must point **inward**:

- adapters depend on ports/application;
- application depends on domain and abstractions;
- domain depends on nothing external.

### 8.3 Composition root

A `main.py` or bootstrap file assembles the service:

- instantiate repositories,
- instantiate publishers/clients,
- construct use cases,
- inject use cases into transport adapters,
- start server or consumer loops.

### 8.4 Internal visual schema

```mermaid
flowchart TB
    subgraph InboundAdapters[Inbound Adapters]
        GRPC[gRPC Server]
        HTTP[HTTP Controller]
        MSGIN[Message Consumer]
    end

    subgraph Application[Application Layer]
        PortsIn[Inbound Ports]
        UseCases[Use Cases]
        PortsOut[Outbound Ports]
    end

    subgraph Domain[Domain Layer]
        Entities[Entities]
        Rules[Business Rules]
        Events[Domain Events]
    end

    subgraph OutboundAdapters[Outbound Adapters]
        Repo[Repository Impl]
        Pub[Event Publisher]
        GRPCClient[gRPC Client]
    end

    GRPC --> PortsIn
    HTTP --> PortsIn
    MSGIN --> PortsIn
    PortsIn --> UseCases
    UseCases --> Domain
    UseCases --> PortsOut
    PortsOut --> Repo
    PortsOut --> Pub
    PortsOut --> GRPCClient
```

---

## 9. Detailed service responsibilities

## 9.1 Menu Service

### Purpose

The Menu Service owns all menu-related business data.

### Inbound operations

- `GetMenuItem`
- `CheckAvailability`
- `ListMenu`
- optional `UpdateMenuItem`

### Outbound responsibilities

- publish `MenuItemUpdated`
- publish `StockAdjusted`

### Domain objects

- `MenuItem`
- `Money`
- `AvailabilityStatus`

### Example domain rule

A menu item cannot have a negative stock level.

---

## 9.2 Order Service

### Purpose

The Order Service is the main command side of the platform.

### Inbound operations

- `CreateOrder`
- `GetOrder`
- `ConfirmOrder` (optional if explicit)

### Outbound responsibilities

- gRPC query to Menu Service for availability
- publish `OrderCreated`
- publish `OrderConfirmed`
- publish `OrderRejected`

### Domain objects

- `Order`
- `OrderLine`
- `OrderStatus`

### Example domain rule

An order cannot be confirmed if availability validation fails.

---

## 9.3 Recommendation Service

### Purpose

Builds recommendation results from event-driven signals and current menu state.

### Inbound operations

- `GetRecommendations(customerId, limit)`

### Inbound event handling

- `OrderCreated`
- `OrderConfirmed`
- `MenuItemUpdated`
- `StockAdjusted`

### Domain objects

- `RecommendationScore`
- `RecommendationSnapshot`

### Example domain rule

Unavailable items must be filtered before returning recommendations.

---

## 9.4 Analytics Service

### Purpose

Consumes events and builds analytical projections.

### Inbound query operations

- `GetDashboardSummary`
- `GetTopItems`
- `GetRevenueSnapshot`

### Inbound event handling

- `OrderCreated`
- `OrderConfirmed`
- `OrderRejected`
- `StockAdjusted`

### Domain objects

- `OrderMetric`
- `RevenueAggregate`
- `ItemTrend`

### Example domain rule

Duplicate consumption of the same event must not double-count totals.

---

## 10. Data ownership and persistence boundaries

A **shared business database** should be avoided. Each bounded context owns its own data.

| Service | Owns data | Must not directly write to |
|---|---|---|
| Menu Service | menu items, prices, categories, stock | order tables, analytics projections |
| Order Service | orders, order lines, status history, outbox | menu tables, recommendation tables |
| Recommendation Service | recommendation scores, snapshots | order write model |
| Analytics Service | metrics, aggregates, trends | order write model |

### 10.1 Why this matters

This preserves:

- service autonomy;
- domain isolation;
- independent schema evolution;
- reduced coupling.

---

## 11. gRPC contracts

All synchronous contracts should be designed before code implementation.

## 11.1 `menu.proto`

```proto
syntax = "proto3";

package menu;

service MenuQueryService {
  rpc GetMenuItem(GetMenuItemRequest) returns (GetMenuItemResponse);
  rpc CheckAvailability(CheckAvailabilityRequest) returns (CheckAvailabilityResponse);
  rpc ListMenu(ListMenuRequest) returns (ListMenuResponse);
}

message GetMenuItemRequest {
  string item_id = 1;
}

message GetMenuItemResponse {
  string item_id = 1;
  string name = 2;
  double price = 3;
  bool available = 4;
  int32 stock = 5;
  repeated string categories = 6;
}

message CheckAvailabilityRequest {
  string item_id = 1;
  int32 quantity = 2;
}

message CheckAvailabilityResponse {
  bool available = 1;
  string reason = 2;
}

message ListMenuRequest {}

message MenuItemDto {
  string item_id = 1;
  string name = 2;
  double price = 3;
  bool available = 4;
}

message ListMenuResponse {
  repeated MenuItemDto items = 1;
}
```

## 11.2 `orders.proto`

```proto
syntax = "proto3";

package orders;

service OrderQueryService {
  rpc GetOrder(GetOrderRequest) returns (GetOrderResponse);
}

message GetOrderRequest {
  string order_id = 1;
}

message OrderLineDto {
  string item_id = 1;
  int32 quantity = 2;
  double unit_price = 3;
}

message GetOrderResponse {
  string order_id = 1;
  string customer_id = 2;
  string status = 3;
  repeated OrderLineDto lines = 4;
  double total = 5;
}
```

## 11.3 `recommendations.proto`

```proto
syntax = "proto3";

package recommendations;

service RecommendationService {
  rpc GetRecommendations(GetRecommendationsRequest) returns (GetRecommendationsResponse);
}

message GetRecommendationsRequest {
  string customer_id = 1;
  int32 limit = 2;
}

message RecommendationDto {
  string item_id = 1;
  string reason = 2;
  double score = 3;
}

message GetRecommendationsResponse {
  repeated RecommendationDto items = 1;
}
```

### 11.4 Implementation note

Generate stubs from the `.proto` contracts first. Treat them as **canonical inter-service contracts**.

---

## 12. Event-driven backbone and event schemas

The asynchronous backbone carries domain events from publishers to independent consumers.

## 12.1 Event envelope convention

A consistent event envelope is recommended.

```json
{
  "eventId": "uuid",
  "eventType": "OrderCreated",
  "occurredAt": "2026-03-13T10:15:00Z",
  "correlationId": "corr-123",
  "producer": "order-service",
  "payload": {}
}
```

## 12.2 Core event types

### `OrderCreated`

```json
{
  "eventId": "uuid",
  "eventType": "OrderCreated",
  "occurredAt": "2026-03-13T10:15:00Z",
  "correlationId": "corr-123",
  "producer": "order-service",
  "payload": {
    "orderId": "ord-123",
    "customerId": "cust-9",
    "lines": [
      { "itemId": "item-1", "quantity": 2, "unitPrice": 8.5 }
    ],
    "total": 17.0
  }
}
```

### `OrderConfirmed`

```json
{
  "eventId": "uuid",
  "eventType": "OrderConfirmed",
  "occurredAt": "2026-03-13T10:15:01Z",
  "correlationId": "corr-123",
  "producer": "order-service",
  "payload": {
    "orderId": "ord-123",
    "customerId": "cust-9",
    "total": 17.0
  }
}
```

### `MenuItemUpdated`

```json
{
  "eventId": "uuid",
  "eventType": "MenuItemUpdated",
  "occurredAt": "2026-03-13T10:20:00Z",
  "correlationId": "corr-456",
  "producer": "menu-service",
  "payload": {
    "itemId": "item-1",
    "name": "Chicken Wrap",
    "price": 8.5,
    "available": true
  }
}
```

### `StockAdjusted`

```json
{
  "eventId": "uuid",
  "eventType": "StockAdjusted",
  "occurredAt": "2026-03-13T10:20:10Z",
  "correlationId": "corr-456",
  "producer": "menu-service",
  "payload": {
    "itemId": "item-1",
    "delta": -2,
    "newStock": 14,
    "reason": "ORDER_CONFIRMED"
  }
}
```

## 12.3 Who publishes and who consumes

| Event | Publisher | Consumers |
|---|---|---|
| `OrderCreated` | Order Service | Analytics, Recommendation |
| `OrderConfirmed` | Order Service | Analytics, Recommendation, optional Menu |
| `OrderRejected` | Order Service | Analytics |
| `MenuItemUpdated` | Menu Service | Recommendation, Analytics |
| `StockAdjusted` | Menu Service | Recommendation, Analytics |

### 12.4 Event-flow visual diagram

```mermaid
flowchart LR
    OrderSvc[Order Service] -->|OrderCreated / OrderConfirmed| Broker[(Broker)]
    MenuSvc[Menu Service] -->|MenuItemUpdated / StockAdjusted| Broker
    Broker --> RecSvc[Recommendation Service]
    Broker --> AnalyticsSvc[Analytics Service]
```

---

## 13. End-to-end execution flows

## 13.1 Order creation flow

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order Service
    participant M as Menu Service
    participant B as Broker
    participant A as Analytics Service
    participant R as Recommendation Service

    C->>O: CreateOrder
    O->>M: CheckAvailability(itemId, qty)
    M-->>O: available / not available
    O->>O: create Order aggregate
    O->>O: persist order
    O->>B: publish OrderCreated
    O->>B: publish OrderConfirmed (if accepted)
    B-->>A: consume event
    B-->>R: consume event
```

### 13.2 Menu update flow

```mermaid
sequenceDiagram
    participant Admin as Admin/Operator
    participant M as Menu Service
    participant B as Broker
    participant R as Recommendation Service
    participant A as Analytics Service

    Admin->>M: Update item / stock
    M->>M: persist update
    M->>B: publish MenuItemUpdated / StockAdjusted
    B-->>R: consume event
    B-->>A: consume event
```

### 13.3 Recommendation query flow

1. A client calls `GetRecommendations(customerId, limit)`.
2. Recommendation Service loads its read model.
3. It filters unavailable items if needed.
4. It ranks items by score.
5. It returns the top results.

---

## 14. Fault tolerance and resilience strategy

The project should not claim resilience abstractly. It should implement at least a minimal concrete strategy.

### 14.1 gRPC timeouts

All synchronous inter-service calls should have deadlines.

```python
response = stub.CheckAvailability(request, timeout=2.0)
```

### 14.2 Fail fast and controlled degradation

If Menu Service is unavailable:

- Order Service should not hang indefinitely;
- it should return a controlled error or mark the operation as failed gracefully.

### 14.3 Circuit breaker discussion

Even if a full circuit breaker library is not implemented, the design should mention:

- temporary failure protection,
- retry limits,
- prevention of repeated overload.

### 14.4 Outbox pattern

To avoid losing events between “save order” and “publish event”, store pending events in an **outbox table** and publish them reliably.

### 14.5 Idempotent consumers

Analytics and Recommendation consumers should track processed event IDs.

### 14.6 Dead-letter handling

If using a broker that supports dead-letter queues, failed messages should be redirected instead of being silently dropped.

### 14.7 Resilience sketch

```mermaid
flowchart LR
    CreateOrder[Create Order] --> Persist[Persist order + outbox]
    Persist --> Publish[Outbox publisher]
    Publish --> Broker[(Broker)]
    Broker --> Consumer[Consumer]
    Consumer -->|success| Ack[Ack]
    Consumer -->|failure| Retry[Retry / DLQ]
```

---

## 15. Observability and runtime management

## 15.1 Minimum observability requirements

Each service should expose or support:

- a health endpoint or gRPC health service;
- structured logging;
- correlation IDs;
- basic counters or timing metrics.

### 15.2 Recommended metrics

- number of orders created;
- gRPC latency to Menu Service;
- event publish failures;
- event consumer failures;
- recommendation query count;
- analytics projection lag.

### 15.3 Runtime validation sequence

1. Start the stack with `docker compose up --build`.
2. Call Menu Service `ListMenu` or `GetMenuItem` to verify the gRPC server starts.
3. Submit a sample order to Order Service and verify the order persists.
4. Confirm that order events appear on the broker or in consumer logs.
5. Verify Analytics projections update after the order event is consumed.
6. Verify Recommendation scores or top items update after the same event path.
7. Check health endpoints and inspect logs for correlation IDs.

> The numbering above is intentionally **local to this subsection**. It is not a continuation of the chapter numbering.

---

## 16. Recommended folder structure

## 16.1 Platform root

```text
data-driven-platform/
├── proto/
│   ├── menu.proto
│   ├── orders.proto
│   └── recommendations.proto
├── contracts/
│   └── events/
│       ├── order_created.json
│       ├── order_confirmed.json
│       ├── menu_item_updated.json
│       └── stock_adjusted.json
├── services/
│   ├── menu-service/
│   ├── order-service/
│   ├── recommendation-service/
│   └── analytics-service/
├── infrastructure/
│   ├── broker/
│   └── db/
├── docker-compose.yml
└── README.md
```

## 16.2 Internal structure for one hexagonal service

```text
order-service/
├── src/
│   ├── domain/
│   │   ├── entities/
│   │   ├── value_objects/
│   │   ├── events/
│   │   └── services/
│   ├── application/
│   │   ├── ports/
│   │   │   ├── inbound/
│   │   │   └── outbound/
│   │   ├── dto/
│   │   └── use_cases/
│   ├── adapters/
│   │   ├── inbound/
│   │   │   ├── grpc/
│   │   │   ├── http/
│   │   │   └── messaging/
│   │   └── outbound/
│   │       ├── persistence/
│   │       ├── grpc/
│   │       └── messaging/
│   └── main.py
├── tests/
├── requirements.txt
└── Dockerfile
```

---

## 17. Step-by-step implementation methodology

This is the recommended implementation order.

## 17.1 Phase 1 — Design before code

Produce the following first:

- bounded contexts;
- service list;
- context map;
- gRPC methods;
- event list;
- data ownership map.

### Output of Phase 1

- one architecture diagram;
- one list of services and responsibilities;
- one list of contracts;
- one list of event schemas.

## 17.2 Phase 2 — Define contracts

Create:

- `menu.proto`
- `orders.proto`
- `recommendations.proto`
- event JSON schema files

Do this **before implementing transports**.

## 17.3 Phase 3 — Scaffold each service in hexagonal form

For each service create:

- domain folder;
- application folder with ports;
- adapters folder;
- `main.py` composition root.

## 17.4 Phase 4 — Implement Menu Service first

Reason: Order Service depends on it.

Implement:

- domain model `MenuItem`;
- use cases `GetMenuItem`, `CheckAvailability`, `ListMenu`;
- repository adapter;
- gRPC server adapter.

## 17.5 Phase 5 — Implement Order Service

Implement:

- `CreateOrderUseCase`;
- `GetOrderUseCase`;
- outbound gRPC client to Menu Service;
- event publisher port and adapter;
- order repository and outbox.

## 17.6 Phase 6 — Implement Analytics Service

Implement:

- event consumer;
- aggregate projection updater;
- query adapter for dashboard metrics.

## 17.7 Phase 7 — Implement Recommendation Service

Implement:

- event consumer;
- score updater;
- recommendation query endpoint.

## 17.8 Phase 8 — Add Docker and Compose

Package each service separately.

## 17.9 Phase 9 — Add tests and runtime validation

Test:

- unit logic;
- contract interactions;
- end-to-end event flow.

---

## 18. Detailed coding guidance by service

## 18.1 Menu Service coding sequence

### Step A — Domain entity

```python
from dataclasses import dataclass

@dataclass
class MenuItem:
    item_id: str
    name: str
    price: float
    stock: int
    active: bool = True

    def is_available(self, quantity: int) -> bool:
        return self.active and quantity > 0 and self.stock >= quantity
```

### Step B — Outbound port

```python
from abc import ABC, abstractmethod
from typing import Optional, List

class MenuRepositoryPort(ABC):
    @abstractmethod
    def get_by_id(self, item_id: str):
        pass

    @abstractmethod
    def list_all(self):
        pass
```

### Step C — Use case

```python
class CheckAvailabilityUseCase:
    def __init__(self, menu_repo: MenuRepositoryPort):
        self.menu_repo = menu_repo

    def execute(self, item_id: str, quantity: int) -> tuple[bool, str]:
        item = self.menu_repo.get_by_id(item_id)
        if not item:
            return False, "Item not found"
        if not item.is_available(quantity):
            return False, "Insufficient stock or inactive item"
        return True, "Available"
```

### Step D — gRPC adapter

```python
class MenuQueryGrpcService(menu_pb2_grpc.MenuQueryServiceServicer):
    def __init__(self, check_availability_uc, get_menu_item_uc, list_menu_uc):
        self.check_availability_uc = check_availability_uc
        self.get_menu_item_uc = get_menu_item_uc
        self.list_menu_uc = list_menu_uc
```

---

## 18.2 Order Service coding sequence

### Step A — Domain aggregate

```python
from dataclasses import dataclass, field
from typing import List

@dataclass
class OrderLine:
    item_id: str
    quantity: int
    unit_price: float

@dataclass
class Order:
    order_id: str
    customer_id: str
    lines: List[OrderLine]
    status: str = "CREATED"

    def total(self) -> float:
        return sum(line.quantity * line.unit_price for line in self.lines)
```

### Step B — Outbound ports

```python
from abc import ABC, abstractmethod

class OrderRepositoryPort(ABC):
    @abstractmethod
    def save(self, order):
        pass

    @abstractmethod
    def get_by_id(self, order_id: str):
        pass

class MenuQueryPort(ABC):
    @abstractmethod
    def check_availability(self, item_id: str, quantity: int) -> tuple[bool, str]:
        pass

class EventPublisherPort(ABC):
    @abstractmethod
    def publish(self, event: dict) -> None:
        pass
```

### Step C — CreateOrder use case

```python
class CreateOrderUseCase:
    def __init__(self, order_repo, menu_query_port, event_publisher):
        self.order_repo = order_repo
        self.menu_query_port = menu_query_port
        self.event_publisher = event_publisher

    def execute(self, order):
        for line in order.lines:
            available, reason = self.menu_query_port.check_availability(line.item_id, line.quantity)
            if not available:
                order.status = "REJECTED"
                self.order_repo.save(order)
                self.event_publisher.publish({
                    "eventType": "OrderRejected",
                    "payload": {"orderId": order.order_id, "reason": reason}
                })
                return order

        order.status = "CONFIRMED"
        self.order_repo.save(order)
        self.event_publisher.publish({
            "eventType": "OrderCreated",
            "payload": {"orderId": order.order_id, "customerId": order.customer_id, "total": order.total()}
        })
        self.event_publisher.publish({
            "eventType": "OrderConfirmed",
            "payload": {"orderId": order.order_id, "customerId": order.customer_id, "total": order.total()}
        })
        return order
```

### Step D — gRPC client adapter to Menu Service

```python
class GrpcMenuQueryAdapter(MenuQueryPort):
    def __init__(self, stub):
        self.stub = stub

    def check_availability(self, item_id: str, quantity: int) -> tuple[bool, str]:
        request = menu_pb2.CheckAvailabilityRequest(item_id=item_id, quantity=quantity)
        response = self.stub.CheckAvailability(request, timeout=2.0)
        return response.available, response.reason
```

---

## 18.3 Recommendation Service coding sequence

### Core idea

This service should maintain a **read model** or ranking store built from events.

### Minimal algorithm

- increment item score when an order is confirmed;
- decrement or suppress unavailable items;
- return top-N items.

```python
class UpdateScoresFromOrderUseCase:
    def __init__(self, score_repo):
        self.score_repo = score_repo

    def execute(self, event: dict):
        for line in event["payload"].get("lines", []):
            self.score_repo.increment(line["itemId"], line["quantity"])
```

---

## 18.4 Analytics Service coding sequence

### Core idea

This service builds **aggregates** from the event stream.

### Minimal aggregates

- total orders;
- total revenue;
- top item counts.

```python
class ApplyOrderConfirmedToAnalyticsUseCase:
    def __init__(self, analytics_repo):
        self.analytics_repo = analytics_repo

    def execute(self, event: dict):
        payload = event["payload"]
        self.analytics_repo.increment_orders()
        self.analytics_repo.add_revenue(payload["total"])
```

---

## 19. Dockerfiles and containerisation

Each service should have an independent Dockerfile.

## 19.1 Example Dockerfile for a Python service

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 50051

CMD ["python", "src/main.py"]
```

### 19.2 Notes

- `python:3.11-slim` is a reasonable starting base image for coursework.
- Keep Dockerfiles small and predictable.
- Expose the correct internal service port.

---

## 20. Docker Compose orchestration

## 20.1 Example `docker-compose.yml`

```yaml
services:
  menu-service:
    build: ./services/menu-service
    ports:
      - "50051:50051"

  order-service:
    build: ./services/order-service
    ports:
      - "50052:50052"
    depends_on:
      - menu-service
      - broker

  recommendation-service:
    build: ./services/recommendation-service
    ports:
      - "50053:50053"
    depends_on:
      - broker

  analytics-service:
    build: ./services/analytics-service
    ports:
      - "8084:8084"
    depends_on:
      - broker

  broker:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
```

## 20.2 Compose diagram

```mermaid
flowchart TB
    Broker[(RabbitMQ)]
    Menu[menu-service]
    Order[order-service]
    Rec[recommendation-service]
    Analytics[analytics-service]

    Order -->|gRPC| Menu
    Order --> Broker
    Menu --> Broker
    Broker --> Rec
    Broker --> Analytics
```

---

## 21. Testing strategy

A strong project should contain multiple test levels.

## 21.1 Unit tests

Test:

- domain rules;
- state transitions;
- score calculation;
- aggregation logic.

## 21.2 Contract tests

Test that:

- `.proto` contracts are respected;
- message payload shapes are consistent.

## 21.3 Integration tests

Test:

- Order Service to Menu Service via gRPC;
- event publishing to broker;
- event consumption into projections.

## 21.4 End-to-end tests

Test an order from submission through analytics/recommendation update.

### Example unit test

```python
def test_menu_item_available_when_stock_is_sufficient():
    item = MenuItem(item_id="item-1", name="Wrap", price=8.5, stock=3)
    assert item.is_available(2) is True
```

---

## 22. Runtime validation checklist

Use this checklist after bringing the stack up.

### 22.1 Startup checks

- [ ] `docker compose up --build` completes without fatal errors.
- [ ] All containers are visible in `docker ps`.
- [ ] Broker management UI is reachable if enabled.
- [ ] Menu Service gRPC endpoint is reachable.
- [ ] Order Service endpoint is reachable.

### 22.2 Functional checks

- [ ] `ListMenu` returns menu data.
- [ ] `CreateOrder` returns a valid order result.
- [ ] The created order is persisted.
- [ ] An order event is published.
- [ ] Analytics projections update.
- [ ] Recommendation scores update.

### 22.3 Runtime quality checks

- [ ] Health endpoints respond successfully.
- [ ] Logs include useful service context.
- [ ] Correlation IDs can be followed through the flow.
- [ ] Temporary downstream failures do not freeze the system indefinitely.

---

## 23. Common mistakes and how to avoid them

## 23.1 Mistake: fake hexagonal structure

**Problem:** folders are named `domain`, `application`, `adapters`, but business logic is still written inside the controller or gRPC server.

**Fix:** keep controllers thin; move orchestration and business decisions into use cases.

## 23.2 Mistake: use cases calling libraries directly

**Problem:** a use case creates gRPC channels, broker clients, or SQL sessions directly.

**Fix:** use outbound ports and inject adapter implementations.

## 23.3 Mistake: shared database

**Problem:** Recommendation or Analytics directly query Order Service write tables.

**Fix:** consume events and build their own read stores.

## 23.4 Mistake: unclear events

**Problem:** JSON messages are published without a stable envelope or event type.

**Fix:** use an explicit event envelope with `eventId`, `eventType`, `occurredAt`, `producer`, `payload`.

## 23.5 Mistake: no idempotency

**Problem:** duplicate deliveries corrupt aggregates.

**Fix:** store processed event IDs or enforce idempotent projection logic.

## 23.6 Mistake: no deadlines

**Problem:** synchronous calls hang indefinitely.

**Fix:** set timeouts on all inter-service calls.

---

## 24. Suggested delivery and documentation structure

A clean academic submission could include:

```text
submission/
├── README.md
├── architecture/
│   ├── context-map.md
│   ├── service-boundaries.md
│   └── diagrams.md
├── proto/
├── services/
├── docker-compose.yml
├── tests/
└── reflection.md
```

### 24.1 README should explain

- what the platform does;
- why the services are separated as they are;
- how to run the stack;
- how to test the main flows.

### 24.2 Reflection should explain

- why gRPC was chosen for synchronous calls;
- why events were chosen for analytics and recommendations;
- how domain isolation was preserved;
- what resilience/observability mechanisms were implemented.

---

## 25. Appendix A: full blueprint snippets

## 25.1 Example platform bootstrapping sequence

```python
# order-service/src/main.py

def build_app():
    order_repo = InMemoryOrderRepository()
    menu_channel = grpc.insecure_channel("menu-service:50051")
    menu_stub = menu_pb2_grpc.MenuQueryServiceStub(menu_channel)
    menu_query = GrpcMenuQueryAdapter(menu_stub)
    publisher = RabbitEventPublisher(host="broker")

    create_order_uc = CreateOrderUseCase(order_repo, menu_query, publisher)
    get_order_uc = GetOrderUseCase(order_repo)

    grpc_server = build_order_grpc_server(create_order_uc, get_order_uc)
    return grpc_server
```

## 25.2 Example event consumer adapter

```python
class AnalyticsEventConsumer:
    def __init__(self, apply_order_confirmed_uc):
        self.apply_order_confirmed_uc = apply_order_confirmed_uc

    def on_message(self, message: dict):
        if message["eventType"] == "OrderConfirmed":
            self.apply_order_confirmed_uc.execute(message)
```

## 25.3 Example in-memory repository for early development

```python
class InMemoryOrderRepository(OrderRepositoryPort):
    def __init__(self):
        self.orders = {}

    def save(self, order):
        self.orders[order.order_id] = order

    def get_by_id(self, order_id: str):
        return self.orders.get(order_id)
```

---

## 26. Appendix B: topic-to-module-material map

This appendix helps you connect each major design choice in the project to your uploaded learning materials.

| Topic in this guide | Relevant uploaded material |
|---|---|
| microservices are cohesive and decoupled; single responsibility | `SOFT8026 - 01 - Introduction to Microservices.pdf` — “Microservices” fileciteturn1file0 |
| smart endpoints, dumb pipes | `SOFT8026 - 01 - Introduction to Microservices.pdf` — “Microservices”; `SOFT8026 – 02 - The Architect.pdf` — “Smart endpoints, dumb pipes” fileciteturn1file0 fileciteturn1file1 |
| out-of-process communication and contracts | `SOFT8026 - 01 - Introduction to Microservices.pdf` — “Interfaces” fileciteturn1file0 |
| hexagonal architecture prevents business logic from bleeding across layers | `SOFT8026 - 01 - Introduction to Microservices.pdf` — “Hexagonal Architecture”; `Hexagonal.pdf` fileciteturn1file0 fileciteturn1file2 |
| architect focuses on what happens between services | `SOFT8026 – 02 - The Architect.pdf` — “What to worry about” fileciteturn1file1 |
| health monitoring, heartbeat, protection | `SOFT8026 – 02 - The Architect.pdf` — “Health Monitoring” fileciteturn1file1 |
| Docker basics for service packaging | `SOFT8026 - Tutorial 01.pdf` — “Part 1 Installing Docker and Running some Containers” fileciteturn1file3 |
| gRPC contracts and language-agnostic design | `SOFT8026 - Tutorial 01.pdf` — “Part 2 – Getting started with gRPC”, “More Python-gRPC Basics”, “Conclusion” fileciteturn1file3 |
| orchestration, scaling, resilience, observability | `SOFT8026 - 01 - Introduction to Microservices.pdf` learning outcomes and assessment notes fileciteturn1file0 |

---

## Final note

This guide is intentionally designed as a **methodological companion** to implementation work. It should be used in the following order:

1. read Sections 4–8 to understand the architecture;
2. follow Section 17 as the build sequence;
3. use Sections 18–20 while coding;
4. use Sections 21–22 for verification;
5. use Appendix B when writing your academic explanation or reflective report.

