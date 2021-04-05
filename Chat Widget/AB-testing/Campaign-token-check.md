# Get story campaign details

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Request Example](#request-example)
5. [Success Response Example](#success-response-example)
6. [Error Response Example](#error-response-example)

## Introduction

* This API is used to validate campaign token and return widget information based on the user information.

## How It Works

* When POST request comes from client side for validate campaign.
    |Name|Type|Description|
    |---|---|---|
    |campaign|string|Campaign token for find and validate token|
    |config|string|Campaign config object|
    |sessionData|string|Session data of the old user if found else null string|
* When request come in router it will create key for find from redis and get campaign Information. Then check campaign information is undefined or not.
* Before get campaign information, get request Ip from the headers and stored in the `requestIP` instance. Also create `response` object with valid field as a false.
* If campaign information found then update the valid field of `response` as a true.
  * After this create widget mapping data of campaign.
  * Create `selectedToken` instance with default first widget token of campaign array data.
  * Create condition object for find widget information with the following fields
    * `resources.defaultIp` : Request IP
    * `campaign` : Campaign id of campaign information object
    * `widget` : Campaign widget ids with `$in` conditions
  * Check request body has `sessionData` then add sessionId field in the `conditions` object.
  * Find the widget user from the `widget_user` collection using conditions and response of `findOne()` function, added in the `widgetUser` instance.
    * Check `widgetUser` instance value is null or not. If not null then check `status` of `widgetUser` instance value is `active` and `sessionData` of request body is not undefined or null string then add token of current user's widget in the `selectedToken`. Else get next campaign story widget token and added in the `selectedToken`.
  * Now get the widget data from the redis using key. Where key is created using `selectedToken`.
  * Add configuration of widget data in configuration and also following value from widget information.
    |Field-Name|Description|
    |---|---|
    | name | Name of bot |
    | description | Description of widget.|
    | enabledAvatar | Avatar of bot enabled true or false|
    | avatar | Avatar of bot|
    | coverImage | Cover image of bot|
    | enabledCoverImage | Cover image of bot enabled true or false|
  * Check length for `quickTiles` field of widget information is greater then 0 then add quickTiles in the configuration data and also add quick tiles icon path.
  * Add Configuration in response object and following value of widget.
    |Field-Name|Description|
    |---|---|
    | workspace | Workspace id of watson story |
    | story | Story id |
    | company | Company id |
    | configuration | Configuration which create from widget information |
  * Then after send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number and response object.
* If campaign information is undefined then send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number and response object with valid false value.
* If any error occurring then call [sendErrorMsg()](/Back%20End/Common-Function.md) function of common functions with parameter like req, res and code number.

## Request Url

```txt
POST : http://<domain>/api/chat-conversion/campaign-token-check
```

## Request Example

```json
{
    "campaign": "3ccbb6b9-324b-433a-8ffa-810875145e7c",
    "config": "{\"version\":\"v1.0\",\"endpoint\":\"http://tron.tester.com/HTML/robot.html\",\"displayBtnAfter\":5000,\"debug\":true,\"test\":false,\"campaign\":\"3ccbb6b9-324b-433a-8ffa-810875145e7c\",\"chatUrl\":\"http://localhost:3000/\"}",
    "sessionData": "{\"sessionId\":\"98d0c5f2-3e45-4868-bd13-57fef51f7cf1\",\"sessionTimeout\":900000,\"widget\":\"5f1924c6ed8f4c3744be81d5\"}"
}
```

## Success Response Example

```json
{
    "type": "success",
    "data": {
        "valid": true,
        "widget": {
            "_id": "5f182217f0e47674ffd901cd",
            "token": "7be4dcdc-9c48-4020-9842-d4f4d6420628"
        },
        "campaign": {
            "status": "active",
            "deleted": false,
            "name": "Small Talks",
            "description": null,
            "campaign": [
                {
                    "_id": "5f182217f0e47674ffd901ca",
                    "token": "2bcbd401-4ece-4567-ae2d-10b2a99391da",
                    "story": "5f0bf5808cb96224648fc289"
                },
                {
                    "_id": "5f182217f0e47674ffd901cd",
                    "token": "7be4dcdc-9c48-4020-9842-d4f4d6420628",
                    "story": "5f115d128702c61f48e2ea43"
                },
                {
                    "_id": "5f18259e7aec777c5fdd4382",
                    "token": "5dd188d2-1c05-4f9a-9adb-96e9c70a0033",
                    "story": "5f0d56cf3e995774870081fd"
                }
            ],
            "company": "5f0b165f3ae910460716bf4a",
            "id": "5f18178cf0984c6a6bbdf73d",
            "token": "bcd7a6a9-a3f1-47a5-beaa-0b784bf4b73b"
        },
        "workspace": "53907524-66cf-4385-9dea-13d8079f1f97",
        "story": "5f115d128702c61f48e2ea43",
        "storyDeleted": false,
        "storyStatus": "active",
        "company": "5f0b165f3ae910460716bf4a",
        "configuration": {
            "enabledWelcomeScreen": true,
            "enabledWhiteLabel": true,
            "theme": "light",
            "themeColor": "#004382",
            "fontColor": "light",
            "buttonType": "circle",
            "buttonText": "Chat with us!",
            "name": "Watson bot",
            "description": "This bot is designed to help you get things done. Ready on day one to provide answers and complete basic tasks.",
            "enabledAvatar": true,
            "avatar": "",
            "coverImage": "",
            "enabledCoverImage": true,
            "autoStartConversation": false
        },
        "botAttachment": {
            "image": "./public/uploads/bot-responses/image/",
            "card": "./public/uploads/bot-responses/card/",
            "carousel": "./public/uploads/bot-responses/carousel/",
            "horizontal-card": "./public/uploads/bot-responses/horizontal-card/",
            "horizontal-carousel": "./public/uploads/bot-responses/horizontal-carousel/"
        },
        "config": {
            "version": "v1.0",
            "endpoint": "https://a3094fd1303d.ngrok.io/public/test_embed.html",
            "displayBtnAfter": 5000,
            "debug": true,
            "test": false,
            "campaign": "bcd7a6a9-a3f1-47a5-beaa-0b784bf4b73b",
            "chatUrl": "https://a3094fd1303d.ngrok.io/"
        },
        "storyWarning": "",
        "location": {
            "href": "https://a3094fd1303d.ngrok.io/public/test_embed.html",
            "origin": "https://a3094fd1303d.ngrok.io",
            "pathName": "/public/test_embed.html",
            "host": "a3094fd1303d.ngrok.io",
            "protocol": "https:"
        }
    },
    "message": "Campaign token is valid",
    "code": 367
}
```

OR

```json
{
    "type": "success",
    "data": {
        "valid": false
    },
    "message": "Campaign token is not valid",
    "code": 368
}
```

## Error Response Example

```json
{
    "type": "error",
    "data": {},
    "message": "Story campaign record not exists",
    "code": 354
}
```

OR

```json
{
  "type": "error",
  "data": {},
  "message": "Something went wrong while Validating campaign token", // When find function throw error
  "code": 369
}
```
