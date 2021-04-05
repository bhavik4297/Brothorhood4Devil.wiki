# Time span filter

## Introduction

* Time span filter is basically used for create the follow-up type bot response.
* When the user add this filter in the bot responses and during the conversation this bot responses occurring then add current response in the pending responses collection and remove the it from the bot responses array.

## How its work ?

* When the user add this filter in the bot responses and during the conversation this bot responses occurring in the `prepareResponses()` function of the the `controller.chat.conversation.js` file. Then called the `timeSpanFilter()` function of same file and stored its responses in `timespan` variable. If the value of the `timespan` object's `valid` is true then add the following object in the `messages` array.

  ```json
  {
      "date" : "2020-05-12T11:56:14.482Z",
      "type" : "follow-up",
      "failed" : false,
      "unit" : "minutes",
      "value" : 20,
      "sendingTime" : "2020-05-12T12:17:14.443Z"
  }
  ```

* If the value of the `timespan` object's `valid` is false then add the following object in the `messages` array.

  ```json
  {
      "type" : "follow-up",
      "failed" : true,
      "error" : "Follow up could not be created",
      "date" : "2020-05-12T11:56:14.443Z"
  }
  ```

* Then called the continue `statement`.

## timeSpanFilter()

* This function return new promise. This function called with the following parameters.
  |Parameters|Description|
  |-----|-----|
  |filter|Filter's values|
  |response|Current response|
  |sessionData|User session data|
* First of all, Create try catch block in this function. In the try block, get session information from the session key of redis.
* If user's integration type is "Facebook messenger"
  * First, we split the redis key and get the prefix, middel and postfix value of session key.
  * After this prepare the `optionsOfPendingResponses` Object for the add pending bot responses in the `pending_responses` collection of central database using the [addPendingResponses()](#addPendingResponses) function.
  * Then after add the `followupPending` flag in the session data of the Redis.
  * Resolve the promise with true value for valid key.
* If user's integration type is not "Facebook messenger" then resolve the promise with false value for valid key.
* If any error occurring during above the process then reject the promise.

## addPendingResponses()

* This function return new promise. This function called with `object` as parameter.
* Called the create function for the `pending_responses` model of the `centralDB.models` with `object` as a parameter. Resolve the promise with created pending response record.
* If any error occurring, it handle using catch function and reject the promise with error data.
