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
## Functions

- functions accept parameters that have types, and can return a value that has a type

  ```ts
  function double(x: number): number {
    return 2 * x;
  }
  ```

- types can also be used with lambda functions 

  ```ts
  const double = (x: number): number => 2 * x;
  ```

