# token-validate

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Success Response Example](#success-response-example)
5. [Error Response Example](#error-response-example)

## Introduction

* This API is used for validate the token of test window user.

## How It Works

* When this router is called. This will send request in `verifyAuthToken` function of `Auth.js` function. This will decode the token and check user details in database.
* IF user data is validate then `next()` function executed.
* After this send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number, and Object like the following key-value pairs.
    |Key|Value|
    |---|---|
    |valid| true|
    |userId| User id|
* If any error accruing while whole process of finding record then [sendErrorMsg()](https://git.webcodegenie.com/nodejs/chatbot/blob/report-entity/tehnical-documents/Back%20End/Common-Function.md) of common function with parameter like req, res and code number.

## Request Url

```
http://<domain>/api/test-window/token-validate
```

## Success Response Example

```
{
    "type": "success",
    "data": {
        "valid": true,
        "userId": "5d78a3adb6aa470016c37b6b"
    },
    "message": "Widget token is valid",
    "code": 140
}
```

## Error Response Example

```
{
    "type": "error"
    "message": "Missing auth token"
}
```