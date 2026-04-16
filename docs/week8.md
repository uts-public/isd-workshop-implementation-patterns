# Controller of MVC

We continue to work on the backend to improve modularity and testability of different components.

## Modelling Entities & Attributes – Model (of MVC) Refactoring

We create a `User` class to be used in the DAL `db_crud.py`. More specifically, this changes the return values from the `sqlite3.Row` object with user data to a `User` object for read operations, e.g., in `get_user_by_email`, `get_user_by_id`, `get_all_users`. 

Modelling entities helps ensure consistent formatting across return values. Modelled entities can be mapped to database tables with aligned fields and constraints. This improves collaboration with other developers and supports maintainability as the project evolves. 

> Caveat: In the sample code, we haven't incorporated the `User` class in other operations yet as it's uncessary for now.

## Separating Controllers From Routes

We refactor `auth.py` and `users.py` to separate `auth.py` into `auth_controller.py` + `auth.py`; and separate `users.py` into `user_controller.py` + `users.py`. 

> Routes

Now routes only expose the API endpoints, get the data from the request and format responses as `jsonify(response), status` to ensure consistency. The first returned value of a Flask route is always the response body, while the second value is interpreted as the status code if it's an int. We also move the definition of `login_user` to the User Controller. 

``` python
from backend.controllers.auth_controller import login_user

auth_bp = Blueprint("auth", __name__)

@auth_bp.route("/login", methods=["POST"])
def login():
    data = request.json
    response, status = login_user(data)
    return jsonify(response), status
```

The response will later be handled by the frontend via JavaScript `fetch()` (more in Week 9).

> Controllers

The controllers `auth_controller.py` and `user_controller.py` use the `CRUD` functions defined on the DAL. 
The input parameter `data` to the `login_user` function below is the payload of the HTTP request.
The controllers are designed with return values in the same format `{"status": "<success/failure>", "message": "xxx"}, status_code`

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

    return {
        "status": "success",
        "message": "Login successful",
        "user": {
            "name": user.name,
            "email": user.email,
            "gender": user.gender,
            "favcol": user.favcol
        }
    }, 200
```

> Format Validation

We implement server-side validation for email and password format during registration in `auth_controller.py`. If the email and password meet formatting requirements, the user request is forwarded to the corresponding route.

``` python
import re

def is_email_valid(email):
    return bool(re.match(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$', email))
```

In the code above, `re` is the Python regex module, and here we want to match the email with the pattern `r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'`. This regex requires the email to be a string in the format of `x@y.z` where

- `r''` is used for creating raw (unformatted) strings
- `^` is the start of the string
- `[...]` is a character class meaning matching any one character from this set
- `+` at least one (of the characters) in the previous `[...]`
- `x` is a combination of letters (lower case or upper case), digits and some symbols (`._%+-`)
- `y` is a combination of letters (lower case or upper case), digits and some symbols (`.-`)
- `z` is a string of 2 or more letters (lower or upper case)
- inside of `[...]`, `+` is just a literal plus sign
- `re.match(<pattern>,<string>)` returns a match object if it matches at the beginning, otherwise `None`
- then use `bool()` to convert it to `True` or `False`

`sqlite3` query responses are sometimes hard to interpret or may not provide what the user needs. Hence your controller needs to return meaningful messages that can be understood by the developers and users. For example, when querying a user by email with `get_user_by_email`, if the queried user doesn't exist, `fetchone()` will return `None` instead of raising an error. In this case, your controller should interpret this as "Queried user does not exist."

> Dynamic route

Flask allows defining routes with variables, or dynamic routes (as opposed to static routs with fixed paths). The code snippet below provides an example (depite not integrated in the sample workshop code).


``` python
@app.route('/user/<username>/project/<int:project_id>')
def show_project(username, project_id):
    return f'{username} is allocated to project {project_id}'
```

Here,
- `<username>` is a URL parameter placeholder; Flask automatically captures its value from the incoming request and passes it as an argument to the view function `show_project`.
- the URL parameter names must match the view function's parameter names.
- `<int:post_id>` is a type converter, it automatically converts the URL segment to an integer.

### Request Flow
The request flow between the different (MVC) components hence become

```mermaid
flowchart BT
    Database["Database"]
    DAL["DAL (Model)"]
    Controller["Controller"]
    APIEndpoints["API Endpoints"]
    Frontend["Frontend"]

    Frontend -- "HTTP request" --> APIEndpoints
    APIEndpoints -- "Route request to controller" --> Controller
    Controller -- "Invoke business logic & Send requests to access/modify data" --> DAL
    DAL -- "Execute SQL query" --> Database

    Database -- "Return query results" --> DAL
    DAL -- "Responses (data, status, notifications of changes)" --> Controller
    Controller -- "Prepare API response" --> APIEndpoints
    APIEndpoints -- "HTTP response" --> Frontend
```

### Testing (of Controller)
Separating controllers from routes allows controllers to be tested separately without starting the API server and initiating HTTP requests, which enables developers to perform unit testing efficiently. As an example, in the test case `test_admin_add_and_get_user()`, we add a new user with `add_new_user()` defined in the user controller, and test that the user has been successfully added to database with `view_user()`.

The script `backend/tests/test_auth_api.py` contains tests for API endpoints. For simplicity, we will use the `unittest` module to manage API endpoint tests. *Other alternatives such as Postman and cURL are not required in ISD.* You need to import the `requests` module to enable sending HTTP requests, and use the following syntax to send the request and obtain the response. 
``` python
    response = requests.post(f"{BASE_AUTH_URL}/register", json=TEST_USER, headers=HEADERS)
```

To analyze the response, you can use `response.status_code` to get the status code,  `response.text` to get the response message, and `response.json()` to parse response in the JSN format, following syntax
``` python
    data = response.json()
    print(data["user_id"])
```

> What to check in the tests

- Exact value: verify returned data matches expected values
    * E.g., after creating a user, querying should return correct user info (email, name, etc.)
    * Also good for status/type fileds
- None-existing item: ensure proper handling of missing data
    * E.g., with `assertIsNone()`
- Status code: verify HTTP status codes
- Response structure: check JSON fields exist and have correct types
    * Consider using partial match with `assertIn()`, e.g., `self.assertIn("not found", data["message"].lower())`
- Edge cases/invalid input: missing fields, invalid email, weak password, etc

## Security Enhancement

We add the following to the `create_app()` function in `app.py` to limit the maximum number of fields in POST requests to `MAX_FIELDS` to prevent abuse/denial-of-service (DOS) attacks. Function `limit_request_fields` is executed automatically on every incoming request.

```python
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

## API Testing (Managed with `unittest`)

API testing using modules `unittest` and `requests` for HTTP requests in `test_auth_api.py`.

``` python
import unittest
import requests

BASE_AUTH_URL = "http://127.0.0.1:8080/auth"
HEADERS = {"Content-Type": "application/json"}

TEST_USER = {
    "email": "authuser@example.com",
    "password": "XXXXXXXX",
    "name": "Auth User"
}

...

def test_1_register_user(self):
    """Test POST /auth/register"""
    print("="*30)
    print("1 POST /auth/register")
    print("="*30)
    response = requests.post(f"{BASE_AUTH_URL}/register", json=TEST_USER, headers=HEADERS)
    print(response.status_code, response.text, "\n")
    self.assertIn(response.status_code, [200, 201], "User registration failed")
```

In the above code,
- `request.post` sends an HTTP POST request to the specified URL `{BASE_AUTH_URL}/register`, sendings the details of the `TEST_USER` and specifying headers `{"Content-Type": "application/json"}` so that the data is sent as a JSON object. 
- The response is then returned from the API endpoint with the status code and response text.
- We use `assertIn` to check the value of the `status_code`, and if it is not 200 or 201, the test has failed.

> API endpoint testing in Postman/cURL

- Postman organizes tests by collections, each collection contains requests, 
- Data should be sent in the body as raw JSON, not as URL parameters.
- cURL is a command-line tool available on all major operating systems which also supports sending HTTP requests. The setup is much simpler for cURL and it can be used for API endpoint testing alongside development. The example command 
``` bash
curl -X POST http://127.0.0.1:8080/welcome -H "Content-Type: application/json" -d '{"name":"alice"}'
``` 
sends the payload `{"name":"alice"}` to the API endpoint `http://127.0.0.1:8080/welcome` using an HTTP POST method with the header specified.
