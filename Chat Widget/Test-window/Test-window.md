# Conversion of widget

## Index

1. [Description](#description)
2. [Flow diagram of test window work](#Flow-diagram-of-test-window-work)
3. [Update custom function file](#update-custom-function-file)
4. [Update chat conversions function file](#update-chat-conversions-function-file)

## Description

- This window only used for testing story by login user in this web application.
- This window react like original bot widget. It gives all responses which is executed with appropriate response messages.

## Flow diagram of test window work

```mermaid
graph TB
    Start -->|User login| login[UserLogin] 
    login -->|get token from localstorage and passed in embedded code| embed["Embedded code"]
    embed -->|Add wrapper file js in web application| wrapper[wrapper file added and load script]
    wrapper -->|Called load chat|loadChat["Called loadChat() function"]
    loadChat -->|Check jquery if not available then add then called init function| init["Called init() function"]
    init --> checkUser{"User type"}
    checkUser -->|if widget user then called validateToken function| validateToken["Called validateToken() function"]
    checkUser -->|if test window user then called validateTestToken function| validateTestToken["Called validateTestToken() function"]
    validateToken -->|check response of validate token| checkResponse{"check response"}
    validateTestToken -->|check response of validate token| checkResponse
    checkResponse -->|false| log["Console log: 'Token is not valid'"]
    checkResponse -->|true| renderUI["Called renderUI() function"]
    renderUI -->|Add iframe based on the conditions| renderChatWindowModel["Called renderChatWindowModel() function"]
    renderChatWindowModel -->|Check user type| iframeCheckUser{"Check user type"}
    iframeCheckUser -->|If widget user| iframe["Called iframeCreate() function"]
    iframeCheckUser -->|If test window user| iframe["Called iframeCreate() function"]
    iframe -->|if test window user| testUser["If test window user"]
    testUser -->|Append show json div| showJSON["Append showJSON div"]
    showJSON -->|Bind close popup event of show json| close[Close event of show json popup]
    close -->|Add function in Object class| jsonUpdateFunctionInitialize["Called jsonUpdateFunctionInitialize() function"]
    jsonUpdateFunctionInitialize -->|This function add updateJSON function for update json key and value| Object.updateJSON["Object.updateJSON()"]
    jsonUpdateFunctionInitialize -->|Append script file| initializeTriggerEvent["Called initializeTriggerEventI() function"]
    initializeTriggerEvent --> |Bind event listener for iframe message response| evenListenerCreate["Called evenListenerCreate() function"]
    iframe -->|If widget user|evenListenerCreate
    renderUI -->|Append css| loadCSS["Called loadCSS() function"]
    renderUI -->|Add div for widget| prepareUIWrapper["Called prepareUIWrapper() function"]
```

  - Above diagram we can see the flow of test window iframe append in our application.
  - When user logged in the web application then embedded code is run. It will append wrapper file and called the function of `loadScrip()` function.
  - This function check jquery is available or not. If not available then append jquery and called `init()` function else direct called `init()` function.
  - The flow wise function calling and its description are as the following.

  - **init()**
    - This function check config of parameter has token and its value is not undefined or null then create log "Widget token not found".
    - If token is available then check config has a key of `test` then called `validateTestToken()` function else `validateToken()` function with config variable.

  - **validateTestToken()**
    - This function called ajax and check token.
    - Before of ajax send, it will add token as `Authorization` in header of request.
    - This ajax return error or success. If error then create log "Token is not valid".
    - Else check response type is success and token is valid then create lof of "Token is valid". Assign `response.data` to `authenticate` object and add location details in `authenticate` Object. Then called `renderUI()` function.
    - If response type is not success or token is not valid then create log "Token is not valid" with message if available.

  - **renderUI()**
    - This function called three function one after another. The list of function are the following.
      - loadCSS()
      - prepareUIWrapper()
      - renderChatWindowModel()

  - **loadCSS()**
    - This function append style tag in head for apply styles to widget dom.

  - **prepareUIWrapper()**
    - This function append div tag in last of body tag.
    - This div hold the iframe and based on the event react this div.

  - **renderChatWindowModel()**
    - This function create iframe model and append in dom also create one event listener that listen event of iframe and react on the event.
    - This will check user type, if widget user then create iframe for widget user and create listener.
    - If user is test window user then create iframe with test window ui render in iframe. After this create one div for show json of user message.
    - For this show json div, Bind close event.
    - Also called `jsonUpdateFunctionInitialize()` function for Object and `initializeTriggerEvent()` function for add other event which is ony use for test window user.
    - Iframe create using `iframeCreate()` function.

  - **jsonUpdateFunctionInitialize()**
    - This function create `updateJSON()` function in Object class.
    - It will update key and value based on the type of value for show json object.

  - **initializeTriggerEvent()**
    - This function add script of API. Which used for trigger event like reset context or select story in test window.

      - **testStory()**
        - It will send the following data in iframe.
          - testStoryTrigger(true)
          - debug [get from config of _AppChat]
          - authenticate [Details of collected, till this process]
          - storyData [Selected story details for test]
            - storyName
            - storyId
            - workspace
        - Then iframe create session for above data with fullfil following details.
          - If session already available in test window and test window is open then destroy old session and create new session.
          - If session already available in test window and test window is close then destroy old session, create new session and open the test window.
          - If session is not available in test window and test window open then create direct session for triggered story.
          - If session is not available in test window and test window close then create direct session for triggered story and open window.
      
      - **updateStoryWithInteraction()**
        - When interaction added in story and this story's session available in test story then test window screen blur and in center of test window display reset context button.
        - Now User should be to reset the context and re-test the story.

  - **evenListenerCreate()**
    - This function add event listener in current page.
    - In this it will check data and based on the data action perform. Some example like the following.
      - If power-link click in iframe then flotivo web site open in new window.
      - If iframe is loaded then create instance for iframe.
      - If iframe open then main div size update.
      - If iframe close then main div size reduced and based on the button type adjust the size.
    
  - **showHistoryJSON()**
    - This function called with following parameters.
      
      |Parameter| Description |
      |---|---|
      |id| id of selected message |
      |redisKey| Redis key of test window user |
    
    - This function is called the `POST` ajax on the following path with `json` type of data.
    
      ```
      http://<domain>/api/test-window/get-history-message
      ```
    
    - Ajax called with the following data.
      
      |Key| Description |
      |---|---|
      |_id| id of selected message |
      |testUser|default value true for check user type|
      |redisKey| Redis key of test window user |
    
    - Check response of ajax if response type is success then empty json-data and add new json data of selected message.
    - Open the popup of show json.
    - Before data added in code tag updateJSON() called for update value of json.
    - IF return error by ajax then create log in console.

## Update custom functions file

- In `custom.js` updated with following function added and add every where check condition of user type.
  
  - **init()**
    - This function is constructor of custom functions class.
    - In this it will create event listener for iframe.
    - This event lister function assigned to `eventListerFunction` instance.
  
  - **eventListerFunction()**
    - This function get event data and based on the event data action perform in iframe.
    - This will the following type action perform.
      - If data has debug value is true then assign value to custom function's debug variable.
      - If data has authenticate value is not undefined/null then assign value to custom function's authenticate variable. And check user type, If test user then don't set configuration and stored test variable true for future use. If widget user then `serConfiguration()` function call.
      - If testStoryTrigger is not undefined then validate value and called `chatActionButton()` function.

  - Other functions of customFunction class are as it is worked.

## Update chat conversions function file

- In `chat.conversion.js` file updated with following changes.

  - **getMessage()**
    - This function flow as it is working.
    - When its socket event is called then it will check data.
    - IF conversion data is history or bot response data then check user type. If user is widget user then called `processOnMessages()` function as it is. If user is test user then called `processOnMessagesForTestWindow()` function same like widget user's called.
    - Then all messages appended in conversion screen as it is.

  - **processOnMessagesForTestWindow()**
    - It will create message html based on the message type.
    - If message type is user then it will message showing in left side.
    - Or bot responses then it will showing in right side.
    - In this function all the type of bot responses html content created.
    - The following type of bot responses are working as it.
      - Text
      - Image
      - Button
      - Quick-replies
      - Card
      - Carousel
    - Other bot responses are following that executed in server side and showing in test window.
      
      - **close-chat**
        - In test window session is never destroy automatically, if manually destroying the session using close-chat action then also not destroy. because in test window close-chat is not execute.
        - In conversion screen showing alert with following message with  title like `Close a chat was not executed`.
          > Your story must be connected to the Chat Widget integration to use this action.

      - **webhook**
        - When webhook type bot response are coming then check in message that failed of message value is true then showing alert box with error message which is available in message data.
        - If failed key value is false then in message like the following.
          > `<webhook-name> is executed`
      
      - **reset-contexts**
        - When this type of message is return in bot response. It will showing just `reset-contexts` in message block.
      
      - **set-attributes**
        - When this type of bot response is return in bot response, it will showing attributes with actions and value(if available) in message block.

      - **add-to-segment**
        - When this type of bot response is return in bot response, it will showing like the following message in message block.
          > User has been added to the segment <segment-name>
        
      - **remove-from-segment**
        - When this type of bot response is return in bot response, it will showing like the following message in message block.
          > User has been remove from the segment <segment-name>
      
      - **goto**
        - When this type of bot response is return in bot response, it will showing like the following message in message block.
          - If execution is failed then following title showing with error message.
            > Go to interaction <interaction-name> was not executed
          - else
            > Interaction <interaction-name>
        
      - **backtracking**
        - When this type of bot response is return in bot response, it will showing like the following message in message block.
          - If backtracking type is subsequence interaction
            > Search has been limited to the subsequent interactions and the root
          - If backtracking type is root and subsequence interaction
            > Search has been limited only to the subsequent interactions
      
      - **collected-attributes**
        - When other parameters and collected attributes are available this whole bot message responses then in server side it will create `collected-attributes` type bot response message and added in last position of bot responses.
        - this type of bot response is return in bot response, it will all the collected attributes key and value showing one by one in message block.

  - **sessionDestroy()**
    - This function trigger event of server after session time is completed.
    - Server will check user data and it will trigger event of client using its connected socket ids.
    - In this function, first of all check session data is widget user's session data then it allow to `sessionTimeout` event emit, otherwise don't allow to emit event.
    - This function check timeoutForceFully is true then set sessionTimeout of sessionData is 1000ms and trigger `sessionTimeout` event.

  - **sessionDestroyOfClient()**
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
    - If widget user and chat-window is open then hide message input block and show start-again-conversion button. Also bind event for start-again-conversion button. On click of this button create new session and start new conversion.
    - If test window user then empty conversion screen.
    - Add following key and value in `widgetInfo` of customFunction class.
      
      |Key|Value|
      |story|story id of data|
      |workspace|workspace of data|

    - Check `updateStoryWithInteraction` of customFunction class is true then assign value false and remove screen of reset-context from test window.
    - And `startConversion` function called with new widgetInfo data and story-name of data.
  
  - `show-json` Link
    - Every message in conversion screen has `messageId` of chat history collection stored in show-json link.
    - When click on the it will send post message in out side of iframe with Object that has the following fields.
      
      |Key|Description|
      |---|---|
      |showJSON|messageId of link|
      |redisKey|test user's redis key|

    - Outside of iframe, eventLister listen the message and check conditions and called the [`showHistoryJSON()`](#showHistoryJSON) function.

## Update custom functions file

- In `test-window.custom.js` create file from the `custom.js` file and update the following changes.

  - **createSessionForSelectedStory()**
    - Add this function in the `test-window.custom.js` file.
    - This function is called the `GET` ajax on the following path with `json` type of data.
    
      ```
      http://<domain>/api/test-window/story/:id
      ```
    
    - Check response of ajax if response type is success then empty quick tiles data and add new quick tiles content, after this check session data available then destroy session of this conversion and create new conversion with session and called `sessionDestroy()` function with true value. It will destroy old session and start the story  Else `prepareWelcomeScreen()` function with story data.
    - IF return error by ajax then create log in console.

## Update chat conversions function file

- In `chat.conversion.js` file updated with following changes.

  - **sessionDestroyOfClient()**
    - In this function on socket event for `sessionDataDestroy`.
    - This event emitted by server.
    - When `sessionTimeout` event emitted, In server side it will remove session data from redis and updated value of active is false in widget_user collection of central database. After this process, emit `sessionDestroyOfClient` event using user's socket-ids which are connected.
    - This event get session data from client side and stored in `sessionData` instance.
    - Then assign value of customFunction's variable like wise the following.
      - `socketConnected` is false
      - `sessionId` is null
      - `disabledUserInput` is true
    - Also Remove sessionId from the local storage of the window.
    - Then check user type from session data.
    - If test window user then empty conversion screen.
    - Add following key and value in `widgetInfo` of customFunction class.
      
      |Key|Value|
      |story|story id of data|
      |workspace|workspace of data|

    - Check `updateStoryWithInteraction` of customFunction class is true then assign value false and remove screen of reset-context from test window.
    - Set up default values to all default flags and UI elements.
    - And `createSessionForSelectedStory()` function called with new widgetInfo data and story-name of data.
