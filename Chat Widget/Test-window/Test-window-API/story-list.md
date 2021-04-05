# List of stories

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Success Response Example](#success-response-example)
5. [Error Response Example](#error-response-example)

## Introduction

* This API is used to get all names of stories with id and workspace.

## How It Works

* This API will first fetch all active stories from company database with the following fields.
  * _id [story id] 
  * name [story name]
  * workspace [Workspace]
* After this send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number, and value find query.
* If any error accruing while whole process of finding record then [sendErrorMsg()](https://git.webcodegenie.com/nodejs/chatbot/blob/report-entity/tehnical-documents/Back%20End/Common-Function.md) of common function with parameter like req, res and code number.

## Request Url

```
GET : http://<domain>/api/test-window/stroy-list
```

## Success Response Example

```
{
    "type": "success",
    "data": [
        {
            "_id": "5d4bad4288e232271b9f7ff5",
            "name": "Test-Story",
            "workspace": "f274476f-e750-4da3-b776-58d5ea118ef1",
            "id": "5d4bad4288e232271b9f7ff5"
        }
    ],
    "message": "Stories list found successfully",
    "code": 212
}
```

## Error Response Example

```
{
    "type": "error",
    "data": {},
    "message": "Something went wrong while fetching stories list",
    "code": 213
}
```