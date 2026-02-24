# Frontend-Backend Integration

## Sending HTTP requests with JavaScript fetch
The JavaScript `fetch` allows sending HTTP requests. It is used to enable the frontend to send HTTP requests to backend APIs. 

We will demonstrate the use of JavaScript `fetch` through `login.js`.
`login.js` contains the login form that requests the user to enter email and password. 

``` javascript
/*  use data.status to get HTTP response status (success/error)
	use data.message to get the human-readable message from the backend

	display the HTTP response (error/success) in the frontend
*/

fetch("http://127.0.0.1:8080/auth/login", {
	method: "POST",
	headers: {
		"Content-Type": "application/json",
	},
	body: JSON.stringify(credentials),
	credentials: "include" // ensures browser includes cookies
})
	.then((response) => response.json())
	.then((data) => {
		if (data.status === "success") {
			const user = data.user;
			console.log("Login successful:", user.name, user.email);
			window.location.href = "welcome.html";
		} else if (data.message === "Email doesn't exist. Please register.") {
			// display an inline error if the email is not registered
			emailError.textContent = "The email address you entered isn't connected to an account.";
			emailError.style.display = "block";
			document.getElementById("email").focus();
			console.error("Login failed:", data.message);
		} else if (data.message === "Incorrect password.") {
			passwordError.textContent = "The password that you've entered is incorrect.";
			passwordError.style.display = "block";
			document.getElementById("password").focus();
			console.error("Login failed:", data.message);
		}
	})
	// Network / request-level failure (not application error)
	// Examples:
    // - server down
    // - CORS failure
    // - network disconnected
	.catch((error) => console.error("Error:", error));
```

## Frontend Cookie + Backend Session
In Week 4, we used frontend `sessionStorage` to store a user's information after the user has logged in, and pass variables between pages. However, it is not secure because it is fully accessible to JavaScript and offers no built-in access control. Users who control the browser environment can modify `sessionStorage` values using developer tools. Therefore, `sessionStorage` is generally used only for non-sensitive UI data. User details stored in the frontend `sessionStorage` can be stolen upon a successful XSS (cross-site scripting) attack, where the attacker injects JavaScript inside your page that can read from `sessionStorage`.

One common mitigation strategy is to use the pattern *frontend cookie + backend session*. We will walk through how it works using the user login example.

> Frontend Cookie
- A frontend cookie is a small key-value data stored in the user's browser. It is automatically sent to the server with each request.
- You can control the cookie-sending behavior by setting the `credentials` option in the `fetch` request. `credentials: "include"` tells the browser to include cookies (and HTTP auth headers) with all requests, including cross-origin requests. This requires server to allow it via CORS (Cross-Origin Resource Sharing).
- If the cookie is `HttpOnly`, JavaScript cannot read it via `document.cookie` -> inspect with your browser's developer tools (e.g., on Chrome, Inspect -> Application -> Cookies).

> Same-origin (as opposed to cross-origin)
- Same protocol: `http` or `https`
- Same domain (host): `localhost`, `127.0.0.1`, etc
- Same port

> Backend Flask `session`

Storing data in the backend session (physically on the server) is more secure than storing it in the frontend. The steps below explains how Flask backend `session` works with the frontend cookie.
1. Flask session creation
	- when a user logs in, Flask generates a session ID and stores the user info
	- the session data is not sent to the client - only the session ID is
2. Session cookie
	- Flask sends a session cookie to the browser, containing only the session ID
	- the cookie can be configured with flags like `HttpOnly`, `SameSite`, etc
3. Request identification
	- on subsequent request, the browser automatically sends the session cookie
	- Flask reads the session ID from the cookie and retrieves the corresponding session data from the server
	- this allows the server to identify the user and maintain state securely

Add the below settings in `app.py` to enable Flask sessions.

``` python
app.secret_key = "session-secret-key" # required; Flask uses `secret_key` to sign session cookies

app.config.update( 
	SESSION_COOKIE_HTTPONLY=True, # JS cannot read 
	SESSION_COOKIE_SECURE=False, # allow HTTP for local testing 
)
```

The configuration below specifies the frontend origin allowed for HTTP requests. Now you need to access your frontend through the URL "http://127.0.0.1:8000", note that Flask (and the browser's same-origin policy) considers `localhost` and `127.0.0.1` as different origins, and hence if you use the URL "http://localhost:8000" the HTTP request will fail the CORS check. 

``` python
# http://127.0.0.1:8000 is the frontend origin allowed
# r"/*" matches all backend api endpoints
# supports_credentials=True tells Flask to send the proper CORS headers so that browsers will include and accept cookies for cross-origin requests
# altogether: all backend endpoints are configured to allow cross-origin access from http://127.0.0.1:8000.
CORS(app,
	resources={r"/*": {"origins": "http://127.0.0.1:8000"}},
	supports_credentials=True)
```

<!-- TODO: complete code examples -->
To retrieve the data stored in `session`, you can use
Create a `/me` endpoint for the frontend to verify user identity
Clean the session before storing data into a new session
Clean the session upon logging out

<!-- Todo: Other notes with “for flask sessions” on the backend code -->
When not supplying all required fields in the frontend request, I got a CORS error (the error message should be propagated from the backend instead) – related to preflight OPTIONS request -> to check all error propagations
CORS headers allow a server to tell the browser which origins are allowed to access its resources.

## UML Sequence Diagram
<!-- TODO: complete -->
Now let's visualise how the entire system connects

## End-to-End (E2E) Tests
<!-- TODO: complete -->
Selenium is a widely accepted industry standard for E2E testing. 

We provide examples of end-to-end (E2E) testing for pages `register.html`, `login.html`.

For `register.html` we check for missing fields, invalid email or password, when user registers successfully, duplicated registration

For `login.html` missing fields, invalid email or password, when user logs in successfully, logs in unsuccessfully

## Summary of Scripts Updated/Added
<!-- TODO: double check -->
- `register.js`, `login.js`, `logout.js`
	* On login, the password input type was temporarily changed to `text` to demonstrate E2E testing.
- `logout.html`, `register_successful.html` (for a successful registration)
- `welcome.html` (for a successful login)
- `app.py`

## Extensions 
> Server-Side Rendering (SSR)
Server-side rendering ([SSR](https://developer.mozilla.org/en-US/docs/Glossary/SSR)) is the process of generating the HTML of a web page on the server instead of in the browser. 
The fully rendered page is then sent to the client, which reduces the amount of client-side JavaScript execution. 
Frameworks such as [Next.js](https://nextjs.org/docs/pages/building-your-application/rendering/server-side-rendering) supports built-in SSR. SEO and performance are also improved because crawlers receive fully rendered HTML.
> Secure webside design considerations
- HTTPS
- Input validation & output Encoding
- Secure cookies
- Many more ...