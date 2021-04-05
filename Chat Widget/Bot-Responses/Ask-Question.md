# Ask Question Action

## Introduction

* Ask-Question action allows to collect information from user. Ask question gives tools to plan and manage the flow of our questions.

* Ask-question is an action that can be beneficial when we require specific information from our clients to proceed with their request. Maybe we've an online shop and want to verify usernames before completing the order or need email addresses to reach back to our clients.

* We've write ask-question process functions in file `/common/ask-question-response.js` file.

* Inside `ask-question-response.js` file we've following functions to process ask-question flow.
  * manageQuestionQueueInRedis : `Function to manage current question and pending question queue in Redis.`
  * checkAttributeValue : `Function to check attribute values is set or not.`
  * processAnswerValidation : `Function to process user answer validation.`
  * validateAnswer : `Function to validate user answer with used entity.`
  * processValidAnswer : `Function for process valid answer.`
  * processInvalidAnswer : `Function for process in-valid answer.`
  * getUserEntity : `Function to get user defined entity from database.`
  * getNextPendingQuestion : `Function to get next remaining question or response of current triggered interaction.`
  * removeAskQuestionDataFromRedis : `Function to remove ask-question related data from Redis.`
  * getResponseFromDb : `Function to get bot response from database based on condition.`
  * getFallbackResponse : `Function to get fallback responses from database.`

## How it works

* When current triggered interaction's bot responses has `ask-question` type response then we're processing ask-question action flow.

* Ask-question action has following options to use :
  * Questions : `Question to ask user, we can set multiple title as array for a single question. Our application will pick random question from array and ask to user as type text.`
  * Validation Type : `We can select an entity to validate user input,There are two types of entity, one is user defined and other is system defined. System entity start with prefix "_sys".`
  * Save Answer To Attribute : `We can set here name of an attribute to save the answer of user.`
  * Answer Required : `This option has values yes and no. If it's set to "false", then user our system will first try to match answer with other interaction,if it matched then it'll send matched interaction's bot responses and destroy current asked question data. If value is set to "true" then system will prevent matching answer with other interaction.`
  * If Attribute Exists : `This option has two values one is "Ask-Again" and other is "Don't ask". When option is set to "Ask-Again" then our system will ask question to user even attribute used to store answer is already been filled. If option is set to "Don't Ask", then our system will first check value of an attribute if attribute value is set then skip current question and go for next response otherwise ask question to user.`
  * Ask No.of Time : `This option has value from 1 to 5 and -1. Here -1 means ask current question to user until user can't give right answer. And for value 1 to 5 ask-question to user as per specified no.of time.`
  * Failure Action : `This option has two values one is "process" and other is "fallback". This option is used to manage fail action when maximum no.of questions is reached. When value is set to "process" then find next question or next response and send to user. When value is set to "fallback" then find child fallback or root fallback response and send to user.`

* On ask-question flow, first we're calling `manageQuestionQueueInRedis` function of ask-question-response class from function `prepareResponses` of file `controller.chat.conversion.js`.

* On `manageQuestionQueueInRedis` function we're storing current question to ask,all pending questions,current triggered interaction,response delay time,ask-question response index in response array and flag `is-in-complete` to true.  In this function we're iterating ask-question response questions to get first question to ask and check option `ask-if-exists`. If option `ask-if-exists` is set to `false` then we're checking value of attribute which is used to store answer of question using function `checkAttributeValue`. If attribute value exists then skip current question otherwise ask current question. Also, ask current question if option `ask-if-exists` is set to `true`.

* On next when we receive user input, first we're checking flag `is-in-complete`. If flag is set to `false` it means normal user conversation flow. If flag is set to `true` it means ask-question process is on then called `handleAskQuestionAction` function.

* Now after receiving user input in `handleAskQuestionAction` function, first check option answer is required or not If answer is not required then try to match user input with other interactions. If user input match with other interaction then send their bot responses and remove ask-question related data from redis. If option value is set to `true` then validate user input based on used entity using function `processAnswerValidation` of `ask-question-action` class.

* Inside function `processAnswerValidation`, we've called function internal `validateAnswer` function. In this function we've checked type of entity used for validate answer. If validation entity is system entity then we've validated user answer using regex pattern for used entity. If validation entity is user defined then first find that entity from database and validate answer by searching user answer in synonyms of each value of an entity. If user answer match with any synonyms of value then return that matched value as answer of user with flag valid answer as true.

* If user answer is invalid then we've called function `processInvalidAnswer` from `processAnswerValidation` function and inside `processInvalidAnswer` function we've first checked value of how many time ask question to user. If value is `-1` it means ask again current question to user until user can not give right answer. If value is from `1 to 5` then first increment failed counter and compare it with value of ask no.of time counter. If failed counter value if greater or equal to ask no.of time value then stop processing ask-question flow and go for fail action. Otherwise ask same question again to user.

* When user wrong answer failed counter limit exceed to specified time then we've called function `getFallbackResponse` from `processInvalidAnswer` function. Inside `getFallbackResponse` function we've first find current triggered interaction's child fallback interaction. If child fallback interaction found then we've send their responses to user otherwise we've find root fallback interaction and send their responses to user.

* If user answer is valid then we've called function `processValidAnswer` from `processAnswerValidation` function and inside `processValidAnswer` function we've called function `getNextPendingQuestion` which will find next pending question or not found pending question then find next response. Also, inside `processValidAnswer` function we're updating session params as user give right answer we need to add/update used attribute value with user answer.

* Inside `getNextPendingQuestion` function, we're finding next pending questions from array of current triggered interaction. If we found next pending question then ask that question to user. Otherwise find next pending responses of current triggered interaction from database. If next responses also has ask-question type response then we've updated value of ask-question response index with next ask-question response index and previous ask-question response index. If next ask-question index is at `0` position then we've added `+1` in index to get exact index of next remaining response of current triggered interaction. And inside this function we've called function `removeAskQuestionDataFromRedis` to remove ask-question related data from redis.

* Inside the `handleAskQuestionAction` function, Before prepare the bot response messages check current question has `callPostAPI` flag and its value is true then update the `nextBotResponses` array with adding the following object at first. Means that it will process for the "post-api" type bot response.
  
  ```json
  {
      "responseType": "post-api"
  }
  ```

* Following is flow diagram of Ask-Question action process :

    ```mermaid
        graph TD
        Start --> receiveUserInput["Received User Input"]
        receiveUserInput --> checkIncomplete{"Check Incomplete Flag"}
        validateAnswer --> |Valid| checkForNextQuestion{"Check Next Question Available"}
        validateAnswer --> |In Valid| incrementFailedCounter["Increment Failed Counter"]
        incrementFailedCounter --> compareCounter{"Compare Counter With No.Of Time Ask Counter"}
        compareCounter --> |Limit Exceed| checkFailAction{"Check Failed Action"}
        checkFailAction --> |Process Next Message| checkForNextQuestion
        checkFailAction --> |Fallback| findFallbackResponse["Find Fallback Response"]
        findFallbackResponse --> checkCurrentQuestion{"Check current<br>question has<br>callPostAPI<br>flag"}
        compareCounter --> |Limit Not Exceed| askAgainQuestion["Ask Again Same Question"]
        askAgainQuestion --> checkCurrentQuestion
        checkIncomplete --> |true| checkRequired{"Check Question Required Or Not"}
        checkRequired --> |No| matchOtherInteraction["Match Input In Other Interaction"]
        matchOtherInteraction --> matchedInput{"Matched User Input"}
        checkForNextQuestion --> |Yes| checkAttributeExists{"Check Attribute Exists Option"}
        checkForNextQuestion --> |No| findRemainingResponse["Find Remaining Response"]
        findRemainingResponse --> checkCurrentQuestion
        matchedInput --> |No| validateAnswer
        matchedInput --> |Yes| sendResponse
        checkRequired --> |Yes| validateAnswer{"Check For Valid Answer"}
        checkAttributeExists --> |Ask Again| askQuestion["Ask Next Question"]
        askQuestion --> checkCurrentQuestion
        checkAttributeExists --> |Don't Ask| checkAttributeValue{"Check Attribute Value Set Or Not"}
        checkAttributeValue --> |No| askQuestion
        checkAttributeValue --> |Yes| checkForNextQuestion
        checkIncomplete --> |false| findAndProcessResponse["Find and Process Responses"]
        findAndProcessResponse --> checkResponseType{"Check Response Type"}
        checkResponseType --> |Other Responses| sendResponse["Send Responses To User"]
        checkCurrentQuestion --> |If true| updateBotResponses["Update the next bot responses"]
        updateBotResponses --> sendResponse
        checkCurrentQuestion --> |If false or not found flag| sendResponse
        sendResponse --> Stop
        checkResponseType --> |Ask Question Response| askQuestionResponse["Ask Question Response"]
        askQuestionResponse --> manageQuestionQueue["Store All Question As Queue In Redis"]
        manageQuestionQueue --> storeDetailInRedis["Store Current Interaction and Response Id In Redis"]
        storeDetailInRedis --> storeCurrentAskedQuestion["Store Current Asked Question In Redis"]
        storeCurrentAskedQuestion --> sendResponsesWithAskQuestion["Send Previous Responses With Ask Question's First Question"]
        sendResponsesWithAskQuestion --> Stop
    ```
