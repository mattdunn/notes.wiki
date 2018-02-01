## Compiling
- [CLI](https://kotlinlang.org/docs/tutorials/command-line.html)

## Basics
- class generated for first order functions: When a file only contains first-order functions, the compiler creates a [filename]Kt class
- var: variable and can change
- val: immutable
- no new keyword: call constructor function directly
```
class Person {
  var Name: String = ""
}

val frank = Person()
frank.Name = "Frank"
```
- constructor parameters
```
class Person (var Name: String) {
}

val frank = Person("Frank")
```
