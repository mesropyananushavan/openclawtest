# Backend Scaffold Plan — HotelOps Mini V1

## 1. Краткий вывод

Для **Mini V1** backend нужно строить не как “полный PMS”, а как **устойчивый операционный каркас**: multi-tenant база, базовый auth, справочники объекта размещения, инвентарь номеров, бронирования, гости, платежные записи, housekeeping-задачи и audit trail.

Цель первой итерации — получить **рабочий backend foundation**, на котором команда сможет быстро собирать UI и следующие бизнес-фичи без переделки модели данных и прав доступа.

---

## 2. Что должен содержать backend scaffold в первой итерации

### Обязательная основа
- **Modular monolith structure** в Next.js/TypeScript
- **PostgreSQL + Prisma** с первой production-ready схемой
- **Tenant isolation** на уровне hotel/property
- **Migration pipeline**
- **Seed data** для demo/dev среды
- **Validation layer** для входных данных
- **Error model** и единый API response format
- **Auth + RBAC**
- **Audit fields / audit log**
- **Soft delete** там, где это оправдано
- **Basic observability**
  - request logging
  - error logging
  - health check
- **Environment config**
- **Idempotent business operations** для критичных действий (создание брони, check-in/check-out, платежные записи)

### Организационная структура backend
Рекомендуемые backend-модули в коде:
- `auth`
- `organization / hotels`
- `rooms`
- `guests`
- `reservations`
- `payments`
- `housekeeping`
- `staff / users`
- `audit`
- `shared` (types, validation, errors, db utils, permissions)

---

## 3. Какие модули делаем первыми

### P0 — foundation
1. **Auth & Users**
2. **Hotels / Properties / Settings**
3. **Rooms & Room Types**
4. **Guests**
5. **Reservations**
6. **Roles / Permissions**
7. **Audit / Activity Log**

### P1 — operations basic
8. **Payments / Folio-lite**
9. **Housekeeping tasks**
10. **Dashboard aggregates / occupancy summaries**

### Почему именно так
Потому что ядро mini PMS для small hotels — это:
- кто работает в системе
- каким объектом он управляет
- какие есть номера
- кто гость
- какая бронь
- какой статус размещения
- какие базовые деньги/операции были зафиксированы

Без этого нет operational core.

---

## 4. Какие Prisma models нужны сначала

### Tenant / org layer
- `Hotel`
- `HotelSettings`
- `User`
- `UserHotelAccess`
- `Role`

### Room inventory
- `RoomType`
- `Room`
- `RoomStatusHistory` *(optional, but strongly recommended early)*

### Guests & bookings
- `Guest`
- `Reservation`
- `ReservationGuest` *(если допускаем many-to-many / несколько гостей в брони)*
- `Stay` *(желательно, чтобы отделить бронь от фактического проживания)*
- `ReservationStatusHistory`

### Finance
- `Payment`
- `Charge` *(если нужен folio-lite с минимальной детализацией)*
- `PaymentMethod`

### Operations
- `HousekeepingTask`
- `HousekeepingTaskComment` *(optional for V1)*

### Audit / system
- `AuditLog`
- `Session` / `RefreshToken` *(если stateful auth)*
- `OutboxEvent` *(optional, если закладываем eventing later)*

### Минимальные enum’ы
- `UserRole`
- `ReservationStatus`
- `StayStatus`
- `RoomStatus`
- `PaymentStatus`
- `PaymentMethodType`
- `HousekeepingTaskStatus`

### Что важно в модели данных
Практически каждая бизнес-сущность должна иметь:
- `id`
- `hotelId`
- `createdAt`
- `updatedAt`
- `createdBy` *(где уместно)*
- `updatedBy` *(опционально)*
- `deletedAt` *(для soft delete, где нужно)*

---

## 5. Какие API / server actions нужны сначала

Лучше стартовать с **server actions / route handlers** как с внутреннего API слоя, сохраняя явные contracts.

## API/contracts — минимальный набор

### Auth
- `POST /auth/login`
- `POST /auth/logout`
- `GET /auth/me`

### Hotel / settings
- `GET /hotels/current`
- `PATCH /hotels/current`
- `GET /hotels/current/settings`
- `PATCH /hotels/current/settings`

### Users / staff
- `GET /staff`
- `POST /staff`
- `PATCH /staff/:id`
- `PATCH /staff/:id/role`
- `PATCH /staff/:id/active`

### Rooms
- `GET /room-types`
- `POST /room-types`
- `PATCH /room-types/:id`
- `GET /rooms`
- `POST /rooms`
- `PATCH /rooms/:id`
- `PATCH /rooms/:id/status`

### Guests
- `GET /guests`
- `POST /guests`
- `GET /guests/:id`
- `PATCH /guests/:id`

### Reservations
- `GET /reservations`
- `POST /reservations`
- `GET /reservations/:id`
- `PATCH /reservations/:id`
- `POST /reservations/:id/confirm`
- `POST /reservations/:id/check-in`
- `POST /reservations/:id/check-out`
- `POST /reservations/:id/cancel`

### Payments
- `GET /reservations/:id/payments`
- `POST /reservations/:id/payments`
- `POST /reservations/:id/charges`
- `GET /payments`

### Housekeeping
- `GET /housekeeping/tasks`
- `POST /housekeeping/tasks`
- `PATCH /housekeeping/tasks/:id`
- `POST /housekeeping/tasks/:id/complete`

### Audit / activity
- `GET /activity` *(admin/manager only)*

## Business logic — критично с первого дня
Нужно сразу зафиксировать правила:
- номер нельзя дважды забронировать на пересекающиеся даты
- check-in только для допустимых статусов
- check-out только после активного stay/check-in
- отмененная бронь не может быть checked-in
- платежи и начисления должны быть привязаны к hotel + reservation
- изменения статуса логируются

---

## 6. Какие auth / roles нужны в первой backend-итерации

### Auth
Для V1 достаточно:
- **email + password**
- secure session / JWT + refresh strategy
- password reset можно отложить, но лучше хотя бы заложить модель/token flow

### Multi-tenant access
Пользователь может иметь доступ к одному или нескольким объектам через:
- `UserHotelAccess`
- роль задается в контексте конкретного `hotelId`

### Минимальные роли
1. **Owner**
   - полный доступ
   - управление staff, settings, billing-like operations later

2. **Manager**
   - бронирования
   - гости
   - номера
   - housekeeping
   - платежные записи
   - просмотр отчетных summary

3. **Receptionist**
   - гости
   - бронирования
   - check-in/check-out
   - ограниченные платежные операции

4. **Housekeeper**
   - только housekeeping tasks
   - просмотр assigned room statuses

### На старте не нужен слишком granular RBAC
Не надо строить permission matrix на 50 действий.
Для первой итерации достаточно:
- role-based guards
- несколько явных permission checks на sensitive actions

---

## 7. Что intentionally не делать в первой backend-итерации

### Не делать в V1 scaffold
- channel manager integrations (Booking.com, Airbnb, Expedia)
- dynamic pricing / revenue management
- accounting-grade folio / invoicing engine
- document OCR / passport scanning
- messaging center / WhatsApp / SMS automation
- advanced reporting / BI
- multi-property HQ dashboard
- housekeeping automation rules engine
- task scheduler-heavy architecture
- event bus / microservices
- public booking engine
- rate plans / seasonal pricing / restrictions matrix
- complex discounts / promo engine
- full-blown notifications framework
- localization complexity beyond basic i18n readiness
- file storage-heavy features
- offline mode

### Почему
Для сегмента 5–40 rooms сначала нужна **операционная надежность**, а не platform breadth.

---

## 8. Порядок backend delivery по шагам

### Step 1 — Project foundation
- app/module structure
- DB connection
- Prisma setup
- migrations
- env schema
- logging
- error handling
- validation helpers

### Step 2 — Auth + RBAC + tenant context
- user model
- hotel model
- role binding
- auth flow
- current user/current hotel resolution
- route/server-action guards

### Step 3 — Core inventory
- room types
- rooms
- room statuses
- basic settings

### Step 4 — Guest + reservation domain
- guest CRUD
- reservation CRUD
- status transitions
- overlap validation
- occupancy-related queries

### Step 5 — Stay operations
- check-in
- check-out
- room assignment logic
- reservation/stay state consistency

### Step 6 — Payment records (lite)
- charges
- payments
- reservation balance calculation
- payment auditability

### Step 7 — Housekeeping basics
- task creation
- assignment
- completion
- room cleaning status sync

### Step 8 — Audit + reporting basics
- activity log
- simple summary queries:
  - arrivals today
  - departures today
  - occupied rooms
  - dirty/clean rooms
  - unpaid balances

### Step 9 — Seeds + test coverage + docs
- seed demo hotel
- seed staff/users/rooms/reservations
- integration tests for critical flows
- backend README / contracts doc

---

## 9. Definition of done для backend scaffold

Backend scaffold можно считать готовым, если выполнено следующее:

### Data model
- Prisma schema покрывает core сущности
- migrations применяются cleanly
- есть seed для demo/dev

### API/contracts
- реализованы базовые CRUD и status actions
- есть единый contract/validation format
- ошибки типизированы и предсказуемы

### Security
- auth работает стабильно
- tenant isolation enforced
- роли ограничивают доступ корректно

### Business logic
- нет double booking на одни даты и номер
- check-in/check-out работают через валидные transition rules
- платежные записи не теряются и привязаны к reservation/hotel
- audit log фиксирует ключевые действия

### Engineering readiness
- модули разделены по доменам
- есть базовые integration tests на core flows
- код готов к наращиванию без рефакторинга всей схемы
- backend documented enough for parallel frontend work

---

## 10. Финальная рекомендация

Для **HotelOps Mini V1** правильный старт — это **не широкий backend**, а **строгий core around reservations + stay operations + room inventory + staff access**.

Рекомендация:
- строить **modular monolith**
- держать **Prisma schema максимально ясной**
- сразу заложить **tenant boundaries, RBAC, audit, status transitions**
- payments и housekeeping делать в **lite-формате**, без попытки превратить V1 в enterprise PMS

Если совсем коротко:

**первый backend должен уметь безопасно хранить объект, номера, пользователей, гостей, брони, статусы проживания и базовые платежные операции — и делать это предсказуемо, расширяемо и без архитектурного долга.**
