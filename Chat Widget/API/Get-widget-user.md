# Add User

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Request Example](#request-example)
5. [Success Response Example](#success-response-example)
6. [Error Response Example](#error-response-example)

## Introduction

* This API is used for get information of widget user from redis and validate widget session data.

## How It Works

* When post request comes from client side for get widget user information with following filed of sessionId parameters.
    |Name|Type|Description|
    |---|---|---|
    | sessionId | Session id of widget user |
    | widget | widget id which use by widget user |
    | sessionTimeout | session timeout of widget user |
* When request come in router we create object response with valid as a key and false as a value.
* Then after create key for find widget user from redis and get information from redis data and stored in `widgetUser` variable.
* If `widgetUser` is not undefined then update response object with adding following fileds.
    |Field-Name|Description|
    |---|---|
    | sessionId | session id of widget user |
    | widget | widget id which was used by user |
    | sessionTimeout | session timeout of widget user |
    | valid | true |
* Then after send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number and sessionData variable.
* If any error occurring while whole process then call [sendErrorMsg()](/Back%20End/Common-Function.md) function of common functions with parameter like req, res and code number.

## Request Url

```
http://<domain>/api/chat-conversion/widget-users/get
```

## Request Example

```
{
    sessionData: {
        "sessionId":"8db36764-6fe1-44f9-a546-206aaa9669f2",
        "widget":"5d516bde28fd425704b29abc",
        "sessionTimeout":1800000
    }
}
```

## Success Response Example

```
{
    "type":"success",
    "data":{
        updatedSessionId: {
            sessionId: "8db36764-6fe1-44f9-a546-206aaa9669f2",
            widget: "5d516bde28fd425704b29abc",
            sessionTimeout: 1800000
        }
        valid: true
    },
    "message":"Widget user found",
    "code":142
}
```
OR
```
{
    "type":"success",
    "data":{
        "valid":false
    },
    "message":"Widget user is found", // if widget token data is null or undefined
    "code":141
}
```

## Error Response Example

```
{
   "type": "error",
   "data": {},
   "message": "Widget user is not found", // When find function throw error
   "code": 143
}
```