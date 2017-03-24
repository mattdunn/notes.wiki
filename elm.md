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