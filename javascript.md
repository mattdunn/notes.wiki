- debug using the debug package

  ```js
  export DEBUG=my-key
  ...
  const logger = require('debug')('my-key');
  ...
  logger('Log this message')
  ```

- [difference between `let` and `var`](https://stackoverflow.com/questions/762011/what-is-the-difference-between-let-and-var)

- destructuring
  ```js
  const person = {
    firstName: "Jack",
    lastName: "Jones"
  }

  const {firstName, lastName} = person;
  ```

  default values can also be specified, applied in this case as religion is not present in the person object

  ```js
  const {firstName, lastName, religion = 'none'} = person;
  ```

- array destructuring
  ```js
    const dimensions = [20, 5]
    const [width, height] = dimensions;
  ```

- spread

  ```js
  const person = {
    id: 1,
    name: "Sam"
  };

  const details = {
    age: 23,
    loggedIn: true
  };

  const person_details = {...person, ...details};
  /*
  {
    id: 1,
    name: "Sam",
    age: 23,
    loggedIn: true
  }
  */
  ```

  can be combined with destructuring (the rest property):

  ```js
  const person = {
    id: 1,
    name: "Sam"
  };

  const {id, ...rest} = person;

  console.log(id); //1
  console.log(rest); //{name: "Sam", age: 23}
  ```

- imports
  ```js
    import React, {useState} from "react";
  ```
  React is the default export, hence no curly braces needed
  useState is a named export