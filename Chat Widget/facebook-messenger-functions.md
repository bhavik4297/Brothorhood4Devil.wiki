# Facebook messenger functions

* This file has the number of function that will processed for the facebook messenger user's actions and query.
* There are the following functions are available in this files.

  * [userSave()](#userSave)
  * [getProfileDetails()](#getProfileDetails)
  * [getWelcomeResponses()](#getWelcomeResponses)
  * [processForReferralCallback()](#processForReferralCallback)
  * [getAndSendResponses()](#getAndSendResponses)
  * [prepareAndSendBotResponses()](#prepareAndSendBotResponses)
  * [sendMessageAfterDelay()](#sendMessageAfterDelay)
  * [callMarkAsRead()](#callMarkAsRead)
  * [sendTypingIndication()](#sendTypingIndication)
  * [sendMessage()](#sendMessage)
  * [__callMessengerAPI()](#__callMessengerAPI)
  * [__prepareButtonResponse()](#__prepareButtonResponse)
  * [__prepareButtonsTemplates()](#__prepareButtonsTemplates)
  * [__prepareImageResponse()](#__prepareImageResponse)
  * [__prepareQuickReplyResponse()](#__prepareQuickReplyResponse)
  * [__prepareCardsResponse()](#__prepareCardsResponse)

## userSave()

* This function return new promise. This function called with the following parameters
  |Parameter|Description|
  |-----|-----|
  |pageId|Receiver id of webhook body data|
  |userId|Sender id of webhook body data|
* First of all get the page details form the Redis using the pageId and stored in the `pageDetails` Object.
* Check `pageDetails` Object values.
  * If value are not null then called [getProfileDetails()](#getProfileDetails) function and returned response stored in the `userInformation` Object.
    * After this prepare the object of the user information for create record of `widgetUser` collection of central database.
    * Returned created record data stored in the `facebookChatUserData` Object and prepared `data` object with all the information for the session data. Stored the `data` Object in the `Redis` using the session key which is created from the `pageId` and `userId`.
    * Finally, Resolve the promise with `data` object.
 * If value are null then Reject the promise with `User could not be created` as errro message.
* If any error occurring during above the process then reject the promise with error data.

## getProfileDetails()

* This function return new promise.
* In this function, Called the facebook graph API for get person basic information using person id and page access token.
* Promise resolve with response of the graph API.
* If any error occurring from the graph API then reject the promise with error.

## getWelcomeResponses()

* This function return new promise.
* Create company database connection and get welcome interaction's bot responses from the bot_responses collection using session data. Bot responses stored in the `botResponses` variable.
* If `botResponse` variable value is not null then prepared responses and stored in the chat history collection. Resolve the promise with the prepared bot responses.
* If `botResponse` variable value is null then resolve the promise with null conversion in the object.
* During above process any error occurring then reject the promise with error data.

## processForReferralCallback()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |userId|Sender Id of webhook request body data|
  |pageId|Receiver Id of webhook request body data|
  |referral|referral data of webhook request body data|
* First of all check the `referral` has `source` key with `ADS` value and `ad_id` key has not null string then called the [userSave()](#userSave) function with `pageId`, `userId` and Object with `utmSource` as a key and `ad_id` of `referral` parameter as a value. Returned session data stored in the `sessionData` variable.
* Then after add fbNewUser key with true as a value in the `sessionData` Object and called `SocketIO.welcomeInteraction()` function in async. Finally resolve the promise without any parameter.
* During above process any error occurring then reject the promise with error data.

## getAndSendResponses()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |messageData|Message of webhook request body data|
  |sessionData|User session data|
* Prepare the `options` object using the `widgetUser` key with `sessionData` as a value and parameters as a null object.
* Check `messageData` Object fileds.
  * If `postback` value of `messageData` is not null then update the options with the following change.
    * Create `button` Object from the `messageData.postback.payload` and `userInput` key added in the `options` with `button.value` as a value.
    * Add `messageResources` of buttons in the `options.widgetUser`.
    * Check `button` object has actions then add in the `messagesResources`.
  * If `quick_reply` value of `messageData.message` is not null then update the options with the following change.
    * Create `button` Object from the `messageData.message.quick_reply.payload` and `userInput` key added in the `options` with `button.value` as a value.
    * Add `messageResources` of buttons in the `options.widgetUser`.
  * If `text` value of `messageData.message` is not null then update the options using the add the `userInput` as key and `messageData.message.text` as a value.
* After this called the `getResponsesOnUserInput()` function of `controller.chat.conversion.js` file with `options` as a parameter.
* Resolve the promise the with responses.
* During above process any error occurring then reject the promise with error data.

## prepareAndSendBotResponses()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |messageData|Messages array|
  |receiver|Receiver Id of webhook request body data|
  |accessToken|Page access token|
* First of all check the `messageData` array length. If length is greater then 0, So we will process on the `messageData`.
  * Create `messages` variable with null array.
  * Create loop of the `messageData` Array and check `type` of message. if message's type is 'text' or 'button' or 'quick-replies' or 'image' or 'card' or 'carousel' then pushed message in `messages` Array.
  * Now create a loop of `messages` Array and send one by one message using [sendMessageAfterDelay()](#sendMessageAfterDelay) function after complete its timeout.
* Finally resolve the promise with null value.
* During above process any error occurring then reject the promise with error data.

## sendMessageAfterDelay()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |message|Current sending message data|
  |receiver|Receiver Id of webhook request body data|
  |accessToken|Page access token|
  |lastMessage|Current message is last message or not|
  |delay|Current message delay|
* First of all create timeout variable and assign `setTimeout()` function.
* Create try-catch block in the `setTimeout()` function. In try block, Called the [sendMessage()](#sendMessage) function. If the `lastMessage` flag is true then called [sendTypingIndication()](#sendTypingIndication) function for start the typing indicator in messenger then called `clearTimeout()` function for the `timeout` variable and resolve the promise.
* During above process any error occurring then called `clearTimeout()` function for the `timeout` variable and reject the promise with error data.

## callMarkAsRead()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |receiver|Receiver Id of webhook request body data|
  |accessToken|Page access token|
* Prepare the `message` Object with `sender_action` as a `mark_seen`.
* Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
* Resolve the promise with the `response` object.
* During above process any error occurring then reject the promise with error data.

## sendTypingIndication()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |indication|Typing indication|
  |receiver|Receiver Id of webhook request body data|
  |accessToken|Page access token|
* Prepare the `message` Object with `sender_action` based on the `indication` variable. If `indication` is 'on' then `sender_action` is `typing_on` else `typing_off`.
* Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
* Resolve the promise with the `response` object.
* During above process any error occurring then reject the promise with error data.

## sendMessage()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |responseType|Current sending message type|
  |responseObj|Current sending message|
  |accessToken|Page access token|
  |receiver|Receiver Id of webhook request body data|
* First of all, create `response` variable as null value and create `message` object with default values.
* After update the `message` object based on the `responseType` value. For this create switch case block with the following cases.
  * text
    * If curren message type is `text` then update `message` object with adding values in the `text` field in the `message` key of `message` Object.
    * Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
    * Then after break the switch case.
  * button
    * If curren message type is `button` then update `message` object with adding `attachment` key and value as response of the [__prepareButtonResponse()](#__prepareButtonResponse) function.
    * Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
    * Then after break the switch case.
  * image
    * If curren message type is `image` then update `message` object with adding `attachment` key and value as response of the [__prepareImageResponse()](#__prepareImageResponse) function.
    * Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
    * Then after break the switch case.
  * quick-replies
    * If curren message type is `button` then update `message` object with adding `quick_replies` key and value as response of the [__prepareQuickReplyResponse()](#__prepareQuickReplyResponse) function. Also add the `text` as a key and `title` of  current message as a value.
    * Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
    * Then after break the switch case.
  * card
    * If curren message type is `button` then update `message` object with adding `attachment` key and value as response of the [__prepareCardsResponse()](#__prepareCardsResponse) function.
    * Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
    * Then after break the switch case.
  * carousel
    * If curren message type is `button` then update `message` object with adding `attachment` key and value as response of the [__prepareCardsResponse()](#__prepareCardsResponse) function.
    * Called the [__callMessengerAPI()](#__callMessengerAPI) function that send messages to receiver and response of the function stored in the `response` object.
    * Then after break the switch case.
* Resolve the promise with the `response` object.
* During above process any error occurring then reject the promise with error data.


## __callMessengerAPI()

* This function return new promise. This function called with the following parameters.
  |Parameter|Description|
  |-----|-----|
  |message|Current sending message|
  |accessToken|Page access token|
* First of all, called the graph API for the `/me/messages` path using `POST` method and `message` parameter as a `json`.
* Promise resolve with response of the graph API.
* If any error occurring from the graph API then reject the promise with error.

## __prepareButtonResponse()

* This function return new promise. This function called with `responseObj` as a parameter.
* Create try catch block and prepare the `response` object based the `responsesObj` data.
* For add `buttons` content in the `response` Object then called [__prepareButtonsTemplates()](#__prepareButtonsTemplates) function.
* Resolve the promise with the `response` object.
* During above process any error occurring then reject the promise with error data.

## __prepareButtonsTemplates()

* This function return new promise. This function called with `buttons` as a parameter.
* Set `count` variable to execute loop, As messenger allows to set max 3 buttons we need check length of button and if it more than 3 then we need to set max 3.
* Create loop from 0 to `count` value. prepared `button` Object with `title` as a key and current button's title as a value.
* Check button type and based on it prepare buttons response related to messenger.
* Update the `button` object based on the type. After pushed `button` object in the `buttonsObj` array.
* Resolve the promise with the `buttonsObj` array.
* During above process any error occurring then reject the promise with error data.

## __prepareImageResponse()

* This function return new promise. This function called with `responseObj` as a parameter.
* Create try catch block and prepare the `response` object based the `responsesObj` data.
* Resolve the promise with the `response` object.
* During above process any error occurring then reject the promise with error data.

## __prepareQuickReplyResponse()

* This function return new promise. This function called with `responseObj` as a parameter.
* Set `count` variable to execute loop, As messenger allows to set max 13 quick-reply buttons we need check length of button and if it more than 13 then we need to set max 13.
* Create loop from 0 to `count` value and prepare the quick-reply message related to the messenger.
* Resolve the promise with the `response` object.
* During above process any error occurring then reject the promise with error data.

## __prepareCardsResponse()

* This function return new promise. This function called with `responseObj` as a parameter.
* Create `count` variable to execute loop, as messenger allows to set max 10 elements we need check length of elements and if it more than 10 then we need to set max 10.
* Create `elements` variable with null array.
* Create loop from 0 to `count` value and prepare the `elementObject` object.
  * Create `card` variable with the current element value of the `responseObj.elements`.
  * Check the length of `card` object's `title`. If grater then 80 characters then substring from the 0 to 80 character otherwise no change and added as `title` in the `elementObject`.
  * Check the length of `card` object's `subtitle`. If grater then 80 characters then substring from the 0 to 80 character otherwise no change and added as `subtitle` in the `elementObject`.
  * Check the image value, If found then added in the `image_url`.
  * Check buttons length, If not null array then add `buttons` as key and responses of the [__prepareButtonsTemplates()](#__prepareButtonsTemplates) function as a value in the `elementObject` Object.
  * After push `elementObject` in the `elements` array.
* Prepare the object for the `response` variable and resolve the promise with the `response` object.
* During above process any error occurring then reject the promise with error data.
