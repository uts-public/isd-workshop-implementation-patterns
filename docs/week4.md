# Flask Backend & Unit Testing

## Setup

> venv

The `venv` module is a built-in Python module (v3.3+) for creating isolated Python environments or "virtual environments". Each virtual environment contains its own independent set of Python packages installed in their site directories.

- start a venv in the `weekx/` folder (we will always run code from this folder) with `$ python -m venv <venv_folder_name>`. By doing so, we put the `venv/` folder in the same directory as the backend project `backend/`.
- (in bash) activate the virtual environment with `$ source <venv_folder_name>/Scripts/activate`
- deactivate the venv with `$ deactivate`
- add `**/venv/` to your `.gitignore`

> Running Python scripts as modules

In Python, a relative path is resolved relative to the current working directory (CWD), and you are not restricted to running your script from a particular folder. Therefore, we suggest that you run Python scripts as modules instead.

- add a `__init__.py` in the root (Python project) folder (in this case, `backend/`) to enable it to run as a module; the file can be empty.
- in the `weekX/` folder, run your script `backend/app.py` as a module with `-m`: `$ python -m backend.app`.

## Flask Backend

> Flask

[Flask](https://flask.palletsprojects.com/en/stable/) is a lightweight, micro web framework for Python. It’s designed for building web applications and APIs quickly.

> Installation

Flask supports Python v3.9+. Activate your venv and install Flask into it with `$ pip install Flask`.

> Minimal backend app with no framework

The code snippet below shows how we create a minimal backend with the `http.server` library only. This enables an API endpoint for a POST request.

``` python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        if self.path == "/welcome":
            length = int(self.headers["Content-Length"])
            data = json.loads(self.rfile.read(length))
            name = data.get("name")

            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.end_headers()

            self.wfile.write(
                json.dumps({
                    "status": "success",
                    "message": f"Hello, {name}!"
                }).encode()
            )

if __name__ == "__main__":
    HTTPServer(("127.0.0.1", 8080), Handler).serve_forever()
```

You subclass `BaseHTTPRequestHandler` and define methods like `do_GET` and `do_POST`. The built-in dispatch mechanism maps HTTP methods to reserved method names:

- GET → `do_GET()`
- POST → `do_POST()`
- PUT → `do_PUT()`

Handle the request with `self.path`, `self.headers`, and `self.rfile`; construct the response with `send_response()`, `send_header()`, `end_headers()`, and `wfile.write()`.

> Equivalence in Flask

With Flask, the above code becomes:

``` python
from flask import Flask, request

app = Flask(__name__)

@app.route("/welcome", methods=["POST"])
def welcome():
    data = request.json
    username = data.get("name")
    return {"status": "success", "message": f"Hello, {username}!"}, 200

if __name__ == "__main__":
    app.run(debug=True, host="127.0.0.1", port=8080)
```

Flask simplifies the coding by:

- creating a Flask application instance `app = Flask(__name__)`;
- using `@app.route` to map a URL endpoint to a Python function;
- using `methods=["POST"]` to specify which HTTP methods the endpoint accepts;
- providing the `request` object for access to the incoming HTTP request data.

> Running the app

- `app.run(debug=True, host="127.0.0.1", port=8080)`
  - `app.run` starts Flask's built-in development server.
  - `debug=True` enables automatic reloading and detailed debugging.
  - `127.0.0.1` and `8080` specify the network interface and port.
- start the server by running `$ python -m backend.app`

Dynamic routes can capture values from the URL:

``` python
@app.route("/welcome/<username>")
def welcome_user(username):
    return f"Welcome, {username}"
```

Visiting `http://127.0.0.1:8080/welcome/yh` returns `Welcome, yh`.

> Caveat

You normally create a GET endpoint to retrieve data. According to the HTTP specification, GET requests should not include a body, and Flask does not reliably process a payload in a GET request. If you need to send a request with a body, use a POST endpoint.

## Unit Testing

Unit testing is a form of software testing by which isolated source code is tested to validate expected behavior. Unit testing describes tests that are run at the unit level, e.g., a single function, method, class, or small module.

> Project bidding [^1]

Project bidding is a simple algorithm to decide if a student can be assigned to a project. The full implementation is provided in `week5/backend/project_bidding.py`. The bidding rules are:

- Each student (user) has 10 bids and can nominate themselves to 1 project.
- Students submit bids to the technical, communication, and innovation categories.
- A project defines the weights for each category.
- The weighted bids are calculated as the sum of the weighted bids in all categories.
- Each project defines the maximum number of students, with 6 as the default maximum.
- Students are ranked based on their weighted bids and the top X students are placed on a project, where X is at most the project maximum.

> Python's `unittest`

The Python `unittest` module is a built-in testing framework. Create a test class by extending `unittest.TestCase`, for example:

``` python
class TestAllocation(unittest.TestCase):
```

- `setUp()` runs before each test case.
- `tearDown()` runs after each test case.
- Test methods start with `test_`.
- `assertEqual()`, `assertTrue()`, and `assertIn()` check test results.
- Run tests with `python -m unittest discover -s <folder-name>` or `python -m unittest backend/test_project_bidding.py`.

> Test coverage

Test coverage depends on risk, business needs, quality, and regulatory requirements. Unit tests should cover core business logic, integration tests should cover key workflows, and end-to-end tests should cover core flows.

[^1]: Project bidding logic is not fully incorporated in the sample code.
