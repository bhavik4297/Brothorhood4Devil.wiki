# token-validate

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Request Example](#request-example)
5. [Success Response Example](#success-response-example)
6. [Error Response Example](#error-response-example)

## Introduction

* This API is used get single user's message details in json formate, which JSON is used for only show json while click on the show json link of conversion screen message.

## How It Works

* When post request comes from client side for get message information from chat-history collection with the following parameters.

    |Name|Type|Description|
    |---|---|---|
    | _id | String | which will find message from chat-history collection of company's database  |
    | testUser | Boolean | user type is test user |
    | key | String | which will find session data from radis and combine with message info |
    
* When request come in router, this will get message record from chat-history collection of company database using dbConnection of locals and _id of request parameters with populating data from interaction collection for get a interaction name.
* Create `response` Object with the following data.

    |Key|Description|
    |---|---|
    |sessionId|"chat user id"|
    |integration|Interaction name and id in object|
    |userQuery|chat user's query|
    |story|story id|
    |widget|widget id if available|
    |lifespan|lifespan during this message|
    |score|Score of watson|
    |isInComplete|response is completed or not|
    |parameters|If parameters available|
    |sessionParameters|Get session data from redis|
    |responses|Bot response messages|

* After this send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number, and response Object.
* If any error accruing while whole process of finding record then [sendErrorMsg()](https://git.webcodegenie.com/nodejs/chatbot/blob/report-entity/tehnical-documents/Back%20End/Common-Function.md) of common function with parameter like req, res and code number.

## Request Url

```
http://<domain>/api/test-window/get-history-message
```

## Request example

```
{
    "_id": "5ddba85d07c0ba728b978e44"
    "testUser": "true"
    "key": "TestWindowUser:5d4bad4288e232271b9f7ff5:60741b18-c6be-4cbf-b186-2fa9862d8061"
}
```

## Success Response Example

```
{
    "type": "success",
    "data": {
        "sessionId": "5dc93fc2f67f2c0e3afaab86",
        "integration": "Inbuilt chat",
        "userQuery": "qwerty",
        "story": "5d4bad4288e232271b9f7ff5",
        "interaction": {
            "action": null,
            "interaction": "Ask me",
            "id": "5dc3fc472f2d227fed422cb6"
        },
        "lifespan": "2",
        "score": "1.00",
        "parameters": {
            "defaultUrl": "http://localhost:3000/dashboard"
        },
        "sessionParameters": {
            "username": "ABC",
            "defaultUrl": "http://localhost:3000/dashboard"
        },
        "responses": [
            {
                "type": "text",
                "date": "2019-11-11T11:16:57.867Z",
                "delay": 2000,
                "value": "HelloAsk me called"
            }
        ]
    },
    "message": "Conversation message found successfully",
    "code": 215
}
```

## Error Response Example

```
{
    "type": "error",
    "data": {},
    "message": "Something went wrong while get message json of selected user",
    "code": 214
}
```