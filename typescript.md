## Basic types

- variables have static types. types come after a :
  ```ts
  let sum: number = 1 + 1;
  ```

- a variable of one type cannot be assigned to a variable of another type, this causes a type error
  ```ts
  let n: number = 1 + 1;
  let s: string = n;
  s;

  "type error: Type 'number' is not assignable to type 'string'"
  ```
