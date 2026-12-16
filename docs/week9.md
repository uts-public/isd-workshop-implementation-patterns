# Controller of MVC

We continue to work on the backend to improve modularity and testability of different components.

## Modelling Entities & Attributes – Model (of MVC) Refactoring

We create a `User` class to be used in the DAL `db_crud.py`. This changes return values from `sqlite3.Row` objects to `User` objects for read operations such as `get_user_by_email`, `get_user_by_id`, and `get_all_users`.

Modelling entities helps ensure consistent formatting across return values and supports maintainability as the project evolves.

## Separating Controllers From Routes

We separate `auth.py` and `users.py` into routes and controller modules.

> Routes

Routes expose API endpoints, get data from the request, and format responses as `jsonify(response), status`.

``` python
from backend.controllers.auth_controller import login_user

auth_bp = Blueprint("auth", __name__)

@auth_bp.route("/login", methods=["POST"])
def login():
    data = request.json
    response, status = login_user(data)
    return jsonify(response), status
```

> Controllers

Controllers use CRUD functions defined in the DAL and return values in the format `{"status": "<success/error>", "message": "..."}, status_code`.

``` python
def login_user(data):
    email = data.get("email")
    password = data.get("password")

    if not email or not password:
        return {"status": "error", "message": "Email and password required"}, 400

    user = get_user_by_email(email)
    if user is None:
        return {"status": "error", "message": "Email doesn't exist. Please register."}, 404

    if user.password != password:
        return {"status": "error", "message": "Incorrect password."}, 401

    session.clear()
    session["user_name"] = user.name
    session["user_email"] = user.email

    return {"status": "success", "message": "Login successful", "user": {
        "name": session["user_name"],
        "email": session["user_email"]
    }}, 200
```

The login controller stores only the user's name and email in the Flask session. It clears any existing session data first, then sets `session["user_name"]` and `session["user_email"]`. The login response also returns only the name and email under `user`; fields such as gender and favourite colour are not stored in the session.

> Format Validation

We implement server-side validation for email and password format during registration in `auth_controller.py`.

``` python
import re

def is_email_valid(email):
    return bool(re.match(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$', email))
```

The password pattern requires at least one lowercase letter, one uppercase letter, one digit, and one special character (`@$#%`), and a length between 6 and 20 characters.

> CORS

The frontend and backend use different ports, so the browser treats them as different origins. Cross-Origin Resource Sharing (CORS) allows the backend to accept requests from the frontend origin.

``` python
CORS(
    app,
    origins=["http://127.0.0.1:8000"],
    supports_credentials=True
)
```

## Request Flow

```mermaid
flowchart BT
    Database["Database"]
    DAL["DAL (Model)"]
    Controller["Controller"]
    APIEndpoints["API Endpoints"]
    Frontend["Frontend"]

    Frontend -- "HTTP request" --> APIEndpoints
    APIEndpoints -- "Route request to controller" --> Controller
    Controller -- "Invoke business logic & send requests to access/modify data" --> DAL
    DAL -- "Execute SQL query" --> Database
    Database -- "Return query results" --> DAL
    DAL -- "Return data and status" --> Controller
    Controller -- "Prepare API response" --> APIEndpoints
    APIEndpoints -- "HTTP response" --> Frontend
```

## Testing

Separating controllers from routes allows controllers to be tested separately without starting the API server.

The scripts `backend/tests/test_auth_api.py` and `backend/tests/test_users_api.py` contain tests for API endpoints. We use `unittest` and the `requests` library to send HTTP requests to the running Flask server:

``` python
import unittest
import requests
```

- `response.status_code` gets the status code.
- `response.text` gets the response message.
- `response.json()` parses JSON.
- `requests.Session()` preserves cookies across multiple requests.

For the authentication API tests, `BASE_AUTH_URL` is `http://127.0.0.1:8080/auth` and `HEADERS` specifies `Content-Type: application/json`. The test class uses `setUp()` and `tearDown()` to delete any stale test user before and after each test.

``` python
def test_1_register_user(self):
    response = requests.post(
        f"{BASE_AUTH_URL}/register",
        json=TEST_USER,
        headers=HEADERS
    )
    self.assertIn(response.status_code, [200, 201], "User registration failed")
```

The login test first registers `TEST_USER`, then uses a `requests.Session()` so the Flask session cookie is retained:

``` python
register_response = requests.post(
    f"{BASE_AUTH_URL}/register",
    json=TEST_USER,
    headers=HEADERS
)
self.assertIn(register_response.status_code, [200, 201])

payload = {
    "email": TEST_USER["email"],
    "password": TEST_USER["password"]
}

with requests.Session() as client:
    response = client.post(
        f"{BASE_AUTH_URL}/login",
        json=payload,
        headers=HEADERS
    )
    self.assertEqual(response.status_code, 200)

    me_response = client.get(f"{BASE_AUTH_URL}/me")
    self.assertEqual(me_response.status_code, 200)
    self.assertEqual(
        me_response.json()["user"],
        {"name": TEST_USER["name"], "email": TEST_USER["email"]}
    )
```

The same session can also access `/auth/welcome`. This endpoint uses the email stored in the session and returns `Welcome back, <email>!`.

The user API tests use `setUp()` to remove stale test users and create five test users. `tearDown()` removes them after the test. They test the list, view, add, and update endpoints. Requests to the protected list endpoint include the API key header `x-api-key: admin-secret-key`.

### Testing Flask sessions

The session-failure test registers and logs in a user, then uses separate `requests` calls so that the session cookie is not retained:

``` python
def test_get_session_failure(self):
    register_response = requests.post(
        f"{BASE_AUTH_URL}/register",
        json=TEST_USER,
        headers=HEADERS
    )
    self.assertIn(register_response.status_code, [200, 201])

    login_response = requests.post(f"{BASE_AUTH_URL}/login", json=TEST_USER, headers=HEADERS)
    self.assertEqual(login_response.status_code, 200)

    response = requests.get(f"{BASE_AUTH_URL}/me", headers=HEADERS)
    self.assertEqual(response.status_code, 401)
```

The login succeeds, but these separate `requests` calls do not automatically share cookies. The `/me` request therefore has no session cookie and returns `401`. A browser that has retained the login cookie can send it with a subsequent request to `http://127.0.0.1:8080/auth/me` and retrieve the user's identity.

The unauthenticated welcome test also requests `/welcome` without a session cookie and expects `401`.

`requests` is a synchronous HTTP client: `requests.post(...)` waits for the response before execution continues.

Start the Flask server before running the API test scripts. From the `week9/` folder, run:

``` bash
python -m unittest backend.tests.test_auth_api
python -m unittest backend.tests.test_users_api
```

## Security Enhancement

We limit the maximum number of fields in POST requests to prevent abuse or denial-of-service attacks.

``` python
MAX_FIELDS = 5

@app.before_request
def limit_request_fields():
    if request.method == "POST":
        data = request.json
        if data and len(data) > MAX_FIELDS:
            return jsonify({
                "status": "error",
                "message": f"Too many fields in request. Maximum allowed is {MAX_FIELDS}."
            }), 400
```
