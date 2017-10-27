## Syntax

http://elm-lang.org/docs/syntax

## Installing
### Via Docker

- [Docker image for Elm development](https://hub.docker.com/r/codesimple/elm/)
```
elm make
elm package
elm reactor -a 0.0.0.0
elm repl
elm test
```

### Via NPM
```
npm i -g elm
npm i -g elm-format
```

### Configuring Sublime support
- Install Elm Language Support via Package Control
- Configure autoformat on save: look for [elm_format_on_save](https://packagecontrol.io/packages/Elm%20Language%20Support) and follow instructions

### Online editor
http://elm-lang.org/try
https://ellie-app.com/
https://ellie-app.com/byWWbX2Ppa1/0

## Compiling
```
elm make Hello-World.elm --output=hello-world.js
```
- In Sublime: <kbd>Command</kbd> + <kbd>B</kbd>

## Referencing from HTML
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="style.css">
    <script src="bingo.js"></script>
  </head>
  <body>
    <script>
      Elm.Bingo.fullscreen();
    </script>
  </body>
</html>
```

## Live reloading
```
elm-live Hello-World.elm --open
```

## Debugging
```
elm-live Hello-World.elm --open --debug
```

## REPL
```
elm-repl
```

## Functions
```
> String.toUpper "test"
"TEST" : String
```

- chaining with pipe operator
```
  Html.text (String.repeat 3 (String.toUpper "Hello")) 
```
becomes
```
  "Hello" 
      |> String.toUpper 
      |> String.repeat 3 
      |> Html.text
```
makes it easier to add a new transformation

- chaining filter/map/sum
```
sumMarkedPoints : List Entry -> Int
sumMarkedPoints entries =
    let
        markedEntries =
            List.filter .marked entries

        pointValues =
            List.map .points markedEntries
    in
        List.sum pointValues

becomes

sumMarkedPoints : List Entry -> Int
sumMarkedPoints entries =
    entries
        |> List.filter .marked
        |> List.map .points
        |> List.sum

and using foldl

sumMarkedPoints : List Entry -> Int
sumMarkedPoints entries =
    entries
        |> List.filter .marked
        |> List.foldl (\e sum -> sum + e.points) 0
```

- defining
```
  add x y = x + y
```
- rewriting previous rendering function
```
playerInfo : String -> String -> String
playerInfo name gameNumber =
    name ++ " Game " ++ gameNumber


playerInfoText : String -> String -> Html.Html msg
playerInfoText name gameNumber =
    playerInfo name gameNumber
        |> String.toUpper
        |> Html.text


main : Html.Html msg
main =
    playerInfoText "Matt" "3"
```
- anonymous
are defined with preceding backslash and arrow
```
    \x y -> x + y
```
can be assigned to variable
```
    adder = \x y -> x + y
```
- qualified import
```
  import Html

  Html.h2 [] [ Html.text "test" ]
```
- unqualified import of specific functions
```
  import Html exposing (text, h2)

  h2 [] [ text "test" ]
```
- unqualified import of all functions
```
  import Html exposing (..)

  h2 [] [ text "test" ]
```
- let for local scoping
```
viewPlayer : String -> String -> Html.Html msg
viewPlayer name gameNumber =
    let
        playerInfoText : Html.Html msg
        playerInfoText =
            playerInfo name gameNumber
                |> String.toUpper
                |> Html.text
    in
        h2 [] [ playerInfoText ]
```

## HTML

- Rendering dom elements: the first list is attributes, the second is child elements:
```
  import Html exposing (..)
  import Html.Attributes exposing (..)
  h2 [ id "someId", class "aClass" ] [ text "test"]
```
- 

## Types

- elm make command has a handy --warn option that reports warnings to improve code quality such as adding type annotations

## Currying

- elm supports concept of partially applied function application, for instance:
```
> String.repeat 2 "test"
"testtest" : String
> String.repeat 2
<function> : String -> String
> twoTimes = String.repeat 2
<function> : String -> String
> twoTimes "here"
"herehere" : String
```
- all functions in elm accept one argument, and return either a value or another function, thus all functions are curried
- this is enables the use of the pipe
- another currying example:
```
> names = ["matt", "mary"]
["matt","mary"] : List String
> List.map
<function> : (a -> b) -> List a -> List b
> starStudded = String.pad 10 '*'
<function> : String -> String
> List.map starStudded names
["***matt***","***mary***"] : List String
```

## Records

- Are denoted by braces:
```
greeting = { hello = "world"}
```
- Properties can be accessed via dot notation:
```
> greeting.hello
"world" : String
```
and via anonymous functions:
```
> .hello test
"world" : String
```
- [more info](http://elm-lang.org/docs/records)

- "updating" a record:
```
> point2D = { x = 0, y = 0 }
{ x = 0, y = 0 } : { x : number, y : number1 }
> { point2D | y = 1 }
{ x = 0, y = 1 } : { x : number1, y : number }
```
- records can be pattern-matched against:
```
> hypotenuse {x,y} = sqrt (x^2 + y^2)
> hypotenuse { x = 2, y = 2 }
2.8284271247461903 : Float
```

## Type Aliases

- Can be applied to records, and introduce clarity where records are referred to multiple times :
```
type alias Point =
    { x : Int
    , y : Int
    }

startingPoint : Point
startingPoint = { x = 10, y = 20}
```
- When defined, also provides a record constructor
```
> Point 1.1 2.2
{ x = 1.1, y = 2.2 } : Repl.Point
```

## Messages
### Message without arguments
- declared using Msg union type
```
type Msg = NewGame
```

- declare update function
```
-- UPDATE

type Msg = NewGame

update : Msg -> Model -> Model 
update msg model =
    case msg of
        NewGame ->
            { model | gameNumber = model.gameNumber + 1 }
```

- make view emit message 
```
import Html.Events exposing (onClick)
...
        , div [ class "button-group" ]
              [ button [ onClick NewGame ] [ text "New Game" ] ]
```

- ensure main reacts to update events 
```
main : Program Never Model Msg
main =
    Html.beginnerProgram
        { model = initialModel
        , view = view
        , update = update
        }
```

### Message with arguments

- declared as follows
```
type Msg
    = NewGame
    | Mark Int
```

- update actions handled 

```
-- UPDATE

update : Msg -> Model -> Model 
update msg model =
    case msg of
        ...
        Mark id ->
            let
                markEntry e =
                    if e.id == id then
                        { e | marked = (not e.marked) }
                    else
                        e
            in
                { model | entries = List.map markEntry model.entries }
```
- make view emit message 
```
import Html.Events exposing (onClick)
...
    li [ classList [ ( "marked", entry.marked ) ], onClick (Mark entry.id) ]
        [ span [ class "phrase" ] [ text entry.phrase ]
        , span [ class "points" ] [ text (toString entry.points) ]
        ]
```

## Tuples

- can contain values of different types
```
(7, "my lucky number", True)
```

## Effects and Commands
### Update needs to return command to execute in tuple
```
update : Msg -> Model -> ( Model, Cmd Msg)
update msg model =
    case msg of
        NewGame ->
            ( { model
                | gameNumber = model.gameNumber + 1
                , entries = initialEntries
              }
            , Cmd.none
            )

        Mark id ->
            let
                markEntry e =
                    if e.id == id then
                        { e | marked = (not e.marked) }
                    else
                        e
            in
                ( { model | entries = List.map markEntry model.entries }, Cmd.none )
    ...

```
### Main signature needs to change
```
main : Program Never Model Msg
main =
    Html.program
        { init = ( initialModel, Cmd.none )
        , view = view
        , update = update
        , subscriptions = \_ -> Sub.none
        }
```

### Update returns command for runtime to execute
Which returns result wrapped in another update message that the model is updated with.

```
update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        NewGame ->
            ( { model | entries = initialEntries }, generateRandomNumber )

        ...

        NewRandom randomNumber ->
            ( { model | gameNumber = randomNumber }, Cmd.none )

generateRandomNumber : Cmd Msg
generateRandomNumber =
    Random.generate NewRandom (Random.int 1 100)
```
