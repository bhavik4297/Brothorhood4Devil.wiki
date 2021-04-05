# Add User

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Request Example](#request-example)
5. [Success Response Example](#success-response-example)
6. [Error Response Example](#error-response-example)

## Introduction

* This API is used for store details of widget user in widget_user collection of central database as well as in Redis data with unique key.

## How It Works

* When post request comes from client side for save widget user information in collection with following parameters.
    |Name|Type|Description|
    |---|---|---|
    | clientInfo | Object | Widget user all information like widget info, browser info, location details and sources|
* When request come in router we create object `clientInfo` using client clientInfo's value of parameter after parse using JSON parse.
* Get IP address from headers of request.
* Make `resources` object with following details.
    |Field-Name|Description|
    |---|---|
    | defaultIp | Ip address of widget user |
    | browserName | Browser name of widget user |
    | defaultUrl | widget user's current web page url link |
    | profileColor | Random color select for widget user's profile |
* Make `userData` object with following details.
    |Field-Name|Description|
    |---|---|
    | sessionId | Generate unique id for session |
    | resources | resources object  |
    | company | widget user's current web page url link |
    | widget | Random color select for widget user's profile |
    | story | Random color select for widget user's profile |
* Check the `campaign` data found the `clientInfo` then add campaign id in the `userData`.
* Then after passed `userData` object in `addWidgetUser()` function and return value store in `widgetUser` variable.
* After successfully widget user record added in collection then create key for redis and passed `widgetUser` with extra fields like configuration from `clientInfo` variable, workspace in resources fields of widget User from `clientInfo` variable.
* Add record of widget user in redis using `userData` variable and key.
* If error occurring while add record in redis then create log.
* After all this create `sessionData` object for following fields.
    |Field-Name|Description|
    |---|---|
    | sessionId | session id of widget user |
    | widget | widget id which was used by user |
    | sessionTimeout | session timeout of widget user |
* Then after send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number and sessionData variable.
* If any error occurring while whole process then call [sendErrorMsg()](/Back%20End/Common-Function.md) function of common functions with parameter like req, res and code number.

## Request Url

```
http://<domain>/api/chat-conversion/widget-users/save
```

## Request Example

```
{
    clientInfo: {
        "valid":true,
        "widget":{
            "_id":"5d516bde28fd425704b29abc",
            "token":"6d4673b2-e1e3-4e2a-9bef-1e9e3217e894"},
            "workspace":"f274476f-e750-4da3-b776-58d5ea118ef1",
            "story":"5d4bad4288e232271b9f7ff5",
            "company":"5cc2d3e474f7b04472de08c0",
            "configuration":{
                "enabledWelcomeScreen":false,
                "enabledWhiteLabel":true,
                "theme":"dark",
                "themeColor":"#450b0b",
                "fontColor":"light",
                "buttonType":"circle",
                "buttonText":"Chat with us!",
                "name":"Cortana bot",
                "description":"This bot is designed to help you get things done. Ready on day one to provide answers and complete basic tasks.",
                "enabledAvatar":true,
                "avatar":"",
                "coverImage":"",
                "enabledCoverImage":true
            },
            "location":{
                "href":"http://mylocal.com/test_embed.html",
                "origin":"http://mylocal.com",
                "pathName":"/test_embed.html",
                "host":"mylocal.com",
                "protocol":"http:"
            },
            "browserName":"Chrome (75.0.3770.100)",
            "source":"http://mylocal.com/test_embed.html"
        }
    }
}
```

## Success Response Example

```
{
    "type":"success",
    "data":{
        "sessionId":"ea587ce9-d7fe-4737-b16a-3cab44395b50",
        "widget":"5d516bde28fd425704b29abc",
        "sessionTimeout":1800000
    },
    "message":"Widget user successfully created",
    "code":144
}
```

## Error Response Example

```
{
   "type": "error",
   "data": {},
   "message": "Widget user could not created",
   "code": 145
}
```