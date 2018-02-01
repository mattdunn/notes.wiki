## Compiling
- [CLI](https://kotlinlang.org/docs/tutorials/command-line.html)

## Basics
- When a file only contains first-order functions, the compiler creates a [filename]Kt class
- var: variable and can change
- val: immutable
- no need to use new keyword to create instances of classes:
```
class Person {
  var Name: String = ""
}

val frank = Person()
```