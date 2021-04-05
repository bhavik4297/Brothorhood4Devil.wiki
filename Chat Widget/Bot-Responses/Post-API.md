# Post API Action

## Introduction

* This bot responses will send request on the other server with prepared body data and headers if current story has post api data.

## How it works?

* If admin add integrates of the "Post API" from the plugins page. And add other server's API information in the post api data. Also add "post-api" type bot response in the story.
* During the conversation of the user, the "post-api" type bot responses occurring then it will first fetch post_api for the story and check the post_api data. Then after prepare the body data based on the attributes value of post API and session data. Based on the body data and post API data request on the URL with post API type. Also create a message block for the "post-api" type response.

## Flow diagram of Post API type's response process

```mermaid
graph TD
  Start --> ReceiveUserInput["Received User Input"]
  ReceiveUserInput -->|Process user input on Watson,<br>send input to watson and<br>prepare responses based on triggered dialog| getResponsesOnUserInput["getResponsesOnUserInput()"]
  getResponsesOnUserInput --> |Preparing bot_responses and pushed in<br>messages and return messages| prepareResponses["prepareResponses()"]
  prepareResponses --> |Check bot response type| checkBotResponseType{"Check<br>bot response<br>type"}
  checkBotResponseType --> Text
  checkBotResponseType --> Image
  checkBotResponseType --> Button
  checkBotResponseType --> postAPI["post-api"]
  checkBotResponseType --> other["...,etc"]
  postAPI --> |Get post API data form the session data| postAPIData["Get post api data"]
  postAPIData --> checkPostAPIData{"Check<br>post API<br>Data"}
  checkPostAPIData --> |If post API data is founded then<br>process for the post API<br>First of all prepare body data using<br>session data and attributes values of post API data| creteBodyDataForPostAPI["creteBodyDataForPostAPI()"]
  creteBodyDataForPostAPI --> |After the prepare message of post-api<br>with failed field as a false and<br>send the request on the post-api| requestForPostAPI["requestForPostAPI()"]
  requestForPostAPI --> |Add message of post-api<br>in the messages| messages["Messages"]
  checkPostAPIData --> |If post API data is not founded then<br>add failure message of post-api<br>in the messages| messages["Messages"]
  messages --> |Send messages to users| sendMessages["SocketIO.sendMessages()"]
  sendMessages --> Stop
```

* First of all we got the user input and process on the user input on Watson and get bot response then stored in the variable.
* Returned bot response are processed using the `prepareResponses()` function.
* In the `prepareResponses()` function, get one by one bot response and process on its type.
* If bot response type is "post-api" then first of all get post API data from the `post_api` collection using stroy id of active user's session data.
* If post API data is not founded then create message object like the following, Break the process of post API and further processes are completed then pushed in the `messages` Array and returned it to active user.
  
  ```json
  {
      "type" : "post-api",
      "date" : "2020-05-22T04:25:24.115Z",
      "failed" : true,
      "error" : "Post API data not found for the \"Test Bot System\" story"
  }
  ```
  
* If post API data is founded then prepare body data for post API request using `creteBodyDataForPostAPI()` function of `common` directory's `function.js` file.
* After this prepared body data added in the post API data and  remove attributes data from post API data.
* Create message object like the following object data using prepared body data and post API Data.

  ```json
  {
      "type": "post-api",
      "date": "2020-05-22T04:27:57.538Z",
      "failed": false,
      "request": {
            "url": "https://mychat.ngrok.io/local-api",
            "type": "POST",
            "body": {
                  "user_email": "",
                  "user_city": "",
                  "user_looking_job": "Tester",
                  "user_zipcode": "363001",
                  "campaign_id": "de43852d75de64ee1a3aa8c4",
                  "user_type": "Tester"
            }
      }
  }
  ```

* Now called `requestForPostAPI()` function in sync process with cloned post API data. Break the after this function processes and prepared message object of "post-api", pushed in the `messages` Array and returned it to active user.

## creteBodyDataForPostAPI()

* This function prepared the body data using the session data and attributes mapping data.
* This function return new promise. And Function accept the following parameters.
  * **key** : Active user's Redis session data key
  * **attributes** : Attributes list of Post API data
* First of all create `bodyData` with null Object for store body one bye one null body data.
* After this check `attribute` parameter's length.
* If length is not greater then 0 then return promise with null `bodyData` Object.
* Else get session data and default data from the Redis session data using `Redis.hmget()` function and Redis key of active user.
* Create a loop for the `attributes` array and get one by one attributes.
* Check attribute's type, If attribute's type is "custom" then add attribute's name as a key and attribute as a value in the `bodyData` Object.
* If attribute type is "attribute" then check its value from the session data. If value is no null then add attribute's name as key and checked session data as a value in the `bodyData` Object.
* Same process for the all the attributes value.
* In final resolve the promise with prepared `bodyData` Object.
* If any kind of error occurring in whole process then reject the promise with `error`.

## requestForPostAPI()

* This function prepare the options for the request and call the URL of defined url of post API using defined Method of post API and creates its request responses logs.
* This function return new promise. And Function accept the following parameters.
  * **reqOption** : This object has the following fields of Post API data.

    |Fields| Descriptions |
    |------|-----|
    | url | Post API Request URL |
    | method | Post API Request method |
    | headers | Post API Request Defined headers data |
    | data | Prepared Body data Object for the post API |

* First of all the get body of `reqOption` Object and assign to `data` variable and prepared `options` Object with the following key and values.
  
  |Fields| Descriptions |
  |------|-----|
  | uri | Post API Request URL |
  | method | Post API Request method |
  | headers | Null object |
  | timeout | Default defined request timeout for post API in config |

* After this check headers value of `reqOptions` object, If founded then prepared headers keys and values and added in the `options` Object.
* Also, Check `data` variable, If data is not undefined then add the following keys and values in the `options` object.

  |Fields| Descriptions |
  |------|-----|
  | json | By default value true |
  | body | Assign value of `data` Variable |
* Finally called `RequestPromise()` function of `request-promise` node module with `options` Object in try block. It successfully called then create its logs in the `postAPIRequestLog` named file and resolve the promise with response of request function.
* If any kind of error occurring in `RequestPromise()` function  then create logs in the `postAPIRequestErrorLog` named file and reject the promise with error.
