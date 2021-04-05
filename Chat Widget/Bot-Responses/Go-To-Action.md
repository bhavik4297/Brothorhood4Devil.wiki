# Go To Action

## Introduction

* Go-to action allows the user to jump from one part of a story to another. Go-to can be used as the action of a button or as response action.
* Go-to action triggered always even if user not reached to that scenario.
* We're doing this process on file `/common/controller.chat.conversion.js`. This file has a function named `getResponsesOnUserInput`, inside this function we're processing go-to as an action of the button. And another function named `prepareResponses`, inside this we're processing go-to as response action.
* Go-to action will have an id of interaction to jump.

## How it works

* When go-to action performed on button click then we directly send responses of interaction which is used for go-to without processing on Watson. This action will perform on `getResponsesOnUserInput` function.

* When go-to used as response action then it'll process on `prepareResponses` function.

* When we found go-to as response type of bot then first we're checking flag `gotoCalled` from Redis. If `gotoCalled` flag is set to false then we're finding responses of interaction which is used as go-to and processing responses by calling the self function `prepareResponses` and mark `gotoCalled` flag as true in Redis.

* If `gotoCalled` flag is set to true then we're skipping that go-to action and mark go-to action as failed with the error message.

* Also, when we found go-to action bot response then we're skipping the rest of the responses to be executed of an interaction.

* To show the name of interaction in the chat history, we're storing interaction name for go-to response action in the chat-history collection. If go-to action failed then we'll store error message and mark that action as failed.


    **Flow diagram of go-to action process**

    ```mermaid
        graph TD
        Start --> checkActionFor{"Check go-to action type"}
        checkFlag --> |No| findBotResponse
        checkActionFor --> |As Button Action| findBotResponse["Find Bot Response From DB"]
        checkActionFor --> |As Response Action| checkFlag{"Check Already Go-To Called"}
        checkFlag --> |Yes| returnWithError["Return With Error"]
        returnWithError --> Stop
        findBotResponse --> prepareResponses["Prepare Responses"]
        prepareResponses --> sendBotResponse["Send Bot Responses"]
        sendBotResponse --> Stop
    ```