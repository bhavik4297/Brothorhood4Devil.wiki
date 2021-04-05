# Jump to story

## Introduction

* When an admin set this type bot responses for the interaction from the action section of the responses menu and user reach this bot response during the chat then it will switch the story and gets new bot responses based on selected interaction of the jumped story responses with old messages.
* After of this bot responses all the user's query searched from the jumped story.

## How it works

### Flow diagram

```mermaid
graph TD
    Start --> checkBotResponses{"Check<br>Responses<br>"}
    checkBotResponses --> text["text"]
    checkBotResponses --> button["button"]
    checkBotResponses --> jumpToStory["jump-to-story"]
    checkBotResponses --> etc["...,etc"]
    jumpToStory -->|Get story information from the stories collection| story["Get jumped story information"]
    story -->|Check story data| checkStory{"Check stroy information"}
    checkStory -->|If founded| processForJumpToStory["processForJumpToStory() function called"]
    checkStory -->|If not founded<br>Add error message object of<br>jump-to-story in the messages| messages["Messages"]
    processForJumpToStory -->|Return jumped story bot responses| messages
    messages --> Stop
```

* When the "jump-to-story" type bot responses occurring in the bot responses while the `prepareResponses()` function prepare the bot responses then get story details from the company database.
* If story data is not founded then add message Object with failed key as a true and error key as a `error.message` in the `messages` Array. And after this continues bot responses prepare function.
* If story data is founded then called the `processForJumpToStory()` function in async and prepare message Object with the following keys.
  * name (Current jumped story name)
  * interactionId (Selected interaction id)
  * interactionName (Selected interaction name)
  * failed (`true` as a value)
* Returned values of the `processForJumpToStory()` function assigned to the `responses` object.
* Get messages from the `responses` object and concat with `messages`.
* After this break this function's for loop and resolved promise with messages, lifespan, score, etc filed in the.

#### processForJumpToStory()

```mermaid
graph TD
    Start --> processForJumpToStory["processForJumpToStory()"]
    processForJumpToStory -->|Get interaction id and<br>user session data from the Redis<br>And check jumped story data is in the oldStory data| checkOldStory{"check<br>oldStory_<storyID><br>of session data"}
    checkOldStory -->|If founded then updateSessionData with oldStory data| updateSessionData["Update user's session data"]
    checkOldStory -->|If not founded then create new session in Watson| createSessionOFAssistant["Create session in the Assistant"]
    createSessionOFAssistant -->|Update session data with<br>new story and Watson data| updateSessionData
    updateSessionData -->|Prepare condition and get bot responses from the collection| getBotResponses["Get bot responses from DB"]
    getBotResponses --> checkBotResponses{"Check bot responses"}
    checkBotResponses -->|If bot responses founded<br>then update session data<br>with new interaction id<br>and prepared responses| prepareResponses["prepareResponses()"]
    prepareResponses -->|Returned prepared responses assigned to responses| responses["responses"]
    checkBotResponses -->|If not founded then<br>create responses object<br>with null messages and<br>current lifespan,score etc.| responses
    responses -->|Resolve promises with responses| Stop
```

* This function returns new `Promise`. And creates try-catch block in the promises functions. Inside of catch block reject the promise with `error`.
* In try block, First of all we get interaction id  from the `responsesData` object and assigned to the `interactionId` instance.
* After that get user session data from the `Redis` using `sessionId` value and assigned to the `userSessionData` instance.
* Create a `updatedSessionData` instance with null object.
* Check the `oldStory` value of `userSessionData` object with jumped story id. If founded then add the following fields in the `updatedSessionData` Object.
  * story (story id of oldStory data)
  * workspace (story workspace of oldStory data)
  * storyName (story name of oldStory data)
  * context (Watson last triggered context of oldStory data)
  * previousContextObject (Watson's all the triggered context of oldStory data)
* If `oldStory` data not founded then called the `Assistant.processUserInput()` function in async. Which return Watson session details for jumped story. And add the following fields in the `updatedSessionData` Object.
  * story (story id of jumped story data)
  * workspace (story workspace of jumped story data)
  * storyName (story name of jumped story data)
  * context (Watson triggered context of `Assistant.processUserInput()` function)
  * previousContextObject (Watson triggered context of `Assistant.processUserInput()` function added in `$default.welcome` key and assigned to `previousContextObject` key)
* After this, Add `oldStory` with last story id as a key and value as the following keys in the `updatedSessionData` Object.
  * story
  * workspace
  * storyName
  * context
  * previousContextObject
* Now called `hmset()` function of `Redis` with sessionId from the sessionData and `updatedSessionData` object.
* Create `condition` object with `story` and `enableResponse` keys and value.
* Update the `condition` object based on the interaction id values.
* Also create null Object type `responses` instance.
* Then after get bot responses form the `bot_responses` collection of company database and check bot responses.
* If responses length is greater then 0 then called `prepareResponses()` function and returned value of this function assigned to the `responses` object.
* If responses length is not greater then 0 then update the `responses` object with null messages value, current lifespan and score values.
* After this resolve the promise with interaction name and responses value.
