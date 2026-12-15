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

    return {"status": "success", "message": "Login successful", "user": {
        "name": user.name,
        "email": user.email,
        "gender": user.gender,
        "favcol": user.favcol
    }}, 200
```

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
CORS(app, origins=["http://127.0.0.1:8000", "http://localhost:8000"])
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

The script `backend/tests/test_auth_api.py` contains tests for API endpoints. We use `unittest` and `requests`:

``` python
response = requests.post(
    f"{BASE_AUTH_URL}/register",
    json=TEST_USER,
    headers=HEADERS
)
```

- `response.status_code` gets the status code.
- `response.text` gets the response message.
- `response.json()` parses JSON.

### Testing Flask sessions

The following illustrative test logs in with an existing user, then requests their identity without sending the session cookie:

``` python
def test_get_session_failure(self):
    login_response = requests.post(f"{BASE_AUTH_URL}/login", json=TEST_USER, headers=HEADERS)
    self.assertEqual(login_response.status_code, 200)
    response = requests.get(f"{BASE_AUTH_URL}/me", headers=HEADERS)
    self.assertEqual(response.status_code, 401)
```

The login succeeds, but these separate `requests` calls do not automatically share cookies. The `/me` request therefore has no session cookie and returns `401`. A browser that has retained the login cookie can send it with a subsequent request to `http://127.0.0.1:8080/auth/me` and retrieve the user's identity.

To retain cookies across requests in a test, use `requests.Session()`. The API tests use this to log in and then access `/welcome`; their unauthenticated tests request `/me` or `/welcome` without a session cookie.

`requests` is a synchronous HTTP client: `requests.post(...)` waits for the response before execution continues.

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
