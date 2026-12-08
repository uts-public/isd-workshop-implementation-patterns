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
  const response = await fetch("http://127.0.0.1:8080/data");
  const data = await response.json();
  console.log(data);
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
function renderData(items) {
  container.innerHTML = "";

  items.forEach(item => {
    const div = document.createElement("div");
    div.textContent = item.name;
    container.appendChild(div);
  });
}
```

What's happening:

- `container.innerHTML = ""` — wipe whatever was there before
- `document.createElement("div")` — build a new DOM element in memory
- `appendChild(div)` — actually attach it to the page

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
function handleSearch(event) {
  const value = event.target.value;
  console.log("User typed:", value);
}

searchBox.addEventListener("input", handleSearch);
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
  showAdminControls();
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
await performAction();
await loadData();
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

Unit tests check **one function**. End-to-end tests check **the whole user journey**, by actually opening a browser:

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("http://localhost:8000/page.html")

form = driver.find_element(By.ID, "form")
form.submit()
```

> **Think about it:** How is this different from unit testing?
>
> <details><summary>Show answer</summary>
>
> | Unit test | End-to-end test |
> |---|---|
> | Tests one function | Tests the full app |
> | Fast (milliseconds) | Slow (seconds) |
> | No browser | Real browser |
> | Catches logic bugs | Catches integration bugs |
>
> You want both — unit tests for fast feedback, E2E tests to catch the things unit tests miss.
>
> </details>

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
