From [Execute Program](https://www.executeprogram.com/courses/typescript-basics)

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

## Types

- the `type` keyword allows declaring user-defined types, naming is pascal-cased

  ```ts
  type MyStringType = string;
  let s: MyStringType = 'hello';
  ```

  a string can be assigned to a MyStringType and vice-versa.

- types are only used at compilation time, thus not available at runtime

## Function Types

- functions can also be used with user-defined types

  ```ts
  function five(): number {
    return 5;
  }

  type TakesNothingReturnsNumber = () => number;

  const myFive: TakesNothingReturnsNumber = five;
  myFive();
  ```

- if the user-defined type signature doesn't match the function signature, then a type error is raised

- only arrow functions can be used with user-defined types, not functions declared with the `function` keyword