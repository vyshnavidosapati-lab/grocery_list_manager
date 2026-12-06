# Grocery List Manager – APIs Developed and Used

## 1. Summary

The project is a server-rendered Flask application. It **develops** its own HTTP endpoints (form-based, returning HTML pages or redirects) and **uses** only Python libraries. **No third-party web/REST APIs** (payment, maps, SMS, etc.) are called.

| Category | Items |
|---|---|
| APIs developed | 10 HTTP routes (Section 3) and 7 internal helper functions (Section 5) |
| Third-party web APIs used | None |
| Libraries used | Flask, Werkzeug security, sqlite3, secrets, functools |

---

## 2. Common Rules

**Base URL (development):** `http://127.0.0.1:5000`

**Authentication:** session cookie created at login (`session["user_id"]`). Routes marked *Login required* redirect to `/login` if there is no session.

**CSRF protection:** every `POST` must include a form field `csrf` equal to the token stored in the session. A missing or wrong token returns **400 Bad Request**. Templates insert it with:

```html
<input type="hidden" name="csrf" value="{{ csrf }}">
```

**Content type:** `application/x-www-form-urlencoded` (HTML forms).

**Permission levels for lists:**

| Level | Who | Can do |
|---|---|---|
| Owner | `grocery_lists.user_id` | everything, including sharing |
| Edit member | `list_members.permission = 'edit'` | view, add items, mark purchased, delete items |
| View member | `list_members.permission = 'view'` | view only |

**Common error responses**

| Code | Meaning |
|---|---|
| 302 | Redirect (after successful POST or when login is required) |
| 400 | Missing/invalid CSRF token |
| 403 | User has no access, or not enough permission, for the list |
| 404 | List or item not found |

---

## 3. Endpoints Developed

### 3.1 `GET /register` · `POST /register`
Create a new account.

| Field | Rules |
|---|---|
| `name` | required, trimmed |
| `email` | must contain `@`, stored lower-case, unique |
| `password` | minimum 6 characters, stored as salted hash |
| `csrf` | required |

- Success: flash "Registration successful. Please log in." → **302** `/login`
- Invalid input: flash "Enter a name, a valid email and a 6+ character password." (page re-shown)
- Duplicate email: flash "Email already used."

### 3.2 `GET /login` · `POST /login`
Authenticate a user.

| Field | Rules |
|---|---|
| `email` | registered email (case-insensitive) |
| `password` | checked with `check_password_hash` |
| `csrf` | required |

- Success: session reset, `user_id` and `name` stored → **302** `/`
- Failure: flash "Invalid email or password."

### 3.3 `GET /logout`
Clears the session → **302** `/login`.

### 3.4 `GET /`  *(Login required)*
Dashboard. Shows all lists the user owns or is a member of, with item count, purchased count, estimated total and budget.

### 3.5 `POST /lists/new`  *(Login required)*
Create a list.

| Field | Rules |
|---|---|
| `title` | required |
| `budget` | number ≥ 0 (empty = 0) |
| `csrf` | required |

- Success: **302** `/lists/<new_id>`
- Invalid: flash "Enter a title and a valid budget." → **302** `/`

### 3.6 `GET /lists/<list_id>`  *(Login required, owner or member)*
Shows the list page: items grouped by category (ordered by category, then name), budget, estimated total, remaining budget, purchased count and status.

Errors: **403** (no access), **404** (no such list).

### 3.7 `POST /lists/<list_id>/items/add`  *(Login required, owner or edit member)*
Add an item.

| Field | Rules |
|---|---|
| `name` | required |
| `quantity` | number > 0 |
| `unit` | free text (kg, litre, packet …) |
| `price` | number ≥ 0 (unit price) |
| `category` | `category_id` (integer) |
| `csrf` | required |

- Success: flash "<name> added." → **302** `/lists/<list_id>`; status starts as `Pending`
- Invalid: flash "Invalid item details." (nothing saved)
- View-only member: **403**

### 3.8 `POST /items/<item_id>/purchase`  *(Login required, owner or edit member)*
Marks the item `Purchased` and inserts a row in `purchase_history` with the user and `amount = quantity × unit_price`. → **302** to the list.

Errors: **404** item not found, **403** insufficient permission.

### 3.9 `POST /items/<item_id>/delete`  *(Login required, owner or edit member)*
Deletes the item and its purchase-history rows. → **302** to the list.

### 3.10 `POST /lists/<list_id>/share`  *(Login required, owner only)*

| Field | Rules |
|---|---|
| `email` | email of a registered user |
| `permission` | `view` or `edit` |
| `csrf` | required |

- Success: flash "List shared." (inserts or replaces the membership row)
- Unknown email: flash "That email is not registered."
- Non-owner: **403**

---

## 4. Endpoint Summary

| Method | URL | Auth | Permission | Success |
|---|---|---|---|---|
| GET, POST | `/register` | No | – | 302 `/login` |
| GET, POST | `/login` | No | – | 302 `/` |
| GET | `/logout` | No | – | 302 `/login` |
| GET | `/` | Yes | – | 200 |
| POST | `/lists/new` | Yes | – | 302 list |
| GET | `/lists/<id>` | Yes | owner / member | 200 |
| POST | `/lists/<id>/items/add` | Yes | owner / edit | 302 list |
| POST | `/items/<id>/purchase` | Yes | owner / edit | 302 list |
| POST | `/items/<id>/delete` | Yes | owner / edit | 302 list |
| POST | `/lists/<id>/share` | Yes | owner | 302 list |

---

## 5. Internal Functions (Python API)

| Function | Purpose |
|---|---|
| `get_db()` | Opens one SQLite connection per request (`row_factory = Row`, foreign keys ON) |
| `close_db()` | Closes the connection after the request (`teardown_appcontext`) |
| `init_db()` | Runs `schema.sql` and inserts the default categories |
| `login_required(view)` | Decorator that redirects anonymous users to `/login` |
| `csrf_protect()` | `before_request` hook that rejects POSTs without a valid token (400) |
| `inject_csrf()` | Context processor that makes the token available as `{{ csrf }}` |
| `get_list(list_id, need_edit=False)` | Returns the list or aborts 404/403 depending on ownership and permission |
| `list_summary(list_id)` | Returns `total_items`, `purchased`, `estimated` using one SQL query |

---

## 6. Libraries and Services Used

| Library / service | Used for |
|---|---|
| Flask | Routing, sessions, templates, test client |
| Jinja2 (bundled with Flask) | HTML templates with auto-escaping (XSS protection) |
| Werkzeug `generate_password_hash`, `check_password_hash` | Salted password hashing |
| `sqlite3` | Database access (demo/testing) |
| `secrets` | Random CSRF token generation |
| `functools.wraps` | Decorator support |
| `unittest` | Automated tests |
| Bootstrap (planned UI framework) | Responsive layout |
| MySQL 8 (production) | Database in deployment |
| Nginx + Gunicorn (deployment) | Web and application server |
| Postman / Selenium (testing tools in plan) | Manual API and UI testing |

---

## 7. Example Requests (curl)

```bash
# 1. Get a session + CSRF token (cookie jar keeps the session)
curl -c jar.txt http://127.0.0.1:5000/login -o /dev/null
# The token is in the page HTML:  <input type="hidden" name="csrf" value="...">

# 2. Register
curl -b jar.txt -c jar.txt -X POST http://127.0.0.1:5000/register \
  -d "name=Ravi&email=ravi@example.com&password=secret123&csrf=<TOKEN>"

# 3. Login
curl -b jar.txt -c jar.txt -X POST http://127.0.0.1:5000/login \
  -d "email=ravi@example.com&password=secret123&csrf=<TOKEN>"

# 4. Create list
curl -b jar.txt -c jar.txt -X POST http://127.0.0.1:5000/lists/new \
  -d "title=Weekly Groceries&budget=3000&csrf=<TOKEN>"

# 5. Add item
curl -b jar.txt -c jar.txt -X POST http://127.0.0.1:5000/lists/1/items/add \
  -d "name=Rice&quantity=5&unit=kg&price=60&category=4&csrf=<TOKEN>"

# 6. Mark purchased
curl -b jar.txt -c jar.txt -X POST http://127.0.0.1:5000/items/1/purchase -d "csrf=<TOKEN>"

# 7. Share with edit permission
curl -b jar.txt -c jar.txt -X POST http://127.0.0.1:5000/lists/1/share \
  -d "email=sita@example.com&permission=edit&csrf=<TOKEN>"
```

Note: the session cookie is re-issued after login, so fetch a fresh CSRF token from any page after logging in.

**Category IDs** (inserted in this order): 1 Vegetables, 2 Fruits, 3 Dairy & Eggs, 4 Grains & Pulses, 5 Bakery, 6 Snacks, 7 Beverages, 8 Oil & Spices.

---

## 8. Database Tables Used by the APIs

| Table | Used by |
|---|---|
| `users` | register, login, share |
| `categories` | list page, add item |
| `grocery_lists` | dashboard, new list, view list |
| `list_members` | share, access control |
| `items` | add, purchase, delete, summary |
| `purchase_history` | purchase, delete |

---

## 9. Planned APIs (Future Work, not in the current code)

Suggested JSON endpoints for the mobile apps and the features listed in the report:

| Method | URL | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Token-based login |
| GET | `/api/lists` | List all lists of the user |
| GET | `/api/lists/<id>/items?category=&status=&q=` | Search and filter items |
| PUT | `/api/items/<id>` | Edit an item |
| GET | `/api/lists/<id>/summary` | Budget summary |
| GET | `/api/history` | Purchase history |
| GET | `/admin/reports/monthly` | Spending and usage report |
| POST | `/api/barcode/lookup` | Barcode scanning (future) |
