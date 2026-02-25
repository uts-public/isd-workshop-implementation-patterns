# Extending Software Features

Now let's extend the functionality of the software. We also introduce a new role — the admin, who has different access from a student. We will enable the admin to manage projects and allow students to self-assign to projects.

## Avoid Race Conditions
Asynchronous operations (Promises, `setTimeout`, `fetch`, event listeners) can complete in an unpredictable order, resulting in race conditions. For example, we want to make sure only the admin can create a project (only the admin can access the create-project page). If we check the user's role and render the UI in the following manner, we may have a race condition, as `fetch` is async and the role check is not guaranteed to complete before the UI is rendered.

``` javascript
let role = null;

fetch("http://127.0.0.1:8080/auth/me", {
    credentials: "include"
})
.then(response => response.json())
.then(data => {
    if (data.status === "success") {
        role = data.user.name;
    } else {
        console.error("Failed to fetch role:", data.message);
    }
})

if (role === "admin") {...}
```

Therefore we should wait for the role check to complete before rendering the UI:

``` javascript
let role = null;

fetch("http://127.0.0.1:8080/auth/me", {
    credentials: "include"
})
.then(response => response.json())
.then(data => {
    if (data.status === "success") {
        role = data.user.name;
        if (role === "admin") {...}
    } else {
        console.error("Failed to fetch role:", data.message);
    }
})
```

As our codebase becomes more complex, we refactor the frontend into a more modular design by defining handler functions. `fetchUserRole` is an async function to get the user's role. `handleCreateProject` handles project creation when the create button is clicked.

``` javascript
let role = null; 

async function fetchUserRole() {
    try {
        const response = await fetch("http://127.0.0.1:8080/auth/me", {
            credentials: "include"
        });
        const data = await response.json();
        role = data.user.name;
    } catch (err) {
        console.error("Failed to fetch role:", err);
    }
}

async function handleCreateProject() {
    formError.textContent = "";

    const projectName = projectNameInput.value.trim();
    const clientName = clientNameInput.value.trim();

    try {
        fetch("http://127.0.0.1:8080/projects/create", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "Authorization": "admin-secret-key"
            },
            body: JSON.stringify({
                name: projectName,
                client: clientName,
            }),
        })
            .then((response) => response.json())
            .then((data) => {
                if (data.status !== "success") {
                    alert("Error creating project: " + data.message);
                    return;
                }
            });

        alert("Project created successfully!");
        projectNameInput.value = "";
        clientNameInput.value = "";
        projectNewNameInput.value = "";
        clientNewNameInput.value = "";

    } catch (err) {
        console.error("Error creating project:", err);
    }
}

function renderCreateMode() {
    projectNameInput.style.display = "block";
    projectNameTr.style.display = "table-row";
    clientNameInput.style.display = "block";
    clientNameTr.style.display = "table-row";

    projectNewNameInput.style.display = "none";
    projectNewNameTr.style.display = "none";
    clientNewNameInput.style.display = "none";
    clientNewNameTr.style.display = "none";

    createBtn.style.display = "inline-block";
    updateBtn.style.display = "none";

    createBtn.addEventListener("click", handleCreateProject);
}
```

Then we use a selection statement to render UI depending on the user's role.

``` javascript
await fetchUserRole();

if (role === "admin") {
    renderCreateMode();
} else {
    renderSomethingElse();
}
```

<!-- TODO: refine -->
## Summary of Updated/Added Scripts
- `project-form.html`, `project-form.js`
    * Create, edit should be on a new page with a form
- `welcome.html`, `welcome.js`
    * retrieves the project if found
    * if no project is found, show a link to project-dashboard
    * changed the method for “view-project-by-student” to POST to enable payload to be added to the request (instead of using parameters) 
- `project-dashboard.html`, `project-dashboard.js`
    * shared by students and admin: student gets only a view button; admin gets view, edit, delete (delete project with all its allocations)
    * on an individual project page, the admin can assign and remove students
    * once an admin logs in, they should see all projects
    * admin can add a new project
    * Delete prompts with an alert for user to confirm before proceeding
    * project allocations, project list need to be updated upon CRUD
    * enable search for projects in the frontend/search users by admin in the frontend
    * using insertBefore to add new html elements
- `project-status.html`, `project-status.js`: 
    * student gets a self-assign (double self-assign should get an alert, trying to join a project with > project_obj.max_students students should get an alert), admin gets an assign button
    * project page shows the current allocation
    * Using appendChild to add new html elements
    * Async functions loadAllocations() loadProjects() and use await to call them;
- `login.html`, `login.js`
    * add an element role, which is checked upon login
    * if role == user -> continue with user login
    * user login should be logged into the db
    * if role == admin -> go to admin-dashboard