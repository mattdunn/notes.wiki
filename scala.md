**Getting Started**
 - sbt 
   - tutorial: https://class.coursera.org/progfun-2012-001/wiki/view?page=SbtTutorial
   - compiling assignment: change into assignment folder, then issue sbt command
   - starting scala interpreter: console
   - stopping scala interpreter: ctrl-d
   - other commands:
     - compile
     - test
     - run
     - styleCheck
     - submit contact@mattonsoftware.com my-password

 - working on assignment code warning
   "When working on an assignment, it is important that you don't change any existing method, class or object names or types."

 - scala
   - object keyword vs class: creates singleton object, cannot use new keyword. Alternative to statics in java.
<pre>
     object X { 
       def y() = print("hello") 
     }

     scala> X.y
	 hello
</pre>	
   - values, variables and methods of an object can be statically imported into a scope. Scala permits you to be as granular as you want with your imports: any block of code has its own scope.
<pre>
     scala> import X._
	 import X._

	 scala> y
	 hello
</pre>	
    
 - scalatest
   - === is more descriptive for test failures than ==

 - other stuff
   - O'Reilly OSCON Java 2011: Martin Odersky, "Working Hard to Keep It Simple"
   - http://www.youtube.com/watch?v=3jg1AheF4n0
   - .par function on colelctions for parallellism

**Functions and Evaluations**
- scala uses the substitution model for evaluating expressions 
- call by name and call by value techniques for evaluating operands are possible
  - call by name: dont evaluate operand, pass through to function
  - call by value: evaluate operands before passing through to function
- scala normally uses call by value evaluation, but call by name evaluation can be requested for a parameter if prefixed with the => operator 
<pre>
  def constOne(x: Int, y: => Int) = 1
</pre>
- call by name useful when defining higher-order functions

**Conditions and Value Definitions**
- if-else is an expression in scala, therefore, it will always return a value
- similar to expression evaluation using the substitution model, so do definitions.
  - def is by name
  - val is by value (and evaluated when defined)
<pre>
    val x = 2
    val y = square(x)  // y is assigned 4 at this point
</pre>   

**Recursion**
- recursive functions need an explicit return type, non-recursive functions don't

**Blocks and Lexical Scoping**
- functions can be defined inside other functions, using blocks {}
<pre>
  def something(x: Boolean) = {
    def somethingElse() = true
  }
</pre>
- blocks can contain definitions or expressions
- the last element of the block is an expression that defines its value
- blocks are also expressions
- expressions/definitions inside a block are only visible inside the block
- expressions/definitions inside a block shadow/override the same named expressions/definitions outside the block

**Semicolons**
- optional, unless more than one statement on a line
- multiline expressions are possible by the use of parentheses, or placing the operator at the end of the first line

**Tail Recursion**
- in scala, only directly recursive calls to the current functions are optimised
- tail recursive function implementations can be required by using the @tailrec annotation

**Higher Order Functions**
- functions that accept other functions as a parameter, or return them as results
- input and output types need to be defined for parameters:
<pre>
  def something(f: Int => Int, a: Int) = {
    f(a)
  }
</pre>

**Currying**
- test