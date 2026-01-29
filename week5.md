# Flask Backend & Unit Testing

## Setup

> venv

The `venv` module is a built-in Python module (v3.3+) for creating isolated Python environments or "virtual environments". Each virtual environments contains their own independent set of Python packages installed in their site directories.

- start a venv in the `weekx/` folder (we will always run code from this folder) with `$ python -m venv <venv_folder_name>`. By doing so, we put the `venv/` folder in the same directory as the backend project `backend/`.
- (in bash) activate the virtual environment with `$ source <venv_folder_name>/Scripts/activate`
- deactivate the venv with `$ decativate`
- add `**/venv/` to your `.gitignore`

> Runing Python scripts as modules

In Python, a relative path is resolved relative to the current working directory (CWD), and you are not restricted to running your script from a particular folder. This can lead to issues when importing or accessing files from other Python scripts if the working directory differs from the script’s location. Therefore, we suggest that you run Python Scripts as modules instead. Below are the steps.

- add a `__init__.py` in the root (Python project) folder (in this case, `backend/`) to enable it to run as module; the file can be empty.
- in the `weekx/` folder, run your script `backend/app.py` as a module with `-m`:`$ python -m backend.app`.

## Flask Backend
> Flask

[Flask](https://flask.palletsprojects.com/en/stable/) is a lightweight, micro web framework for Python. It’s designed for building web applications and APIs quickly.

> Installation

Flask supports Python v3.9+. Activate your venv and install Flask into it with `$ pip install Flask`.

> Minimal backend app with no framework

The code snippet below shows how we create a minimal backend with the `http.server` library only. This enables an API endpoint for a GET request, you need to manually send the response, header

```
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

where,
- you subclass `BaseHTTPRequestHandler` and define methods like `do_GET`, `do_POST` 
- you handle the request with 
    * `self.path` - the API endpoint
    * `self.headers` - the HTTP headers sent by the client
    * `self.rfile` - the request body
- you construct the response with
    * `self.send_response(200)` - the HTTP status code
    * `self.send_header("Content-Type", "application/json")` and `self.end_headers()` - adds a single HTTP header to the response
    * `self.wfile.write(json.dumps({...}).encode())` - sends the response content to the client
- you run the backend app on the HTTPServer and enable it to listen for requests with `HTTPServer(("127.0.0.1", 8080), Handler).serve_forever()`

> Equivalence in Flask

With Flask, the above code becomes:

```
from flask import Flask, request

app = Flask(__name__)

@app.route('/welcome', methods=["POST"])
def welcome():
    data = request.json
    username = data.get("name")
    return {"status":"success", "message": f'Hello, {username}!'}, 200

if __name__ == "__main__":
    app.run(debug=True, host="127.0.0.1", port=8080)
```

Flask simplifies the coding by:
- Creating a Flask application instance `app = Flask(__name__)`
- Using the decorator `@app.route` to map a URL endpoint (`/welcome`) to a Python function (`welcome`). `methods=["POST"]` specifies which HTTP methods this endpoint accepts. It is equivalent to `app.route("/welcome", methods=["POST"])(welcome)`. Note that in Python, a decorator only applies to the function (or class) immediately below it.
- The `request` object, which gives access to the incoming HTTP request data (headers, body, form, JSON); as the request's `Content-Type` is `application/json`, you can use `request.json` to access the payload (body) of the request; eliminating handling of raw bytes or manual json parsing.

> Running the app

- `app.run(debug=True, host="127.0.0.1", port=8080)` 
    * `app.run` starts Flask's built-in development server (usually not used in production)
    * `debug=True` switches on the debug mode which support automatic reloading (on saved changes)
    * the debug mode enables Flask to print detailed information about requests and a detailed traceback in the browser when an error occurs
    * specifies the network interface (`127.0.0.1` or localhost) and port (8080) the server listens on; the full ip address of the server is `http://127.0.0.1:8080/`
- start the server by running `$ python -m backend.app`

> Caveat: You normally create a GET endpoint to retrieve data. However, according to the HTTP specification, GET requests should not include a body, and Flask does not reliably process a payload in a GET request. If you need to send a request with a body, the standard approach is to use a POST endpoint instead.

## Unit Testing
> Theory

> unittest

a.	A simple algorithm (present a pseudocode) to decide if a student can be assigned to a project
b.	TestAllocation(unittest.TestCase), setUp(), teardown()
c.	explain available assertions at least 2 and insert them in code, e.g., self.assertEqual(), self.assertTrue()

`python -m unittest backend.tests.unittest.test_login_db_crud`

## Secure Backend Design

a.	backend-based session storage + server-side rendering is more secure, but we omit it in this class
b.	prevent unnecessary data from being passed through http requests: set max # of parameters or define the parameters accepted
c.	https://onewebcare.com/blog/best-practices-for-secure-website-development/
d.	SSR https://developer.mozilla.org/en-US/docs/Glossary/SSR
e.	Next.js https://nextjs.org/docs/pages/building-your-application/rendering/server-side-rendering
