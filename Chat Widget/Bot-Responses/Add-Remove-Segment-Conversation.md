# Segment Adding or Removing While Conversation

## Introduction

Segment meaning is a group of some specific requirements or predefined informative group of elements. In other words Segment meaning is group of special category which can be identified easily from it's specifications.

## How It Works

To add or remove a user into a specific segment when responseType is `add-to-segment` or `remove-from-segment` there are two separate function which will perform updation on the **widget_users** collection more information is given below :

## Response Structure 
```
responses:[
    {
        responseType: 'add-to-segment / remove-from-segment',
        segment:`ObjectId of Segment`
    }
]
```
### 1. Add To Segment:
Whenever responseType is `add-to-user` in that case one function will be called its name is **addToSet()** . This function will add ObjectId of the segment in **widget_users** with $addToSet which will add ObjectId if its not in there. To perform this query **_id** is stored in redis session. To update specific record of **widget_users** collection from the key of redis session **hmget()** will get _id then update the **widget_users** collection.

### 2. Remove From Segment

When responseType is `remove-from-segment` same procedure is followed as add-to-segment but here the difference is segment id will be removed from the array of segments of **widget_users** collection with using **$pull**.

First of all **hmget()** will fetch the `_id` of specific `widget_users` collection's record then updates it by removing ObjectId from `segment` field.