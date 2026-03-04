# The React Way

## React for dynamic project, allocation list update upon CRUD

React is a modern JavaScript library for building user interfaces. 
React allows us to create reusable UI components, making code more modular and maintanable. 
React is designed to improve rendering performance.
React is a library, not a full framework, meaning that we can integrate it gradually into existing projects without having to refactor everything.

> React may not be the optimal choice for simple static websites and does not support SSR.

## Installation & Setup
> Install [Node.js](https://nodejs.org/en/download)

This also installs the Node Package Manager `npm` by default.

> Create a `vite+react` project

``` bash
npm create vite@latest <project-name> --template react
```

Vite is the development environment and build orchestrator for React applications. It provides a fast development server and optimizes the build process and output structure.
Vite doesn't affect the way your write the core React code.
The above code tells Vite to initialize a React project using its default React template.
The default React template now includes ESLint (for code quality check) as part of its setup (hence you may notice a few additional items in the folder).

> Install necessary packages

The `package.json` file specifies the dependencies and build configurations of the project. This should be included in the root folder of your React project. 
The `"scripts":{...}` section defines commands for building and running the project. For example, `"dev":"vite"` means that running the development script will start the Vite development server. 

Running
``` bash
npm install 
```
will install all packages listed in `dependencies` and `devDependencies` (packages needed during the development, testing, and building phases) and add them to the `node_modules/` folder. 
When working on a React project with other developers, you share `package.json` (and `package-lock.json`) but not `node_modules/`. 
The `package-lock.json` ensures that everyone installs the exact same package versions, providing consistency across different development environments.

> Run the React frontend from the `week11/` folder

``` bash
npm --prefix ./frontend-react run dev
```

The `npm run dev` command (also called "dev script") starts the project in development mode.

## Re-Writing Project in React

> JSX - React syntax

> Steps to convert Plan JS + HTML Code to JSX
1. Convert html to jsx (wrapped in a pair of `<>` and `</>` - shorthand for `React.Fragment`) https://transform.tools/html-to-jsx
    - Remove everything in <head></head>
2. Add routes import export functions
3. Use states, use effect for default loading of projects, allocations, navigation, Link

> New frontend folder structure

```
week11/
├── frontend/
│   ├── src/                  # The source folder that contains most of the source code.
|   │   ├── main.jsx          # Entry point of the React application.
│   │   ├── App.jsx           # Root React component (main UI container).
│   │   ├── assets/           # Static resources used by the app.
│   │   └── components/       # Reusable UI components. 
|   ├── node_modules/         # Auto-generated folder when installing packages with `npm`.
|   ├── index.html            # Single HTML page used by the React app.
|   ├── package-lock.json     # Ensures consistency across different development environments
│   └── package.json          # Project configuration and dependency list.
└── backend/                  # Same backend as before.
```

> Keep things modular
