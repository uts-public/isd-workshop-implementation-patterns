# Flask Backend & Unit Testing

## Setup

### venv

The `venv` module is a built-in Python module (v3.3+) for creating isolated Python environments or "virtual environments". Each virtual environment contains its own independent set of Python packages installed in their site directories.

- start a venv in the `weekx/` folder (we will always run code from this folder) with `$ python -m venv <venv_folder_name>`. By doing so, we put the `venv/` folder in the same directory as the backend project `backend/`.
- (in bash) activate the virtual environment with `$ source <venv_folder_name>/Scripts/activate`
- deactivate the venv with `$ deactivate`
- add `**/venv/` to your `.gitignore`

### Running Python scripts as modules

In Python, a relative path is resolved relative to the current working directory (CWD), and you are not restricted to running your script from a particular folder. Therefore, we suggest that you run Python scripts as modules instead.

- add a `__init__.py` in the root (Python project) folder (in this case, `backend/`) to enable it to run as a module; the file can be empty.
- in the `weekX/` folder, run your script `backend/app.py` as a module with `-m`: `$ python -m backend.app`.

## Flask Backend

### Flask

[Flask](https://flask.palletsprojects.com/en/stable/) is a lightweight, micro web framework for Python. It’s designed for building web applications and APIs quickly.

### Installation

Flask supports Python v3.9+. Activate your venv and install Flask into it with `$ pip install Flask`.

```python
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

### GET and request bodies

You normally create a GET endpoint to retrieve data. According to the HTTP specification, GET requests should not include a body, and Flask does not reliably process a payload in a GET request. If you need to send a request with a body, you can use a POST endpoint.

### Running the app

- `app.run(debug=True, host="127.0.0.1", port=8080)`
  - `app.run` starts Flask's built-in development server.
  - `debug=True` enables automatic reloading and detailed debugging.
  - `127.0.0.1` and `8080` specify the network interface and port.
- start the server by running `$ python -m backend.app`

## Unit Testing

Unit testing is a form of software testing by which isolated source code is tested to validate expected behavior. Unit testing describes tests that are run at the unit level, e.g., a single function, method, class, or small module.

### Project bidding

Project bidding is a simple algorithm to decide whether a student can be registered for a project and allocated to one. The implementation is provided in `backend/project_bidding.py` in Week 4. The bidding rules are:

- Each student (user) has 10 bids and can nominate themselves to 1 project.
- Students submit bids to the technical, communication, and innovation categories.
- A project defines the weights for each category.
- The weighted bids are calculated as the sum of the weighted bids in all categories.
- Each project defines the maximum number of students, with 6 as the default maximum.
- Students are ranked based on their weighted bids and the top X students are placed on a project, where X is at most the project maximum.
- Registering negative bids or bids that exceed the available 10 bids should fail.
- A student who has already registered should not be able to register again.

### Python's `unittest`

The Python `unittest` module is a built-in testing framework. Create a test class by extending `unittest.TestCase`, for example:

```python
class TestAllocation(unittest.TestCase):
```

The test class in `backend/test_project_bidding.py` uses `setUp()` to create a new in-memory `DB`, an `Admin`, three `Project` objects, and 20 `User` objects before every test. `tearDown()` clears the in-memory lists and removes the test references after each test.

Test methods start with `test_`. For example, the registration test calls `User.register()` and compares the result with the expected message:

```python
def test_registration_success(self):
    student = self.students[0]
    m = student.register("Coorporate Website Redesign", 5, 3, 2)
    self.assertEqual(student.registered, True)
    self.assertEqual(m, "Registration successful!")
```

The test for duplicate registration first registers a student and then calls `register()` again:

```python
def test_duplicated_registration_fail(self):
    student = self.students[0]
    student.register("Coorporate Website Redesign", 5, 3, 2)
    m = student.register("Coorporate Website Redesign", 5, 3, 2)
    self.assertEqual(m, "You have already registered")
```

The allocation test creates random registrations, calls `Admin.allocate()` for a project, and verifies that the number of allocations does not exceed the project's `max_students` value:

```python
self.admin.allocate(project_name)
project_allocations = self.db.get_allocations_by_project_name(project_name)
project = self.db.get_project_by_name(project_name)
self.assertTrue(len(project_allocations) <= project.max_students)
```

- `setUp()` runs before each test method.
- `tearDown()` runs after each test method.
- `assertEqual()` checks whether two values are equal.
- `assertTrue()` checks whether a condition is true.
- Test files and test classes can use `random` data, but tests should still assert the expected invariants.

From the `week4/` folder, run the test file directly with:

```bash
python -m unittest backend.test_project_bidding
```

You can also discover tests in a folder with:

```bash
python -m unittest discover -s backend
```

### Test coverage

Test coverage depends on risk, business needs, quality, and regulatory requirements. Unit tests should cover core business logic, integration tests should cover key workflows, and end-to-end tests should cover core flows.
