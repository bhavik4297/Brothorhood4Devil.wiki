# Backtracking Action

## Introduction

* Backtracking action resets the history of previously entered interactions to help us control the conversation flow.

* We're doing this process on file `/common/controller.chat.conversion.js`. In `prepareResponses` function when we found response type as `backtracking` then we've called a function `removeContext`, inside this we're processing backtracking response action flow.

* We've implemented backtracking to the subsequent interactions and the root.

## How it works

* When backtracking response action found we're calling a function `removeContext`.

* In `removeContext` function we're fetching previous context object from Redis. From the previous context object first we're fetching a parent intent of current triggered intent.

* We've prepared one array of intents for remove context of them. First we've added an immediate parent of current triggered intent in this array.

* After this process we've checked option, that root search is set to true or false and based on that we've executed while loop to prepare array of intent to remove its context. As of now we've implemented only root search option backtracking action.

* We've executed while loop on context data until we can't find parent intent as `$default.welcome`. We've pushed each parent intent in array to remove its context.

* After preparing an array we've executed for loop on prepared array and for each element removed context from previous context object and prepared new context object.

* On last, updated previous context object with backtracking flag and root search option in Redis.

* When we receive user input and it's not matched on current dialog flow then before going to handle fallback process we've checked first that backtracking option is not set or set then root search option is also set then go to handle fallback process otherwise do not handle fallback process.

* On `prepareAndUpdateContextInRedis` function we've checked watson context if we found `branch_exited` flag to true in context then we've removed backtracking flag and root search fields from Redis.

```
[{ 
    order: 1,
    responseType: 'backtracking',
    rootSearch:true
}]
```