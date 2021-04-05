# Widget Window

## Index

1. [Description](#description)
    - [Embedded code example](#embedded-code-example)
2. [How its work?](#how-its-work?)
    - [Flow Diagram of How embedded code working?](#flow-diagram-of-how-embedded-code-working?)
3. [UI of Chat window](#ui-of-chat-window)
4. [How conversion start in widget?](#how-conversion-start-in-widget?)

## Description

* When user want to use bot story in other platforms like webpages, messengers, slack, whatsapp etc.
* Chat widget is a readied to-use chat window, you can adjust and directly paste into your site. The widget will make a chat window, you can use on your presentation page or a specific page of your site.
* One Chat Widget can be connected to one story. You can create as many Chat Widgets as you need for one story.
* Select your preferred colors, avatar, and the chat window shape for set configuration of chat widget window.
* Chat widget work using embedded code. which was put in your presentations page of your site.

    ### Embedded code example

    ```
        <!-- START chat-window widget -->
        <script>
            (function (window, document) {
                if (window._AppChat !== undefined) {
                    window._AppChat.log("You could have only 1 ChatBot code on your website!");
                } else {
                    let scriptEle = document.createElement("script");
                    scriptEle.type = "text/javascript";
                    scriptEle.async = true;
                    let config = {
                        token: "' + token + '",
                        chatUrl: "##chaturl##"
                    };
                    scriptEle.onload = function () {
                        window._AppChat.loadChat(config);
                    };
                    scriptEle.src = config.chatUrl + "/public/embed/plugin/chat-window-wrapper.js";
                    var scriptTagFirst = document.getElementsByTagName("script")[0];
                    scriptTagFirst.parentNode.insertBefore(scriptEle, scriptTagFirst);
                }
            })(window, document);
        </script>
        <!-- END chat-window widget -->
    ```

## How its work?

* When user implement embedded code of widget in own web site that time first one script called in his page which is create Chat widget window.
* When page visit by any visitor and which page has installed embedded code then before page load embedded code script is called. In this script called function with following two parameters
  - window
  - document
* In this function first check window has `_AppChat` variable then return message in console for alert message like 'You could have only 1 ChatBot code on your webpage!', if window has not AppChat variable then this insert one js file in current page and onload of this webpage, called loadChat function with config variable.
* `config` variable has following type of value.
    |Name|Type|Description|
    |---|---|---|
    |token|String|for unique identification of widget|
    |chatUrl|String|Request url for widget to send request to server|
    |debug|Boolean|Development mode on/off|

    ### Flow Diagram of How embedded code working?

    ```mermaid
    graph TB
        Start --> User-Web-Page
        User-Web-Page -- Installed embedded code in page --> embed["Embedded-Code"]
        embed -- Check widget is already installed --> check_AppChat{"check _AppChat"}
        check_AppChat --> |True| msg["Already installed embedded code"]
        check_AppChat --> |False| chatbot["Append chat-window-wrapper.js file in this page"]
        chatbot -- Before load page --> loadChat["loadChat()"]
        loadChat -- Check Jquery is available in this page --> check_${Check Jquery}
        check_$ --> |True| init["init()"]
        check_$ --> |False| append_$["Append jquery"]
        append_$ --> init
        init -- Check Token available in Embedded code --> check_Token{"Check Token"}
        check_Token --> |True| validateToken["validateToken()"]
        check_Token --> |False| tokenNotFound(Token not found)
        validateToken -- Token Check for validation using ajax --> ajax_Validation["AJAX for validation"]
        ajax_Validation -- Response success --> renderUI["renderUI()"]
        renderUI -- Check Authentication of widget token is valid or not -->validate{"Authentication of token"}
        validate --> |True| loadCSS["loadCSS()"]
        loadCSS -- Append CSS file for UI of chat window --> append_CSS["style.css"]
        validate--> |True| prepareUIWrapper["prepareUIWrapper()"]
        prepareUIWrapper -- This function append div  in html --> div["Div structure append in html"]
        validate -->|True| renderChatWindowModel["renderChatWindowMode()"]
        validate --> |False| validationError["Token is not Valid"]
        renderChatWindowModel -- This function append iframe --> iframe["iframe append in div which created by prepareUIWrapper"]
        iframe -- Add Event Listener for iframe --> addEventListener[Add Event Listener Which wait for iframe response]
        addEventListener -- After load iframe it will postMessage to parent window --> Check_Message{Decision}
        Check_Message --> |When visitor click on the Power Link| url["Open url in new tab"]
        Check_Message --> |Loaded| Loaded["Iframe Loaded"]
        Loaded --> addConfiguration["Data send to iframe"];
        addConfiguration --> Stop
        loadChat --> log{Decision}
        append_$ --> log
        init --Init function called --> log
        tokenNotFound -- Token not found in widget Embedded code --> log
        validateToken -- Validation function called --> log
        ajax_Validation -- Ajax Called for check Validation and Response print --> log
        renderUI -- Render UI function called --> log
        validationError -- Validation Error of widget token --> log
        iframe -- Iframe appended Successfully --> log
        log -- debug value true --> console_log["log() called for print log"]
    ```

    - In above flow diagram, When client visit page which has chat widget, before page load it will check window has already chat widget and check widget already created or not.
    - If created then return message in console Already installed embedded code else add script tag with src of [chat-window-wrapper.js](https://app.flotivo.com/public/embed/plugin/chat-window-wrapper.js).
    - After this script add in current page, on load of this sctipt file we call `loadChat()` function which is use for check jquery already installed in current page then called `init()` function else jquery append in current page and then called `init()` function.
    - When init() function called we check token is available in Object `config` of embedded code. If true then `checkValidation()` function called else return "Token not found" and stop to executing script.
    - `checkValidation()` function check validation of token using ajax post request. This ajax request at server side it will check token. if validation done then return valid true with widget all details else return valid false.
    - Response of ajax is success then add response data in Authentication variable and call renderUI() function.
    - This function is check widget validation, If false then return message in console Token is not valid. If valid true then call loadCss() function which append style tag for [style.css](https://app.flotivo.com/public/embed/stylesheets/style.css) file, call prepareUIWrapper() function which prepare div structure for chat window placement and chat window buttons, and call renderChatWindowModel() function which append iframe in chat window div and create on event listener for get message from iframe and send message in iframe.
    - After iframe append, iframe load. When iframe is loaded then it return message with data value loaded is true. Event listener get message and check loaded is true, after that make iframe object and send message to iframe using its object with debug value and authentication value which has all configuration of chat window UI.
    - Set all configuration and display widget buttons.

## UI of Chat window

* There are following three type of UI of chat widget window.
  - **Welcome screen**
    - User set configuration for widget with welcome enable then Welcome screen show in chat window when click on the button. There are following content available in welcome screen.
        - Avatar of bot(If set and avatar is enable)
        - Background Image(If set and background image is enable)
        - Name of bot
        - Description
        - Start Conversion(Button)
            - When  click on the  start conversion button then display conversion start and bot response coming if default welcome response on in the story of bot.
        - Quick tiles
    - If user disable welcome screen then it will disabled in widget configuration then direct conversion screen show in widget window and conversion started
  - **Conversion screen**
    - When click on the start conversion or widget button if welcome screen disable then conversion start.
    - Bot response is left hand side of visitor and visitors message displayed in right hend side.
    - In top bar Bot title, avatar and its status display.
    - In button of the chat window message input box, send button available.
  - **Buttons view**
    - There are two type of buttons available for widget window.
        - Cricle
        - Square [For this type button you can update title of button]

## How conversion start in widget?

* When chat widget window is loaded before page loaded, that time check condition that visitor is old or new using session data of visitor and if session data available and chat window open true then after page load direct open chat window and display old conversion else chat window not open.
* Visitor click on the button of chat widget and session data available then check session data and display conversion screen with old conversion.
* If new visitor then button show. When visitor click on the button, after check welcome screen is enable in widget configuration then display welcome screen else direct display conversion screen and conversion start.
* When welcome screen is display and visitor click on the start conversion button then conversion screen display and start conversion.