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

Up to 4.Calling Functions (2:50)