# Reset contexts

## Index

- [Description](#Description)
- [Structure for bot responses schema](#Structure-for-bot-responses-schema)
- [Process of reset contexts](#process-of-reset-contexts)
- [Flow Diagram of Reset contexts](#flow-diagram-of-reset-contexts)
- [Flow Diagram of resetContextOfUser function](#flow-diagram-of-resetContextOfUser-function)
- [resetContextOfUser()](#resetContextOfUser)

## Description

- Utilise the reset activity to clear settings and properties in ongoing conversation.
- The reset activity permits cleaning every single gathered attributes and contexts anytime of the discussion without intruding on the continuous session. Every single saved attributes are getting lost, and the conversation way comes back to its default settings so the client can get to just root communications.
- Reset is executed after all activities and responses, paying little heed to its situation in the bot responses.

## Structure for bot responses schema

```js
{
    "responseType": "reset-contexts",
    "order":2, // order for response
	"filters": []
}
```

## Process of reset contexts

- For reset-contexts, user want set reset-contexts type action in bot responses.
- When user send query and bot return responses, that responses has reset-context type bot responses Then server side called the `resetContextOfUser()` function in try-catch block.
- If error return by `resetContextOfUser()` function then catch handle the error and add key as a failed and value true with error message in message object

### Flow Diagram of Reset contexts
```mermaid
graph TB
  Start --> getResponsesOnUserInput["getResponsesOnUserInput()"]
  getResponsesOnUserInput --> |Get user conversion id and passed in watson with user input as an example| watson["getBotResponse()"]
  watson --> |Based on the watson triggered interaction id find interaction| findInteraction["db.models.interaction.find()"]
  findInteraction --> GetRes["Get response and add context in redis data"]
  GetRes --> |Preparing bot response content| prepareResponses["prepareResponses()"]
  prepareResponses --> |Create loop of bot response| resLoop["Loop of Responses"]
  resLoop --> |Based on the response type prepare response type| switchCase["Switch case"]
  switchCase --> resetContexts["Reset context"]
  resetContexts --> resetContextOfUser["resetContextOfUser()"]
  resetContextOfUser --> Object["Object"]
  Object --> message["Append Object data in messages"]
  message --> |While response lenght not reached| resLoop
  message --> |Send message using Socket.io| sendMsg["Send response messages using Socket"]
  sendMsg --> Stop
```

## Flow Diagram of resetContextOfUser() function

```mermaid
graph TB
  Start --> resetContextOfUser["resetContextOfUser()"]
  resetContextOfUser --> Return["Return new Promise"]
  Return --> tryStart["Try Block"]
  tryStart -->|Get all the previous contexts from redis and stored in variable| previousContextObject["Get previouseContext from Redis"]
  previousContextObject --> |Get $default.welcome keys values and set context,previousContextObject. then sessionData as a null set in widget user's redis data| Redis["Set value in Redis with ['context','previousContextObject','sessionData'] keys"]
  Redis -->|IF throw error then reject with error| catch["catch(error)"]
  catch --> reject["reject(error)"]
  Redis --> |Set successfully then resolve with false| resolve["resolve(false)"]
  reject --> Stop
  resolve --> Stop
```

## resetContextOfUser()

- This function return new promise.
- Create try-catch block in this function. In try block get `previousContextObject` key value using widget user's redis key and stored in `previousContextObject` variable.
- After this calling `Redis.hmset()` function with following parameters.
  - widget users's redis key
  - context
    - Get first('$default.welcome') value from `previousContextObject` object.
  - previousContextObject
    - Get first('$default.welcome') value from `previousContextObject` object and set in object like following this.
      ```js
      {
        '$default.welcome': previousContextObject['$default.welcome']
      }
      ```
  - sessionData
    - This is collected attributes during conversion.
    - set as null object
- It will update widget user data in redis with welcome conversion context and null sessionData. Then promise resolve with false as parameter.
- If any error occurring while this process then reject promise with error.