# Add User

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Request Example](#request-example)
5. [Success Response Example](#success-response-example)
6. [Error Response Example](#error-response-example)

## Introduction

* This API is used for get all widget users from redis return keys and browser name of every widget user.

## How It Works

* When get request comes from client side for get widget users from redis then get all key from redis data for widget user.
* Then after call `hgetallKeyVal()` function of redis with widget user's keys for get all the details of widget user and stored in `widgetUserInfo` variable.
* While this process is stop when any error occurring then create log of this.
* After this process create `response` variable with null object.
* Create one loop for `widgetUserInfo`. If it not undefined.
* Then after get browser name as widget user name from browserName field of widget user's resources, if not undefined. Else "Anonymous" with number set for widget user name. Add this user name as value and key of widget user as key for response.
* Then after response object  passed in send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, null and object. which has key as a userName and response as a message also add long_message as key and 'Widget users found' as a value.
* If any error occurring while whole process then call [sendErrorMsg()](/Back%20End/Common-Function.md) function of common functions with parameter like req, res, null and custom_message in object form.

## Request Url

```
http://<domain>/api/chat-conversion/widget-users/get-all
```

## Success Response Example

```
{
    "type":"success",
    "data":{
        "widgetUser:5d516bde28fd425704b29abc:d8366fec-88d9-434c-8859-8c76dddb2e4d" : "Chrome (75.0.3770.100)",
        "widgetUser:5d516bde28fd425704b29abc:fa254277-f571-48b0-9c86-74066183c5e2" : "Chrome (75.0.3770.100)",
        "widgetUser:5d516bde28fd425704b29abc:4d4b2124-09ac-4a74-bb48-c8424023baa4" : "Chrome (75.0.3770.100)",
        "widgetUser:5d516bde28fd425704b29abc:7c57170a-c99c-4fe1-9ec3-61d1f9422c9e" : "Chrome (75.0.3770.100)",
        "widgetUser:5d516bde28fd425704b29abc:8db36764-6fe1-44f9-a546-206aaa9669f2" : "Chrome (75.0.3770.100)",
        "widgetUser:5d516bde28fd425704b29abc:658f594d-998c-4692-b53a-04edb1dc6182" : "Chrome (75.0.3770.100)",
        "widgetUser:5d516bde28fd425704b29abc:ea587ce9-d7fe-4737-b16a-3cab44395b50" : "Chrome (75.0.3770.100)"
    },
    "message":"Widget users found",
    "code":null
}
```

## Error Response Example

```
{
   "type": "error",
   "data": {},
   "message": "Widget users not found", // When find function throw error
   "code": null
}
```