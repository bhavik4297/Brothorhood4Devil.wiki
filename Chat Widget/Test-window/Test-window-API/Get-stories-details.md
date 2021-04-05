# Get stories details

## Index

1. [Introduction](#introduction)
2. [How It Works](#how-it-works)
3. [Request Url](#request-url)
4. [Success Response Example](#success-response-example)
5. [Error Response Example](#error-response-example)

## Introduction

* This API is used to get stories inforamtion from the `stories` collection using id.

## How It Works

* First of all we fetch stories details form the `storis` collection using id of request params and add in the `storyData` istance.
* After this successfully get details of the story then check story details is not undefined and also `quickTiles` field is not undefined and its length is not greater then 0, then add active quick tiles and `quickTilesIconPath` field in the `storyData` instance.
* After this send back response using `sendSuccessMsg()` function of common functions with parameters like req, res, code Number, and value of `storyData` instance.
* If any error accruing while whole process of finding record then [sendErrorMsg()](https://git.webcodegenie.com/nodejs/chatbot/blob/report-entity/tehnical-documents/Back%20End/Common-Function.md) of common function with parameter like req, res and code number.

## Request Url

```
GET : http://<domain>/api/test-window/stroy/:id
```

## Success Response Example

```json
{
    "type": "success",
    "data": {
        "_id": "5f0bf5808cb96224648fc289",
        "quickTiles": [
            {
                "type": "postback",
                "title": "Debt Consolidation",
                "active": true,
                "icon": "0a8d9626-66a2-4da6-abdd-0eb481b59294.png",
                "value": "about"
            },
            {
                "type": "postback",
                "title": "Catch up bills",
                "active": true,
                "icon": "8f2bb5cd-afa8-453a-9787-8507965aa845.png",
                "value": "hi"
            },
            {
                "type": "postback",
                "title": "Personal use",
                "active": true,
                "icon": "454c739c-218e-43c0-bbd4-f683158e1b73.png",
                "value": "hello"
            }
        ],
        "quickTilesIconPath": "./public/uploads/stories/qucik-tiles/"
    },
    "message": "Story details found successfully",
    "code": 085
}
```

## Error Response Example

```json
{
    "type": "error",
    "data": {},
    "message": "Error while getting a story details",
    "code": 086
}
```