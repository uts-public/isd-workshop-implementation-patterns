# Connecting Backend to the Database

> Model-View-Controller (MVC)

MVC is an architectural pattern commonly used to enable modular designs and enforce separation of concerns.

- View is the interface that presents information to and accepts it from the user.
- Model represents application data, enforces business rules, and manages database access.
- Controller orchestrates requests from the View to the Model and determines how responses are rendered.

In ISD, we use a hybrid frontend-backend MVC, with the frontend serving as the View.

> Data Access Layer (DAL)

We introduce a manual DAL as part of the Model, implemented in `db_crud.py`. The DAL handles database connections, queries, commands, and mapping database records to application data structures.

``` python
def add_user(name, email, password, gender, favcol):
    conn = get_connection()
    cursor = conn.cursor()
    try:
        cursor.execute("""
            INSERT INTO users (name, email, password, gender, favcol)
            VALUES (?, ?, ?, ?, ?)
        """, (name, email, password, gender, favcol))
        conn.commit()
    except sqlite3.IntegrityError as e:
        raise ValueError(f"Email '{email}' already exists.") from e
    finally:
        conn.close()
```

If a queried user does not exist, `fetchone()` returns `None`, and `fetchall()` returns an empty list.

Note that we pass raw SQL queries directly, so this manual DAL is not an ORM.

> Flask Blueprints

Flask Blueprints help organize routes into modular, reusable components. Add an empty `__init__.py` file to `backend/` to turn it into an importable Python package.

``` bash
python -m backend.app
```

Import the Blueprints in `app.py`:

``` python
from backend.routes.users import users_bp
from backend.routes.auth import auth_bp

app.register_blueprint(users_bp, url_prefix="/users")
app.register_blueprint(auth_bp, url_prefix="/auth")
```

`auth.py` manages authentication, while `users.py` manages user information, primarily for the system admin.

> Endpoint function

An endpoint defines a URL and HTTP method. The endpoint function defines the behavior.

``` python
@auth_bp.route("/login", methods=["POST"])
def login():
    data = request.json
    email = data.get("email")
    password = data.get("password")

    if not email or not password:
        return jsonify({"status": "error", "message": "Email and password required"}), 400

    user_row = get_user_by_email(email)
    if user_row is None:
        return jsonify({"status": "error", "message": "Email doesn't exist. Please register."}), 404
```

The response values use a unified format:

``` python
{"status": "error" | "success", "message": "..."}, status_code
```

> API Key

User management is primarily relevant to the admin. We restrict access with an API key known only to the authorized user.

``` python
ADMIN_API_KEY = "admin-secret-key"

def require_api_key(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        api_key = request.headers.get("x-api-key")
        if api_key != ADMIN_API_KEY:
            return jsonify({"status": "error", "message": "Invalid or missing API key"}), 401
        return f(*args, **kwargs)
    return decorated
```

Place `@require_api_key` above the endpoint function that needs to be protected.

## Unit Testing for DAL

> Think: How would you design your tests when testing databases? Choices include temporarily or permanently changing the database state.

Create a test class `TestDBCRUD` in `backend/tests/test_db.py`. In `setUp()`, drop the existing `users` table and create a clean test table. In `tearDown()`, delete all test rows from the table.

``` python
class TestDBCRUD(unittest.TestCase):
    def setUp(self):
        conn = get_connection()
        cursor = conn.cursor()
        cursor.execute("DROP TABLE IF EXISTS users")
        cursor.execute("""
            CREATE TABLE users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                email TEXT NOT NULL UNIQUE,
                password TEXT NOT NULL,
                gender TEXT,
                favcol TEXT
            )
        """)
        conn.commit()
        conn.close()

    def tearDown(self):
        conn = get_connection()
        cursor = conn.cursor()
        cursor.execute("DELETE FROM users")
        conn.commit()
        conn.close()
```

The tests cover database connection setup, adding and retrieving a user, duplicate email handling, retrieving all users, updating a user, and deleting a user. Duplicate email insertion raises `ValueError`, and deleting a user makes `get_user_by_email()` return `None`.

Run the test with `python -m unittest backend.tests.test_db`.
