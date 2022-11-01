## React DOM

- Reconciliation
  - When ReactDOM synchronises the UI to changes in the DOM

- Simplest React app

  ```html
  <!DOCTYPE html>
  <html lang="en">
    <head>
      <script defer src="index.js"></script>
    </head>
    <body>
      <div id="root"></div>
    </body>
  </html>
  ```

  ```js
  import { createRoot } from "react-dom/client";

  const rootElement = document.getElementById("root");
  const root = createRoot(rootElement);

  root.render(
    <p>Hello</p>
  );
  ```

- StrictMode
  - [Highlights potential problems](https://reactjs.org/docs/strict-mode.html) in an app, in development mode

  ```js
  import { StrictMode } from "react";

  <StrictMode>
    <App />
  </StrictMode>
  ```

## JSX

- Syntactic sugar for React.createElement

  ```js
  // Note that React no longer needs to be imported (since React 17)

  const title = <h1>Hello World</h1>
  ```

  which is equivalent to:

  ```js
  import React from "react";

  const title = React.createElement("h1", {}, "Hello World");
  ```

  Babel is typically used to perform this conversion

- JSX can appear anywhere `React.createElement()` can be used

  - Assigned to a variable
    ```js
    const title = <h1>Hello World</h1>
    ```

  - Returned from an arrow function
    ```js
    const getTitle = () => {
      <h1>Hello World</h1>
    };
    ```

## JSX Expressions

- Are a javascript expression that can be included using braces

  ```js
  const title = <h1>You have {2 + 3} notifications</h1>;
  ```

- Can also be used with attributes

  ```js
  const limit = 5;
  const element = <input type="number" max={limit} />;
  ```

- Template strings are useful when part of a value is dynamic

  ```js
  const count = 8;
  const listItem = <li id={`item-${count}`}></li>
  ```