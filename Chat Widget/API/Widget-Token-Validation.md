# 

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Request Example](#request-example)
5. [Success Response Example](#success-response-example)
6. [Error Response Example](#error-response-example)

## Introduction

* This API is used for validate token of widget using redis data.

## How It Works

* When post request comes from client side for validate widget token then in collection with following parameters.
    |Name|Type|Description|
    |---|---|---|
    |token|string|widget token for find and validate token|
* When request come in router it will create key for find from redis and get widget Information. Then check widget information is undefined or not.
* If not then add configuration of widget data in configuration and also following value from widget information.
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
* Then after add valid true in response object and send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number and response object.
* If widget information is undefined or any error occurring then call [sendErrorMsg()](/Back%20End/Common-Function.md) function of common functions with parameter like req, res and code number.

## Request Url

```text
GET : http://<domain>/api/chat-conversion/widget-token-check
```

## Request Example

```json
{
   "token": "d4673b2-e1e3-4e2a-9bef-1e9e3217e894"
}
```

## Success Response Example

```json
{
	"type":"success",
	"data":{ // if widget token data is not null or undefined
		"valid":true,
		"widget":{
			"_id":"5d516bde28fd425704b29abc",
			"token":"6d4673b2-e1e3-4e2a-9bef-1e9e3217e894"
		},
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
			"avatar":"f4588c17-b954-4f4a-9073-98d519d45c51.jpg",
			"coverImage":"",
			"enabledCoverImage":true
		}
	},
	"message":"Widget token is valid",
	"code":140
}
```

## Success Response Example

```json
{
    "type":"success",
	"data":{
		"valid":false
	},
	"message":"Widget token is not valid", // if widget token data is null or undefined
	"code":141
}
```

OR

```json
{
    "type":"Error",
	"data":{
		"valid":false
	},
	"message":"Widget token is not valid", // When find function throw error
	"code":141
}
```