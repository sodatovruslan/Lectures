# Студент 3 — Order-services

> Папка: `Order-services/` (frontend + backend)
> Порт: `:8003` · БД: `orders_db` (PostgreSQL) · Этап 2: SMTP-уведомления
> Зона ответственности: заказы, оркестрация межсервисных вызовов, конечный автомат статусов, курьеры-назначения.
> Общая схема связей и контракт — в `00_BACKEND_ARCHITECTURE.md`.

---

## 1. За что отвечаешь

Твой сервис — вертикальный срез: **backend + frontend**.
- `Order-services/backend/` — вся логика ниже.
- `Order-services/frontend/` — экран оформления заказа и отслеживания статуса
  (created → cooking → delivering → delivered) для клиента и курьера.
  Все запросы идут только на Gateway (`:8000`).

В бэкенде твой сервис — **самый важный и самый интеграционный**: он не имеет смысла сам по себе и живёт
за счёт данных двух других сервисов. Ты — единственный, кто **активно вызывает чужие API**
(через Gateway), поэтому обработка сбоев — твоя главная тема.

## 2. Задачи

### Этап 1
1. Таблица `orders` (позиции — JSONB-массив) + Alembic-миграции.
2. `POST /api/orders` — создание заказа. Последовательность (см. сценарий в `00_BACKEND_ARCHITECTURE.md`):
   - `GET {GATEWAY}/internal/users/{user_id}` — пользователь существует и он `customer`;
   - `GET {GATEWAY}/internal/restaurants/{restaurant_id}` — ресторан существует;
   - `POST {GATEWAY}/internal/menu-items/batch` — все позиции существуют, `available=true`, принадлежат этому ресторану;
   - `total_price` считается по ценам **из ответа Restaurant Service** (Decimal!), а не из тела запроса;
   - INSERT со `status='created'`, в `items` — снимок позиций (id, name, quantity, price).
3. `GET /api/orders` — заказы текущего пользователя (`X-User-Id` от Gateway).
4. `GET /api/orders/{id}` — детали (только владелец или admin).
5. `DELETE /api/orders/{id}` — отмена, только пока `status='created'`.

### Этап 2
1. Конечный автомат статусов: `created → cooking → delivering → delivered`; `cancelled` — только из `created`. Любой недопустимый переход → 409 `INVALID_STATUS_TRANSITION`.
2. При переходе в `delivering`:
   - `GET {GATEWAY}/internal/couriers/available` — взять первого свободного;
   - `PATCH {GATEWAY}/internal/couriers/{id}/status {"courier_status": "busy"}`;
   - сохранить `courier_id`. Нет свободных курьеров → 409 `NO_COURIER_AVAILABLE`.
   - При `delivered` — освободить курьера (`available`).
3. Email-уведомление пользователю на каждый переход статуса (aiosmtplib + Mailtrap).
4. Устойчивость: timeout 5 сек, 1–2 retry на сетевые сбои, при недоступности сервиса — 503 `SERVICE_UNAVAILABLE` в едином формате, никаких голых 500.

## 3. Структура проекта (по образцу Exam 1/Backend)

```
Order-services/
├── frontend/               # оформление заказа + отслеживание статуса (ходит только на Gateway :8000)
└── backend/
    ├── ...                 # структура ниже

Order-services/backend/
├── main.py                 # FastAPI, CORS, include_router
├── database.py             # async engine, get_db(), Base
├── config.py               # .env: DATABASE_URL, GATEWAY_URL, INTERNAL_TOKEN, SMTP_* (Этап 2)
├── alembic/  alembic.ini
├── requirements.txt  .env.example  Dockerfile
├── Order/
│   ├── models.py           # orders (items JSONB)
│   ├── schemas.py          # OrderOut строго по контракту 8.3, OrderCreate
│   ├── crud.py
│   ├── routes.py           # /api/orders/*
│   ├── state_machine.py    # допустимые переходы статусов
│   └── clients.py          # httpx-клиенты: user_client, restaurant_client (все вызовы через GATEWAY_URL)
└── Notification/
    └── email.py            # aiosmtplib, шаблоны писем по статусам (Этап 2)
```

> **Dockerfile создать нужно**, но **локально им не пользуемся**. В разработке запускаешь напрямую:
> `uvicorn main:app --reload --port 8003`, PostgreSQL — локальный, `GATEWAY_URL=http://localhost:8000`.
> `docker compose up` — только на этапе деплоя на сервер.

## 4. Модель данных

```sql
orders
  id            SERIAL PRIMARY KEY
  user_id       INTEGER NOT NULL        -- id из User Service (без FK — чужая БД!)
  restaurant_id INTEGER NOT NULL        -- id из Restaurant Service
  items         JSONB NOT NULL          -- снимок: [{menu_item_id, name, quantity, price}]
  total_price   NUMERIC(10,2) NOT NULL
  status        VARCHAR DEFAULT 'created'
  courier_id    INTEGER NULL            -- id курьера из User Service
  created_at    TIMESTAMP DEFAULT now()
```

`user_id`, `restaurant_id`, `courier_id` — **логические ссылки без FOREIGN KEY**: данные живут
в чужих базах, целостность проверяется HTTP-вызовом в момент операции. `items` — намеренный
снимок цен на момент заказа (цена в ресторане может поменяться, заказ — нет).

## 5. Как ты берёшь данные из других сервисов

**Ты — главный потребитель.** Все вызовы — через Gateway (`GATEWAY_URL` из .env),
с заголовком `X-Internal-Token`.

| Когда | Вызов | Владелец | Что делаешь с ответом |
|-------|-------|----------|----------------------|
| Создание заказа | `GET /internal/users/{id}` | Студент 1 | 404 → 404 `USER_NOT_FOUND` |
| Создание заказа | `GET /internal/restaurants/{id}` | Студент 2 | 404 → 404 `RESTAURANT_NOT_FOUND` |
| Создание заказа | `POST /internal/menu-items/batch` | Студент 2 | цены → `total_price`; `available=false` → 409 `MENU_ITEM_UNAVAILABLE`; чужой `restaurant_id` → 422 |
| Статус → delivering | `GET /internal/couriers/available` | Студент 1 | пусто → 409 `NO_COURIER_AVAILABLE` |
| Статус → delivering / delivered | `PATCH /internal/couriers/{id}/status` | Студент 1 | busy при назначении, available при доставке |
| Каждый переход статуса | SMTP (email пользователя из `/internal/users/{id}`) | — | письмо о новом статусе |

**Пока сервисы коллег не готовы** — подними мок-сервер (простое FastAPI-приложение или
`pytest-httpx`), отвечающий строго по контракту 8.1/8.2. Контракт зафиксирован — значит,
ты можешь разрабатываться параллельно с первой недели.

## 6. Критерии готовности (DoD)

- Невозможно создать заказ: с несуществующим пользователем, несуществующим рестораном, недоступной позицией, позицией чужого ресторана.
- `total_price` считается только по ценам Restaurant Service, тип Decimal.
- Статусы меняются только по цепочке (из `created` сразу в `delivered` — нельзя).
- При недоступности Restaurant Service — понятная 503 в едином формате, а не голый 500.
- Пользователь видит только свои заказы; отмена — только из `created`.
- Тесты pytest + pytest-httpx: успешный заказ (моки обоих сервисов) и минимум один сценарий ошибки (недоступная позиция / лежащий сервис).

## 7. Технологии для изучения

httpx.AsyncClient (вызовы через Gateway) · state machine · обработка частичных сбоев и retry ·
JSONB в PostgreSQL · aiosmtplib (Этап 2) · pytest-httpx (мокирование HTTP).

## 8. Предложения по новым функциям (сверх ТЗ)

1. **Промокоды** — таблица `promo_codes` (code, discount_percent, expires_at, usage_limit); поле `discount` в заказе; `POST /api/orders` принимает `promo_code`.
2. **Повторить заказ** — `POST /api/orders/{id}/repeat`: пересобрать корзину из `items` старого заказа, перепроверить цены и доступность через batch (цены могли измениться — показать разницу).
3. **Стоимость и время доставки** — поле `delivery_fee` (фикс или по городу) и `estimated_delivery_at`; входит в `total_price`.
4. **История статусов** — таблица `order_status_history` (order_id, status, changed_at): на демо показывает весь путь заказа с таймстампами.
5. **Статистика для админа** — `GET /api/orders/stats`: заказы за день, выручка, топ ресторанов (образец — модуль `Statistics` из Exam 1); плюс `/internal/orders/stats` для «популярных блюд» Студента 2.
6. **Заказ к времени** — поле `scheduled_at`: заказ уходит в `cooking` не сразу, а к назначенному времени (фоновая задача `asyncio` или APScheduler).
7. **Идемпотентность создания заказа** — заголовок `Idempotency-Key`, чтобы даблклик фронтенда не создавал два заказа. Дёшево реализовать, дорого выглядит на защите.
