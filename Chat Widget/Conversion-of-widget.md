# Conversion of widget

## Index

1. [Description](#description)
2. [How to set Widget Configuration in UI?](#how-to-set-widget-configuration-in-ui?)
   - [setConfiguration()](<#setConfiguration()>)
3. [How widget user session start?](how-widget-user-session-start?)
4. [How conversion flow work?](#how-conversion-flow-work?)
5. [Bot Response](#bot-response)
   - [Type of bot response](#type=of-bot-response)

## Description

- In this documentation we understand about bot response and how get visitor solution of query from widget. How visitor session start? etc.
- Following was the flow diagram for widget setup, event bind, start session and start conversion for widget user and test window user.

  **Flow Diagram of iframe page render**

  ```mermaid
  graph TB
      Start --> visitorPage["Web page which installed widget"]
      visitorPage -- Webpage make event listener for get message --> webEventListener["Event Listener"]
      webEventListener --> End
      webEventListener -- Event listener check data and take decision --> decision{"Check data"}
      decision --> |When iframe page rendered| iframeLoaded["Iframe Loaded"]
      iframeLoaded --> |Create iframe instance and send message to iframe| iframeObj["Send Message to iframe"]
      decision --> |When click on the powerLink| powerLink["Open url in new tab"]

      StartIframe["Start"] --> iframe["Iframe page"]
      iframe --> postMessage["postMessage sent to parent window"]
      postMessage --> decision
      postMessage --> eventListener["Create event listener"]
      eventListener -- Received message from web page of client--> checkData{"check Message in iframe"}
      checkData --> |If debug true then Add log in console of browser| debug["Print Logs"]
      checkData --> |Check Authentication| auth["Authentication check"]
      checkData --> |If request for widget preview| preview["Preview of widget"]
      eventListener -- Bind event for powerLink --> powerLinkEvent["Bind event of PowerLink"]
      powerLinkEvent -- click on the powerLink then postMessage to parent window --> decision
      auth -- After bind event for button --> chatActionButton["call chatActionButton()"]
      preview -- Find widget info  --> getWidgetPreviewInformation["call getWidgetPreviewInformation()"]
      getWidgetPreviewInformation -- Called Ajax and find widget information --> ajaxCalled["Ajax called"]
      auth -- Called function with configuration data and store in variable --> setConfig["call setConfiguration()"]
      ajaxCalled -- Get configuration and set configuration using called setConfiguration function --> setConfig
      ajaxCalled -- Take Decision Based on screen --> checkScreen{"Check Display Screen"}
      checkScreen --> |Welcome Screen| welcomeScreen["Welcome Screen"]
      checkScreen --> |Conversion Screen| conversionScreen["Conversion Screen"]
      checkScreen --> |Button Screen| buttonView["Button View"]

      chatActionButton -- When click on the button --> clickBtn["Click on button"]
      clickBtn --> |check client Session| sessionCheck{"Check Session"}
      sessionCheck --> |True| checkSocket{"Socket Connect"}
      checkSocket --> |True| validateSession["call validateSession()"]
      sessionCheck --> |False| checkSessionData{"Again Check Session"}
      checkSessionData --> |Check Web page has session Data| validateSession
      checkSessionData --> |Check Web page has no session data| responseAction["call responseAction()"]
  ```

  Above diagram described in next points.

## How to set Widget Configuration in UI?

- When embedded code is implement in web page and load widget.
- Widget embedded code append iframe and send postMessage using iframe object.
- In postMessage, there are following data.
  - Debug
    - If embedded code used for testing that time debug true field added in embedded code. It will print all the message in console of browser.
  - test
    - When user type is test user then display widget based on the story and session data.
  - authentication
    - This Object has all the configuration of chat widget which come from redis while token is valid.
- Then after iframe page's event listener check configuration data and passed in `setConfiguration()` function. Before call this function check user is using test window, If true then don't call `setConfiguration()` function and direct bind event for action button.

  #### setConfiguration()

  - Set configuration has following part of check conditions.

    - Button type

      - There are two type of buttons in widget configuratuion.
        - Square button
        - Circle button
      - First of all check button type, if square button then show only square button and hide circle button and add title between of button tag for square button.
      - If button is circle then hide square button and show circle button.

    - Add global values :

      - Add value of bot name, description, bot-status from configuration.

    - Check theme

      - There are two type of theme in widget configuration
        - Dark
        - Light
      - If user set theme dark and then conversion screen background color is dark and welcome screen's body part background color set dark. Same things done for light theme.

    - Check Theme color

      - User can set any color from color platter for set background colour for widget button, user says message, top-bar of conversion screen and cover-image-div of welcome screen.
      - Every screen text color based on the theme color automatically selected and set in UI.

    - Check avatar enabled

      - IF bot avatar is enabled then show avatar of bot in welcome screen and with every message of bot response in conversion screen else remove image from welcome screen and image not added in every message.

    - Check Cover Image enabled

      - IF bot cover image is enabled then show cover image of bot in welcome screen else remove cover image from welcome screen.

    - Check white label

      - Check White label is enabled then show powered by link else remove powered by link.

    - Check quick tiles
      - Check quick tiles length is above of 0 then prepare the tiles html content based on the length. after this append in the welcome screen of widget window.

## How widget user session start?

- First of check user type if user is test window user then story page show if session not started.
- When click on the start conversion or chat widget button when welcome screen disabled that time first we create session using ajax and store basic details of visitor.
- Basic details store using following flow.
  - When click on the button of start conversion or chat widget button when welcome screen is disabled then check session data available or not.
  - if available and socket connected then called `validateSession()` function.
  - else check web page has session data. if true then called `validateSession()` function else called `responseAction()` function with widget information.
    - **validateSession()**
      - Called Ajax using session data and check server side widget user is valid or not.
      - If valid then call `responseAction()` function with session data else call `responseAction()` function with widget information and remove old session.
      - Before all this stuff, check user type using session data and check current request widget type if both are match then check session data else check widget user session data is available and current user type is test window user then destroy session data oe else check session data.
    - **responseAction()**
      - This function get session data, if session available then based on condition call `startConversion()` function.
        - If session not available then check welcome screen enabled or not using configuration, if true then display welcome screen and also bind click event for start conversion button and quick tiles else direct call `startConversation()` function.
          - On click of start conversion button or quick tiles call `startConversation()` function.
        - If session not available then check `openFlotivoChatWindow` filed of `triggerEvent` is true then direct call `startConversation()` function. This field is trun when the use click on the button that called the rest api event.
        - If session not available then check `autoStartConversation` filed of `triggerEvent` is true then direct call `startConversation()` function. When the admin turn on the auto start conversation for the widget then start the conversion.
    - **startConversation()**
      - This function is use for start conversion with bot based on condition.
      - If session available then direct connect socket with session
      - Else it will do following things.
        - Create session data from widget data.
        - Call `getBrowserInfo()` function for get client browser name and add in session data.
        - Add defaultUrl from widget data url in session data.
        - Add story name for session data after check user type.
        - Add integration type based on the user type.
        - Called Ajax which store basic details in database and redis.
        - After success response of ajax add session data in localStorage also in javascript variable, connect socket with session and set socketConnected variable true.
- Above all process completed started conversion for new or old widget user and display widget window based on session data.
- Then widget Open parameter true and Bind close button event of widget window.

## How conversion flow work?

- When start conversion then called `connect()` function.
- This function is connect with socket and add server side socket id in redis data.
- after connection called following functions.

  - **loadConfiguration()**

    - This function is set configuration for bot response and add in web page variable.
    - It will check avatar is enabled and avatar value is found in configuration of widget then create html content.

  - **getMessage()**

    - This function is user for get bot response from server.
    - In function, socket's `on()` function called for `getMessage` event.
    - After in callback of socket's `on()` function check conversion.
    - if not undefined then check data is for history then call `processOnMessages()` function with conversion data and true value. Else direct call `processOnMessages()` function with conversion data.
    - IF user is test window user then called `processOnMessagesForTestWindow()` function instead of `processOnMessages()` function.

  - **processOnMessages()**

    - This function check bot response type.
    - For all html content we call `formatText()` function for title and value. And for conversion time and day/date we call `checkDate()` function.
    - If chat response type is user then create html content for user says.
    - Else check following type using conditions.
      - Text
        - If text type of bot response then create html content and add in object. If history data then push in array.
      - image
        - If image type of bot response then create html and add in object.If history data then push in array.
      - Button
        - If button type of bot response then create html content of title, create button html bind event for with timeout and add in object.If history data then push in array.
      - Quick-Reply
        - If quick-replies type of bot response then create html content of title and check condition.
        - It is last message then add quick-replies html, bind event for buttons and add in object.If history data then push in array.
      - card
        - If card type of bot response then create html content with image, title, description and buttons, after add in object.
        - If history data then push in array.
        - Bind event for buttons of card with timeout while it was not append in conversion.
      - carousel
        - If cards type of bot response then create html content with image, title, description and buttons, after add in object.
        - If history data then push in array.
        - Bind event for buttons of card and carousel next/previous buttons with timeout while it was not append in conversion.

  - **formatText()**

    - This function is used for format text.
    - There are the following text format available.

      | Syntax                                                                                | Description                                               |
      | ------------------------------------------------------------------------------------- | --------------------------------------------------------- |
      | [\*\*Content\*\*]                                                                     | for Bold text                                             |
      | [\_\_Content\_\_]                                                                     | for italic text                                           |
      | [\_Content\_]                                                                         | for underlined text                                       |
      | [\~Content\~]                                                                         | for add strike line on text                               |
      | [\!\[alt-text\]\(\<URL_of_image\> \=\<height\>x\<width\> \"\<title\>\[optional\]\"\)] | For inline image                                          |
      | [\[alt-text\]\(<URL>\)]                                                               | For inline link                                           |
      | [\# - \#\#\#\#\#\#]                                                                   | For headings                                              |
      | [\* item-1]                                                                           | For list                                                  |
      | [<1-9> item-1]                                                                        | For number type list                                      |
      | [\> context]                                                                          | For add inline quote                                      |
      | [\`context\`]                                                                         | For add code type block                                   |
      | [\\n]                                                                                 | For new line                                              |
      | [link]                                                                                | For which text has ["http://", "https://","fts://","www"] |
      | [mailto]                                                                              | For which text has "abc@xyz.com" like content             |

* **checkDate()**

  - This function is used for get day from date using moment calender function.

* **getUser()**

  - This function is again validate session and based on session return response of client session conversion data.
  - If new user then it will send welcome message if welcome message is on and add socket id in session data.
  - If old user then send all the conversion and add socket id in session data.

* **sendMessage()**

  - This function is used for send messages from server to client using ids of socket's connected ids.
  - Also this function add conversion messages in chat history and redis conversion data.

* **sessionDestroy()**

  - This function trigger event of server after session time is completed.
  - Server will check user data and it will trigger event of client using its connected socket ids.
  - In this function, first of all check session data is widget user's session data then it allow to `sessionTimeout` event emit, otherwise don't allow to emit event.
  - This function check timeoutForceFully is true then set sessionTimeout of sessionData is 1000ms and trigger `sessionTimeout` event.

* **sessionDestroyOfClient()**

  - In this function on socket event for `sessionDataDestroy`.
  - This event emitted by server.
  - When `sessionTimeout` event emitted, In server side it will remove session data from redis and updated value of active is false in widget_user collection of central database. After this process, emit `sessionDestroyOfClient` event using user's socket-ids which are connected.
  - This event get session data from client side and stored in `sessionData` instance.
  - Then assign value of customFunction's variable like wise the following.
    - `socketConnected` is false
    - `sessionId` is null
    - `disabledUserInput` is true
  - Also Remove sessionId from the local storage of window.
  - Then check user type from session data.
  - If widget user then.
    - Check widget user has campaign data or not
      - If found then check chat-window is open.
        - If true Hide message input block and show start-again-conversion button and reset all the default flags of `chat-conversation.js` file. Also bind event for start-again-conversion button. On click of this button called the `changeStoryWidget()` function.
        - Else called `changeStoryWidget()` function.
      - Else check chat-window is open then hide message input block and show start-again-conversion button. Also bind event for start-again-conversion button. On click of this button create new session and start new conversion.
  - If test window user then empty conversion screen.
  - Add following key and value in `widgetInfo` of customFunction class.

    |Key|Value|
    |story|story id of data|
    |workspace|workspace of data|

  - Check `updateStoryWithInteraction` of customFunction class is true then assign value false and remove screen of reset-context from test window.
  - And `startConversion` function called with new widgetInfo data and story-name of data.

* **changeStoryWidget()**

  - This function called AJAX for the ["api/chat-conversion/campaign-token-check"](campaign-token-check.md) path that validate the campaign token.
  - AJAX called with the following data as a body.

    | Name        | Type   | Description                                            |
    | ----------- | ------ | ------------------------------------------------------ |
    | campaign    | string | Campaign token for find and validate token             |
    | config      | string | Campaign configuration                                 |
    | sessionData | string | Session data of the old user if found else null string |

* After success of AJAX response, update the `widgetInfo` Object of customFunction. Then `resetWidget()` function called of customFunction.
* Called the `setConfiguration()` function the Update configuration of widget UI.
* Now check widget has warning or not. If found then called the `warningPagesAndActionButtonEvent()` function else called the `chatActionButton()` function.
* After this check chat window is open or not. If open then called `responseAction()` function with `widgetInfo` object of `customFunction`.

## Bot Response

- Bot response is the answer of widget user's query.
- When user send message in widget or click on the button then related story send him/her identifies the query from story's example text. Then it will send related examples response message and display to widget user.

  ### Types of bot responses

  - There are following types of bot responses.
    - Text
    - Image
    - Buttons
    - Quick Replies
    - Card
    - Carousel (card slider)
