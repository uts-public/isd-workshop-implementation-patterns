# Frontend-Backend Integration

## Implementation
### Sending HTTP requests with JavaScript fetch
The JavaScript `fetch` allows sending HTTP requests. It is used to enable the frontend to send HTTP requests to backend APIs.

We will demonstrate the use of JavaScript `fetch` through `login.js`.
`login.js` contains the login form that requests the user to enter email and password.
The form submission is handled with `addEventListener("submit", ...)`. Before sending the request, `login.js` validates that the fields are not empty and that the email and password formats are valid.

```javascript
fetch("http://127.0.0.1:8080/auth/login", {
	method: "POST",
	headers: {
		"Content-Type": "application/json",
	},
	body: JSON.stringify(credentials),
	credentials: "include", // ensures browser includes and accepts cookies
})
	.then((response) =>
		response.json().then((data) => ({ response, data }))
	)
	.then(({ response, data }) => {
		if (response.ok && data.status === "success") {
			window.location.href = "welcome.html";
			return;
		}

		if (response.status === 404) {
			emailError.textContent = "The email address you entered isn't connected to an account.";
			emailError.style.display = "block";
			document.getElementById("email").focus();
		} else if (response.status === 401) {
			passwordError.textContent = "The password that you've entered is incorrect.";
			passwordError.style.display = "block";
			document.getElementById("password").focus();
		} else {
			formError.textContent = data.message || "Login failed. Please try again.";
			formError.style.display = "block";
		}
	})
	.then(undefined, (error) => {
		console.error("Login failed:", error);
		formError.textContent = "Unable to log in. Please try again.";
		formError.style.display = "block";
	});
```

The first `.then()` pairs the HTTP `response` with the parsed JSON `data`. `response.ok` indicates whether the HTTP request was successful, while `data.status === "success"` identifies the application-level login result. HTTP error statuses such as `404` and `401` can then be used to display the appropriate inline error.

`fetch` does not treat HTTP error statuses as network errors, so the code checks the response status instead of relying only on `.catch()`. The final rejection handler handles request-level failures such as a server being unavailable, a CORS failure, or a disconnected network.

`login.js` also validates empty fields and the email and password formats before sending the request.

```javascript
function isEmailValid(email) {
	const emailPattern = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
	return emailPattern.test(email);
}

function isPasswordValid(password) {
	const passwordPattern = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$#%])[A-Za-z\d@$#%]{6,20}$/;
	return passwordPattern.test(password);
}
```

### Frontend Cookie + Backend Session
In Week 4, we used frontend `sessionStorage` to store a user's information after the user has registered, and pass variables between pages. As discussed in [Week 2](week2.md#cookies-and-browser-storage), JavaScript can access browser storage. `sessionStorage` offers no built-in access control, and users who control the browser environment can modify its values using developer tools. Therefore, `sessionStorage` is generally used only for non-sensitive UI data. User details stored in `sessionStorage` can be stolen upon a successful XSS (cross-site scripting) attack, where the attacker injects JavaScript inside your page that can read from `sessionStorage`.

One common mitigation strategy is to use the pattern *frontend cookie + backend session*. 
We will walk through how it works using the user login example.

#### Frontend Cookie

Cookies are key-value pairs; see [Week 2](week2.md#cookies-and-browser-storage) for an introduction to cookies.

- You can control the cookie-sending behavior by setting the `credentials` option in the `fetch` request. When a user logs in from the frontend, the frontend may send a `fetch` request with `credentials: "include"` which tells the browser to include cookies (and HTTP auth headers) with all requests, including cross-origin requests. 
    - This requires server to explicitly allow credentials via CORS (Cross-Origin Resource Sharing, with implementation below)
- If the cookie is marked `HttpOnly` by Flask (with implementation below), JavaScript cannot read it via `document.cookie`
    - Inspect with your browser's developer tools, e.g., on Chrome, **Inspect** → **Application** → **Cookies**.
    - This helps mitigate cookie theft via XSS by preventing JavaScript access, but it does not fully prevent XSS attacks, as attackers may still perform actions as the user using the authenticated session.

#### Backend Flask `session`

The steps below explains how Flask backend `session` works (default behaviour) with the frontend cookie.

1. Flask session creation
    - When a user logs in, Flask stores session data (e.g. `user_name`) in the `session` object
    - The session data is signed with `SECRET_KEY` (set with `app.secret_key` with implementation below)
    - If `app.secret_key` is changed during an active session, existing session cookies will become invalid because Flask signs session data using this key.
    - The entire session data is stored in a client-side cookie (not a session ID)
    - The cookie can be configured with flags like `HttpOnly`, `SameSite`, etc
    - No session data is stored server-side by default
2. Request identification
    - On subsequent requests, the browser automatically sends the session cookie
    - Flask verifies the cookie signature using the `SECRET_KEY`.
    - If valid, Flask decodes the session data from the cookie and restores the `session` object.
    - This allows the server to identify the user and maintain state without a server-side session store.

Even though the data is stored in the frontend cookie, the Flask `session` object provides the simple dictionary interface to encode/decode cookies and sign data, and automatically verifies it on every request.

#### Enabling Flask sessions (Implementation)

Add the below settings in `app.py`.

```python
app.secret_key = "session-secret-key" # required; Flask uses `secret_key` to sign session cookies

app.config.update( 
	SESSION_COOKIE_HTTPONLY=True, # mark the cookie HttpOnly; JS cannot read 
	SESSION_COOKIE_SECURE=False, # allow HTTP for local testing 
	SESSION_COOKIE_SAMESITE="Lax", # prevents the browser from sending session cookies on cross-site POST requests
)

# http://127.0.0.1:8000 is the frontend origin allowed
# r"/*" matches all backend api endpoints
# supports_credentials=True tells Flask to send the proper CORS headers so that browsers will include and accept cookies for cross-origin requests
# altogether: all backend endpoints are configured to allow cross-origin access from http://127.0.0.1:8000.
CORS(
	app,
	origins=["http://127.0.0.1:8000"],
	supports_credentials=True
)

app.register_blueprint(users_bp,url_prefix = "/users")
app.register_blueprint(auth_bp,url_prefix = "/auth")
```

The `CORS` configuration specifies the frontend origin allowed for HTTP requests. Access the frontend through `http://127.0.0.1:8000`; see [Week 2](week2.md#the-client-server-architecture) for why `localhost` and `127.0.0.1` are different origins.

#### Storing user data after the user has logged in

In Week 7, the `/login` route in `backend/routes/auth.py` stores the user data in the backend `session`.

```python
session.clear() # clears the session for the newly logged in user
session["user_name"] = user["name"] # stores key-value pair "user_name": user["name"] in the session object
session["user_email"] = user["email"] # stores key-value pair "user_email": user["email"] in the session object
```

#### Retrieving user identity from the backend `session`

We have created a `/me` endpoint in `auth.py` which allows HTTP GET requests from the frontend to retrieve the user's identity from the backend `session`.

```python
@auth_bp.route("/me", methods=["GET"])
def me():
    if "user_name" not in session or "user_email" not in session:
        return jsonify({"status": "error", "message": "Not logged in"}), 401
    return jsonify({
        "status": "success",
        "user": {
            "name": session["user_name"],
            "email": session["user_email"],
        }
    }), 200
```

On the frontend welcome page, once a user is logged in and directed to the welcome page, we confirm the user's identity with the following `fetch` script.
This will be used to control access based on user role and identity in future weeks. 

```javascript
fetch("http://127.0.0.1:8080/auth/me", {
	method: "GET",
	credentials: "include", // include cookies in the request
})
```

#### Clear Flask backend session

We also create an api endpoint `/logout` on `auth.py`, which clears the backend `session`.

When a logged-in user clicks the `Logout` button on `welcome.html`, they are navigated to `logout.html`. The page loads `logout.js`, which sends a `GET` `fetch` request with `credentials: "include"` to `/auth/logout` to clear the Flask backend `session`.

```python
@auth_bp.route("/logout", methods=["GET"])
def logout():
    session.clear()
    return jsonify({"status": "success", "message": "Logged out successfully"}), 200
```

The `/debug-session` route returns the contents of the current Flask session and can be used while developing session behaviour.

```python
@auth_bp.route("/debug-session", methods=["GET"])
def debug_session():
    return jsonify(dict(session))
```

### DOM Manipulation With JavaScript
On the welcome page, we display a logout button for logged-in users and a message prompting users to log in if they are not authenticated. This requires different UI for different users. We use JavaScript below to insert the logout button so that it is only rendered for logged-in users.
- `document.createElement` creates the `button` element
- `appendChild` appends the logout button to the `mainContainer` element

```javascript
const logoutBtn = document.createElement("button");
logoutBtn.id = "logoutBtn";
logoutBtn.textContent = "Logout";
mainContainer.appendChild(logoutBtn);
```

## UML Sequence Diagram
Now let's visualise how the entire system connects thorugh a sequence diagram. You can refer to the example [Login Sequence Diagram](images/login-uml-sequence-diagram.jpg).

A sequence diagram is an interaction diagram that emphasizes the time-ordering of messages. It can be used to illustrate particular senarios involving the user interacting with the system. It should include:
- External actor 
- Lifeline of all participants
- Messages
- Sequence fragments (also called combined fragments, including loops, branches, alternatives)

For more details on notations, refer to the guides below:
 
- [Sequence Diagram](https://www.visual-paradigm.com/learning/handbooks/software-design-handbook/sequence-diagram.jsp) 
- [Sequence Diagram Tutorial](https://online.visual-paradigm.com/diagrams/tutorials/sequence-diagram-tutorial/)
- [Alternative Combined Fragments](https://knowhow.visual-paradigm.com/uml/seq-diagram-combined-fragment/)

## Summary of Major Code Changes
- `login.html`, `login.js`
    - Adds frontend email and password validation.
    - Sends login credentials with `credentials: "include"`.
- `logout.html`, `logout.js`
    - Logs out through the backend session endpoint.
- `register-successful.html`, `register-successful.js`
    - Confirms registration status after successful student registration
- `welcome.html`, `welcome.js`
    - Student page after successful login.
    - Retrieves and displays the logged-in user and creates the logout button.
- `auth.py`
    - Stores the user identity in the Flask session and provides `/me`, `/logout`, and `/debug-session` endpoints.
- `app.py`
    - Configures the session cookie and credential-enabled CORS.

## Extensions 
### Session security and deployment considerations

- Production-grade systems may support key rotation by maintaining multiple valid signing keys simultaneously.
- Storing session data on the backend (*server-side session storage*) can improve security and control compared with storing session data entirely in the client-side cookie, but is not automatically secure.
    - Out of scope for ISD (introductory-level, prototype software, minimal framework).
    - To enable server-side sessions in Flask, additional components are required, e.g., Flask-Session with a backend store such as Redis or a database to persist session data outside the client cookie.
    - In production systems, server-side session management is commonly used to improve security and control.
        - Explore modern frameworks such as `Django` which have more integrated authentication/session handling options.

### Server-Side Rendering (SSR)

Server-side rendering ([SSR](https://developer.mozilla.org/en-US/docs/Glossary/SSR)) is the process of generating the HTML of a web page on the server instead of in the browser. 
The fully rendered page is then sent to the client, which reduces the amount of client-side JavaScript execution. 
Frameworks such as [Next.js](https://nextjs.org/docs/pages/building-your-application/rendering/server-side-rendering) supports built-in SSR. SEO and performance are also improved because crawlers receive fully rendered HTML.

### Secure webside design considerations

- HTTPS
- Input validation & output Encoding
- Secure cookies
- Many more ...