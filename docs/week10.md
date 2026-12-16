# Week 10 — Connecting Frontend & Backend (Student Walkthrough)

Welcome! This week we're going to take everything you've learned so far and **wire it all together** to build a real, dynamic web app.

By the end, you'll be able to:

- Send data between a JavaScript frontend and a Python (Flask) backend
- Fetch data from an API and display it on a page
- React to user input (clicks, typing) and update the UI
- Understand *why* `async`/`await` matters
- Run an end-to-end test that drives a real browser

> **How to use this guide:** Read each section, run the code yourself, and try the *Think about it* questions before peeking at the answers. Don't just copy — type it out.

---

## What You Should Already Know

Before starting, you should be comfortable with:

- JavaScript basics (variables, functions, arrays)
- Event handlers — `onclick`, `addEventListener`
- `async` / `await`
- A basic Flask backend (routes, returning JSON)

If any of these feel shaky, go back and review **Week 2** before continuing.

---

## 1. The Big Picture

Every modern web app follows roughly the same flow:

```
User Action → JavaScript → fetch() → Backend (Flask) → Database → Response → UI Update
```

Each arrow is a step where things can go wrong, so it pays to know exactly which piece is doing what.

> **Think about it:** Where does JavaScript run? Where does Python run?
>
> <details><summary>Show answer</summary>
>
> JavaScript runs **in the user's browser** (client-side). Python/Flask runs **on the server** (your laptop, or a deployed machine). They communicate over HTTP.
>
> </details>

---

## 2. Frontend Code Structure

When your `script.js` grows past ~50 lines, you'll want to split it into three clear sections:

```js
// ─── Data ────────────────────────────────
async function loadData() { /* fetch from backend */ }

// Handlers
function handleClick() {}

// ─── Rendering ───────────────────────────
function renderData() { /* update the UI */ }
```

Why three groups?

| Group | Job |
|---|---|
| **Data** | Talk to the backend, get/send data |
| **Handlers** | React to what the user does |
| **Rendering** | Put data on screen |

> **Think about it:** Why not just put everything inside one big function?
>
> <details><summary>Show answer</summary>
>
> - Hard to read (you scroll forever)
> - Hard to debug (where's the bug? somewhere in 200 lines…)
> - Not reusable (you can't call "the rendering part" by itself)
>
> </details>

---

## 3. Fetching Data from the Backend

This is the bridge between your frontend and backend:

```js
async function loadData() {
  const response = await fetch("http://127.0.0.1:8080/projects/list");
  const data = await response.json();
  if (data.status === "success") {
    renderProjects(data.projects);
  }
}
```

Breakdown:

- `fetch(...)` — sends an HTTP request to the URL
- `await` — waits for the network response before continuing
- `.json()` — parses the JSON body into a JS object

> **Think about it:** What happens if you remove `await`?
>
> <details><summary>Show answer</summary>
>
> `fetch()` returns a **Promise** — a placeholder for a future result. Without `await`, `response` would be a Promise object, not the actual response, and `response.json()` would crash.
>
> </details>

---

## 4. Rendering Data to the UI

Once you have the data, you need to put it on screen. The pattern is **clear, then build**:

```js
function renderProjects(projects) {
  const tableBody = document.getElementById("project-table-body");
  tableBody.innerHTML = "";

  projects.forEach(project => {
    const row = document.createElement("tr");
    row.innerHTML = `
      <td>${project.name}</td>
      <td>${project.client}</td>
    `;
    tableBody.appendChild(row);
  });
}
```

What's happening:

- `tableBody.innerHTML = ""` — wipe whatever was there before
- `document.createElement("tr")` — build a new table row in memory
- `appendChild(row)` — actually attach it to the table body

> **Think about it:** Why do we clear `innerHTML` first?
>
> <details><summary>Show answer</summary>
>
> Otherwise every time `renderData()` runs, it **adds** more items on top of the old ones — you'll end up with duplicates piling up forever.
>
> </details>

---

## 5. Handling User Input

Most interactivity comes from listening to events on inputs:

```js
const searchInput = document.getElementById("project-search");

searchInput.addEventListener("input", function () {
  const searchTerm = searchInput.value.toLowerCase();
  const filteredProjects = allProjects.filter(project =>
    project.name.toLowerCase().includes(searchTerm) ||
    project.client.toLowerCase().includes(searchTerm)
  );
  renderProjects(filteredProjects);
});
```

> **Think about it:** Where does the `event` parameter come from? You never call `handleSearch(event)` yourself.
>
> <details><summary>Show answer</summary>
>
> The browser passes it in automatically. When the event fires (the user types), the browser calls **your** function with an `Event` object describing what happened.
>
> </details>

---

## 6. Conditional UI Rendering

Different users see different things. Admins see admin buttons, regular users don't:

```js
if (role === "admin") {
  const createButton = document.createElement("button");
  createButton.textContent = "Create New Project";
  createButton.id = "project-create-button";
  createButton.addEventListener("click", handleCreateProject);
  dashboard.insertBefore(createButton, searchInput);
}
```

> **Think about it:** Is hiding the admin button enough to make the system secure?
>
> <details><summary>Show answer</summary>
>
> **No.** Anyone can open DevTools and unhide the button, or just hit the admin endpoint directly with `fetch()`. Frontend hiding is for *user experience*, not *security*. Real security must be enforced on the **backend** by checking the user's role on every request.
>
> </details>

---

## 7. Async Gotchas (Race Conditions)

Here's a bug that catches almost everyone the first time:

```js
// BROKEN
fetchUserRole();
if (role === "admin") { /* ... */ }
```

The `if` runs *before* `fetchUserRole()` has finished, so `role` is still undefined.

```js
// FIXED
await fetchUserRole();
if (role === "admin") { /* ... */ }
```

> **Think about it:** Why does the first version fail?
>
> <details><summary>Show answer</summary>
>
> `fetchUserRole()` is asynchronous — it kicks off a request and returns immediately. JavaScript doesn't wait. By the time the data arrives, the `if` line has already been evaluated (and skipped). `await` forces JavaScript to pause until the promise resolves.
>
> </details>

---

## 8. Updating the UI After Changes

When you change something on the backend (delete, update, create), the frontend doesn't know about it until you tell it to refresh:

```js
await handleRemoveProject(projectName);
loadProjects();
```

> **Think about it:** What happens if you skip the second line?
>
> <details><summary>Show answer</summary>
>
> The backend changes, but the frontend is still showing stale data. Users see the *old* state and think nothing happened. Worst case: they click delete twice.
>
> </details>

---

## 9. Optional — Auto Refresh

If you want the UI to keep itself up to date without the user clicking anything:

```js
setInterval(loadData, 5000); // every 5 seconds
```

**Use sparingly.** Calling the backend every 5 seconds for every user adds up fast. Only use it when fresh data really matters (live dashboards, chats).

---

## 10. End-to-End Testing

Unit tests check **one function**. End-to-end (E2E) tests check the **whole user journey** by opening a real browser and interacting with the frontend. The Week 10 test suite uses Selenium WebDriver with Chrome to test the registration page.

Install Selenium in the virtual environment:

```bash
pip install selenium
```

Create the test file `frontend/tests/e2e/test_register_e2e.py`. Import Selenium and the database helper used to prepare test data:

```python
import unittest
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.chrome.options import Options
from backend.models.db_crud import add_user, delete_user
```

Before each test, `setUp()` removes stale test users and opens Chrome on `http://127.0.0.1:8000/register.html`. It also locates the registration form and its input fields:

```python
def setUp(self):
    delete_user(TEST_USER["email"])
    delete_user(TEST_USER["duplicated_email"])

    self.driver = webdriver.Chrome(options=Options())
    self.driver.get("http://127.0.0.1:8000/register.html")

    self.form = self.driver.find_element(By.ID, "register-form")
    self.name_input = self.driver.find_element(By.ID, "name")
    self.email_input = self.driver.find_element(By.ID, "email")
    self.password_input = self.driver.find_element(By.ID, "password")
    self.gender_input = self.driver.find_element(By.ID, "gender")
    self.favcol_input = self.driver.find_element(By.ID, "favcol")
    self.tos_checkbox = self.driver.find_element(By.ID, "tos-checkbox")
```

After each test, `tearDown()` removes test users and closes the browser:

```python
def tearDown(self):
    delete_user(TEST_USER["email"])
    delete_user(TEST_USER["duplicated_email"])
    self.driver.quit()
```

For example, the invalid-email test enters values into the form and submits it. Selenium waits for the inline error to become visible before checking its text:

```python
def test_email_invalid(self):
    self.tos_checkbox.click()
    self.name_input.send_keys(TEST_USER["name"])
    self.email_input.send_keys(TEST_USER["invalid_email"])
    self.password_input.send_keys(TEST_USER["password"])
    self.gender_input.send_keys(TEST_USER["gender"])
    self.favcol_input.send_keys(TEST_USER["favcol"])

    self.form.submit()

    email_error = WebDriverWait(self.driver, 5).until(
        EC.visibility_of_element_located((By.ID, "email-error"))
    )
    self.assertEqual(
        email_error.text,
        "Please enter a valid email address."
    )
```

The registration test suite covers these user journeys:

- Empty name: submitting the form displays `Please enter all required fields.`
- Invalid email: submitting the form displays `Please enter a valid email address.`
- Invalid password: submitting the form displays `Password must contain at least one number, one uppercase letter, one lowercase letter, one special character ($, @, #, %) and be between 6 and 20 characters long.`
- Terms not accepted: submitting the form displays `You must agree to the Terms of Service.` in a browser alert.
- Successful registration: submitting valid details redirects to `register-successful.html`.
- Duplicate email: a user already in the database causes the email error to display `Email already in use. Try logging in instead.`

Because JavaScript and network requests can take time, use `WebDriverWait` instead of immediately reading the result:

```python
WebDriverWait(self.driver, 5).until(
    EC.url_contains("register-successful.html")
)
```

Start both servers before running the tests:

```bash
# Terminal 1: serve the frontend
python -m http.server 8000 --directory frontend

# Terminal 2: run the Flask backend
python -m backend.app

# Terminal 3: run the E2E test
python -m unittest frontend.tests.e2e.test_register_e2e
```

---

## 11. Backend Recap

A Flask endpoint just maps a URL to a function that returns JSON:

```python
@app.route("/data")
def get_data():
    return {"items": []}
```

> **Think about it:** Why JSON instead of plain text or HTML?
>
> <details><summary>Show answer</summary>
>
> JSON is structured — it has lists, objects, numbers, booleans. JavaScript can parse it into native objects in one line (`response.json()`). It's the standard "language" for web APIs.
>
> </details>

---

## 12. Database Interaction

Reading from the database:

```python
conn = get_connection()
rows = conn.execute("SELECT * FROM users").fetchall()
conn.close()
```

Three steps every time: **connect → query → close**.

> **Think about it:** Why isn't there a `conn.commit()` here?
>
> <details><summary>Show answer</summary>
>
> `commit()` saves *changes* to disk. We're only reading, not changing anything, so there's nothing to save. You only need `commit()` after `INSERT`, `UPDATE`, or `DELETE`.
>
> </details>

---

## 13. Running the Full System

Open **two terminals** — one for backend, one for frontend.

**Terminal 1 — backend (Flask):**

```bash
python -m backend.app
```

**Terminal 2 — frontend (static file server):**

```bash
python -m http.server 8000 --directory frontend/
```

Then open your browser to:

```
http://127.0.0.1:8000
```

> **Think about it:** Which port is the frontend? Which is the backend?
>
> <details><summary>Show answer</summary>
>
> - Frontend: **8000** (the page you visit)
> - Backend: **8080** (the API the page calls)
>
> They run as two separate programs. The browser loads the page from 8000, then the page's JavaScript calls 8080 in the background.
>
> </details>

---

## 14. Try It Yourself

Now build a small feature using everything above. Aim to:

1. Fetch a list of items from your backend
2. Render them to the page
3. Add a search box that filters the list as the user types
4. Show or hide a "Delete" button based on whether the user is an admin

Got stuck? Go back to the section that covers that step. Don't ask for help until you've tried for at least 15 minutes — debugging *is* the lesson.

---

## 15. Common Mistakes to Watch For

These are the bugs we see every single semester:

- Forgetting `await` (your data is a Promise, not a value)
- Forgetting to refresh the UI after changing data
- Putting fetch + rendering + handling all in one giant function
- Assuming "if I hide the button, it's secure" (it isn't)
- Wrong port number in the `fetch()` URL (frontend is 8000, backend is 8080)
- Forgetting `CORS(app)` on the Flask side → browser blocks the request

---

## 16. Recap

So, what did you build?

- A **dynamic frontend** that updates without page reloads
- A **backend** that serves JSON over HTTP
- A **two-way connection** between them via `fetch()`
- A **real-time UI** that responds to user actions

---

## Final Takeaway

> Frontend sends requests → backend processes → database stores → frontend updates.

That single sentence describes 90% of the web. Every framework you'll ever use (React, Vue, Django, Rails, Express) is just a different flavour of this same pattern.
