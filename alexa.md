## Structure of sentence
```
Alexa, ask History Buff what happened on May 5th
```
- Wake word: Alexa
- Starting phrase: ask
- Skill Invocation Name: History Buff
- Utterance: what happened on May 5th

## Intents

- Behavior of skill

## Lambda functions
```
"use strict";

var Alexa = require("alexa-sdk");

var handlers = {
  "HelloIntent": function () {
    this.response.speak("Hello, Codecademy"); 
    this.emit(':responseReady');
  },
  "LaunchRequest": function () {
    this.response.speak("Welcome to Codecademy"); 
    this.emit(':responseReady');
  }
};

exports.handler = function(event, context, callback){
  var alexa = Alexa.handler(event, context);
    alexa.registerHandlers(handlers);
    alexa.execute();
};
```

## Testing

- https://echosim.io/