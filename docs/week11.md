# The React Way (Optional, Not Assessed)

React is a modern JavaScript library for building user interfaces designed to improve rendering performance. 
React allows us to create reusable UI components, making code more modular and maintanable. React attaches its own "virtual DOM" to manage rendering and enable components to be imported and composed.
React is a library, not a full framework, meaning that we can integrate it gradually into existing projects without having to refactor everything.

> React may not be the optimal choice for simple static websites.

## Installation & Setup

### Install [Node.js](https://nodejs.org/en/download)

> This also installs the Node Package Manager `npm` by default.

### Create a `vite+react` project

```bash
npm create vite@latest <project-name> --template react
```

Vite is the development environment and build orchestrator for React applications. It provides a fast development server and optimizes the build process and output structure.
Vite doesn't affect the way your write the core React code.
The above code tells Vite to initialize a React project using its default React template.
The default React template now includes ESLint (for code quality check) as part of its setup (hence you may notice a few additional items in the folder).

### Install necessary packages

The `package.json` file specifies the dependencies and build configurations of the project. This should be included in the root folder of your React project. 
The `"scripts":{...}` section defines commands for building and running the project. For example, `"dev":"vite"` means that running the development script will start the Vite development server. 

Running
```bash
--prefix ./frontend-react
```
will install all packages listed in `dependencies` and `devDependencies` (packages needed during the development, testing, and building phases) and add them to the `node_modules/` folder. 
When working on a React project with other developers, you share `package.json` (and `package-lock.json`) but not `node_modules/`. 
The `package-lock.json` ensures that everyone installs the exact same package versions, providing consistency across different development environments.

### New frontend folder structure

```
week11/
├── frontend-react/
│   ├── src/                  # The source folder that contains most of the source code.
|   │   ├── main.jsx          # More details provided below.
│   │   ├── App.jsx           # More details provided below.
│   │   ├── assets/           # Static resources used by the app.
|   |   |   └── style.css     # Style sheet
│   │   └── components/       # More details provided below. 
|   ├── node_modules/         # Auto-generated folder when installing packages with npm.
|   ├── index.html            # More details provided below.
|   ├── package-lock.json     # Ensures consistency across different development environments
│   └── package.json          # Project configuration and dependency list.
└── backend/                  # Same backend as before.
```

- `index.html`
    - The browser’s entry point; static HTML; the browser loads `index.html` before it runs the React code.
    - The Vite development server looks for it in the root folder.
    - Provides the `<div id="root"></div>` where React will render.
    - Points to the React app's entry point `main.jsx` with `<script type="module" src="/src/main.jsx"></script>`.
- `main.jsx`
    - The runtime entry point; bootstraps React.
    - As the browser doesn't understand React JSX or ES module import by itself, you can't directly reference a component file like `<App />` in HTML; after creating a React root on `main.jsx`, you can.
    - `document.getElementById('root')` gets the DOM container from `index.html` and tells React where to render the app.
    - `createRoot(...)` creates a React root.
    - `<App />` renders the top-level component.
    - `StrictMode` wraps the app for development checks (detects unsafe lifecycles, deprecated APIs, etc.).

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './assets/style.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
    <StrictMode>
        <App />
    </StrictMode>,
)
```

- `App.jsx`
    - `function App(){...}` defines a React function component
    - `return (...)` specifies what JSX is rendered
    - `Router` wraps your app to enable client-side routing
    - `Routes` is the container for all route definitions
    - `<Route path="..." element={<Component />} />` maps a URL path to a child React component

```jsx
function App() {
    return (
        <Router>
            <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/login" element={<Login />} />
            <Route path="/register" element={<Register />} />
            <Route path="/welcome" element={<Welcome />} />
            <Route path="/register-successful" element={<RegisterSuccessful />} />
            <Route path="/project-status" element={<ProjectStatus />} />
            <Route path="/project-dashboard" element={<ProjectDashboard />} />
            <Route path="/project-form" element={<ProjectForm />} />
            <Route path="/logout" element={<Logout />} />
            </Routes>
        </Router>
    );
}
```

- Individual component, e.g., `./components/ProjectDashboard`, is a reusable piece of UI.

### Run the React frontend from the `week11/` folder

```bash
npm --prefix ./frontend-react run dev
```

The `npm run dev` command (also called "dev script") starts the project in development mode.

## Re-Write the Frontend in React
Let's revisit the project dashboard, this time with `./components/ProjectDashboard.jsx` to replace `project-dashboard.html` and `project-dashboard.js` in `week10`.
The high-level structure of this component is as follow. 

```jsx
import React from "react";
import { useNavigate } from "react-router-dom"; //
import { handleLogout } from "../utils/api";

function ProjectDashboard() {
    /* =========================
    State variables (React useState hooks)
    ========================= */
    const [role, setRole] = React.useState('');
    const [projects, setProjects] = React.useState([]);
    const [searchTerm, setSearchTerm] = React.useState("");
    const navigate = useNavigate();

    /* =========================
    useEffect: runs once on mount to fetch initial data
    ========================= */
    React.useEffect(() => {
        fetchUserRole();
        loadProjects();
    }, []);

    /* =========================
    Event handlers and API Functions (same as in week10)
    ========================= */
    async function fetchUserRole(){...}
    async function loadProjects(){...}
    function handleViewProject(project){...}
    function handleEditProject(){...}
    async function handleRemoveProject(project){...}
    function handleCreateProject(){...}

    /* =========================
    JSX UI rendered by the component
    ========================= */
    return (<>...</>)
}

export default ProjectDashboard;
```

### Function Components and Module Export in React

- `function ProjectDashboard() {...};` is a *function component*
    - Function components are plain JavaScript functions that accept data as input (called *props*) and return React elements that describe what should be rendered.
- `export default ProjectDashboard` 
    - `export` allows this module/file to share something with other files.
    - `default` means this is the primary export of the file.
    - Now you can use `import ProjectDashboard from './ProjectDashboard.jsx';` to import the `ProjectDashboard` component in `App.jsx`.

### React Hooks

React Hooks are special functions used inside React function components. Hooks let components store and update data, control when to execute data fetching functions, access shared global data, etc. 

- React `useState`
    - Adds state variables to function components and provides a function to update them.
    - Used when a function component needs to remember data across re-renders and that data affects the user interface.

- React `useEffect`
    - Used to handle side effects, i.e., things that happen outside the normal rendering of your UI.
        - API calls; synchronize component with an external system
        - State updates
        - Subscriptions/event listeners
    - Syntax `React.useEffect(() => {},[])`
        - `()` is for parameters
        - `{}` is for side effect logic
        - `[]` dependency array, controls when the effect runs; commonly used options are
            - `useEffect(() => {})        // every render`
            - `useEffect(() => {}, [])    // once (on mount)`
            - `useEffect(() => {}, [x])   // when x changes`
    - Rules
        - Only call Hooks at the top-level, not inside loops, conditions or nested functions.
        - Only call Hooks from React function components.
        - Define state outside of `useEffect` and update it inside `useEffect`.

- React `useNavigate`
    - Allows you to programmatically navigate between routes (inside the same website).
    - Syntax
        - `const navigate = useNavigate();`
        - Then use it as `navigate("/home");`

### Difference in project rendering
In `week10`, we called `renderProjects` inside `loadProjects` to manipulate the DOM and render project elements. 

In React we store project data in state using `const [projects, setProjects] = React.useState([]);` 
- `loadProjects` once on component mount inside `useEffect` 
- The UI is then rendered declaratively in JSX by mapping over projects to display them in a table.

### Common React Syntax Patterns

#### Event Handling and Parameter Passing in React

- React only passes events (automatically) in direct handler assignment `onClick={handleViewProject}`
- If you need both event + data, you must explicitly pass the event: `onClick={(e) => handleViewProject(project, e)}

#### The React `<Link>` Component

- Used to display a clickable element that navigates.
- Allows client-side navigation without reloading the page, e.g., navigating between routes within the same React application.
- Syntax: `import { Link } from 'react-router-dom'`

#### Shorthand for Conditional Rendering

Use `{showLoginLink && <Link to='/Login'>Already have an account? Login here</Link>}` for conditional rendering (only "if", no "else").

Use `{showLoginLink ? <Link to="/first">first link</Link> : <Link to="/second">second link</Link>}` for `if...else...`

React evaluates the expression inside `{}`, while the shorthand syntax is provided by JavaScript.

#### Arrow Functions

Arrow functions are common in React. You may re-write the event handlers and API functions with the arrow function syntax illustrated below.

```jsx
const fetchUserRole = async() => {
    try {
        const response = await fetch("http://127.0.0.1:8080/auth/me", {
            credentials: "include"
        });
        const data = await response.json();
        setRole(data.user.name);
    } catch (err) {
        console.error("Failed to fetch role:", err);
    }
}
```

### Returned React Fragment

- Convert HTML (from `register.html`) to JSX (wrapped in a pair of `<>` and `</>` - shorthand for `React.Fragment`) 
    - Use a [HTML to JSX Converter](https://transform.tools/html-to-jsx) to start with
        - Remove everything in <head></head>, as React components only return body content.
    - The entire returned JSX must be wrapped in a single root element (commonly a `<div>` or `<>...</>` fragment).
    - The returned element look like HTML (DOM element), but it is actually a React element.
        - `return <h1>Hello</h1>;` is transformed by the build tool Vite into something like `return React.createElement("h1", null, "Hello");`