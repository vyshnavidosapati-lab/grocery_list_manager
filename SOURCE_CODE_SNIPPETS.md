# Grocery List Manager – Source Code Snippets

All code below was executed and verified: `python test_app.py` passes **12/12 tests** and `python run_demo.py` reproduces the output in the project report (Estimated ₹2,337, Remaining ₹663, Within Budget).

**Contents**
1. Database schema
2. Application setup and database helpers
3. Security helpers (login, CSRF, permissions)
4. Accounts (register, login, logout)
5. Lists, budget calculation and dashboard
6. Items (add, purchase, delete) and sharing
7. Templates
8. Automated tests
9. Demo script

---

## 1. Database Schema

### Tables: users, categories, grocery_lists, list_members, items, purchase_history
`schema.sql`

Run automatically by `init_db()`. For MySQL replace `AUTOINCREMENT` with `AUTO_INCREMENT`.
```sql
CREATE TABLE IF NOT EXISTS users (
    user_id       INTEGER PRIMARY KEY AUTOINCREMENT,
    name          TEXT NOT NULL,
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    role          TEXT NOT NULL DEFAULT 'user',
    created_at    TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS categories (
    category_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT NOT NULL UNIQUE
);

CREATE TABLE IF NOT EXISTS grocery_lists (
    list_id    INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id    INTEGER NOT NULL REFERENCES users(user_id),
    title      TEXT NOT NULL,
    budget     REAL NOT NULL DEFAULT 0,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS list_members (
    list_id    INTEGER NOT NULL REFERENCES grocery_lists(list_id),
    user_id    INTEGER NOT NULL REFERENCES users(user_id),
    permission TEXT NOT NULL DEFAULT 'view',
    PRIMARY KEY (list_id, user_id)
);

CREATE TABLE IF NOT EXISTS items (
    item_id     INTEGER PRIMARY KEY AUTOINCREMENT,
    list_id     INTEGER NOT NULL REFERENCES grocery_lists(list_id),
    category_id INTEGER NOT NULL REFERENCES categories(category_id),
    name        TEXT NOT NULL,
    quantity    REAL NOT NULL DEFAULT 1,
    unit        TEXT,
    unit_price  REAL NOT NULL DEFAULT 0,
    status      TEXT NOT NULL DEFAULT 'Pending'
);

CREATE TABLE IF NOT EXISTS purchase_history (
    history_id   INTEGER PRIMARY KEY AUTOINCREMENT,
    item_id      INTEGER NOT NULL REFERENCES items(item_id),
    user_id      INTEGER NOT NULL REFERENCES users(user_id),
    purchased_on TEXT DEFAULT CURRENT_TIMESTAMP,
    amount       REAL NOT NULL
);
```

---

## 2. Application Setup and Database Helpers

```python
import sqlite3, secrets
from functools import wraps
from flask import (Flask, g, render_template, request, redirect,
                   url_for, session, flash, abort)
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
app.config.update(SECRET_KEY="change-this-in-production",
                  DATABASE="grocery.db")

CATEGORIES = ["Vegetables", "Fruits", "Dairy & Eggs", "Grains & Pulses",
              "Bakery", "Snacks", "Beverages", "Oil & Spices"]


# ---------------------------------------------------------- database
def get_db():
    if "db" not in g:
        g.db = sqlite3.connect(app.config["DATABASE"])
        g.db.row_factory = sqlite3.Row
        g.db.execute("PRAGMA foreign_keys = ON")
    return g.db


@app.teardown_appcontext
def close_db(exc=None):
    db = g.pop("db", None)
    if db is not None:
        db.close()


def init_db():
    db = get_db()
    with open("schema.sql") as f:
        db.executescript(f.read())
    for name in CATEGORIES:
        db.execute("INSERT OR IGNORE INTO categories(name) VALUES (?)",
                   (name,))
    db.commit()
```

---

## 3. Security Helpers

Login guard, CSRF protection and list-permission checking.

```python
def login_required(view):
    @wraps(view)
    def wrapper(*args, **kwargs):
        if "user_id" not in session:
            return redirect(url_for("login"))
        return view(*args, **kwargs)
    return wrapper


@app.before_request
def csrf_protect():
    if request.method == "POST":
        token = session.get("csrf")
        if not token or request.form.get("csrf") != token:
            abort(400)


@app.context_processor
def inject_csrf():
    session.setdefault("csrf", secrets.token_hex(16))
    return {"csrf": session["csrf"]}


def get_list(list_id, need_edit=False):
    """Return the list if the user owns it or is a member with access."""
    db, uid = get_db(), session["user_id"]
    glist = db.execute("SELECT * FROM grocery_lists WHERE list_id=?",
                       (list_id,)).fetchone()
    if glist is None:
        abort(404)
    if glist["user_id"] == uid:
        return glist
    member = db.execute("SELECT permission FROM list_members "
                        "WHERE list_id=? AND user_id=?",
                        (list_id, uid)).fetchone()
    if member is None or (need_edit and member["permission"] != "edit"):
        abort(403)
    return glist
```

**Budget summary query (Estimated Total = Σ quantity × unit price)**

```python
def list_summary(list_id):
    row = get_db().execute(
        "SELECT COUNT(*) AS total_items,"
        " COALESCE(SUM(status='Purchased'),0) AS purchased,"
        " COALESCE(SUM(quantity*unit_price),0) AS estimated"
        " FROM items WHERE list_id=?", (list_id,)).fetchone()
    return dict(row)
```

---

## 4. Accounts

```python
@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        name = request.form["name"].strip()
        email = request.form["email"].strip().lower()
        pw = request.form["password"]
        if not name or "@" not in email or len(pw) < 6:
            flash("Enter a name, a valid email and a 6+ character password.")
        else:
            try:
                get_db().execute(
                    "INSERT INTO users(name,email,password_hash) "
                    "VALUES (?,?,?)",
                    (name, email, generate_password_hash(pw)))
                get_db().commit()
                flash("Registration successful. Please log in.")
                return redirect(url_for("login"))
            except sqlite3.IntegrityError:
                flash("Email already used.")
    return render_template("register.html")


@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        user = get_db().execute("SELECT * FROM users WHERE email=?",
                                (request.form["email"].lower(),)).fetchone()
        if user and check_password_hash(user["password_hash"],
                                        request.form["password"]):
            session.clear()
            session["user_id"] = user["user_id"]
            session["name"] = user["name"]
            return redirect(url_for("dashboard"))
        flash("Invalid email or password.")
    return render_template("login.html")


@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("login"))
```

---

## 5. Lists, Dashboard and Budget Calculation

```python
@app.route("/")
@login_required
def dashboard():
    rows = get_db().execute(
        "SELECT l.* FROM grocery_lists l WHERE l.user_id=:u UNION "
        "SELECT l.* FROM grocery_lists l JOIN list_members m "
        "ON m.list_id=l.list_id WHERE m.user_id=:u",
        {"u": session["user_id"]}).fetchall()
    lists = [dict(r, **list_summary(r["list_id"])) for r in rows]
    return render_template("dashboard.html", lists=lists)


@app.route("/lists/new", methods=["POST"])
@login_required
def new_list():
    title = request.form["title"].strip()
    try:
        budget = float(request.form.get("budget") or 0)
    except ValueError:
        budget = -1
    if not title or budget < 0:
        flash("Enter a title and a valid budget.")
        return redirect(url_for("dashboard"))
    db = get_db()
    cur = db.execute("INSERT INTO grocery_lists(user_id,title,budget) "
                     "VALUES (?,?,?)", (session["user_id"], title, budget))
    db.commit()
    return redirect(url_for("view_list", list_id=cur.lastrowid))


@app.route("/lists/<int:list_id>")
@login_required
def view_list(list_id):
    glist = get_list(list_id)
    items = get_db().execute(
        "SELECT i.*, c.name AS category FROM items i JOIN categories c "
        "ON c.category_id=i.category_id WHERE i.list_id=? "
        "ORDER BY c.name, i.name", (list_id,)).fetchall()
    s = list_summary(list_id)
    s["remaining"] = glist["budget"] - s["estimated"]
    s["status"] = "Within Budget" if s["remaining"] >= 0 else "Over Budget"
    cats = get_db().execute("SELECT * FROM categories").fetchall()
    return render_template("list.html", glist=glist, items=items,
                           s=s, cats=cats)
```

---

## 6. Items and Sharing

```python
@app.route("/lists/<int:list_id>/items/add", methods=["POST"])
@login_required
def add_item(list_id):
    get_list(list_id, need_edit=True)
    try:
        qty = float(request.form["quantity"])
        price = float(request.form["price"])
        cat = int(request.form["category"])
    except (KeyError, ValueError):
        qty = price = -1
    name = request.form.get("name", "").strip()
    if not name or qty <= 0 or price < 0:
        flash("Invalid item details.")
    else:
        db = get_db()
        db.execute("INSERT INTO items(list_id,category_id,name,quantity,"
                   "unit,unit_price) VALUES (?,?,?,?,?,?)",
                   (list_id, cat, name, qty, request.form["unit"], price))
        db.commit()
        flash(f"{name} added.")
    return redirect(url_for("view_list", list_id=list_id))


@app.route("/items/<int:item_id>/purchase", methods=["POST"])
@login_required
def purchase_item(item_id):
    db = get_db()
    item = db.execute("SELECT * FROM items WHERE item_id=?",
                      (item_id,)).fetchone() or abort(404)
    get_list(item["list_id"], need_edit=True)
    db.execute("UPDATE items SET status='Purchased' WHERE item_id=?",
               (item_id,))
    db.execute("INSERT INTO purchase_history(item_id,user_id,amount) "
               "VALUES (?,?,?)", (item_id, session["user_id"],
                                  item["quantity"] * item["unit_price"]))
    db.commit()
    return redirect(url_for("view_list", list_id=item["list_id"]))


@app.route("/items/<int:item_id>/delete", methods=["POST"])
@login_required
def delete_item(item_id):
    db = get_db()
    item = db.execute("SELECT * FROM items WHERE item_id=?",
                      (item_id,)).fetchone() or abort(404)
    get_list(item["list_id"], need_edit=True)
    db.execute("DELETE FROM purchase_history WHERE item_id=?", (item_id,))
    db.execute("DELETE FROM items WHERE item_id=?", (item_id,))
    db.commit()
    return redirect(url_for("view_list", list_id=item["list_id"]))


@app.route("/lists/<int:list_id>/share", methods=["POST"])
@login_required
def share_list(list_id):
    glist = get_list(list_id)
    if glist["user_id"] != session["user_id"]:
        abort(403)
    db = get_db()
    user = db.execute("SELECT user_id FROM users WHERE email=?",
                      (request.form["email"].lower(),)).fetchone()
    if user is None:
        flash("That email is not registered.")
    else:
        db.execute("INSERT OR REPLACE INTO list_members VALUES (?,?,?)",
                   (list_id, user["user_id"], request.form["permission"]))
        db.commit()
        flash("List shared.")
    return redirect(url_for("view_list", list_id=list_id))
```

**Entry point**

```python
if __name__ == "__main__":
    with app.app_context():
        init_db()
    app.run(debug=True)
```

---

## 7. Templates

### Base layout
`templates/base.html`


```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Grocery List Manager</title>
<style>
  body{font-family:Inter,Arial,sans-serif;margin:0;background:#f3f4f3;color:#222}
  nav{background:#2e7d32;color:#fff;padding:12px 20px;display:flex;justify-content:space-between}
  nav a{color:#fff}
  .wrap{max-width:900px;margin:20px auto;padding:0 12px}
  .card{background:#fff;border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin-bottom:16px}
  table{width:100%;border-collapse:collapse}
  th,td{text-align:left;padding:8px;border-bottom:1px solid #eee}
  input,select{padding:6px;margin:2px}
  button{background:#2e7d32;color:#fff;border:0;border-radius:4px;padding:6px 10px;cursor:pointer}
  .ok{color:#2e7d32;font-weight:bold} .bad{color:#c62828;font-weight:bold}
  .flash{background:#fff8e1;border:1px solid #ffe082;padding:8px;border-radius:6px;margin-bottom:12px}
</style>
</head>
<body>
<nav><span>Grocery List Manager</span>
  <span>{% if session.name %}{{ session.name }} | <a href="{{ url_for('logout') }}">Logout</a>{% endif %}</span></nav>
<div class="wrap">
{% with msgs = get_flashed_messages() %}{% for m in msgs %}<div class="flash">{{ m }}</div>{% endfor %}{% endwith %}
{% block body %}{% endblock %}
</div>
</body>
</html>
```

### Login page
`templates/login.html`


```html
{% extends "base.html" %}{% block body %}
<div class="card"><h2>Login</h2>
<form method="post">
  <input type="hidden" name="csrf" value="{{ csrf }}">
  <input name="email" type="email" placeholder="Email" required><br>
  <input name="password" type="password" placeholder="Password" required><br>
  <button>Login</button> <a href="{{ url_for('register') }}">Create account</a>
</form></div>{% endblock %}
```

### Register page
`templates/register.html`


```html
{% extends "base.html" %}{% block body %}
<div class="card"><h2>Create account</h2>
<form method="post">
  <input type="hidden" name="csrf" value="{{ csrf }}">
  <input name="name" placeholder="Full name" required><br>
  <input name="email" type="email" placeholder="Email" required><br>
  <input name="password" type="password" placeholder="Password (6+ characters)" required><br>
  <button>Register</button> <a href="{{ url_for('login') }}">Back to login</a>
</form></div>{% endblock %}
```

### Dashboard
`templates/dashboard.html`


```html
{% extends "base.html" %}{% block body %}
<div class="card"><h2>My Grocery Lists</h2>
<table>
<tr><th>List</th><th>Items</th><th>Purchased</th><th>Estimated</th><th>Budget</th></tr>
{% for l in lists %}<tr>
  <td><a href="{{ url_for('view_list', list_id=l.list_id) }}">{{ l.title }}</a></td>
  <td>{{ l.total_items }}</td><td>{{ l.purchased|int }}</td>
  <td>₹{{ '%.2f'|format(l.estimated) }}</td><td>₹{{ '%.2f'|format(l.budget) }}</td>
</tr>{% else %}<tr><td colspan="5">No lists yet.</td></tr>{% endfor %}
</table></div>
<div class="card"><h3>New List</h3>
<form method="post" action="{{ url_for('new_list') }}">
  <input type="hidden" name="csrf" value="{{ csrf }}">
  <input name="title" placeholder="List title" required>
  <input name="budget" placeholder="Budget (₹)">
  <button>Create</button></form></div>{% endblock %}
```

### List page (budget summary, items, add and share forms)
`templates/list.html`


```html
{% extends "base.html" %}{% block body %}
<div class="card"><h2>{{ glist.title }}</h2>
  Budget: <b>₹{{ '%.2f'|format(glist.budget) }}</b> &nbsp;|&nbsp;
  Estimated Total: <b>₹{{ '%.2f'|format(s.estimated) }}</b> &nbsp;|&nbsp;
  Remaining: <b>₹{{ '%.2f'|format(s.remaining) }}</b><br>
  Items: {{ s.total_items }} &nbsp;|&nbsp; Purchased: {{ s.purchased|int }}
  &nbsp;|&nbsp; Status:
  <span class="{{ 'ok' if s.remaining >= 0 else 'bad' }}">{{ s.status }}</span>
</div>
<div class="card"><table>
<tr><th>Item</th><th>Category</th><th>Qty</th><th>Price</th><th>Cost</th><th>Status</th><th></th></tr>
{% for i in items %}<tr>
  <td>{{ i.name }}</td><td>{{ i.category }}</td>
  <td>{{ '%g'|format(i.quantity) }} {{ i.unit }}</td>
  <td>₹{{ '%.2f'|format(i.unit_price) }}</td>
  <td>₹{{ '%.2f'|format(i.quantity * i.unit_price) }}</td>
  <td>{{ i.status }}</td>
  <td>{% if i.status == 'Pending' %}
    <form method="post" action="{{ url_for('purchase_item', item_id=i.item_id) }}" style="display:inline">
      <input type="hidden" name="csrf" value="{{ csrf }}"><button>Bought</button></form>{% endif %}
    <form method="post" action="{{ url_for('delete_item', item_id=i.item_id) }}" style="display:inline">
      <input type="hidden" name="csrf" value="{{ csrf }}"><button style="background:#c62828">Delete</button></form></td>
</tr>{% endfor %}</table></div>
<div class="card"><h3>Add Item</h3>
<form method="post" action="{{ url_for('add_item', list_id=glist.list_id) }}">
  <input type="hidden" name="csrf" value="{{ csrf }}">
  <input name="name" placeholder="Item name" required>
  <input name="quantity" size="4" placeholder="Qty" required>
  <input name="unit" size="6" placeholder="Unit">
  <input name="price" size="6" placeholder="Price" required>
  <select name="category">{% for c in cats %}
    <option value="{{ c.category_id }}">{{ c.name }}</option>{% endfor %}</select>
  <button>Add</button></form></div>
<div class="card"><h3>Share List</h3>
<form method="post" action="{{ url_for('share_list', list_id=glist.list_id) }}">
  <input type="hidden" name="csrf" value="{{ csrf }}">
  <input name="email" placeholder="Member email" required>
  <select name="permission"><option value="view">View</option><option value="edit">Edit</option></select>
  <button>Share</button></form></div>{% endblock %}
```

> `base.html`, `login.html`, `register.html` and `dashboard.html` are simple reference versions written to match the screens in the report.

---

## 8. Automated Tests

### 12 unit/integration tests
`test_app.py`

Run with `python test_app.py`.
```python
import os, unittest
from app import app, init_db, get_db


class GroceryTests(unittest.TestCase):
    def setUp(self):
        app.config.update(TESTING=True, DATABASE="test.db")
        if os.path.exists("test.db"):
            os.remove("test.db")
        with app.app_context():
            init_db()
        self.c = app.test_client()
        self.register("Ravi", "ravi@example.com")
        self.login("ravi@example.com")

    def tearDown(self):
        if os.path.exists("test.db"):
            os.remove("test.db")

    def post(self, client, url, **data):
        client.get("/login")
        with client.session_transaction() as s:
            data["csrf"] = s["csrf"]
        return client.post(url, data=data)

    def register(self, name, email):
        return self.post(self.c, "/register", name=name, email=email,
                         password="secret123")

    def login(self, email, password="secret123"):
        return self.post(self.c, "/login", email=email, password=password)

    def make_list(self):
        self.post(self.c, "/lists/new", title="Weekly", budget="1000")

    def add(self, name="Rice", qty="2", price="60", client=None):
        return self.post(client or self.c, "/lists/1/items/add", name=name,
                         quantity=qty, unit="kg", price=price, category="4")

    def count(self, sql="SELECT COUNT(*) FROM items"):
        with app.app_context():
            return get_db().execute(sql).fetchone()[0]

    def test_01_valid_login(self):
        r = self.login("ravi@example.com")
        self.assertEqual(r.status_code, 302)

    def test_02_invalid_password(self):
        r = self.login("ravi@example.com", "wrong")
        self.assertIn(b"Invalid email or password", r.data)

    def test_03_duplicate_email(self):
        r = self.register("Ravi2", "ravi@example.com")
        self.assertIn(b"Email already used", r.data)

    def test_04_create_list(self):
        self.make_list()
        self.assertEqual(self.count("SELECT COUNT(*) FROM grocery_lists"), 1)

    def test_05_add_item_and_total(self):
        self.make_list(); self.add()
        self.assertEqual(self.count("SELECT SUM(quantity*unit_price) "
                                    "FROM items"), 120)

    def test_06_negative_quantity_rejected(self):
        self.make_list(); self.add(qty="-1")
        self.assertEqual(self.count(), 0)

    def test_07_mark_purchased_records_history(self):
        self.make_list(); self.add()
        self.post(self.c, "/items/1/purchase")
        self.assertEqual(self.count("SELECT COUNT(*) FROM items "
                                    "WHERE status='Purchased'"), 1)
        self.assertEqual(self.count("SELECT COUNT(*) "
                                    "FROM purchase_history"), 1)

    def test_08_delete_item(self):
        self.make_list(); self.add()
        self.post(self.c, "/items/1/delete")
        self.assertEqual(self.count(), 0)

    def test_09_over_budget_warning(self):
        self.make_list(); self.add(price="900")
        self.assertIn(b"Over Budget", self.c.get("/lists/1").data)

    def test_10_unauthorized_access_denied(self):
        self.make_list()
        other = app.test_client()
        self.post(other, "/register", name="Sita", email="s@example.com",
                  password="secret123")
        self.post(other, "/login", email="s@example.com",
                  password="secret123")
        self.assertEqual(other.get("/lists/1").status_code, 403)

    def test_11_view_only_member_cannot_edit(self):
        self.make_list()
        other = app.test_client()
        self.post(other, "/register", name="Sita", email="s@example.com",
                  password="secret123")
        self.post(other, "/login", email="s@example.com",
                  password="secret123")
        self.post(self.c, "/lists/1/share", email="s@example.com",
                  permission="view")
        self.assertEqual(other.get("/lists/1").status_code, 200)
        self.add(client=other)
        self.assertEqual(self.count(), 0)

    def test_12_csrf_protection(self):
        r = self.c.post("/lists/new", data={"title": "x", "budget": "1"})
        self.assertEqual(r.status_code, 400)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

---

## 9. Demo Script

### Scripted walkthrough
`run_demo.py`

Run with `python run_demo.py`.
```python
"""Scripted walkthrough of Grocery List Manager (uses a temporary demo.db)."""
import os, re
from app import app, init_db, get_db

app.config.update(TESTING=True, DATABASE="demo.db")
if os.path.exists("demo.db"):
    os.remove("demo.db")
with app.app_context():
    init_db()


def post(client, url, **data):
    client.get("/login")
    with client.session_transaction() as s:
        data["csrf"] = s["csrf"]
    return client.post(url, data=data)


ravi, sita = app.test_client(), app.test_client()

print(">>> Register two users")
for c, n, e in [(ravi, "Ravi", "ravi@example.com"),
                (sita, "Sita", "sita@example.com")]:
    print(post(c, "/register", name=n, email=e, password="secret123").status)

print(">>> Login with wrong password, then correct password")
r = post(ravi, "/login", email="ravi@example.com", password="bad")
print("Wrong password ->", b"Invalid email or password" in r.data)
r = post(ravi, "/login", email="ravi@example.com", password="secret123")
print("Correct password ->", r.headers["Location"])
post(sita, "/login", email="sita@example.com", password="secret123")

print(">>> Create list 'Weekly Groceries' with budget 3000")
r = post(ravi, "/lists/new", title="Weekly Groceries", budget="3000")
print("Redirect:", r.headers["Location"])

print(">>> Add items")
# name, qty, unit, price, category id
items = [("Tomatoes", 2, "kg", 40, 1), ("Onions", 3, "kg", 35, 1),
         ("Apples", 2, "kg", 180, 2), ("Milk", 4, "litre", 56, 3),
         ("Eggs", 2, "dozen", 84, 3), ("Rice", 5, "kg", 60, 4),
         ("Toor dal", 2, "kg", 140, 4), ("Bread", 2, "packet", 45, 5),
         ("Biscuits", 4, "packet", 30, 6), ("Tea powder", 1, "packet", 250, 7),
         ("Cooking oil", 2, "litre", 150, 8)]
for n, q, u, p, c in items:
    post(ravi, "/lists/1/items/add", name=n, quantity=q, unit=u, price=p,
         category=c)
    print(f"Added {n} {q} {u} x Rs.{p} = Rs.{q * p}")

print(">>> Invalid item (negative quantity) is rejected")
post(ravi, "/lists/1/items/add", name="Bad", quantity=-1, unit="kg",
     price=10, category=1)
with app.app_context():
    print("Items in database:",
          get_db().execute("SELECT COUNT(*) FROM items").fetchone()[0])

print(">>> Sita (not a member) tries to open the list")
print("Status:", sita.get("/lists/1").status)

print(">>> Ravi shares the list with Sita (edit permission)")
post(ravi, "/lists/1/share", email="sita@example.com", permission="edit")
print("Sita opens list:", sita.get("/lists/1").status)
post(sita, "/lists/1/items/add", name="Curd", quantity=2, unit="packet",
     price=30, category=3)
print("Sita added Curd")

print(">>> Mark three items as purchased")
for item_id in (1, 2, 4):
    post(ravi, f"/items/{item_id}/purchase")
print("Done")

print(">>> Budget summary (read from the rendered list page)")
html = ravi.get("/lists/1").get_data(as_text=True)
text = re.sub(r"<[^>]+>", " ", html.replace("&nbsp;", " "))
text = re.sub(r"\s+", " ", text)
m = re.search(r"Budget: ₹([\d.]+) \| Estimated Total: ₹([\d.]+) \| "
              r"Remaining: ₹([\d.]+) Items: (\d+) \| Purchased: (\d+) \| "
              r"Status: ([A-Za-z ]+?) Item", text)
b, e, rem, n, p, st = m.groups()
print(f"List : Weekly Groceries\nBudget : Rs.{b}\nEstimated Total : Rs.{e}\n"
      f"Remaining Budget : Rs.{rem}\nItems : {n}\nPurchased : {p}\n"
      f"Status : {st}")

print(">>> Purchase history")
with app.app_context():
    for row in get_db().execute(
            "SELECT i.name, u.name AS who, h.amount FROM purchase_history h "
            "JOIN items i ON i.item_id=h.item_id "
            "JOIN users u ON u.user_id=h.user_id ORDER BY h.history_id"):
        print(f"{row['name']} bought by {row['who']} Rs.{row['amount']:.2f}")
os.remove("demo.db")
```

