## Compiling
- [CLI](https://kotlinlang.org/docs/tutorials/command-line.html)

## Basics
- class generated for first order functions: When a file only contains first-order functions, the compiler creates a [filename]Kt class
- var: variable and can change
- val: immutable
- no new keyword: call constructor function directly
```
class Person {
  var Name = ""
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
- [constructors, secondary constructors and init blocks](https://kotlinlang.org/docs/reference/classes.html)
- members are public by default
- void is Unit
- function that accepts function parameter
```
class Person (var Name: String) {
  fun display(func: (s:String) -> Unit){
    func(Name)
  }
}

val frank = Person("Frank")
frank.display(::printName)

fun printName(name: String){
  println(name)
}
```
- if is an expression and returns a value
```
val message = if ("Frank" == frank.Name) {
    "Hello Frank"
} else {
    "Hello Somebody"
}
```
- [null handling](https://kotlinlang.org/docs/reference/null-safety.html)
  - types not null by default
  - can make types nullable by using ?
```
var message:String? = null
```
  - safe operator can be used with nullable types
```
var message:String? = null
message?.length
```
  - let() function: To perform a certain operation only for non-null values, you can use the safe call operator together with let:
```
val listWithNulls: List<String?> = listOf("A", null)
for (item in listWithNulls) {
  item?.let { println(it) } // prints A and ignores null
}
```
  - also() function: apply some additional operation to non-nullable values, chained with a let():
```
val listWithNulls: List<String?> = listOf("A", null)
for (item in listWithNulls) {
  item?.let { println(it) }?.also{it -> println("non nullable value: $it")}
}
```
  -  safe call can also be placed on the left side of an assignment
```
person?.department?.head = managersPool.getManager()
```
  - elvis operator can also be used where expressions would normally be
```
val l = b?.length ?: -1
```
  - since throw and return are expressions in Kotlin, they can also be used on the right hand side of the elvis operator. This can be very handy, for example, for checking function arguments:
```
fun foo(node: Node): String? {
    val parent = node.getParent() ?: return null
    val name = node.getName() ?: throw IllegalArgumentException("name expected")
    // ...
}
```

  - can explicitly throw NPE with !!
```
var message:String? =  null
val l = message!!.length
```

  - lateinit can be used to initialise an non-null objects value after its declared
```
lateinit var address: Address

fun init(addr: Address){
  address = addr
}
```

  - kotlin also understands annotations that can be used in java
    - @Nullable, @NotNull
    - javax.annotation
    - android.support.annotation
    - org.jetbrains.annotation

- [standard functions: run, with, let, also and apply](https://medium.com/@elye.project/mastering-kotlin-standard-functions-run-with-let-also-and-apply-9cd334b0ef84)

- when statement; kotlin alternative to a switch statement
```
func processMessage(message: String) {
  val exitMessage = "exit"
  when(message){
    exitMessage -> print("exiting")
    else -> print("continuing")
  }
}
```

- try statement can be an expression
```
val a: Int? = try { parseInt(input) } catch (e: NumberFormatException) { null }
```

- for loops are used in conjunction with ranges
```
for (i in 1..10){
  println(i)    
}
```
- ranges also have step capability
```
for (i in 1..10 step 2){
  println(i)    
}
```
- ranges also have reverse step capability
```
for (i in 20 downTo 1 step 2){
  println(i)    
}
```
- ranges have half-closed capability
```
for (i in 1 until 10){
  println(i)    
}
```
- ranges (and other collections) have index that can be iterated through also
```
val numbers = 1..10
for ((e,i) in numbers.withIndex()){
  println("$i: $e")
}
```
## Functions
``` 
fun print(numbers: IntRange): Unit {
    for ((e,i) in numbers.withIndex()){
      println("$i: $e")
    }
}

fun main(args: Array<String>) {
    print(1..10)
}
```
- calling first-class functions from Java: Creates [filename]Kt class, where top-level functions are static

``` 
//filename: Print.kt
package printing

fun print(numbers: IntRange): Unit {
}

// alternatively, can use annotation
@file:JvmName("PrintingFunctions")
```
- default parameters
```
fun processMessage(message: String = "hello") {
   ...
}
```
- for java interop (which doesn't support default parameters) add the @JvmOverloads annotation to generate methods with default parameters and values set

- named parameters
```
processMessage(message = "hello") 
```
- extension functions
```
fun String.printMessage() {
  printLn(this)
   ...
}
```
- infix functions
  - member or extension function
  - has single parameter
```
infix func String.add(another: String): String {

}

val newString = "this" add "that"
```
- operator overloading with infix functions
```
operator infix func String.add(another: String): String {

}

val newString = "this" + "that"
```
- tail recursive functions
  - tailrec keyword
```
tailrec fun fib(n: Int, a: BigInteger, b: BigInteger) : BigInteger {
  return ...
}
```

- function names can be literal strings
```
fun main(args: Array<String>) {
  `function names can be literal strings`()
}

fun `function names can be literal strings`() {
  println("Hello, world!")
}
```

- anonymous functions
```
val calc = { x: Int, y: Int -> x * y }
```
alternatively
```
val calc: (Int, Int) -> Int = { x, y -> x * y }
```


## Programming with types

- interfaces
  - can have default methods
```
interface MyInterface {
  fun bar()
  fun foo() {
    // optional body
  }
}

class MyClass : MyInterface {
  override fun bar(){
  }
}
```

- when a class implements interfaces that have the same default method, the class must explicitly specify which implementation to use
```
interface MyInterface {
  fun foo() {
    // body
  }
}

interface AnotherInterface {
  fun foo() {
    //  body
  }
}


class MyClass : MyInterface, AnotherInterface {
  override fun foo(){
    super<MyInterface>.foo()
  }
}
```

- classes
  - final by default
  - so are methods
  - open keyword allows classes and functions to be derived/overridden
```
open class Person {}
class Student : Person() {}
```

- sealed classes
  - [enums on steroids](https://antonioleiva.com/sealed-classes-kotlin/)
```
sealed class Event {
  class SendEvent : Event()
  class ReceiveEvent : Event()
}
```

- constructors
  - primary is inline with class declaration
```
class Person(val name: String) {}
```
- can also provide init method to do work in constructor
```
class Person(name: String) {
  val name: String

  init {
    this.name = name    
  }
}
```
- secondary is achieved with constructor keyword
```
class Person(val firstName: String) {
  constructor(firstName: String, lastName: String) : this(firstName)
}
```

- data classes
  - provide implementations of equals, hashCode and copy
  - copy can accept fields to modify at time of copy

## Companion Objects

- object keyword
```
object Desks {
  var allDesks = arrayListOf<Int>()
}
```
- companion objects are useful for factory objects and statics
```
class Person {
  companion object {
    fun createPostgrad() {}
  }
}
```

- JvmStatic annotation can be used for interop for other jvm consumers to see companion object functions as static

- the object keyword is also used to create instances of anonymous classes:
```
interface Process {
  fun execute()
}

fun calculateResult(a: Int, b:Int, object : Process {
  override fun execute() {
  }
})
```
## Higher Order Functions

- If the last parameter to a function is a lambda, there are syntax variations for how it can be invoked:
```
calculateResult(1, 2, { s -> println(s) })
calculateResult(1, 2) { s -> println(s) }
calculateResult(1, 2, ::println)
```
## Filtering and Sorting Functions
- Filter:
```
val intsLessThanFour = ints.filter{ it < 4 }
```
- Map:
```
val squaredInts = ints.map{ it * it }
```
- Predicates; all, any, count, find
```
val lessThanFour = { i:Int -> i < 4 }
val allLessThanFour = ints.all(lessThanFour)
```
- FlatMap and distinct:
```
val people = meetings
  .flatMap(Meeting::people)
  .distinct()
```

## Sequences

- lazily evaluated
```
val mondaysMeetingTitles = meetings
  .asSequence()
  .filter { it.title.startsWith("Monday") }
  .map { it.title } 

mondaysMeetingTitles.forEach { ...} // Above is not evaluated until here
```
- one item at a time is processed through chain

- can be terminated
```
val firstMondaysMeetingTitles = meetings
  .asSequence()
  .map { it.title } 
  .find { it.startsWith("Monday") }
```

## SAM Conversions

Kotlin automatically converts lambdas to [Java Single Abstract Methods](https://code.tutsplus.com/tutorials/quick-tip-write-cleaner-code-with-kotlin-sam-conversions--cms-29304)

## Collections

- immutable: listOf, setOf, mapOf, arrayOf
- mutable: mutableListOf
- specific type: arrayListOf, hashSetOf, hashMapOf
- can filter nulls out of nullable collections
```
val nullableList: List<Int?> = listOf(1, 2, null, 4)
val intList: List<Int> = nullableList.filterNotNull()
```
 
## Other
- [Basic Syntax](https://kotlinlang.org/docs/reference/basic-syntax.html)
- [Idioms](https://kotlinlang.org/docs/reference/idioms.html)
- [Compared to Java](https://kotlinlang.org/docs/reference/comparison-to-java.html)