# Add User

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Request Example](#request-example)
5. [Success Response Example](#success-response-example)
6. [Error Response Example](#error-response-example)

## Introduction

* This API is used for send message to selected widget user by admin/user, Who is connected with bot in widget window.

## How It Works

* When post request comes from user side for send message to selected widget user with following parameters.
    |Name|Type|Description|
    |---|---|---|
    |key|string| Selected widget user's redis key |
	|message|string| Message for selected widget user |
* When request come in router it will create `response` object with following fields as key and value.
	|Name|Description|
	|---|---|
	| value | Message of parameter |
	| type | Message response type, by default this value is 'text' |
	| delay | delay for display message, by default this value set is 2000 |
	| date | Current date and time |
* After this called [sendMessage()](/Bot-responses.md) function of socket with response as object of array.
* Then after send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, null and object. which has key as a userName and response as a message also add long_message as key and 'Widget users found' as a value.
* If any error occurring while whole process then call [sendErrorMsg()](/Back%20End/Common-Function.md) function of common functions with parameter like req, res, null and custom_message in object form.

## Request Url

```
http://<domain>/api/chat-conversion/widget-users/response?key:widgetUser:5d516bde28fd425704b29abc:15bc89cc-c0c8-41a7-84e7-3196a54aec78&message=hello
```

## Success Response Example

```
{
    "type":"success",
    "data":{
        "widgetUsers":{
            "value":"hello",
            "type":"text",
            "delay":2000,
            "date":"2019-08-26T12:14:57.027Z"
        }
    },
    "message":"Message send successfully",
    "code":null
}
```

## Error Response Example

```
{
    "type":"Error",
    "data":{},
    "message":"Message could not send",
    "code":null
}
```