## Structure of sentence
```
Alexa, ask History Buff what happened on May 5th
```
- Wake word: Alexa
- Starting phrase: ask
- Skill Invocation Name: History Buff
- Utterance: what happened on May 5th

## Supported phrases

- ask
  - ask <invocation name>
    - to, about, for, if, whether
    - blank

- tell
  - tell <invocation name>
    - to, that
    - blank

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
- The test tab on the alexa developer console allows typing commands and seeing request/response structures

## How it works

- When we said hello, our speech audio was sent to Alexa in the cloud.
- Alexa used Automatic Speech Recognition (ASR), and Natural Language Understanding (NLU) technologies to parse our request and figured out that we want to talk to the Codecademy skill.
- It then sent a request (in the form of a JSON object), as shown in the Lambda Request and Lambda Response boxes to the right. The requests include the intent (in red) to our Lambda function. In our case, the JSON request included the "HelloIntent".
- Our Lambda function received the request and responded to Alexa with another JSON object, which included the output speech in text format.
- Alexa converted this output speech from text to speech and returned the audio to the device where it is played back.