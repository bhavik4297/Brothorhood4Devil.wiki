# Chat Widget

## Description

* When user create story and he wants to integrate in own website's pages then he want to create widget of this story.
* Widget is create in web page using embedded code. This embedded code has one token.
* Using this token we want to validate and get information from token.
* After Create session of widget user. In this it will add user in widget_user collection of central database.
* If conversion started with user and after refresh the page or comes in again in this page then we get session from client side and validate session of user.

## Create widget

* For create widget user want to visit a page of Widget from the `Menu > Plugin > Chat widget` path.
* Select story and click on the `Create widget` button. After this got the popup that has widget embed code, installation instruction, copy to clipboard button, Go to customize button and cancel button.
* For customize widget for make more effective look of your widget click on the `Go to customize` button it will show the widget configuration settings and show preview of widget. Where you can edit configuration and check it instance look at in preview window.
* For learn more about the preview window that How it work then [click here](Widget-Window.md)

## More Information about chat widget

* There are following point wise flow perform in chat conversion.
    1. [Widget Window](./Widget-Window.md)
    2. [Bot Responses](./Bot-responses.md)
       - [Bot responses with filters](./Bot-Response-with-filters.md)
       - [Actions](./Actions.md)
    3. [Conversion of widget](./Conversion-of-widget.md)
    4. API for Widget window
        1. Widget Management
            - [Widget token validation](API/Widget-Token-Validation.md)
            - [Get Widget Information](API/widget-get.md)
        2. Widget User Management
            - [Add widget user](API/Add-widget-user.md)
            - [Get widget user](API/Get-widget-user.md)
            - [Get all widget Users](API/Get-all-widget-user.md)
            - [Send response to widget user](API/Send-response-to-widget-user.md)