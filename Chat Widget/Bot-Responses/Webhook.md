# Webhook

## Index

- [Description](#Description)
- [Why webhook ?](#Why-webhook)
- [Main characteristics](#main-characteristics)
- [Limitations](#limitations)
- [Webhook request Object](#webhook-request-object)
- [Structure for bot responses schema](#structure-for-bot-responses-schema)
- [Process of Webhook](#process-of-webhook)
- [Flow Diagram of webhook](#flow-diagram-of-webhook)
- [Flow Diagram of getWebHookResponse() function](#flow-diagram-of-getWebHookResponse-function)
- [getWebHookResponse()](#getWebHookResponse)
  - [requestToWebHook()](#requestToWebHook)

## Description

- Web hook give a mechanism where by a server-side application can inform a customer side application when a new event (that the client side application might be interested in) has happened on the server.
- Webhooks, additionally called a web callback or HTTP push API, are the API ideas that are getting increasingly famous. On account of their lightweight and speed they give information between applications right away. With webhooks, you can pass and recover data from a coordinated communication to your web administration.

## Why webhook ?

- Your bot doesn't need to be only a talkative aide. It can likewise deal with further developed activities for you, for example, finishing buys, sending receipts and sending refreshed information from your databases. You can do that utilizing webhooks.

## Main characteristics

- You can set up isolated webhooks for every interaction
- Pick the language you like to make webhooks: PHP, Node.js, Java, JavaScript, C++ and so forth.
- Webhooks returns responses to your bot, that is the reason reactions from webhooks are added to bot reactions
- There are following type of responses you will added in API
  - Text [Random text response]
  - Image
  - Button ['webview', 'postback', 'url', 'phone']
  - Quick-replies ['webview', 'postback', 'url', 'phone']
  - Card
  - Carousel

## Limitations

- Break for call request response is 10 seconds.
- The responses must be given in JSON group.

## Webhook request Object

```js
{
    "userQuery": "contact",
    "lifespan": 3,
    "storyId": "5d4bad4288e232271b9f7ff5",
    "sessionParameters": {
        "defaultRealName": "Not set",
        "defaultName": "User",
        "defaultEmail": "Not set",
        "defaultAvatar": "Not set",
        "defaultId": "Not set",
        "defaultTimezone": "Asia/Kolkata",
        "defaultIp": "122.169.78.133",
        "defaultCity": "Ahmedabad",
        "defaultState": "Not set",
        "defaultRegion": "Gujarat",
        "defaultCountry": "India",
        "defaultReferer": "Not set",
        "defaultLanguage": "Not set",
        "defaultUrl": "http://mylocal.com/test_embed.html",
        "defaultGender": "Not set"
    }
}
```

## Structure for bot responses schema

```js
{
    "webhookId" : "5d9439ce6dc44c3ad1567e52",
    "order" : 1, // order for response
    "responseType" : "webhook",
    "filters" : []
}
```

## Process of Webhook

- For webhook action, user want set webhool type action in bot responses.
- When user send query and bot return responses, that responses has webhook type bot responses then get webhook details using database connection.
- Add following webhook details in messageOption object.
  |Key|Value|
  |---|---|
  |webhookId|webhookId|
  |failed|false|
  |name|webhookData.name|
- Create try catch block.
- If error return during this process then catch block handle the error. With adding following values in messageOption object.
  |Key|Value|
  |---|---|
  |failed|true|
  |error|error.message|
- Then after called [getWebHookResponse()](#getWebHookResponse) function.

### Flow Diagram of webhook
```mermaid
graph TB
  Start --> getResponsesOnUserInput["getResponsesOnUserInput()"]
  getResponsesOnUserInput --> |Get user conversion id and passed in watson with user input as an example| watson["getBotResponse()"]
  watson --> |Based on the watson triggered interaction id find interaction| findInteraction["db.models.interaction.find()"]
  findInteraction --> GetRes["Get response and add context in redis data"]
  GetRes --> |Preparing bot response content| prepareResponses["prepareResponses()"]
  prepareResponses --> |Create loop of bot response| resLoop["Loop of Responses"]
  resLoop --> |Based on the response type prepare response type| switchCase["Switch case"]
  switchCase --> webhook["Webhook"]
  webhook -->|Get webhook data from database| getWebhook["sessionData.dbConn.models.webhooks.findOne()"]
  getWebhook --> |Add widget details in message object| Object
  getWebhook --> webhookResponse["getWebHookResponse()"]
  webhookResponse --> |Add webhook response in messages before new messages added| Object
  webhookResponse --> |Prepare bot responses and concat with old responses of bot| prepareResponses
  webhookResponse --> newResponses
  newResponses --> |Concat with new messages| messages
  messages --> message
  Object --> message["Append Object data in messages"]
  message --> |While response lenght not reached| resLoop
  message --> |Send message using Socket.io| sendMsg["Send response messages using Socket"]
  sendMsg --> Stop
```

## Flow Diagram of getWebHookResponse() function

```mermaid
graph TB
  Start --> getWebHookResponse["resetContextOfUser()"]
  getWebHookResponse --> Return["Return new Promise"]
  Return --> tryStart["Try Block"]
  tryStart -->|Get all details of widget user from redis and stored in variable| sessionDetails["Get all details of widget user from Redis"]
  sessionDetails --> |Check webhook already called| true["reject(custom error)"]
  true --> | You can not use multiple Webhook response in one batch of bot responses| reject["reject(error)"]
  sessionDetails --> |Set true value for Webhook called in widget user info| setWebhookCalled["Redis.hmset()"]
  setWebhookCalled --> prepareDataForRequest["Prepare request Data"]
  prepareDataForRequest --> requestToWebHook["prepareDataForRequest()"]
  requestToWebHook --> response
  requestToWebHook --> |Return error| catch["catch(error)"]
  catch --> log["create log"]
  response --> |Try to JSON parse| response
  response --> |Check web hook response is not undefined and its length is greater then 0| responses{"response.responses.length > 0"}
  responses --> |Check responses type is validate using type is from text, image, buttons, card, quick-replies, carousel, set-attributes, ask-question and break| invalidResponseIndex["update 'invalidResponseIndex'"]
  invalidResponseIndex --> |Reject promise| webhookFound["reject(custom error)"]
  webhookFound --> |You can not use multiple Webhook response in one batch of bot responses| reject
  responses --> |Resolve promise with responses of response data| resolve["resolve(response.responses)"]
  log --> reject
  reject --> Stop
  resolve --> Stop
```

## getWebHookResponse()

- This function return new promise.
- Create try-catch block in this function.
- In this try block get all the session data of widget user from Redis and Check webhook already called or not from widget user redis data.
- If already called then reject the promise with custom message like following.
   > You can not use multiple \"Webhook\" response in one batch of bot responses.
- If not called webhook then Set true value for Webhook called in widget user session data.
- Then after Check widget user has session variables or not, if not then create null object, after that concat object with widget user's default data and Prepare data for form(like [Webhook request Object](#webhook-request-object)), While requesting in web hook that time send user's information in web hook.
- `requestToWebHook()` function called with webhookData and data(like [Webhook request Object](#webhook-request-object)).
- And wait for response of webhook response.
- If this function will return error then catch block handle the error and send error message with Promise reject.
- If response are coming from `requestToWebHook()` function then check response length.
- If response length is not greater then 0 then resolve promise with response data else check responses.
- In response of webhook, Check each and every object's response type of webhook response Array is validate in loop of webhook response Array using type is from `['text', 'image', 'buttons', 'card', 'quick-replies', 'carousel', 'set-attributes', 'ask-question']` or not. If any response found that is not from defined type then hold the index of this response object in `invalidResponseIndex` variable and break the for loop.
- After check `invalidResponseIndex` variable is not null, then Reject promise with custom Error messages of Validation Error like following
  > Validation Error: "response" at position 0 contains a invalid type response in value: "responses.0"

### requestToWebHook()

- This function is used for send request and on the another server using that server details.
- In webhook data all the information available of another server.