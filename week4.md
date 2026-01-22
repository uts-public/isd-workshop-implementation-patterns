# Frontend Basics

## Static Webpages with HTML

In most web servers, if you request a directory path (e.g., `http://localhost:8080/`) rather than a specific file, the server will automatically look for a default file, usually `index.html`.

Below is a code snippet for a very basic `index.html`.

```
<!doctype html>
<html>
  <head>
    <title>Home</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="content-container">
      <h1>Project Management System</h1>
      <nav>
        <a href="index.html">Home</a>
        <a href="register.html">Register</a>
      </nav>
      <img
        src="sunflower.jfif"
        alt="A beautiful sunflower"
        title="Click to download this sunflower"
        class="main-item"
      />
    </div>
  </body>
</html>
```

HTML files are composed of HTML elements, which define the structure and content of a web page. HTML elements are created using tags. Below is an explanation of the elements used in this snippet. A complete reference for HTML elements can be found at [HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)

- `<!doctype html>` declares the document type and version of HTML. It ensures the browser renders the page in standards mode.
- `<html>` is the root element of the HTML document. All other elements are nested inside it.
- `<head>` and `<body>`
    *  `<head>` contains metadata about the document, such as the page title, character encoding, linked stylesheets, and scripts.
    *  `<body>` contains all the content that is displayed to the user, including text, images, links, and other HTML elements.
- `<title>` specifies the title of the document, which appears in the browser tab or window title bar.
- `<link rel="stylesheet" href="style.css" />` links an external CSS file to style the HTML page. The `rel="stylesheet"` attribute specifies the relationship, and `href="style.css"` points to the CSS file.
- `<div class="content-container">` is a generic container element used to group and style content. The `class` attribute allows this div to be targeted with a class selector in CSS `.content-container`.
- `<h1>` is the main heading of the page.
- `<nav>` defines a navigation section with links to other pages of the website.
- `<img src="..." alt="..." title="..." class="..."/>` inserts an image. `src` specifies the path to the image file [^1], and when downloading this file the browser uses the `src` filename as the downloaded name. `alt` provides alternative text for screen readers and when the image cannot be displayed. `title` shows a tooltip when the user hovers over the image.

## JavaSctipt to control element behaviour

JavaScript is used to control the behavior of HTML elements, such as what happens when a button is clicked, when a user enters input into a form, or when a page is dynamically updated. Let’s walk through an example of a form submission.

> User Registration Example

We want to create a page for a user to register. The file `register.html` contains a registration form (of type `<form>`) with several `<input>` fields that are monitored. When the form is submitted (i.e., the `Register <button>` is clicked), the user is taken to a `welcome.html` page. The values of the input fields, such as `name` and `email`, can either be passed through the URL or stored in `sessionStorage`.

You can include the JavaScript file `register.js` and refer to it in `register.html` with `<script src="register.js"></script>`. Place it at the end of the `<body>` so that the DOM elements are loaded before the script executes. 

Example `register.js`

```
document.addEventListener("DOMContentLoaded", function () {
  const form = document.getElementById("register-form");

  form.addEventListener("submit", function (event) {
    event.preventDefault(); // stop form from automatically submitting, required

    const name = document.getElementById("name").value;
    const email = document.getElementById("email").value;

    // Option 1: storing data in the url (exposing sensitive info)
    // if (name.trim() === "" || email.trim() === "") {
    //   alert("Please enter your name and email.");
    // } else {
    //   // Redirect to welcome page with name in URL
    //   window.location.href = `welcome.html?name=${encodeURIComponent(name)}&email=${encodeURIComponent(email)}`;
    // }

    // Option 2: storing data in sessionStorage
    const user = {"name":name, "email":email}
    sessionStorage.setItem("user", JSON.stringify(user))
    window.location.href = "welcome.html"
  });
});
```

- `DOMContentLoaded` event: `document.addEventListener("DOMContentLoaded", function () {});` adds an event listener to the HTML document. The `DOMContentLoaded` event fires when the DOM has been fully loaded and parsed. - The callback function (unnamed in this case) runs when the DOM content is loaded. Callback functions are an essential concept in JavaScript for handling asynchronous events.
<!-- to add more about callback functions -->
- Dynamic Data Passing via URL
    * *query parameters* are a common method to pass dynamic data from the client (browser) to the server via the URL. 
    * You can construct a URL like `http://example.com/page?name=Jane&age=55` to send "Jane" as the name and 55 as the age. All query parameters are sent as strings in the URL, so their types need to be handled by the server.
    * Drawbacks: Query parameters expose all data in the URL (visible to users and browser history) and are unsuitable for sensitive or complex data.
- Using `sessionStorage` 
    * `sessionStorage` allows you to store data for the current browser session. The data is cleared when the tab or browser is closed.
    * E.g., `sessionStorage.setItem("user", JSON.stringify(user))` stores the user as a json in the `sessionStorage`, which can be retrieved on `welcome.html` with `const user = JSON.parse(sessionStorage.getItem("user"));`

## Styling with Plain CSS

[^1] You can use relative paths (paths relative to the location of the HTML file), or absolute paths (root-relative path, e.g., `<img src="/images/sunflower.jfif" />` where `/` means start from the root of the website, not the HTML file location), or full URL (e.g., `<img src="https://example.com/images/sunflower.jfif" />
` for broswer to fetch the image from the external server).