# Frontend Scaffold Plan — HotelOps Mini V1

## 1. Краткий вывод

Для первой итерации нужен не “красивый полный продукт”, а **устойчивый frontend scaffold**, на котором быстро собираются основные операционные сценарии отеля: вход, обзор, бронирования, гости, номера, задачи и базовые настройки.

Цель V1 frontend scaffold:
- быстро запустить core workflows для отеля 5–40 номеров,
- задать единый UI/UX-каркас,
- минимизировать хаос в state, routing и формах,
- подготовить основу для дальнейшего расширения без раннего усложнения.

---

## 2. Что должен содержать frontend scaffold в первой итерации

### Архитектурно
- **Next.js App Router**
- **TypeScript strict mode**
- **Tailwind + shadcn/ui**
- модульная структура по доменам, а не по типам файлов
- единый layout для authenticated-зоны
- базовая design token / theme foundation
- role-aware navigation
- базовая auth-обвязка на frontend
- API client layer
- единый подход к forms / validation / loading / errors / empty states

### На уровне foundation
- `app/` + route groups
- `features/` или `modules/` по доменам:
  - auth
  - dashboard
  - reservations
  - guests
  - rooms
  - housekeeping/tasks
  - settings
- `shared/ui`, `shared/lib`, `shared/api`, `shared/config`
- глобальные providers:
  - auth/session
  - query client
  - toaster
  - theme (если нужен)
- reusable page shell:
  - header
  - sidebar
  - page title
  - filters/actions bar
  - content states

### Обязательно сразу
- skeleton/loading states
- error boundary / error screen pattern
- empty state pattern
- table/list/card patterns
- modal/drawer pattern
- form pattern
- date & currency formatting
- responsive behavior для desktop-first, usable tablet secondary

---

## 3. Какие страницы/разделы делаем первыми

### Приоритет 1 — каркас продукта
1. **Login / Sign-in**
2. **App Layout**
   - sidebar
   - topbar
   - workspace header
3. **Dashboard**
   - today overview
   - arrivals / departures
   - occupancy snapshot
   - open tasks

### Приоритет 2 — core operations
4. **Reservations**
   - список бронирований
   - фильтры
   - карточка / drawer бронирования
   - создание / редактирование брони
5. **Rooms**
   - список комнат
   - статус комнаты
   - базовый room view
6. **Guests**
   - список гостей
   - guest profile basic

### Приоритет 3 — daily operations
7. **Housekeeping / Tasks**
   - список задач
   - статусы
   - назначение ответственного
8. **Settings (минимум)**
   - hotel profile
   - room types / rooms
   - users / roles basic

### Не в первой волне
- сложный календарь / drag-and-drop planning board
- billing/accounting
- analytics suite
- channel manager UI
- многошаговый onboarding wizard

---

## 4. Какие UI-модули и компоненты нужны сначала

## Базовые layout-компоненты
- AppSidebar
- AppHeader
- PageContainer
- PageTitle / SectionHeader
- ActionBar
- Breadcrumbs (если реально нужны, не обязательно в V1)

## Data display
- DataTable
- FilterBar
- StatusBadge
- InfoCard / KPI Card
- EmptyState
- ErrorState
- Skeleton blocks
- EntitySummaryCard

## Forms
- FormField wrappers
- TextInput / PhoneInput
- Select
- DatePicker / DateRange
- Textarea
- Checkbox / Switch
- Form actions footer
- Inline validation / field hints

## Domain-first components
- ReservationStatusBadge
- ReservationForm
- ReservationList
- ReservationDrawer / ReservationDetailsPanel
- GuestMiniCard
- RoomStatusCard
- RoomStatusBadge
- TaskList / TaskCard

## Overlay / feedback
- Modal / Dialog
- Drawer / Sheet
- Confirm action dialog
- Toast notifications

## Utility
- Search input
- Pagination
- Tabs
- Command-style quick switcher можно отложить, не обязателен

---

## 5. Какие пользовательские роли и UX-сценарии учитывать сразу

## Роли
Минимально учитывать 3 роли:

1. **Owner / Manager**
   - видит все разделы
   - управляет бронированиями, комнатами, пользователями, настройками

2. **Reception / Front Desk**
   - работает с бронированиями, гостями, check-in/check-out, статусами

3. **Housekeeping / Operations Staff**
   - видит задачи и статусы комнат
   - не видит лишние административные разделы

## UX-сценарии, которые надо заложить сразу
1. Войти и быстро понять ситуацию на сегодня
2. Найти бронирование по имени / дате / статусу
3. Создать новое бронирование без перегруженной формы
4. Открыть карточку гостя и связанное бронирование
5. Посмотреть статус комнат
6. Обновить статус задачи / уборки в 1–2 клика
7. Понять, что происходит, если данных нет / сеть упала / операция сохранения идет

## UX-принципы для сегмента small hotels
- минимум кликов
- понятные статусы
- крупные actionable controls
- без перегруженных enterprise-экранов
- приоритет “today operations”, а не глубоких отчетов

---

## 6. Какой state/data fetching подход выбрать сначала

## Рекомендуемый подход
### Server state
- **TanStack Query**
  - fetch lists/details
  - caching
  - refetch
  - optimistic update только точечно

### Client/UI state
- локальный state через **React hooks**
- глобальный UI state только для действительно shared вещей:
  - auth/session
  - sidebar state
  - active hotel/workspace context
- если нужен lightweight global store — **Zustand**, но без раннего разрастания

### Forms
- **React Hook Form**
- schema validation через **Zod**

### API layer
- typed API client
- domain-based query keys
- отдельные adapters/mappers между API model и UI model при необходимости

## Чего избегать сначала
- большой global store “на всё”
- Redux ради будущего
- чрезмерный SSR/CSR mix без нужды
- сложная client-side event architecture
- realtime как обязательную основу

---

## 7. Что intentionally не делать в первой frontend-итерации

Не делать специально, чтобы не размыть старт:

- сложную визуальную бронь-сетку / calendar grid как основной экран
- drag-and-drop планирование
- advanced permissions matrix
- offline-first
- realtime websockets everywhere
- i18n framework с множеством локалей, если реально нужен только один стартовый язык/набор
- белый label / multi-brand theme system
- тяжёлую аналитическую reporting UI
- deep customization per hotel
- mobile app UX внутри web с попыткой покрыть все случаи
- избыточную component library до появления реальных повторов

---

## 8. Порядок frontend delivery по шагам

## Step 1. Foundation
- project structure
- routing skeleton
- app layout
- design primitives
- auth guards
- query/form/toast providers
- error/loading/empty conventions

## Step 2. Dashboard shell
- today dashboard
- KPI cards
- arrivals/departures/tasks widgets
- mocked or integrated data contracts

## Step 3. Reservations MVP
- reservation list
- filters
- reservation details drawer/page
- create/edit reservation form

## Step 4. Rooms + room statuses
- room list
- room status cards/table
- quick status update UI

## Step 5. Guests MVP
- guest list
- guest detail basic
- linking guest ↔ reservations

## Step 6. Housekeeping / Tasks
- tasks list
- task status transitions
- assignment UI basic

## Step 7. Settings minimal
- hotel profile
- rooms / room types basic
- users / role assignment basic UI

## Step 8. Hardening pass
- responsive cleanup
- accessibility pass
- edge states
- form UX cleanup
- QA with realistic hotel scenarios

---

## 9. Definition of done для frontend scaffold

Frontend scaffold можно считать готовым, если:

### Structure
- есть понятная модульная структура проекта
- добавление нового доменного модуля не ломает архитектуру
- routing и layout стандартизированы

### UX foundation
- у всех основных экранов есть:
  - loading state
  - empty state
  - error state
  - success feedback
- навигация и доступ по ролям предсказуемы

### Core screens
- работают экраны:
  - login
  - dashboard
  - reservations
  - rooms
  - guests
  - tasks
  - settings basic

### UI consistency
- компоненты повторно используются, а не копируются
- формы собраны по одному паттерну
- статусы, badges, actions оформлены единообразно

### Data layer
- есть единый API/query approach
- нет хаотичного fetch в компонентах
- формы валидируются единым способом

### Delivery readiness
- scaffold готов для параллельной разработки фич
- frontend команда понимает, куда добавлять новые страницы, компоненты и запросы
- продукт можно показать как рабочий MVP shell, а не как набор несвязанных экранов

---

## 10. Финальная рекомендация

Для **HotelOps Mini V1** лучший старт — это **desktop-first operational scaffold**, сфокусированный на 4 core domains: **Dashboard, Reservations, Rooms, Guests**, с добавлением **Tasks** как базового operational слоя.

Правильный приоритет:
1. сначала каркас и единые UX-паттерны,
2. затем reservation flow,
3. затем room/guest/task modules,
4. и только потом сложные визуальные сценарии.

Если сделать первую итерацию именно так, команда получит:
- быстрый запуск разработки,
- согласованный frontend foundation,
- меньше переделок во второй фазе,
- понятную базу для расширения в полноценный PMS.

**Итоговая рекомендация:**
не пытаться в V1 frontend сразу строить “полный PMS”; строить **операционный shell с сильной reservation-centric основой**, на котором удобно и безопасно наращивать продукт дальше.
