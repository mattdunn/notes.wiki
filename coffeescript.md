- significant whitespace

- dont need to explicitly declare variables (just like ruby)

- dont need to surround parameters in parentheses (like ruby)
  - convention to only do this for outer most function in a chain e.g.

    `alert func(123)`

- dont need semicolons

- string interpolation
  - double quotes is required

  `"yo dawg #{meme}"`

- declaring function expression (anonymous function)
<pre>
  aFunc = ->
    confirm "yo!"
</pre>
  Always has a return value too (last statement evaluation)

- -> vs =>

  Using the fat arrow instead of the thin arrow ensures that the function context will be bound to the local one. For example:
<pre>
  this.clickHandler = -> alert "clicked"
  element.addEventListener "click", (e) => this.clickHandler(e)
</pre>
  Is useful within event handlers defined in cs classes.

- default values for parameters
<pre>
  aFunc = (message = "yo!") ->
    confirm message
</pre>
- command line

  `coffee -c app.coffee` (compiles into js)

   -w  watches a given file and recompiles on change

  `coffee -c src -o js`
 
   compiles coffeescript in a whole folder

- @ is shorthand for this

- conditionals, like ruby:

  `do_something if expression_is_true`

  and, 'then' form:

  `if expression_is_true then do_something`

  optional else clause in above form too.

  unless can be used for expression is false, just like ruby.

- no ternary operator

- operators:
<pre>
				cs		        js
  equals     == or is          ===
  not equal  != or isnt        !==
  not			not             !
  and           and				&&
  or			or				||
  true		true, yes, on		true
  false		false, no, off		false
</pre>
  - examples:

  `pour_coffee if pot is on`

- chained comparisons:

  `if 2 < newLevel < 5 then doSomething`

- switch statement:
<pre>
  message = switch cupsOfCoffee
    when 0 then 'asleep'
    else 'Dangerous'
</pre>
- existential operator: ?

    `doSomething if cupsOfCoffee?`
 
    translates to typeof var not undefined and not null check in js.

  assign variable a default value if it isnt set (similar to rubys ||):

    `cupsOfCoffee ?= 0`

  call a function only if object exists:

   `coffeePot?.brew()`

  can also be chained, and tested on function existence too(which is an object too):

   `coffeePot.brew?().stir?()`

   its like try() in ruby.

- ranges: 
<pre>
    range = [1..4]  1 to 4
    range = [1...4] 1 to 3
</pre>
  return subsets of arrays:
<pre>
    start = 5
    end = 10
   
    range = [start..end]  5 to 10

    range[1..4] 6 to 9

    to end

      range[1...range.length]  6 to 10
</pre>
    wrap around as above alternate syntax

      `range[1..-1]`

- arrays

    can use space instead of commas to delineate elements:
<pre>
      numbers = [
        "one"
        "two"
      ]
</pre>
- loops
<pre>
    numbers.forEach (number, index) ->
      alert "Heres #{number}"
</pre>
    alternatively:
<pre>
      for number in numbers
        alert "Heres #{number}"
</pre>
    or as a list comprehension:

      `alert "Heres #{number}" for number in numbers`

    comprehension returning an array:
<pre>
      "#{number} plus this" for number in numbers 

     ["one plus this","two plus this"]
</pre>
    to assign to a variable, surround in parentheses (important!):

      `newNumbers = "#{number} plus this" for number in numbers `

    filter to skip elements:

     `newNumbers = "#{number} plus this" for number in numbers when number isnt "one"`

- splats

    variable number of arguments to a function:
<pre>
      searchLocations = (brand, cities...) -> 
        cities is a collection dude
</pre>
    can also be used to pass arguments to a function:
<pre>
      params = ["first param", "variable second param", "variable third param"]

      searchLocations(params...)
</pre>
- objects:

    `coffee = { name:"French" , strength: 1 }`

  curly braces are optional:
 
    `coffee = name:"French" , strength: 1`

  so are commas:
<pre>
    coffee = 
      name:"French" 
      strength: 1
</pre>
  functions can refer to this/@ as needed:
<pre>
    coffee = 
      name:"French" 
      strength: 1
      brew: -> alert("brewing #{@name}")
</pre>
  complex objects: objects within objects
<pre>
   coffees =
     french:
       strength: 1
       inStock:  20
     italian:
       strength: 2
       inStock:  25  
</pre>    
  and can navigate as per normal js object nesting:

    `coffees.french.strength`

  and even iterate, with the 'of' keyword:
<pre>
    "#{coffee} has #{attrs.inStock}" for coffee, attrs of coffees
                                         key,    value
</pre>
- object orientation

  constructors and properties
<pre>
    class Coffee
      constructor: (name, strength=1) ->
        @name = name
		@strength = strength
		
	@name/@strength are properties
</pre>
    OR
<pre>
    class Coffee
      constructor: (@name, @strength=1) ->

      brew: -> alert "brewing #{@name}"
</pre>
    to use the constructor:
<pre>
      french = new Coffee("French", 2)
</pre>
  inheritance
<pre>
    class MuddyCoffee extends Coffee
</pre>
    the constructor or other methods from the parent can be overridden just by declaring them as normal.

    to invoke superclass implementation of method, use the super keyword:
<pre>
      brew: -> alert "#{super() is muddy}"
</pre>
   class methods (another use of @)
<pre>
    class Coffee
      @find: -> alert 'finding something'
</pre>

- destructuring

- coffeescript textmate plugin
  - cmd + b: display compiled js from cs
  - cmd + r: run cs and display output