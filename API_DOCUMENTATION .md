# Gather – Grocery List Manager: REST API Documentation

## 1. Summary

The backend is a **Spring Boot 3.5 REST API** (Java 25, Spring Data JPA, MySQL 8). The React frontend calls it with Axios. It **develops** 21 JSON endpoints on 14 URL patterns (Section 4) and **uses** no third-party web APIs (no payment, maps or SMS services).

| Category | Items |
|---|---|
| APIs developed | 21 REST endpoints (14 URL patterns) under `/api` |
| Third-party web APIs used | None |
| Main libraries | Spring Web, Spring Data JPA, Spring Security, Bean Validation, JJWT 0.12.6, BCrypt, MySQL Connector/J |
| Frontend client | Axios (`frontend/src/services/api.js`) |

---

## 2. Common Rules

**Base URL (development):** `http://localhost:8080/api`
(frontend override: `VITE_API_URL` in `frontend/.env.local`)

**Content type:** `application/json` for all request and response bodies.

**Authentication:** stateless JWT. Register or log in to receive a token, then send it on every other request:

```http
Authorization: Bearer <JWT>
```

- Token: HMAC-signed, subject = user id, claim `email`, valid for 24 hours (`app.jwt.expiration-ms=86400000`).
- `JWT_SECRET` is required and must be at least 32 bytes.
- Only `/api/auth/register` and `/api/auth/login` are public. Everything else returns **401** without a valid token.

**CSRF:** disabled, because the API is stateless and uses bearer tokens (no cookies).

**CORS:** a single allowed origin (`FRONTEND_ORIGIN`, default `http://localhost:5173`); methods `GET, POST, PUT, PATCH, DELETE, OPTIONS`; headers `Authorization, Content-Type`.

**Data ownership:** every item, category, budget and reminder belongs to one user. All queries are filtered by the signed-in user's id. Accessing another user's item or reminder returns **404** (existence is not revealed).

**Error format**

```json
{ "message": "Human-readable reason" }
```

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created (register, add item, add category, add reminder) |
| 204 | Deleted (no body) |
| 400 | Validation failed (message is `field: reason`), malformed JSON/date, unknown category, wrong current password |
| 401 | Missing/invalid token, or wrong email/password at login |
| 404 | Item, reminder, list or user not found for this user |
| 409 | Email already registered / category already exists |
| 500 | Unexpected server error (`An unexpected server error occurred`) |

---

## 3. Data Types

| Field | Rules |
|---|---|
| `username` | required, max 60 chars |
| `email` | required, valid email, max 190 chars; stored lower-case, unique |
| `password` | required, 8–72 chars; stored as a BCrypt hash |
| item `name` | required, max 100 |
| item `category` | required, max 60; must match one of the user's saved categories (case-insensitive) |
| item `quantity` | integer 1–10000 |
| item `unit` | required, max 20 (e.g. `kg`, `pcs`, `litre`) |
| item `price` | unit price, ≥ 0.00, up to 8 integer digits and 2 decimals |
| item `priority` | `low`, `medium` or `high` (case-insensitive; stored lower-case) |
| item `purchased` | boolean |
| item `purchaseDate` | optional `YYYY-MM-DD`; if `purchased` is true and no date is sent, today is used; if `purchased` is false it is cleared |
| budget `monthlyLimit` | ≥ 0.01, up to 8 integer digits and 2 decimals |
| budget `month` | optional, `YYYY-MM` (defaults to the current month) |
| reminder `title` | required, max 120 |
| reminder `dueAt` | required, ISO date-time, e.g. `2026-12-10T18:30:00` |

---

## 4. Endpoints

### 4.1 Authentication (public)

#### `POST /api/auth/register` → 201
Creates the account, the eight default categories and a private list named "My grocery list".

```json
// request
{ "username": "Ravi", "email": "ravi@example.com", "password": "secret123" }
// response
{ "token": "eyJhbGciOi...", "user": { "id": 1, "username": "Ravi", "email": "ravi@example.com" } }
```
Errors: 400 validation, 409 `An account with this email already exists`.

**Default categories:** Vegetables, Fruits, Dairy Products, Bakery, Beverages, Snacks, Household Items, Others.

#### `POST /api/auth/login` → 200
```json
// request
{ "email": "ravi@example.com", "password": "secret123" }
// response: same shape as register
```
Errors: 400 validation, 401 `Invalid email or password`.

### 4.2 Profile

| Method | URL | Body | Response |
|---|---|---|---|
| GET | `/api/users/me` | – | `{ id, username, email }` |
| PUT | `/api/users/me` | `{ username, email }` | updated `{ id, username, email }`; 409 if email belongs to another user |
| PUT | `/api/users/me/password` | `{ currentPassword, newPassword }` | 200, empty; 400 `Current password is incorrect` |

### 4.3 Categories

| Method | URL | Body | Response |
|---|---|---|---|
| GET | `/api/categories` | – | `[ { id, name } ]` sorted by name |
| POST | `/api/categories` | `{ name }` (max 60) | 201 `{ id, name }`; 409 `Category already exists` (case-insensitive) |

### 4.4 Grocery list

#### `GET /api/lists` → 200
Returns the user's primary list: `{ "id": 1, "name": "My grocery list" }`. 404 if none exists.

### 4.5 Grocery items

#### `GET /api/items`
Query parameters (all optional):

| Param | Behaviour |
|---|---|
| `search` | case-insensitive "name contains" |
| `category` | exact category name, case-insensitive |
| `sort` | `name` (A–Z) or `price` (low to high); default is newest first |

Response: array of
```json
{ "id": 1, "name": "Rice", "category": "Others", "quantity": 5, "unit": "kg",
  "price": 60.00, "priority": "high", "purchased": false, "purchaseDate": null }
```

#### `POST /api/items` → 201
```json
{ "name": "Rice", "category": "Others", "quantity": 5, "unit": "kg",
  "price": 60, "priority": "high", "purchased": false, "purchaseDate": null }
```
Returns the saved item. 400 `Choose one of your saved categories` if the category is not the user's.

#### `PUT /api/items/{id}` → 200
Same body as POST; returns the updated item. 404 if not the user's item.

#### `PATCH /api/items/{id}/status?purchased=true` → 200
Marks the item purchased (purchase date set to today) or pending (date cleared). The `purchased` parameter is required.

#### `DELETE /api/items/{id}` → 204
404 if not the user's item.

### 4.6 Budget

#### `GET /api/budget?month=YYYY-MM` → 200
`month` is optional (default current month).
```json
{ "month": "2026-12", "monthlyLimit": 3000.00, "spent": 300.00,
  "remaining": 2700.00, "utilizationPercent": 10.0 }
```
- `spent` = sum of `price × quantity` for **purchased** items whose `purchaseDate` is in that month.
- `remaining = monthlyLimit − spent` (negative when over budget).
- With no budget set, `monthlyLimit` is `0.00` and `utilizationPercent` is `0`.

#### `PUT /api/budget` → 200
```json
{ "month": "2026-12", "monthlyLimit": 3000 }
```
Creates or updates that month's budget (one per user per month); returns the same shape as GET. Invalid month → 400.

### 4.7 Reminders

| Method | URL | Body | Response |
|---|---|---|---|
| GET | `/api/reminders` | – | array sorted by `dueAt` ascending |
| POST | `/api/reminders` | `{ title, dueAt, completed }` | 201 reminder |
| PUT | `/api/reminders/{id}` | `{ title, dueAt, completed }` | updated reminder |
| DELETE | `/api/reminders/{id}` | – | 204 |

Reminder shape: `{ "id": 1, "title": "Buy milk", "dueAt": "2026-12-10T18:30:00", "completed": false }`

### 4.8 Dashboard and analytics

#### `GET /api/dashboard`
```json
{ "totalItems": 12, "purchasedItems": 5, "pendingItems": 7,
  "totalSpent": 840.00, "monthlyBudget": 3000.00, "remainingBudget": 2160.00,
  "recentItems": [ /* latest 5 items */ ],
  "upcomingReminders": [ /* up to 4 incomplete, not yet due */ ] }
```
`totalSpent` is for the current month.

#### `GET /api/analytics`
```json
{ "totalItems": 12, "purchasedItems": 5, "pendingItems": 7, "totalSpent": 1240.00,
  "categorySpending": { "Vegetables": 320.00, "Dairy Products": 180.00 },
  "monthlySpending":  { "2026-07": 0, "2026-08": 0, "...": 0, "2026-12": 840.00 },
  "monthlyBudget": 3000.00 }
```
`totalSpent` and `categorySpending` cover all purchased items; `monthlySpending` covers the last 6 months (oldest first); `monthlyBudget` is for the current month.

---

## 5. Endpoint Summary

| # | Method | URL | Auth | Success |
|---|---|---|---|---|
| 1 | POST | `/api/auth/register` | No | 201 |
| 2 | POST | `/api/auth/login` | No | 200 |
| 3 | GET | `/api/users/me` | Yes | 200 |
| 4 | PUT | `/api/users/me` | Yes | 200 |
| 5 | PUT | `/api/users/me/password` | Yes | 200 |
| 6 | GET | `/api/categories` | Yes | 200 |
| 7 | POST | `/api/categories` | Yes | 201 |
| 8 | GET | `/api/lists` | Yes | 200 |
| 9 | GET | `/api/items` | Yes | 200 |
| 10 | POST | `/api/items` | Yes | 201 |
| 11 | PUT | `/api/items/{id}` | Yes | 200 |
| 12 | PATCH | `/api/items/{id}/status` | Yes | 200 |
| 13 | DELETE | `/api/items/{id}` | Yes | 204 |
| 14 | GET | `/api/budget` | Yes | 200 |
| 15 | PUT | `/api/budget` | Yes | 200 |
| 16 | GET | `/api/reminders` | Yes | 200 |
| 17 | POST | `/api/reminders` | Yes | 201 |
| 18 | PUT | `/api/reminders/{id}` | Yes | 200 |
| 19 | DELETE | `/api/reminders/{id}` | Yes | 204 |
| 20 | GET | `/api/dashboard` | Yes | 200 |
| 21 | GET | `/api/analytics` | Yes | 200 |


---

## 6. Internal Classes (Java API)

| Class | Purpose |
|---|---|
| `SecurityConfig` | Stateless security chain, public auth routes, BCrypt encoder, CORS |
| `JwtService` | Creates and verifies signed tokens (`createToken`, `userId`) |
| `JwtAuthenticationFilter` | Reads `Authorization: Bearer`, sets the authenticated user id |
| `AuthService` | Register (with default categories and list), login, current user |
| `UserService` | Update profile, change password |
| `CategoryService` | List and create per-user categories |
| `GroceryService` | Item search/filter/sort, create, update, purchase toggle, delete, ownership checks |
| `BudgetService` | Read/save monthly budget; computes spent, remaining, utilization |
| `ReminderService` | Reminder CRUD with ownership checks |
| `DashboardService` / `AnalyticsService` | Aggregated totals and chart data |
| `ApiExceptionHandler` | Converts exceptions to `{ "message": ... }` responses |

---

## 7. Libraries and Services Used

| Library / service | Used for |
|---|---|
| Spring Boot 3.5.7 | Application framework |
| Spring Web | REST controllers |
| Spring Data JPA + Hibernate | Entities, repositories, `ddl-auto=update` schema creation |
| Spring Security + BCrypt | Stateless auth and password hashing |
| Bean Validation (Jakarta) | Request validation on DTO records |
| JJWT 0.12.6 | JWT signing and parsing |
| MySQL 8 + Connector/J | Database |
| JUnit 5 + Mockito | Backend unit test |
| React 18, Vite, React Router, Axios, Chart.js | Frontend |
| Docker (`backend/Dockerfile`) | Backend container (Maven build, Temurin 25 JRE) |

---

## 8. Example Requests (curl)

```bash
BASE=http://localhost:8080/api

# 1. Register (returns a token)
curl -s -X POST $BASE/auth/register -H "Content-Type: application/json" \
  -d '{"username":"Ravi","email":"ravi@example.com","password":"secret123"}'

# 2. Login and keep the token
TOKEN=$(curl -s -X POST $BASE/auth/login -H "Content-Type: application/json" \
  -d '{"email":"ravi@example.com","password":"secret123"}' | sed 's/.*"token":"\([^"]*\)".*/\1/')

# 3. Add an item
curl -s -X POST $BASE/items -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Rice","category":"Others","quantity":5,"unit":"kg","price":60,"priority":"high","purchased":false}'

# 4. Search / sort
curl -s "$BASE/items?search=ri&sort=price" -H "Authorization: Bearer $TOKEN"

# 5. Mark purchased
curl -s -X PATCH "$BASE/items/1/status?purchased=true" -H "Authorization: Bearer $TOKEN"

# 6. Set this month's budget
curl -s -X PUT $BASE/budget -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"monthlyLimit":3000}'

# 7. Add a reminder
curl -s -X POST $BASE/reminders -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Weekly shop","dueAt":"2026-12-10T18:30:00","completed":false}'

# 8. Dashboard and analytics
curl -s $BASE/dashboard -H "Authorization: Bearer $TOKEN"
curl -s $BASE/analytics -H "Authorization: Bearer $TOKEN"
```

---

## 9. Database Tables Used by the APIs

| Table | Key columns | Used by |
|---|---|---|
| `users` | id, username, email (unique), password_hash | auth, profile |
| `categories` | id, name, user_id (unique per user + name) | categories, add/edit item |
| `grocery_lists` | id, name, user_id | register, lists, add item |
| `grocery_items` | id, name, category, quantity, unit, price, priority, purchased, purchase_date, user_id, list_id | items, dashboard, analytics, budget |
| `budgets` | id, month_key, monthly_limit, user_id (unique per user + month) | budget, dashboard, analytics |
| `reminders` | id, title, due_at, completed, user_id | reminders, dashboard |

Hibernate creates and updates these tables (with foreign keys) when the backend starts.

---

## 10. Possible Future Work (not in the current code)

Sharing a list with other users (view/edit permissions), purchase-history export, barcode lookup, and a mobile client could be added as new endpoints on the same API.
