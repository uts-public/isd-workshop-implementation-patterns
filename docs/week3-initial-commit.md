# HTML, CSS, JavaScript

HTML stands for Hypertext Markup Language. It is the standard markup language for documents designed to be displayed in a web browser. HTML is the structure of a webpage. It tells the browser a component is a heading, a paragraph, an image, a button, etc.

CSS stands for Cascading Style Sheets. It is the style of a webpage. It controls colors, fonts, sizes, and positioning.

JavaScript controls the behavior of websites and makes them interactive. Modern HTML (HTML5) [^1] and JavaScript are tightly connected and designed to work together.

## Static Webpages

Modern browsers like Chrome and Firefox can render HTML files. You can double-click or right-click and select a browser to open them. However, this is not the same as serving the HTML file, as the file is loaded directly from your computer and has limited support for JavaScript and HTTP requests.

To serve the files through a local server, run the default Python server:

``` bash
python -m http.server 8000 --directory frontend/
```

Run the command in the `weekX/` folder. This command looks for an `index.html` file by default, so:

- `http://localhost:8000` loads `index.html`
- `http://localhost:8000/another.html` loads `another.html`

`http.server` supports static websites, not dynamic websites.

[^1]: By using `<!DOCTYPE html>` at the beginning of an HTML file, we tell the browser to use the HTML5 standard.

## Page Structure

The following `index.html` creates a home page with a heading, navigation links, and an image.

``` html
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

The `<link>` element connects `style.css` to the HTML page.

## CSS Styling

`style.css` applies the layout and appearance of the pages. For example:

``` css
body {
  font-family: Arial, sans-serif;
  background-color: #f5f5f5;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}
```

The `.content-container` class styles the form and page container.

``` css
.content-container {
  background: white;
  padding: 30px 40px;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  width: 600px;
  text-align: center;
}
```

The same stylesheet also styles navigation links, images, inputs, buttons, and error messages.

## User Registration

`register.html` contains a registration form with fields for email, name, password, gender, favourite colour, and terms of service.

``` html
<form id="register-form">
  <input type="text" id="email" name="email" />
  <input type="text" id="name" name="name" />
  <input type="password" id="password" name="password" />
  <input type="text" id="gender" name="gender" />
  <input type="text" id="favcol" name="favcol" />
  <input type="checkbox" id="tosCheckbox" name="option1" value="yes" required />
  <button type="reset" id="cancel-btn">Cancel</button>
  <button type="submit" name="register">Register</button>
</form>
```

The JavaScript file is loaded at the end of the HTML page:

``` html
<script src="register.js"></script>
```

## Event Handling

Events occur when a user interacts with the page or the browser loads resources.

### Common HTML Events

Mouse events:

- `onclick` maps to the JavaScript `onclick` property or `addEventListener('click', handler)`.
- `ondblclick` maps to `onclick` or `addEventListener('dblclick', handler)`.
- `onmouseover` maps to `addEventListener('mouseover', handler)`.
- `onmouseout` maps to `addEventListener('mouseout', handler)`.
- `onmousedown` maps to `addEventListener('mousedown', handler)`.
- `onmouseup` maps to `addEventListener('mouseup', handler)`.
- `onmousemove` maps to `addEventListener('mousemove', handler)`.

Keyboard events:

- `onkeydown`
- `onkeyup`
- `onkeypress`

Form events:

- `onsubmit`
- `onchange`
- `onfocus`
- `onblur`
- `oninput`

Load/unload events:

- `onload`
- `onunload`

Events can be mapped to JavaScript through inline event attributes, event properties, or `addEventListener()`.

``` html
<button onclick="myFunction()">Register</button>
```

``` javascript
element.onclick = myFunction;
element.addEventListener("click", myFunction);
```

`addEventListener()` is recommended because it is flexible and allows multiple event handlers for the same event.

## Form Submission

`DOMContentLoaded` fires after the DOM content has loaded.

``` javascript
document.addEventListener("DOMContentLoaded", function () {
  const form = document.getElementById("register-form");

  form.addEventListener("submit", function (event) {
    event.preventDefault();

    const name = document.getElementById("name").value;
    const email = document.getElementById("email").value;
  });
});
```

`event.preventDefault()` stops the form from automatically submitting and reloading the page.

## Passing Data Between Pages

The registered name and email can be stored in the browser's `sessionStorage`.

``` javascript
const user = { "name": name, "email": email };
sessionStorage.setItem("user", JSON.stringify(user));
window.location.href = "welcome.html";
```

`sessionStorage` stores data for the current browser session. `JSON.stringify()` converts the user object to a JSON string before storing it.

On `welcome.html`, the stored user data can be retrieved with:

``` javascript
const user = JSON.parse(sessionStorage.getItem("user"));

if (user) {
  welcomeMessage.textContent =
    `Welcome, ${user.name}! \n Your email address is ${user.email}.`;
} else {
  welcomeMessage.textContent = "Please register!";
}
```

The logout button clears the stored data and opens `logout.html`.

``` javascript
logoutButton.addEventListener("click", function () {
  sessionStorage.clear();
  window.location.href = "logout.html";
});
```

Data can also be passed through URL query parameters. This is less suitable for sensitive information because the values are visible in the URL.

``` javascript
window.location.href =
  `welcome.html?name=${encodeURIComponent(name)}&email=${encodeURIComponent(email)}`;
```

To retrieve the query parameters:

``` javascript
const params = new URLSearchParams(window.location.search);
const name = params.get("name");
const email = params.get("email");
```

## Use a Hard Reload/Refresh

A hard reload forces the browser to bypass the cache and reload all resources:

- Ctrl + F5
- Shift + F5
- Ctrl + Reload button
