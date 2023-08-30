From [React Tutorial](https://react-tutorial.app/)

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

- When running in strict mode and development mode, React will seem to run effects twice. React is actually rendering your component once, removing it, and then adding it one more time.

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

- Template strings are also useful when referencing multiple values:

  ```js
  const firstName = "Fred";
  const lastName = "Jones";
  const listItem = <li>{`${firstName} ${lastName}`}</li>
  ```

- Always wrap JSX elements with parentheses when written after a return to avoid issues from automatic semicolon insertion

  ```js
  function getList() {
    return (
        <ul>
            <li>First Item</li>
            <li>Second Item</li>
        </ul>
    );
  }
  ```

- Self-closing tags: In JSX, you cannot open an element without closing it, thus it's recommended that you use the self-closing tag syntax:

  ```js
  const image = <img src="image.png" />
  ```

- Fragments: Return multiple elements from a function (without fragments, only one can be returned)

  ```js
  function getBanner() {
    return (
        <>
            <h1>Grocery delivered to your door</h1>
            <h2>Free delivery</h2>
            <p>Get started now!</p>
        </>
    );
  }
  ```

  Older syntax is using `<React.Fragment>`. A div could be used instead, however, it will be included in markup whereas fragments are not

- Comments in JSX need to be wrapped in an expression

  ```js
  function Navbar() {
      return <div>{/*this is a comment*/}hi</div>;
  }
  ```

## Components

- A React component is a function that returns one React Element (result of React.createElement). That returned Element can have many children

- Components can be defined with functions:

  ```js
  import {createRoot} from "react-dom/client";

  function Footer() {
      return (
          <>
              <h3>Company name</h3>
              <p>All rights reserved</p>
          </>
      );
  }

  const root = document.querySelector("#root");

  createRoot(root).render(<Footer></Footer>);
  ```

- Components must be pascal-cased, if they are defined with functions then the function name must follow this convention

- Define components in their own files, exporting the named component:

  ```js
  //Footer.js
  export default function Footer() {
      return (
          <>
              <h3>Footer</h3>
              <p>All rights reserved</p>
          </>
      );
  }
  ```
  ```js
  //index.js
  import {createRoot} from "react-dom/client";
  import Footer from "./Footer.js";

  function App() {
      return (<>
          <Footer />
      </>);
  }

  const root = document.querySelector("#root");

  createRoot(root).render(<App />);
  ```

## Props

- Attributes set on a component are passed as properties:
  ```js
  //GreetUser.js
  export default function GreetUser(props) {
      return <div>Welcome {props.user}</div>;
  }
  ```
    ```js
  //index.js
  ...
  <GreetUser user="Fred" />
  ...
  ```

- `props.children` is content between the tags of a component which can be an array or single item
  ```js
  //GreetUser.js
  export default function GreetUser(props) {
      return <div>{props.children}</div>;
  }
  ```
    ```js
  //index.js
  ...
  <GreetUser>Fred</GreetUser>
  ...
  ```

- Destructuring can be used with props
  ```js
  //GreetUser.js
  export default function GreetUser(props) {
      const {userName, notifications} = props
      return <div>Welcome {props.userName} with {notifications} notifications!</div>;
  }
  ```
    ```js
  //index.js
  ...
  <GreetUser userName="Fred" notifications={4} />
  ...
  ```

- Destructuring can also be used in the function parameters
  ```js
  //GreetUser.js
  export default function GreetUser({userName, notifications}) {
      return <div>Welcome {props.userName} with {notifications} notifications!</div>;
  }
  ```

- JSX spread attributes: pass props to another element
  ```js
  function Navbar(props) {
    const {children, ...rest} = props;
    return <h1 {...rest}>{children}</h1>;
  }
  ```

## Pure functions

- Pure functions:
  - Props should not be modified, consider them read-only
  - Components shouldn't modify variables outside of the component

- Purity is needed to allow identification of which components need to be re-rendered when props update 

## Conditional classes with clsx

- clsx simplifies deriving classes
  ```js
  import clsx from "clsx";

  const result = clsx({
      "link": true,
      "link-primary": false
  });

  console.log(result); //"link"
  ```
  ```js
  import clsx from "clsx";

  function MyComponent(props) {
      const className = clsx({"title": props.loggedIn});
      return <h1 className={className}></h1>
  }

  const example1 = <MyComponent loggedIn={true} />; // className="title"
  const example2 = <MyComponent loggedIn={false} />; // className=""
  ```

## State with Hooks

- State:
  - refers to any variable defined inside a Component with the intent to update later
  - variables can be updated from inside the component
  - when a state variable is updated, the component automatically re-renders

- useState
  ```js
  import {useState} from "react";

  function Stopwatch() {
    const [seconds, setSeconds] = useState(0);

    return <div>{seconds}</div>
  }
  ```
  - `seconds` is the name of the state variable
  - `setSeconds` is the function name used to update the state
  - `0` is the default value

- events and state
  ```js
  import {useState} from "react";

  function Counter() {
      const [count, setCount] = useState(0);

      function handleButtonClick() {
          setCount(count + 1);
      }

      return (<>
          <div>{count} times clicked</div>
          <button onClick={handleButtonClick}>Add 1</button>
      </>);
  }
  ```

## Events

- Common event handlers:
  - "click" => onClick
  - "keyup" => onKeyUp
  - "keydown" => onKeyDown
  - "change" => onChange

- onClick with reference to clicked element
  ```js
  function List() {
      const items = [1, 2, 3];

      function handleButtonClick(item) {
          console.log(item);
      }

      return <ul>
          {items.map(item => <li key={item}>
              {item}
              <button onClick={() => handleButtonClick(item)}>Log me</button>
          </li>)}
      </ul>
  }
  ```

## Conditional rendering

- && can be used for conditional rendering in JSX
  ```js
  function Counter(props) {
      return <>
          <h1>You have {props.count} items</h1>
          {props.count > 99 && <p>That is a lot of items.</p>}
      </>;
  }
  ```

## Rules of Hooks

-  React needs to have the same order of hooks with every function call so that state can be managed correctly

## Immutability

- Is required for state so that react can detect when values change and re-rendering is required (this is reconciliation)

- Array immutability
  - Shallow copy
    ```js
    const numbers = [1, 2, 3];
    const grades = [...numbers];
    console.log(grades); // [1, 2, 3]
    ```
  - Concatenate arrays
    ```js
    const winners = ["Jane", "Bob"];
    const losers = ["Ronald", "Kevin"];

    const players = [...winners, ...losers];
    console.log(players); // ['Jane', 'Bob', 'Ronald', 'Kevin']
    ```
  - Add item
    ```js
    const numbers = [1, 2, 3];
    const result = [...numbers, 4];
    console.log(result); //[1, 2 ,3 ,4]
    ```
  - Update item
    ```js
    const grades = [10, 20, 18, 14];
    // change 18 to 17
    const updatedGrades = grades.map(grade => {
        if (grade === 18){
            return 17;
        }
        // in all other cases, keep it as it was
        return grade;
    });
    console.log(updatedGrades); //[10, 20, 17, 14]
    ```
  - Remove items: slice
    ```js
    const grades = [10, 8, 9, 4, 16];
    // remove the first grade
    // think of it as: get all grades except the first one
    const subset1 = grades.slice(1); //start from position 1
    console.log(subset1); // [8, 9, 4, 16]

    // remove the last 2 grades
    // think of it as: get all grades except the last 2
    // so start from 0 and stop after 5 - 2 = 3 items
    const subset2 = grades.slice(0, grades.length - 2); 
    console.log(subset2); // [10, 8, 9]
    ```
  - Remove items: filter
    ```js
    const grades = [10, 8, 9, 4, 16];

    // return all grades >= 10
    const subset1 = grades.filter(grade => grade >= 10);
    console.log(subset1); // [10, 16]

    // remove the 2nd grade
    const subset2 = grades.filter(grade => grade !== 8);
    console.log(subset2); // [10, 9, 4, 16]
    ```
  - Remove items: filter with index
    ```js
    const grades = [10, 8, 9, 4, 16];

    const subset = grades.filter((grade, index) => index !== 1);
    console.log(subset); // [10, 9, 4, 16];
    ```

- Object immutability
  - Add key/value
    ```js
    const data = {
      id: 1,
      name: "Sam"
    }

    const newObj = {...data, age: 18}
    console.log(newObj); // {id: 1, name: "Sam", age: 18}
    ```
  - Replace key/value
    ```js
    const data = {
        id: 1,
        age: 19
    }

    const newObj = {...data, age: 20};
    console.log(newObj); // {id: 1, age: 20}
    console.log(data); // original object did not change {id: 1, age: 19}
    ```
  - Remove key/value
    ```js
    const obj = {
        id: 1,
        title: "Harry potter",
        year: 2017,
        rating: 4.5
    }

    const {year, ...rest} = obj; // destructure the year
    console.log(rest); // { id: 1, title: "Harry potter", rating: 4.5}
    ```

## State with Arrays

- Arrays in JSX
  ```js
  function Grades(){
      const grades = [8, 18, 10, 7, 14];

      // this will generate a warning to provide a key
      return <ul>
          { grades.map(grade => <li>{grade}</li>) }
      </ul>;
  }
  ```
  ```js
  <ul className="store-front">
    {products.map(product => <li key={product.id}>
        <Product details={product} />
    </li>)}
  </ul>
  ```
- Arrays in JSX without warning for key
  ```js
  function Grades() {
      const grades = [8, 18, 10, 10];

      return <ul>{
          grades.map((grade, index) => <li key={index}>{grade}</li>)
      }</ul>;
  }
  ```
  The key is required so React knows which specific item to update, otherwise it regenerates the whole list

## State with Objects

- Objects in JSX
  ```js
  function App() {
      const settings = {
          title: "Blog",
          theme: "dark"
      }

      return <ul>{
          Object.entries(settings).map(item => {
              return <li key={item[0]}>{item[0]} with value {item[1]}</li>
          })
      }</ul>;
  }
  ```

## Arrays of objects & immutability

- Spread when applied to an array creates a shallow copy of the elements
  ```js
  const users = [{
    id: 1,
    name: "Alex"
  }];

  // create a (shallow) copy
  const usersCopy = [...users];
  usersCopy[0].name = "Sam";
  console.log(usersCopy[0].name); // "Sam"
  console.log(users[0].name); // Also changed! "Sam"
  ```
  This is enough for React to detect a change to trigger re-render.

- Functions and libraries exist to perform deep copy of an array of objects
  - [structuredClone](https://web.dev/structured-clone/)
  - [Lodash](https://lodash.com/)
  - [immutable-js](https://immutable-js.com/)
  - [immer](https://immerjs.github.io/immer/)

## Basic Forms

- The `defaultValue` attribute is used to set a default (as opposed to `value` in HTML)
  ```js
  <input type="text" name="address" defaultValue="Amsterdam" />
  ```

- Accessing input value via `onChange` handler (same for `<select />` or `<textarea />`)
  ```js
  <input type="text" name="address" onChange={event => console.log(event.target.value)} />
  ```

- Controlled components: a component that synchronises an input's value as state and update it whenever it changes
  ```js
  import {useState} from "react";

  function Address() {
      const [address, setAddress] = useState("");

      return <input type="text" value={address} onChange={event => setAddress(event.target.value)} />;
  }
  ```

- Submitting forms: have to prevent submit to send data with fetch or similar
  ```js
  function App() {

      function handleFormSubmit(event) {
          event.preventDefault();
      }

      return <form onSubmit={handleFormSubmit}>
          <input type="text" name="name" />
          <input type="submit" value="Add" />
      </form>;
  }
  ```

- Form libraries : [formik](https://formik.org/) and [react hook form](https://react-hook-form.com/)

## Accessibility

- Form-specific accessibility
  - Implement onSubmit to allow users to control form with keyboard (enter)
  - Label inputs (every input (except buttons), textarea, and select), this allows:
    - Mouse users & users with a motor impairment will be able to click on the label tag to access the associated form control. This means there will be a larger clickable area for the input/textarea/select since clicking on the label or the control will activate the element.
    - Visually impaired users use screen-readers that read the associated label tag whenever a form element is focused. This allows them to hear the label that describes the input/textarea/select element.

- Labels in React: The `htmlFor` attribute links the label and input (via input `id` attribute)
  ```js
  <form>
      <label htmlFor="login-email">Email: </label>
      <input type="email" id="login-email" placeholder="alex@email.com" />
      <input type="submit" />
  </form>
  ```

## Passing Functions

- When passing functions, follow the below naming conventions:
  - Functions are still called using our handleSubjectEvent
  - For props that are functions, start them with onSubjectEvent. This makes it easier to distinguish prop items that are functions
  ```js
  function App() {
      function handleStoreOpen() {

      }

      function handleItemClick() {

      }

      return <StoreFront
              onStoreOpen={handleStoreOpen}
              onItemClick={handleItemClick}
          />
  }
  ```

## Lifting Up State

- Passing state from parent to child
  ```js
  import NameForm from "./NameForm.js";

  function App() {
      const [name, setName] = useState("");

      function handleNameChange(event) {
          setName(event.target.value);
      }

      return <div>
          <h2>Hello {name}</h2>
          <NameForm name={name} onNameChange={handleNameChange} />
      </div>
  }
  ```
  ```js
  export default function NameForm(props) {

    return <form>
        <label htmlFor="name">Name: </label>
        <input type="text" id="name" value={props.name} onChange={props.onNameChange} />
    </form>
  }
  ```

- To share a state between two components, you can move the state up to their closest common ancestor
  ```js
  // TodoApp.js
  import {useState} from "react";
  import TodoForm from "./TodoForm.js";
  import TodoList from "./TodoList.js";

  function TodoApp() {
      const [todos, setTodos] = useState([]);
      const [entry, setEntry] = useState("");

      function handleEntryChange(event) {
          setEntry(event.target.value);
      }

      function handleFormSubmit(event) {
          event.preventDefault();
          setTodos([...todos, entry]);
          setEntry("");
      }

      return <>
          <TodoForm entry={entry} onEntryChange={handleEntryChange} onFormSubmit={handleFormSubmit} />
          <TodoList todos={todos} />
      </>;
  }
  ```
  ```js
  // TodoForm.js
  function TodoForm(props) {
      return <form onSubmit={props.onFormSubmit}>
          <label htmlFor="todo">Enter To do: </label>
          <input type="text" id="todo" value={props.entry} onChange={props.onEntryChange} />
      </form>;
  }
  ```
  ```js
  // TodoList.js
  function TodoList(props) {
      return <ul>
          {props.todos.map((todo, index) => <li key={index}>{todo}</li>)}
      </ul>;
  }
  ```

## React Dev Tools

- [Browser extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) to inspect components, and profile their rendering

## State updates are asynchronous

- State updates in React are asynchronous which means that the state does not necessarily update instantly.

- As of React 18, React now [batches state updates](https://blog.bitsrc.io/automatic-batching-in-react-18-what-you-should-know-d50141dc096e) even if they were inside an event handler or a promise callback.

## Functional state update 

- Due to state batching and asynchronous state updates, if the same state is updated several times during one action, if it depends on computing new value based on previous value, it may result in incorrect results
  ```js
  import {useState} from "react";

  function App() {
      const [counter, setCounter] = useState(0);

      function handleButtonClick() {
          setCounter(counter + 1);
          setCounter(counter + 1);
      }

      return <button onClick={handleButtonClick}>Click me {counter}</button>
  }
  ```
  This results in the counter being 1, not 2 as expected. These 2 state updates will be batched together, and having counter = 0, the first setCounter() call set the counter to 0 + 1 = 1, but not immediately because it's asynchronous. Then we have the following call setCounter(counter + 1), but the value of counter is still 0 because the component did not re-render yet. So the second call will also set the state to 1.

- Functional state updates overcome this issue
  ```js
  import {useState} from "react";

  function App() {
      const [counter, setCounter] = useState(0);

      function handleButtonClick() {
          setCounter(prevCounter => prevCounter + 1);
          setCounter(prevCounter => prevCounter + 1);
      }

      return <button onClick={handleButtonClick}>Click me {counter}</button>
  }
  ```
  This is the recommended form of applying state updates when new state is computed from previous state

## Effect hook

- Effects are instructions running outside your component or as a result of your component. Effects are needed when you need to synchronize React with any external API. The effect you schedule with useEffect will run after the component has rendered to the DOM. Heres an example updating the window title
  ```js
  import {useState, useEffect} from "react";

  function Counter() {
      const [counter, setCounter] = useState(0);

      useEffect(() => {
          document.title = `Counter is ${counter}`;
      });

      function handleButtonClick() {
          setCounter(prevCounter => prevCounter + 1);
      }
      
      return <button onClick={handleButtonClick}>Click me {counter}</button>
  }
  ```
  Effects are called after every re-render of the component

- In order to clean up an effect, you have to return a (clean up) function from inside the useEffect call.
  ```js
  import {useEffect, useState} from "react";

  function App() {
    const [counter, setCounter] = useState(0);

    useEffect(() => {
      console.log("effect running");
      return () => {
        console.log("effect cleaning up");
      }
    })

    return (
      <>
        <h2>{counter}</h2>
        <button onClick={() => setCounter(prevCounter => prevCounter + 1)}>Add</button>
      </>
    );
  }
  ```
- The cleanup function could also be named to make it more explicit
  ```js
  useEffect(() => {
    console.log("effect running");
    return function cleanup() {
      console.log("effect cleaning up");
    }
  })
  ```
- Whenever addEventListener is called inside useEffect, you need to clean up afterward by calling removeEventListener.
  ```js
  import React, {useEffect} from "react";

  function App() {

    function handleWindowScroll(event) {
      console.log("page scrolled");
    }

    useEffect(() => {
      window.addEventListener("scroll", handleWindowScroll, {passive: true});

      // cleanup event listener
      return () => {
          window.removeEventListener("scroll", handleWindowScroll, {passive: true});
      }
    });

    return (<>
      <h2>List of products</h2>
      <p>Lorem ipsum...</p>
    </>);
  }
  ```

## Effect dependencies

- The dependencies second parameter in useEffect is an array that will dictate when to re-run the effect. When the items specified in the array determine when the effect is re-run. By default, the dependencies argument is null, which means it will re-run on every update.
  ```js
  import {useState, useEffect} from "react";

  function App() {
      const [counter, setCounter] = useState(0);

      useEffect(() => {
          console.log("effect is running");
      }, [counter]);

      return <button onClick={() => setCounter(prev => prev + 1)}>Click me</button>;
  }
  ```

- Run only once: Pass an empty array. Because it's an empty array, the comparison between the previous render and the next render will always be the same. This means that passing an [] will only run the effect once after the first render.

- In general, it's best to avoid setting state inside useEffect. Calling setState inside a useEffect will most likely lead to an infinite loop. You will have to pass a dependency to useEffect.
  ```js
  import {useState, useEffect} from "react";

  // THIS IS INCORRECT
  function App() {
      const [count, setCount] = useState(0);

      useEffect(() => {
          // this will end up creating an infinite loop
          setCount(previousCount => previousCount + 1);
      });

      return null;
  }
  ```

- Update a clock every second; ensuring the interval is cleaned up
  ```js
  import {useState, useEffect} from "react";

  function Clock() {
      const [date, setDate] = useState(new Date());

      useEffect(() => {
          const intervalId = setInterval(() => {
              // set a new instance of date every second
              setDate(new Date()); 
          }, 1000);
          return () => {
              clearInterval(intervalId);
          }
      }, []);

      return <h2>{date.toLocaleTimeString()}</h2>
  }
  ```

- Flag for running an effect; use a boolean state variable thats queried inside the effect
  ```js
  function Stopwatch() {
    const [counter, setCounter] = useState(0);
    const [running, setRunning] = useState(false);

    useEffect(() => {
      if (running) { 
        let timerId = setTimeout(() => {
            setCounter(prevCounter => prevCounter + 1);
        }, 1000);
        return () => {
            clearTimeout(timerId)
        }
      }
    });

    function handleButtonClick() {
      // Inverts the boolean
      setRunning(prevValue => !prevValue);
    }

    return <>
        <h2>{counter}</h2>
        <button onClick={handleButtonClick}>Start / Pause</button>
    </>
  }
  ```

- State for effects can be stored via useState if needed 
  ```js
  import React, {useState, useEffect} from "react";
  import {createRoot} from "react-dom/client";

  function App() {
      const [marker, setMarker] = useState(); 
      mapboxgl.accessToken = "some token";

      useEffect(() => {
          const map = new mapboxgl.Map({
              container: 'map',
              style: 'mapbox://styles/mapbox/dark-v10',
              center:  [ 12.567898, 55.67583 ],
              zoom: 9
          });
          const mapMarker = new mapboxgl.Marker()
              .setLngLat([12.567898, 55.67583]) //longitude and latitude
              .addTo(map);
          setMarker(mapMarker);
      }, []);

      const stores = {
          central: [12.567898, 55.67583],
          norrebro: [12.553806, 55.699299],
          airport: [12.650784, 55.618042]
      }

      function handleOnChange(event){
          const store = stores[event.target.value];
          marker.setLngLat([store[0], store[1]]);
      }

      return <>
          <div className="map-overlay">
              <h3>Choose store: </h3>
              <select onChange={handleOnChange}>
                  <option value="central">Central station</option>
                  <option value="norrebro">Norrebro street</option>
                  <option value="airport">CPH Airport</option>
              </select>
          </div>
          <div id="map"></div>
      </>;
  }
  ```

## Effect, State & Events

- As state updates are asynchronous, the following console.log will print old value of 0 after button has been clicked/counter incremented
  ```js
  import {useState} from "react";

  function App() {
      const [count, setCount] = useState(0);

      function handleButtonClick() {
          setCount(prevCount => prevCount + 1);
          console.log(count);
      }

      return <>
        <h1>{count}</h1>
        <button onClick={handleButtonClick}>Add 1</button>
      </>;
  }
  ```
  The fix in this example is to make the counter a dependency
  ```js
  import {useState, useEffect} from "react";

  function App() {
      const [count, setCount] = useState(0);

      useEffect(() => {
          console.log(count)
      }, [count]);

      function handleButtonClick() {
          setCount(prevCount => prevCount + 1)
      }

      return <>
        <h1>{count}</h1>
        <button onClick={handleButtonClick}>Click me</button>
      </>;
  }
  ```

##  Storing and retrieving from localStorage

- LocalStorage stores key-value pairs in the browser (both can only be strings). It is limited to approximately 5MB and the API is synchronous
  ```js
  let age = 20
  localStorage.setItem("age", age);
  let age = localStorage.getItem("age");
  age = Number.parseInt(age, 10);
  ```

- Storing and retrieving arrays & objects can be done with JSON.stringify() and JSON.parse()
  ```js
  const person = {
    id: 1,
    name: "Sam"
  };
  localStorage.setItem("person", JSON.stringify(person));
  let person = localStorage.getItem("person");
  person = JSON.parse(person);
  console.log(person); // {id: 1, name: "Sam"}

  // arrays
  const [products, setProducts] = useState(() => {
    return JSON.parse(localStorage.getItem("products"))  ?? [];
  });

  useEffect(() => {
    localStorage.setItem("products", JSON.stringify(products));
  }, [products]);
  ```

- Booleans need to be explicitly tested
  ```js
  localStorage.getItem("dark_theme") === "true"
  ```

- If items don't exist at a given key, null is returned, which can be dealt with in several ways
  ```js
  // using an if condition
  let value = []; // default value
  if (localStorage.getItem("key-here")) {
      value = localStorage.getItem("key-here");
  }

  // OR: using the ternary operator
  const value = localStorage.getItem("key-here") !== null ? localStorage.getItem("key-here") : [];

  // OR: using the nullish coalescing operator
  const value = localStorage.getItem("key-here") ?? [];
  ```

## Lazy initial state

- Pass a function definition rather than an expression that will allow React to only call it on the initial render
  ```js
  import {useState} from "react";

  function App() {
      const [state, setState] = useState(() => {
        return localStorage.getItem("some-state")
      });

      return null;
  }
  ```

## Fetch API

- Promises: resolving and catching errors
  ```js
  functionThatReturnsPromise()
  .then(result => {
    console.log(result); // when successful
  })
  .catch(error => {
    console.error(error); // when there's an error
  })
  ```

- Simple fetch
  ```js
  fetch("https://react-tutorial-demo.firebaseio.com/users.json")
  .then(response => response.json())
  .then(data => {
    console.log(data);
  });
  ```

- As of React 18, it's not recommended to perform fetch operations inside useEffect as useEffect is now called after the component has rendered, which is a little bit too late for a fetch call that initializes the component with the data it needs.

- While it's still technically possible to perform fetch in a React component using useEffect, React recommends using a library such as [useSWR](https://swr.vercel.app/), [react-query](https://tanstack.com/query/v4/), or React Router 6.4+'s data API.

- Using fetch inside useEffect
  ```js
  import {useEffect, useState} from "react";

  function App() {
      const [users, setUsers] = useState();

      useEffect(() => {
        fetch("https://react-tutorial-demo.firebaseio.com/users.json")
        .then(response => response.json())
        .then(data => {
          setUsers(data);
        });
      }, []); // speficy to only run once

      return null;
  }
  ```

- Common fetch error: Cannot read property X of undefined
  ```js
  import {useState, useEffect} from "react";

  function App() {
      const [users, setUsers] = useState();

      useEffect(() => {
          fetch("https://react-tutorial-demo.firebaseio.com/users.json")
          .then(response => response.json())
          .then(data => {
              console.log(data);
              setUsers(data);
          });
      }, []);

      // ❌ This will throw an error
      return <h1>There are {users.length} users</h1>
  }
  ```
  This occurs because users is undefined for the first render (when the users state is initialised). The logical && operator can be used to avoid rendering a specific part of JSX that could break
  ```js
  import {useState, useEffect} from "react";

  function App() {
      const [users, setUsers] = useState();

      useEffect(() => {
          fetch("https://react-tutorial-demo.firebaseio.com/users.json")
          .then(response => response.json())
          .then(data => {
              if (!response.ok) console.log("not ok")
              console.log(data);
              setUsers(data);
          });
      }, []);

      return {users && <h1> There are {users.length} users</h1>}
  }
  ```
- Handling fetch HTTP errors: Non-200 status code: inspect response status code
  ```js
  import {useState, useEffect} from "react";

  function App() {
      const [users, setUsers] = useState();

      useEffect(() => {
          fetch("https://react-tutorial-demo.firebaseio.com/users.json")
          .then(response => {
            if(!response.ok)
              throw 'bad response';
            return response.json()})
          .then(data => {
              if (!response.ok) console.log("not ok")
              console.log(data);
              setUsers(data);
          });
      }, []);

      return {users && <h1> There are {users.length} users</h1>}
  }
  ```
- Handling fetch HTTP errors: Network errors: Catch errors
  ```js
  import {useState, useEffect} from "react";

  function App() {
      const [users, setUsers] = useState();

      useEffect(() => {
          fetch("https://react-tutorial-demo.firebaseio.com/users.json")
          .then(response => response.json())
          .then(data => {
              if (!response.ok) console.log("not ok")
              console.log(data);
              setUsers(data);
          })
          .catch(error => {
            console.log(error);
          });
      }, []);

      return {users && <h1> There are {users.length} users</h1>}
  }
  ```