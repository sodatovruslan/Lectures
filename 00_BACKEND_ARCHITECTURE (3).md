# Bon Appetit — Бэкенд-архитектура (общий документ команды)

> Система доставки еды. 3 микросервиса + API Gateway. FastAPI, PostgreSQL (база на сервис), JWT.
> Этот файл — главный документ: как сервисы связаны и как они берут данные друг у друга.
> **Обновлённый общий контракт API — в конце файла. Менять его можно только по согласованию всей команды.**

---

## 1. Структура монорепозитория и общая схема системы

Каждый сервис — это **пара frontend + backend**, у каждого студента свой полноценный вертикальный
срез продукта. Gateway — отдельная папка в корне, единая точка входа для всех фронтендов.

```
Bon-Appetit/
├── User-services/
│   ├── frontend/          <-- Интерфейс пользователя (Личный кабинет, профиль)
│   └── backend/           <-- Логика (База данных пользователей, авторизация)
├── Restaurant-services/
│   ├── frontend/          <-- Панель для ресторанов (Добавление блюд, меню)
│   └── backend/           <-- Логика (База данных ресторанов и меню)
├── Order-services/
│   ├── frontend/          <-- Экран отслеживания заказа для клиента и курьера
│   └── backend/           <-- Логика (Создание заказа, оплата, статус доставки)
└── gateway/               <-- Единая точка входа (Маршрутизатор запросов)
```

В отличие от исходного ТЗ, в проекте **используется API Gateway**. Все три фронтенда ходят
только на Gateway (`:8000`), а Gateway маршрутизирует запросы в нужный бэкенд.
Межсервисные запросы тоже идут через Gateway — так все связи между сервисами видны в одном месте.

```
   User-services/     Restaurant-services/   Order-services/
     frontend             frontend              frontend
   (личный кабинет)   (панель ресторана)   (отслеживание заказа)
          \                   |                   /
           \                  v                  /
            `──────> ┌──────────────────┐ <────'
                     │   API Gateway    │  :8000
                     │  (FastAPI+httpx) │
                     └───┬─────┬─────┬──┘
            /api/auth/*  │     │     │  /api/orders/*
            /api/users/* │     │     │
                         │     │ /api/restaurants/*
                         v     v     v
              ┌──────────┐ ┌────────────┐ ┌──────────┐
              │ User-    │ │ Restaurant-│ │ Order-   │
              │ services │ │ services   │ │ services │
              │ backend  │ │ backend    │ │ backend  │
              │ :8001    │ │ :8002      │ │ :8003    │
              └────┬─────┘ └─────┬──────┘ └────┬─────┘
                   │             │             │
              users_db      restaurants_db  orders_db
              (PostgreSQL)  (PostgreSQL)    (PostgreSQL)
                                 │
                              Redis (Этап 2, кэш поиска)
```

Межсервисные вызовы (все через Gateway, маршруты `/internal/*`):

```
Order Service ──> Gateway ──> User Service        GET  /internal/users/{id}            (заказ: проверить пользователя)
Order Service ──> Gateway ──> Restaurant Service  POST /internal/menu-items/batch      (заказ: проверить позиции и цены)
Order Service ──> Gateway ──> Restaurant Service  GET  /internal/restaurants/{id}      (заказ: проверить ресторан)
Order Service ──> Gateway ──> User Service        GET  /internal/couriers/available    (Этап 2: найти курьера)
Order Service ──> Gateway ──> User Service        PATCH /internal/couriers/{id}/status (Этап 2: занять/освободить курьера)
Order Service ──> SMTP (Mailtrap)                 email-уведомления о статусах (Этап 2)
```

Правила:
- Сервисы **никогда** не ходят в чужую БД. Только HTTP через Gateway.
- Внешние запросы (от фронтенда) идут на `/api/...`, внутренние (сервис→сервис) — на `/internal/...`.
- `/internal/*` защищён заголовком `X-Internal-Token` (общий секрет из `.env`), снаружи Gateway эти маршруты не открывает для фронтенда без токена.

## 2. Роль API Gateway

Gateway — маленькое FastAPI-приложение (без своей БД), которое:

1. **Маршрутизирует** запросы по префиксу пути (таблица ниже) с помощью `httpx.AsyncClient`.
2. **Проверяет JWT один раз** на внешних маршрутах и прокидывает в сервис заголовки
   `X-User-Id` и `X-User-Role` — сервисам не нужно самим декодировать токен на каждый запрос
   (но секрет у них есть, для подстраховки можно проверять и локально).
3. **Защищает внутренние маршруты**: запросы на `/internal/*` пропускает только с валидным `X-Internal-Token`.
4. Возвращает `503` в едином формате ошибки, если нижестоящий сервис недоступен.

### Таблица маршрутизации

| Префикс на Gateway        | Куда идёт                | Аутентификация      |
|---------------------------|--------------------------|---------------------|
| `POST /api/auth/register` | User Service `:8001`     | нет                 |
| `POST /api/auth/login`    | User Service `:8001`     | нет                 |
| `POST /api/auth/refresh`  | User Service `:8001`     | refresh-токен       |
| `/api/users/*`            | User Service `:8001`     | JWT                 |
| `/api/couriers/*`         | User Service `:8001`     | JWT (role=admin)    |
| `/api/restaurants/*`      | Restaurant Service `:8002`| GET — без JWT; POST/PUT/PATCH — JWT (admin) |
| `/api/menu-items/*`       | Restaurant Service `:8002`| JWT (admin)        |
| `/api/orders/*`           | Order Service `:8003`    | JWT                 |
| `/internal/users/*`, `/internal/couriers/*` | User Service | `X-Internal-Token` |
| `/internal/restaurants/*`, `/internal/menu-items/*` | Restaurant Service | `X-Internal-Token` |
| `/internal/orders/*`      | Order Service            | `X-Internal-Token`  |

**Кто делает Gateway:** Студент 1 (User Service у него самый компактный, а Gateway тесно связан с JWT-аутентификацией, которой он владеет).

## 3. Как сервисы берут данные друг у друга — по шагам

### Сценарий «Создание заказа» (главная цепочка проекта)

```
1. Фронтенд:  POST /api/orders  (JWT в Authorization) ──> Gateway
2. Gateway:   проверил JWT, добавил X-User-Id: 1, X-User-Role: customer ──> Order Service
3. Order Service:
   a) GET  {GATEWAY}/internal/users/1                     ── существует ли пользователь? роль customer?
   b) GET  {GATEWAY}/internal/restaurants/5               ── существует ли ресторан?
   c) POST {GATEWAY}/internal/menu-items/batch            ── одним запросом: [20, 21] → цены + available
   d) Считает total_price по ценам ИЗ ОТВЕТА (не из запроса фронтенда!) как Decimal
   e) INSERT в свою orders_db со status='created'
4. Ответ по контракту 4.3 возвращается через Gateway фронтенду
```

### Сценарий «Назначение курьера» (Этап 2)

```
1. PATCH /api/orders/55/status {"status": "delivering"} ──> Gateway ──> Order Service
2. Order Service: GET  {GATEWAY}/internal/couriers/available   ── список свободных курьеров
3. Order Service: PATCH {GATEWAY}/internal/couriers/7/status {"courier_status": "busy"}
4. Order Service: сохраняет courier_id=7, статус delivering, шлёт email по SMTP
5. При переходе в delivered: PATCH .../couriers/7/status {"courier_status": "available"}
```

### Ключевой принцип

Каждый сервис — **единственный владелец своих данных**. Другие сервисы не хранят чужие данные,
а запрашивают их по HTTP в момент необходимости. Исключение — «снимок» позиций заказа
(`items` JSONB в Order Service): название и цена копируются в заказ намеренно, потому что цена
в ресторане может измениться, а заказ должен помнить цену на момент покупки.

## 4. Обработка сбоев межсервисных вызовов

- Все вызовы через `httpx.AsyncClient` с `timeout=5` секунд.
- Если нижестоящий сервис вернул 404 — это бизнес-ошибка (`USER_NOT_FOUND`, `RESTAURANT_NOT_FOUND`), отдаём 404/422.
- Если сервис недоступен (ConnectError/Timeout) — 1–2 повтора (retry), затем `503 SERVICE_UNAVAILABLE` в едином формате ошибки. Никогда не падаем с голым 500.

## 5. Архитектура каждого бэкенда (единая для всех троих)

Все три бэкенда и Gateway пишутся в одном стиле — как в референс-проекте `Exam 1/Backend`:
**плоская модульная структура**: каждый бизнес-домен — отдельный пакет с `models.py`, `schemas.py`,
`crud.py`, `routes.py`; общие вещи — в корне. Такая структура лежит внутри папки `backend/`
каждого сервиса (`User-services/backend/`, `Restaurant-services/backend/`, `Order-services/backend/`).

```
<Имя>-services/backend/
├── main.py            # FastAPI(), CORS, include_router() всех модулей
├── database.py        # async engine, AsyncSessionLocal, get_db(), Base
├── config.py          # load_dotenv(), чтение настроек из .env
├── alembic/           # миграции (versions/)
├── alembic.ini
├── seed_data.py       # скрипт заполнения тестовыми данными
├── requirements.txt
├── .env.example
├── Dockerfile
└── <Домен>/           # например User/, Restaurant/, Order/
    ├── __init__.py
    ├── models.py      # SQLAlchemy-модели
    ├── schemas.py     # Pydantic-схемы (строго по контракту!)
    ├── crud.py        # работа с БД
    └── routes.py      # APIRouter с эндпоинтами
```

Дополнительные файлы там, где нужны (по образцу Exam 1):
- `User/security.py`, `User/auth.py`, `User/permissions.py` — JWT, хеширование, зависимости ролей;
- `Order/clients.py` — httpx-клиенты к Gateway (аналог `services/` из ТЗ);
- `Restaurant/cache.py` — Redis-кэш (Этап 2).

## 5.1 Запуск: локально без Docker, на сервере — с Docker

`Dockerfile` в каждом сервисе (и в `gateway/`) **обязательно создаётся** — это часть сдачи проекта,
понадобится при деплое на сервер. Но **локально во время разработки Docker не используется**:

- каждый студент поднимает свой бэкенд напрямую: `uvicorn main:app --reload --port 800X` внутри
  своей папки `backend/` (виртуальное окружение — как в `Exam 1/Backend/.venv`);
- PostgreSQL и Redis для локальной разработки ставятся на машину напрямую (или через отдельный,
  «локальный» compose только для БД — без сборки самих сервисов), а не через `docker compose up --build`
  всего проекта;
- фронтенды каждого сервиса тоже запускаются локально своим dev-сервером и ходят на Gateway,
  который тоже поднят локально (`uvicorn main:app --port 8000`);
- `docker-compose.yml` из раздела 7 собирается и проверяется **только на этапе деплоя на сервер**,
  не как часть повседневной разработки.

Это не меняет контракт API и структуру сервисов — только то, как поднимается окружение.

## 6. Стек (без изменений из ТЗ)

Python 3.12, FastAPI, SQLAlchemy 2.0 async + asyncpg, Alembic, PostgreSQL (база на сервис),
Pydantic v2, httpx, JWT (PyJWT/python-jose) + passlib[bcrypt], Redis (Этап 2),
aiosmtplib (Этап 2), pytest + pytest-httpx, Docker + docker-compose, ruff + black.

Деньги — только `Decimal` / `NUMERIC(10,2)`. Ошибки — только в едином формате:

```json
{ "error": { "code": "MENU_ITEM_UNAVAILABLE", "message": "Позиция меню временно недоступна", "status": 409 } }
```

## 7. docker-compose (Этап 1, с Gateway) — только для деплоя на сервер, не для локальной разработки

```yaml
services:
  gateway:
    build: ./gateway
    ports: ["8000:8000"]
    environment:
      - USER_SERVICE_URL=http://user-service:8001
      - RESTAURANT_SERVICE_URL=http://restaurant-service:8002
      - ORDER_SERVICE_URL=http://order-service:8003
      - JWT_SECRET_KEY=change-me
      - INTERNAL_TOKEN=internal-change-me
  user-service:
    build: ./User-services/backend
    environment:
      - DATABASE_URL=postgresql+asyncpg://user:pass@user-db:5432/users_db
      - JWT_SECRET_KEY=change-me
      - INTERNAL_TOKEN=internal-change-me
    depends_on: [user-db]
  restaurant-service:
    build: ./Restaurant-services/backend
    environment:
      - DATABASE_URL=postgresql+asyncpg://user:pass@restaurant-db:5432/restaurants_db
      - JWT_SECRET_KEY=change-me
      - INTERNAL_TOKEN=internal-change-me
    depends_on: [restaurant-db]
  order-service:
    build: ./Order-services/backend
    environment:
      - DATABASE_URL=postgresql+asyncpg://user:pass@order-db:5432/orders_db
      - GATEWAY_URL=http://gateway:8000
      - JWT_SECRET_KEY=change-me
      - INTERNAL_TOKEN=internal-change-me
    depends_on: [order-db, gateway]
  user-db:
    image: postgres:16
    environment: { POSTGRES_USER: user, POSTGRES_PASSWORD: pass, POSTGRES_DB: users_db }
  restaurant-db:
    image: postgres:16
    environment: { POSTGRES_USER: user, POSTGRES_PASSWORD: pass, POSTGRES_DB: restaurants_db }
  order-db:
    image: postgres:16
    environment: { POSTGRES_USER: user, POSTGRES_PASSWORD: pass, POSTGRES_DB: orders_db }
```

На Этапе 2 добавляются `redis` и SMTP-переменные для order-service.

---

## 8. ОБНОВЛЁННЫЙ ОБЩИЙ КОНТРАКТ API (v1.1)

Изменения относительно ТЗ v1.0:
1. Добавлен API Gateway — все внешние пути получили префикс `/api/...`, внутренние — `/internal/...`.
2. Auth-эндпоинты вынесены в группу `/api/auth/*`.
3. Добавлен `GET /internal/menu-items/{id}` и **батч-проверка** `POST /internal/menu-items/batch`
   (Order Service проверяет весь заказ одним запросом вместо N).
4. Добавлен `PATCH /internal/couriers/{id}/status` (Order Service занимает/освобождает курьера).
5. Форматы JSON-объектов (пользователь, позиция меню, заказ, JWT) — **без изменений**, как в разделе 4 ТЗ.

### 8.1 User Service

Объект пользователя (ответ всегда в этом формате):
```json
{
  "id": 1,
  "email": "user@example.com",
  "first_name": "Aziz",
  "last_name": "Davlatov",
  "phone": "+992900000000",
  "role": "customer"
}
```
`role`: `customer | courier | admin`. Для курьеров дополнительно поле `courier_status`: `available | busy`.

| Метод | Внешний путь (через Gateway) | Назначение |
|-------|------------------------------|------------|
| POST  | `/api/auth/register`  | Регистрация (клиент или курьер) |
| POST  | `/api/auth/login`     | Логин, выдача access + refresh JWT |
| POST  | `/api/auth/refresh`   | Обновление access-токена (Этап 2) |
| GET   | `/api/users/me`       | Профиль текущего пользователя |
| PUT   | `/api/users/me`       | Обновление своего профиля |

| Метод | Внутренний путь | Кто зовёт | Назначение |
|-------|-----------------|-----------|------------|
| GET   | `/internal/users/{id}`             | Order Service | Проверка пользователя |
| GET   | `/internal/couriers/available`     | Order Service | Свободные курьеры (Этап 2) |
| PATCH | `/internal/couriers/{id}/status`   | Order Service | `{"courier_status": "busy" \| "available"}` (Этап 2) |

### 8.2 Restaurant Service

Позиция меню (формат ответа `/internal/menu-items/*` и меню ресторана):
```json
{
  "id": 20,
  "restaurant_id": 5,
  "restaurant_name": "Merve Kebab",
  "city": "Dushanbe",
  "name": "Adana Kebab",
  "price": 65.00,
  "currency": "TJS",
  "available": true
}
```

| Метод | Внешний путь | Назначение |
|-------|--------------|------------|
| GET   | `/api/restaurants`             | Поиск: `?city=&cuisine_type=&page=&size=` |
| GET   | `/api/restaurants/{id}`        | Ресторан по id |
| POST  | `/api/restaurants`             | Создание (admin) |
| PUT   | `/api/restaurants/{id}`        | Обновление (admin) |
| GET   | `/api/restaurants/{id}/menu`   | Меню ресторана |
| POST  | `/api/restaurants/{id}/menu`   | Добавить позицию (admin) |
| PATCH | `/api/menu-items/{id}/availability` | Вкл/выкл доступность (Этап 2, admin) |

| Метод | Внутренний путь | Кто зовёт | Назначение |
|-------|-----------------|-----------|------------|
| GET   | `/internal/restaurants/{id}`   | Order Service | Проверка ресторана |
| GET   | `/internal/menu-items/{id}`    | Order Service | Одна позиция меню |
| POST  | `/internal/menu-items/batch`   | Order Service | Тело: `{"ids": [20, 21]}` → массив позиций (формат выше). Несуществующие id → 404 c перечнем |

### 8.3 Order Service

Объект заказа:
```json
{
  "id": 55,
  "user_id": 1,
  "restaurant_id": 5,
  "items": [
    { "menu_item_id": 20, "name": "Adana Kebab", "quantity": 2, "price": 65.00 }
  ],
  "total_price": 130.00,
  "status": "created",
  "courier_id": null,
  "created_at": "2026-07-13T10:00:00Z"
}
```
`status`: `created | cooking | delivering | delivered | cancelled`. Переходы только по цепочке;
`cancelled` — только из `created`.

| Метод | Внешний путь | Назначение |
|-------|--------------|------------|
| POST   | `/api/orders`              | Создание заказа |
| GET    | `/api/orders`              | Заказы текущего пользователя |
| GET    | `/api/orders/{id}`         | Детали заказа |
| PATCH  | `/api/orders/{id}/status`  | Смена статуса (Этап 2) |
| DELETE | `/api/orders/{id}`         | Отмена (только из `created`) |

### 8.4 JWT (без изменений)

```json
{ "sub": "1", "email": "user@example.com", "role": "customer", "exp": 1751000000 }
```
JWT выпускает только User Service. Gateway проверяет подпись общим секретом и прокидывает
`X-User-Id`, `X-User-Role` в сервисы.

### 8.5 Служебные заголовки

| Заголовок | Кто ставит | Смысл |
|-----------|-----------|-------|
| `Authorization: Bearer <jwt>` | фронтенд | внешняя аутентификация |
| `X-User-Id`, `X-User-Role`    | Gateway  | результат проверки JWT |
| `X-Internal-Token`            | сервис-инициатор | доступ к `/internal/*` |
