# Chat Widget Module

## Description

* When user create story and he wants to integrate in own website's pages then he want to create widget of this story.
* In this module there are following feature.
    - Widget validation
    - widget user Management
        - Add widget user
        - Valid widget user
        - delete widget user
* Widget is create in web page using embedded code. This embedded code has one token.
* Using this token we want to validate and get information from token.
* After Create session of widget user. In this it will add user in widget_user collection of central database.
* If conversion started with user and after refresh the page or comes in again in this page then we get session from client side and validate session of user.

## API wise Information

* There are two type of API group for widget.

    1. Widget Management
        - [Widget token validation](Widget-Token-Validation.md)
        - [Get Widget Information](widget-get.md)
    2. Widget User Management
        - [Add widget user](Add-widget-user.md)
        - [Get widget user](Get-widget-user.md)
        - [Get all widget Users](Get-all-widget-user.md)
        - [Send response to widget user](Send-response-to-widget-user.md)