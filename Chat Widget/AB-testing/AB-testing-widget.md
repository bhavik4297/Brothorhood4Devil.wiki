# AB-testing Widget

* A/B tests are useful for understanding user engagement and satisfaction with chat bot.
* At the end of the test, the results can be complied to see interactions, clicks and phone calls made. Which allows admin to rank and order best performing story to lowest performing.

## How to create AB-testing widget?

* For create AB-Testing widget, Click on the "Add AB-testing" button.

  ```
  Menu > AB-testing > List
  ```

* After add name, description and select stories which you want to test and save it.
* Now you will get the embedded code of campaign.
* Add embedded code in your site page before `</body>` tag.

## How its works?

* When user implement embedded code of campaign in own web site that time first one script called in his page which is create Chat widget window.
* When page visit by any visitor and which page has installed embedded code then before page load embedded code script is called. In this script called function with following two parameters
  - window
  - document
* In this function first check window has `_AppChat` variable then return message in console for alert message like 'You could have only 1 ChatBot code on your webpage!', if window has not AppChat variable then this insert one js file in current page and onload of this webpage, called loadChat function with config variable.
* `config` variable has following type of value.
    |Name|Type|Description|
    |---|---|---|
    |campaign|String|for unique identification of campaign|
    |chatUrl|String|Request url for widget to send request to server|

    ### Flow Diagram of How embedded code working?

    ```mermaid
    graph TB
        Start --> User-Web-Page
        User-Web-Page -- Installed embedded code in page --> embed["Embedded-Code"]
        embed -- Check widget is already installed --> check_AppChat{"check _AppChat"}
        check_AppChat --> |True| msg["Already installed<br>embedded code"]
        check_AppChat --> |False| chatbot["Append<br>'chat-window-wrapper.js'<br>file in<br>this page"]
        chatbot -- Before load page --> loadChat["loadChat()"]
        loadChat -- Check Jquery is available in this page --> check_${Check Jquery}
        check_$ --> |True| init["init()"]
        check_$ --> |False| append_$["Append jquery"]
        append_$ --> init
        init -- Check Campaign Token available in Embedded code --> check_Token{"Check Campaign Token"}
        check_Token --> |True| validateToken["validateCampaignToken()"]
        check_Token --> |False| tokenNotFound(Campaign Token not found)
        validateToken -- Campaign Token Check for validation using ajax --> ajax_Validation["AJAX for validation"]
        ajax_Validation -- Response success --> renderUI["renderUI()"]
        renderUI -- Check Authentication of widget token is valid or not -->validate{"Authentication of token"}
        validate --> |True| loadCSS["loadCSS()"]
        loadCSS -- Append CSS file for UI of chat window --> append_CSS["style.css"]
        validate--> |True| prepareUIWrapper["prepareUIWrapper()"]
        prepareUIWrapper -- This function append div  in html --> div["Div structure append in html"]
        validate -->|True| renderChatWindowModel["renderChatWindowMode()"]
        validate --> |False| validationError["Campaign Token is not Valid"]
        renderChatWindowModel -- This function append iframe --> iframe["iframe append<br>in div which<br>created by<br>prepareUIWrapper"]
        iframe -- Add Event Listener for iframe --> addEventListener[Add Event<br>Listener Which<br>wait for<br>iframe response]
        addEventListener -- After load iframe it will postMessage to parent window --> Check_Message{Decision}
        Check_Message --> |When visitor click on the Power Link| url["Open url in new tab"]
        Check_Message --> |Loaded| Loaded["Iframe Loaded"]
        Loaded --> addConfiguration["Data send to iframe"];
        addConfiguration --> Stop
        loadChat --> log{Decision}
        append_$ --> log
        init --Init function called --> log
        tokenNotFound -- Campaign Token not found in widget Embedded code --> log
        validateToken -- Validation function called --> log
        ajax_Validation -- Ajax Called for check Validation<br>and Response print --> log
        renderUI -- Render UI function called --> log
        validationError -- Validation Error of widget token --> log
        iframe -- Iframe appended Successfully --> log
        log -- debug value true --> console_log["console.log() called<br>for print log"]
    ```

    - In above flow diagram, When client visit page which has chat widget, before page load it will check window has already chat widget and check widget already created or not.
    - If created then return message in console Already installed embedded code else add script tag with src of [chat-window-wrapper.js](/public/embed/plugin/chat-window-wrapper.js).
    - After this script add in current page, on load of this script file we call `loadChat()` function which is use for check jquery already installed in current page then called `init()` function else jquery append in current page and then called `init()` function.
    - When `init()` function called we check token is available in Object `config` of embedded code. If true then `validateCampaignToken()` function called else return "Campaign Token not found" and stop to executing script.
    - `validateCampaignToken()` function check validation of token using ajax post request. This ajax request at server side it will check token. if validation done then return valid true with widget all details else return valid false.
    - Response of ajax is success then add response data in Authentication variable and call `renderUI()` function.
    - This function is check widget validation, If false then return message in console Campaign Token is not valid. If valid true then call `loadCss()` function which append style tag for [style.css](/public/embed/stylesheets/style.css) file, call prepareUIWrapper() function which prepare div structure for chat window placement and chat window buttons, and call `renderChatWindowModel()` function which append iframe in chat window div and create on event listener for get message from iframe and send message in iframe.
    - After iframe append, iframe load. When iframe is loaded then it return message with data value loaded is true. Event listener get message and check loaded is true, after that make iframe object and send message to iframe using its object with debug value and authentication value which has all configuration of chat window UI.
    - Set all configuration and display widget buttons.

    ## validateCampaignToken()

    - This function called AJAX for the ["api/chat-conversion/campaign-token-check"](campaign-token-check.md) path that validate the campaign token.

  - Whole process of the widget iframe is working as it is.
