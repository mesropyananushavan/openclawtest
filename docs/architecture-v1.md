# Architecture Doc — HotelOps Mini V1

## 1. Краткий вывод

Для **HotelOps Mini V1** оптимально делать:

- **web-first SaaS**
- **modular monolith**
- **одна база PostgreSQL**
- без микросервисов
- без сложных OTA-интеграций
- без mobile app на старте

Фокус V1:
- брони
- заселение / выселение
- статусы номеров
- housekeeping
- оплаты / долги
- daily dashboard

Главный принцип:

> если фича не помогает сегодня заселить гостя, убрать номер или закрыть оплату — она не нужна в V1.

---

## 2. Scope V1

### Что входит

#### Property setup
- объект
- типы номеров
- номера
- базовая цена
- пользователи и роли

#### Reservations
- создание / редактирование брони
- источник брони
- даты
- гость
- статус
- заметки

#### Front desk
- check-in
- check-out
- перенос номера
- список проживающих

#### Room operations
- статусы номеров
- housekeeping board
- простые задачи по уборке

#### Payments
- начисление за проживание
- оплата
- остаток к оплате
- simple folio / ledger

#### Calendar & dashboard
- календарь загрузки
- arrivals today
- departures today
- unpaid stays
- dirty rooms

#### Basic reports
- occupancy snapshot
- arrivals / departures
- revenue by day
- unpaid balances

#### Audit
- кто изменил бронь / статус / оплату

### Что не входит
- channel manager
- Booking.com / Airbnb bidirectional integrations
- booking engine на сайт
- dynamic pricing
- POS / restaurant
- сложная бухгалтерия
- loyalty / CRM automation
- mobile app
- enterprise multi-property

---

## 3. Системные модули

1. **Auth & Access**
   - login
   - роли
   - изоляция по property

2. **Property Configuration**
   - объект
   - комнаты
   - room types
   - базовые настройки

3. **Reservation Management**
   - бронь
   - статус
   - гость
   - source tracking

4. **Stay / Front Desk**
   - check-in
   - in-house guest list
   - room move
   - check-out

5. **Room Operations**
   - room state machine
   - housekeeping status
   - cleaning queue

6. **Billing & Payments**
   - charges
   - payments
   - balance
   - folio

7. **Dashboard & Reporting**
   - today dashboard
   - occupancy / revenue
   - CSV export

8. **Audit & Activity Log**
   - лог важных действий

---

## 4. Рекомендованный стек

### Рекомендуемый вариант
- **Frontend:** Next.js + React + TypeScript
- **Backend:** Next.js API routes / server actions
- **DB:** PostgreSQL
- **ORM:** Prisma
- **Auth:** Auth.js / Clerk / Supabase Auth
- **UI:** Tailwind + shadcn/ui
- **Hosting:** Vercel + managed Postgres
- **Monitoring:** Sentry
- **Storage:** S3-compatible позже, если понадобится

### Почему
- быстрее старт
- один стек
- меньше DevOps-сложности
- удобно для пилота

---

## 5. High-level architecture

### Подход
**Modular monolith + single PostgreSQL database**

### Логика

```text
[Web App]
   |
   v
[Backend Application Layer]
 - Auth
 - Reservations
 - Stays
 - Rooms
 - Billing
 - Reports
 - Audit
   |
   v
[PostgreSQL]
```

### Принципы
- один deployable unit
- tenant isolation по `property_id`
- вся критичная бизнес-логика на backend
- audit для важных действий
- простые state transitions

---

## 6. Основные сущности данных

### Tenant / Property
- Organization
- Property
- User
- UserRole

### Inventory
- RoomType
- Room
- RatePlan
- RoomStatusLog

### Guest / Reservation
- Guest
- Reservation
- ReservationGuest
- ReservationRoomAssignment
- ReservationNote
- BookingSource

### Stay Operations
- Stay
- CheckInRecord
- CheckOutRecord
- HousekeepingTask

### Billing
- Folio
- Charge
- Payment
- PaymentAllocation

### Reporting / Audit
- AuditLog
- ActivityEvent

---

## 7. Базовые статусы

### Reservation.status
- pending
- confirmed
- checked_in
- checked_out
- cancelled
- no_show

### Room.status
- vacant_clean
- vacant_dirty
- occupied
- out_of_service

### Payment.status
- unpaid
- partially_paid
- paid
- refunded

---

## 8. Core user flows

### 1. Create reservation
- выбрать даты
- увидеть доступные номера
- создать бронь
- указать гостя, цену, источник
- система обновляет availability

### 2. Check-in
- открыть бронь или walk-in
- назначить номер
- подтвердить гостя
- отметить заезд
- номер становится `occupied`

### 3. Check-out
- открыть stay
- проверить charges/payments
- закрыть баланс
- сделать check-out
- номер становится `vacant_dirty`

### 4. Housekeeping cycle
- после check-out номер dirty
- housekeeping видит задачу
- после уборки отмечает clean
- номер снова доступен

### 5. Payment handling
- начисления по брони
- добавить payment
- пересчитать balance
- dashboard показывает unpaid stays

### 6. Daily dashboard
Пользователь открывает dashboard и видит:
- arrivals today
- departures today
- in-house guests
- dirty rooms
- unpaid balances
- occupancy today

---

## 9. Главные риски

1. **Scope creep**  
   попытка сделать “маленький enterprise PMS”

2. **Сложная availability logic**  
   если залезть в split stays, groups и overbooking

3. **Плохой UX ресепшена**  
   если слишком много кликов и медленный UI

4. **Нечёткие статусы**  
   без строгих transitions начнётся хаос

5. **Multi-tenant leakage**  
   нужно жёстко фильтровать всё по `property_id`

6. **Недооценка локальных процессов**  
   надо поддерживать manual-first сценарии

7. **Перегруженные отчёты**  
   в V1 только operational reporting

---

## 10. Delivery plan по неделям

### Week 1 — Foundation
- scope freeze
- domain model
- DB schema
- auth + roles
- property/room setup
- base UI shell
- deployment pipeline

### Week 2 — Reservations core
- reservation CRUD
- guest CRUD
- room assignment
- statuses
- availability basics
- calendar/list MVP

### Week 3 — Front desk operations
- check-in / check-out
- stay model
- in-house list
- room status transitions
- room move
- notes/activity log

### Week 4 — Billing + Housekeeping
- charges/payments/balance
- folio view
- housekeeping board
- arrivals/departures dashboard
- unpaid balances

### Week 5 — Hardening & pilot prep
- audit log
- edge cases
- permissions
- simple reports
- bug fixing
- seed/demo data
- onboarding flow

### Week 6 — Buffer / pilot support
- UAT fixes
- performance cleanup
- UX simplification
- monitoring
- pilot launch support

---

## 11. Финальная рекомендация

### Делать так:
- **Next.js + TypeScript + PostgreSQL + Prisma**
- **modular monolith**
- **focus on daily hotel operations**

### Не делать сейчас:
- тяжёлые интеграции
- mobile app
- enterprise complexity
- слишком широкий scope
