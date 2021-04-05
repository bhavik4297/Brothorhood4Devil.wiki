# Facebook Messenger

## Introduction

* Associate Flotivo stories with your Facebook pages to make it simpler for supporters and potential clients to contact you.
* Coordinate your Flotivo-bots with your Facebook pages to expand the volume of day by day talks with your followers and potential clients. Messenger Integration permits you to quickly distribute your bots on your Facebook pages. You needn't bother with a Facebook application to run this coordination.

## What can be done by your Flotivo’s Messenger bot?

* Welcome your guests with a customized welcome message.
* Utilize rich messages, for example, Card or carousel, Quick replies and more.
* Spare your clients from monitoring things for a suitable reaction. The bot consistently answers immediately.

## Available Bot responses for Facebook Messenger

* Improve client involvement in rich messages highlighting normal and natural visit responses.
  * Pictures
    * Visuals add fun and convey life to conversations
  * Card and Carousel
    * The best way to deal with getting customer thought and show off your offer.
  * Buttons
    * Typeless experience rises to a quick route and expanded client commitment.
  * Quick Replies
    * Proposals that ask the customer to make a move.

## Available Actions and bot responses for Facebook Messenger

* Facebook Messenger supports most of the ChatBot’s responses and actions. Check out the list of possible responses are the following.

  | Bot Responses and Actions | Facebook Messenger |
  |-----|-----|
  | Text | True |
  | Image | True |
  | Button | True |
  | Quick replies | True |
  | Card | True |
  | Carousel | True |
  | Set attributes | True |
  | Add to segment | True |
  | Remove from segment | True |
  | Ask Question | True |
  | Go to interaction | True |
  | Webhook | True |
  | Backtracking | True |
  | Reset Context | True |
  | Close chat | False |

## Testing

* Presently you can test your bot in Messenger. The conversation history is always available in the chat history.

## Process for chat

* There are the following process will be execute for the messenger chat conversion.
  * Messenger Webhook called for
    * Messaging Referral
    * Messaging

## Webhook process flow

* When the webhook called then return response that message is received and create request logs in the log file.
* Now We get first array elements from the `entry` array of request body data and stored in the `messageInfo` variable.
* Create a `receiver` variable that will hold the value of receiver's id from the request body.
* Create a `sender` variable that will hold the value of sender's id from the request body.
* Check request body data
  * [Messaging](#Messaging)
    * If messaging has message field in the `entry` array of request body data, It means it is called for the [Messaging](#Messaging) then process for the message
  * [Messaging referral](#Messaging-referral)
    * If messaging has referral field in the `entry` array of request body data, It means it is called for the [Messaging referral](#Messaging-referral) then process for the referral
* Af any error occurring then created error logs in the log file.

## Messaging

* In the `Messaging` process, get page access token form the Redis using `receiver` variable value and stored in the `pageAccessToken` variable.
* After that called the [callMarkAsRead()](facebook-messenger-functions.md#callMarkAsRead()) function with `sender` and `pageAccessToken` parameters.
* Now we will get user session data using the redis session key which will prepared using `receiver` and `sender` variables values and stored in the `sessionData` variable.
* If `sessionData` data not available then Start the typing indicator in messenger using `sendTypingIndication()` function.
  * Create session data using the [userSave()](facebook-messenger-functions.md#userSave()) function and stored in the `createdSessionData`.
  * Check the message value is available in the `messaging` field of the `messageInfo` Object that means `get started` button not available for messenger profile of the pages. So we called [getAndSendResponses()](facebook-messenger-functions.md#getAndSendResponses()) function with message data and created session data and stored response in the `responses` Object. After this [prepareAndSendBotResponses()](facebook-messenger-functions.md#prepareAndSendBotResponses()) function called with parameters like `conversion` of `responses`, `sender`, `pageAccessToken` of the `createdSessionData`.
  * Check the `postback` value is available in the `messaging` field of the `messageInfo` Object that means `get started` button is available for messenger profile of the page. So we called the `welcomeInteraction()` function and stored response in the `responses` Object. After this [prepareAndSendBotResponses()](facebook-messenger-functions.md#prepareAndSendBotResponses()) function called with parameters like `conversion` of `responses`, `sender`, `pageAccessToken` of the `createdSessionData`.
* If `sessionData` data is available.
  * Check the `postback` value is available in the `messaging` field of the `messageInfo` Object that means `get started` button is available for messenger profile of the page. So we called the [getWelcomeResponses()](facebook-messenger-functions.md#getWelcomeResponses()) function and stored response in the `responses` Object. After this [prepareAndSendBotResponses()](facebook-messenger-functions.md#prepareAndSendBotResponses()) function called with parameters like `conversion` of `responses`, `sender`, `pageAccessToken` of the `sessionData`.
  * Check the message value is available in the `messaging` field of the `messageInfo` Object that means user query is comes. So we called [getAndSendResponses()](facebook-messenger-functions.md#getAndSendResponses()) function with message data and session data and stored response in the `responses` Object. After this [prepareAndSendBotResponses()](facebook-messenger-functions.md#prepareAndSendBotResponses()) function called with parameters like `conversion` of `responses`, `sender`, `pageAccessToken` of the `createdSessionData`.
  
## Messaging referral

* In the `Messaging referral` process, direct called the [processForReferralCallback()](facebook-messenger-functions.md#processForReferralCallback()) function with parameters like `sender`, `receiver` and `referral` object of the `messageInfo` object's messaging Array.
