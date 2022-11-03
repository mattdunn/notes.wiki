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
