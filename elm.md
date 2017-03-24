## Installing

- [Docker image for Elm development](https://hub.docker.com/r/codesimple/elm/)

## Compiling
```
elm-make Hello-World.elm --output=hello-world.js
```
or with docker image and alias:
```
elm make Hello-World.elm --output=hello-world.js
```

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