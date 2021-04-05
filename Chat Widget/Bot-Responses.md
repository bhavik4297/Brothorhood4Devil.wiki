# Conversion of widget

## Index

1. [Description](#description)
2. [Type of bot response](#type=of-bot-response)
3. [Bot response process](#bot-response-process)
4. [Text type bot response](#text-type-bot-response)
5. [Image type bot response](#image-type-bot-response)
6. [Button type bot response](#button-type-bot-response)
7. [Quick Reply type bot response](#quick-reply-type-bot-response)
8. [Card or Carousel type bot response](#card-or-carousel-type-bot-response)
9. [Others type of bot response](#others-type-of-bot-response)

## Description

- Bot response is the answer of widget user's query.
- When user send message in widget or click on the button then related story send him/her identifies the query from story's example text. Then it will send related examples response message and display to widget user.

## Types of bot responses

- There are following types of bot responses.
  - Text
  - Image
  - Buttons
  - Quick Replies
  - Card
  - Carousel (card slider)

## Bot response process

- When user enter message on input box in chat widget window.
- This message sent using `sendMsg()` function. and then disabled the text bot for send message.

  - **Client side**
    - sendMsg()
      - This function is called when type message and hit enter button or click on the sent button.
      - This function get session data append in `conversionObject` variable and add current date-time then add input box value and user as a type.
      - After prepare conversionObject passed in socket's `getUserInput` event.
      - Then after disabled user input, because of when one query send by user and bot is working to process on the message, that time user can not send other query.
    - createButtonHtml()
      - This function used for create button html content based on buttons type.
      - There are following type of buttons in bot response button.
        - Post Back
        - Go to interaction
        - Open URL
        - Phone
        - Open Moment
    - buttonClickEventBindForResponse()
      - When this function call, it will bind event for all buttons.
      - It will check bot response type and bind event for based on the bot response type.
    - actionOnTriggerButtonBasedOnType()
      - This function check button type from className and get value from data-value. Then perform action based on button type
      - There are following button type and action of button.
        - Post Back
          - This type of button set value as a value and when it will trigger button title and value both are passed and value sent direct to watson and display title as message of widget user.
        - Go To Interaction
          - This type of button set interaction id as a value and title set for button text.
          - When click on the button title and its value of interaction id, send to the server.
          - And server id send to the watson and display title as message of widget user.
        - Open url
          - This type of button set url as value in button.
          - When click on the url then open url in new tab of browser.
        - Phone
          - This type of button set phone number as value in button.
          - When click on the url it will call on the phone number.
        - Open Moment
          - This type of button set url as a value and height of moment.
          - When trigger this button it will open tab from bottom and open website inside the widget window based on the height of webview content.
          - When this action called then after call `createWebView()` function.
          - createWebView()
            - This function is used for create web-view UI in chat window and bind event of close button of web-view
            - First of all it check web view already created or opened using webViewOpen value. When webViewOpen flag is not true then create web view in widget window of webView, open this and update flag webViewOpen to true.
            - If value of this button has 'watch?v=' content then replace with 'embed/' (For youtube links) else not update. and then this value passed in iframe. And bind close button event.
            - When click on the close button then remove this web view from widget window and update flag webViewOpen to false.
    - appendQuickRepliesButtonUI()
      - This function create html content of quick-reply and append in conversion page of chat widget window.
      - Then after set timeout function for bind event of this button, with calling `buttonClickEventBindForResponse()` function while all message are not display.
    - createCardView()
      - This function return html content of carousel with card view based on type.
      - In this function it will create basic structure of carousel. Then check type of bot response type. if type is carousel then add next and previous buttons and bind event of this buttons else not add next and previous buttons.
      - Then after create loop which get one by one values from elements of bot response.
      - Then check image is not undefined then crate image html content and add html content in carousel html content.
      - After formate text of element's title and description fields by calling `formatText()` function. Also create buttons html and bind event using call `createButtonHtml()` function. Loop break when last element of bot response is processed.
      - Then check type of response is carousel then call `cardItemCheck()` function for bind event of next and previous buttons event.
      - After all this process return prepared html content of carousel.
    - cardItemCheck()
      - This function is bind event for carousel for every carousel using id of this.
      - Bind event of carousel in ser timeout function. which will not bind event for this while delay time is not completed.
      - In this function create one function `checkItem()`. This function used for check active tab is first then hide previous button or last then hide next button else show both button in carousel.
      - This function called every time when carousel slides.
  - **Server side**

    - getUserInput Event of Socket
      - This event is on at server side while user trigger this event then it will get data from callback function.
      - It will get session info from redis using clientId of event data.
      - Then after call `getResponsesOnUserInput()` function with following parameters.
        - session info
        - message value
        - context of old message
        - parameters
      - Then after this call `sendMessage()` function at server side.
    - getResponsesOnUserInput()
      - This function is used for process on user input using Watson and prepare responses based on triggered dialog.
      - In this function get output from watson with context data. This context data store in user sessions using redis.
      - After this check parameters and assign other parameters which was found from user's message.
      - When get bot response from interaction we prepare message data using call `prepareResponses()` function.
      - Then after call `sendMessage()` function with following parameters
        - socketIds
        - session information of user
        - message
        - user's input message
        - parameters
        - interaction of bot responses
    - prepareResponses()
      - This function return prepare formate for massages based on the the conditions.
      - Following is the format of message.
        - delay
          - waiting time for current message
        - type
          - type of response.
        - value
          - if response type is text, quick-replies or buttons then based on response type set value from bot responses.
        - date
          - current date and time
        - elements
          - When bot response type is card or carousel then its data stored in these field.
        - buttons
          - When bot response type is buttons or quick-replies then its buttons array stored in these field.
        - imageUrl
          - When bot response type is image then url of image added in these field.
        - failed
          - When bot response is not executed or else get error from its child process then this value is true.
        - error
          - When failed value is true then response of failed is stored in this key.
      - This function return message array.
    - getAttributeValues()

      - This function will get users session parameters and replace with the selected string values.
      - This function return new promise.
      - This function called with the following two parameters.

        | Type   | Parameter | Description                        |
        | ------ | --------- | ---------------------------------- |
        | String | value     | string value of bot response       |
        | String | sessionId | Widget user's session key of redis |

      - First of all we define null variable with the `userSessionRedisData` as a name.
      - Check the string value parameter has `[[` character set then get all the attributes from the `value` parameter and assign to the `attributes` instance.
      - After this get the `sessionData` , `defaultData` and `integration` form the user's session information of the Redis using `sessionId` parameters.
      - Now, combine `sessionData` and `defaultData` Objects values of session information and assign to the `sessionAttributes` instance. Then check the `attributes` array item and compare with `sessionAttributes` keys and replace from the the `value` attributes with selected keys value of `sessionAttributes`.
      - If the string of `value` parameter has not `[[` character set then get the integration type from the user session of Redis using `sessionId` parameters.
      - Now check the `integration` value of session data, If its value is `Facebook messenger` then called the `updateTextFormationForFacebook()` function with value and returned responses assigned to value.
      - Now called resolve function with `value` parameter.

    - updateTextFormationForFacebook()
      - This function will update the text formation elements for the facebook messenger.
      - This function called with the `value` parameter.
      - It will return new promise function with resolve parameter.
      - In this function we update the formation rules for the `value` using `regex` and `replace()` functions then assign to `updatedText` instance.
      - There are the following changes done for the formation rules.
        - For Bold
          Use `*context*` instead of `**context**`
        - For italic
          Use `_context_` instead of `__context__`
        - Removed formation
          - Underline
          - Inline-image
          - Inline-link
          - Bullets List
          - Auto phone number identification
          - Auto email identification
      - After this resolve function called with the `updatedText` instance.
    - sendMessage()
      - This function used for send bot-responses/user-message to client's active tabs.
      - There are following parameter are used to call this function.
        - socketIds
        - widgetUserInfo
        - message [Optional]
        - options [Optional]
      - In this function check options is not undefined, if undefined then assign the following like object.
        ```js
        options = {
          userInput: "",
          parameters: null,
          interaction: null,
          isFallbackMsg: null,
        };
        ```
      - Then create one object named `response` with `conversion` as a key and `message` as a value. Also create null array for `returnMessages` variable.
      - Then get conversion from Redis data using widget user's session key.
      - Check default url of session data and default url of parameters are same then delete default url from parameters.
      - After check first value of message array is not a user, then create clone of message for insert record of this responses in chat history collection. This history data has following field to add.
        - \_id [Message id]
        - sessionId [widget user id]
        - story [story id]
        - interaction [interaction id of current response]
        - userQuery [user query/message]
        - response [bot response messages]
        - parameters [collected attributes]
        - unmatched [bot response is fallback then its value is true else false]
        - score [score of watson]
        - integration [integration type of this story]
        - isInCompleted [By default false, when ask question start then it will true]
      - Then check options has lifespan or not, if lifespan has then add in history record.
      - Then check parameters length, if greater then 0 then add in history data.
      - After called `addConversion()` function with chat history object which is prepare above type and company id.
      - This function add conversion in chat history data using company database connection.
      - Above process is working in sync so that next process start.
      - After this we add messageId in every message in loop. Also push in widget user conversation of redis based on the user type.
      - If widget user then add message, after checking type is from the following type or not.
        - text
        - image
        - card
        - button
        - quick-replies
        - carousel
        - close-chat
        - user
      - If test window user then add all the responses.
      - After loop execution complete then check user type, if widget user then add conversion in `response` else add parameters as a bot response in conversion.
      - If first value of message array is user type then check message resources.
      - Message resources has button then replace user message value with button title.
      - Before this check condition add message id in first message.
      - After whole process add messages in widget user's redis data.
      - In last, get socket id one by one using loop and event emit for getMessage of client side which socket id is connected with server. This event send response of last query at client side.

## Text type bot response

- Server side

  - When user set text as response in interaction of story.
  - Then widget user trigger interaction using user's input or click on the button. For this add text as case in switch case of `prepareResponses()` function at server side.
  - This condition prepare text type bot response and get one random message from response's value fileds of bot response collection.

- Client side
  - At client side add image as case in switch case of `processOnMessages()` function at client side.
  - This function create html content for text type of bot response.
  - While prepare this html content, the value of message passed in `formateText()` function for format value.

## Image type bot response

- Server side

  - When user set image as response in interaction of story.
  - Then widget user trigger interaction using user's input or click on the button. For this add image as case in switch case of `prepareResponses()` function at server side.
  - This condition prepare image type bot response and add response's imageUrl field of bot response in imageUrl field of bot response.

- Client side
  - At client side add image as case in switch case of `processOnMessages()` function at client side.
  - This function create html content for image type of bot response.
  - While prepare this html content, the imageUrl of message add in src of img tag.

## Button type bot response

- Server side

  - When user set button as response in interaction of story then after widget user trigger interaction using user's input or click on the button. For this add button as case in switch case of `prepareResponses()` function at server side.
  - This condition prepare buttons type bot response and add response's buttons field of bot_response collection in buttons field of bot response.

- Client side
  - At client side add button as case in switch case of `processOnMessages()` function at client side.
  - This function create html content for title of button then call `createButtonHtml()` function. After this call `buttonClickEventBindForResponse()` function for bind event.

## Quick Reply type bot response

- Server side

  - When user set quick-replies as response in interaction of story then after widget user trigger interaction using user's input or click on the button. For this add quick-replies as case in switch case of `prepareResponses()` function at server side.
  - This condition prepare quick-replies type bot response and add response's buttons field of bot_response collection in buttons field of bot response.

- Client side
  - At client side add quick-replies as case in switch case of `processOnMessages()` function at client side.
  - This function create html content for title of quick-replies then check this response is last message if true then call `appendQuickRepliesButtonUI()` function for create html content. Also `quickReplyEnable` variable set as true. By default this variable value is false.
  - When user sent message or click on the message that time this variable is true then remove buttons of quick-reply. And then after send message at server.

## Card and Carousel type bot response

- Server side

  - When user set card and carousel as response in interaction of story then after widget user trigger interaction using user's input or click on the button. For this add card and carousel as case in switch case of `prepareResponses()` function at server side.
  - This condition prepare card or carousel type bot response and add response's elements field of bot_response collection in elements field of bot response also add one unique id for every carousel and card.

- Client side
  - At client side add card and carousel as case in switch case of `processOnMessages()` function at client side.
  - This function prepare structure for cards and call `createCardView()` function. This function return html of carousel based on type.
  - Then append html in conversion view after message delay time is completed.

## Others type of bot response

- There are the following bot responses also available.
  - [Ask question](./Bot-Responses/Ask-Question.md)
  - [Backtracking](./Bot-Responses/Backtracking-Action.md)
  - [Even financial form](./Bot-Responses/Even-financial-form.md)
  - [Go to interaction](./Bot-Responses/Go-To-Action.md)
  - [Reset context](./Bot-Responses/reset-context.md)
  - [Set attribute](./Bot-Responses/Set-Attributes.md)
  - [Webhook](./Bot-Responses/webhook.md)
  - [Jump to story](./Bot-Responses/jump-to-story.md)
