# Filters for Bot response

## Index

1. [Introduction](#introduction)
2. [Types of Filter](#types-of-filter)
   - [Attribute](#attribute)
   - [Lifespan](#lifespan)
   - [Score](#score)
   - [Resolved query](#resolved-query)
   - [Trigger](#trigger)
   - [Time span](Time-span-filter.md)
3. [Flow for filters](#flow-for-filters)
   - [Flow of calling filter function](#flow-of-calling-filter-function)
   - [Flow of filter function](#flow-of-filter-function)
4. [Prepare rules object for Config Object](#prepare-rules-object-for-config-object)

## Introduction

- Filters allow you to decide when and if the bot responses and actions are shown to the users.
- Responses or actions will be shown to the users only if the criteria in the filters are met.
- You can maximum 10 filters apply on the single response.

## Types of filter

- There are following type of filters available for response of interaction in chatbot.com
  - Attribute
  - Lifespan
  - Score
  - Resolved query
  - Trigger
  - Time span

## Attribute

- There are two types of attributes: user attributes defined and ready to use default attributes.
- User attributes are related to user entities and system entities.
- You can assign custom attributes at any step of the scenario using set attributes action.
- You can use maximum 99 attributes in one interaction.
- There are following type of conditions available in this type of filters.
  
  | Conditions | Type | Rule |
  |---|---|---|
  | Equal | String | is |
  | Not equal | String | isNot |
  | Contains | String | contains |
  | Not contains | String | notContains |
  | Empty | Boolean | empty |
  | Greater than | Number | greater |
  | Less than | Number | less |
  | Greater than or equal | Number | greaterOrEqual |
  | Less than or equal | Number | lessOrEqual |
  | Longer than | Number | longer |
  | Shorter than | Number | shorter |

- There are following type of attributes default available in this type of filters.
  - default_avatar
  - default_name
  - default_email
  - default_id
  - default_city
  - default_country
  - default_ip
  - default_timezone
  - default_url
  - default_referrer
  - default_region
  - default_gender
  - default_language
  - default_real_name
- Structure of filter for this type is like following.
  
  ```js
  {
      "type": "attribute",
      "rule": "is",
      "value": "user",
      "alias": "default_name"
  }
  ```

## Lifespan

- Lifespan resets the conversation when the limit of unsuccessful interactions is reached.
- By default, lifespan is set to 2.
- You can set lifespan value in the range of 1 - 10 using following way to visit page.

  ```txt
  Main menu -> General Settings -> lifespan
  ```

- There are following type of conditions available in this type of filters.
  
  | Conditions | Type | Rule |
  |---|---|---|
  | Equal | String | is |
  | Not equal | String | isNot |
  | Greater than | Number | greater |
  | Less than | Number | less |
  | Greater than or equal | Number | greaterOrEqual |
  | Less than or equal | Number | lessOrEqual |

- Structure of filter for this type is like following.
  
  ```js
  {
      "type": "lifespan",
      "rule": "is",
      "value": "2"
  }
  ```

## Score

- You can decide how precisely your bot interprets what your client says by using Confidence Score.
- Confidence Score is a threshold that determines what the lowest matching score acceptable to trigger an interaction is. If the matching score falls below the confidence score, the bot will trigger fallback interaction, an interaction that asks the user to repeat the query.
- The default confidence score is set to 0.5. You can decide which value fits your story best. Confidence score must be in the range of 0 - 1, where 0 means 0%, 0.5 = 50% and 1 = 100%.
- There are following type of conditions available in this type of filters.
  
  | Conditions | Type | Rule |
  |---|---|---|
  | Equal | String | is |
  | Not equal | String | isNot |
  | Greater than | Number | greater |
  | Less than | Number | less |
  | Greater than or equal | Number | greaterOrEqual |
  | Less than or equal | Number | lessOrEqual |
  
- Structure of filter for this type is like following.
  
  ```js
  {
      "type": "score",
      "rule": "is",
      "value": "0.5"
  }
  ```

## Resolved query

- base the action on the user input
- There are following type of conditions available in this type of filters.

  |Conditions|Type|Rule|
  |---|---|---|
  | Equal | String | is |
  | Not equal | String | isNot |
  | Contains | String | contains |
  | Not contains | String | notContains |
  | Longer than | Number | longer |
  | Shorter than | Number | shorter |
  
- Structure of filter for this type is like following.
  
  ```js
  {
      "type": "resolvedQuery",
      "rule": "is",
      "value": "123"
  }
  ```

## Trigger

- determine triggers to activate bot responses and actions
- When user added trigger in interaction and user set this type of filter and set its value. And widget user click on the trigger button then only display which response is exact match with trigger value.
- There are following type of conditions available in this type of filters.
  
  | Conditions | Type | Rule |
  |---|---|---|
  | Equal | String | is |
  | Not equal | String | isNot |
  | Contains | String | contains |
  | Not contains | String | notContains |
  | Longer than | Number | longer |
  | Shorter than | Number | shorter |

- Structure of filter for this type is like following.
  
  ```js
  {
      "type": "trigger",
      "rule": "is",
      "value": "hii"
  }
  ```

## Time span

- When the user added the time-span type filter in the bot response with time-span value and its unit then add current bot response in the pending responses collection of central db and remove the current responses from the bot responses.  For more information [click here](Time-span-filter.md).
- Structure of filter for this type is like following.
  
  ```js
  {
      "type": "time-span",
      "unit": "minutes",
      "timespan": 20
  }
  ```

### Flow for filters

- Create structure for filters of bot response.
- Add conditions and operators related to conditions in config object.
- Create common function for all type of filters.
- Filters function called in `prepareResponses()` function of controller file while loop is executing.
- In this function we want to update `prepareResponses()` function.
  - Add filters function.
  - Add parameters for calling function.
  - Based on the conditions prepare bot responses using filters return value(If filters return true).
- Filters function check filter type and get conditions for fetch record from session data.
- Filter function called another function based th filter type and where it will find data from database and check it with conditions.

### Flow of calling filter function

```mermaid
graph TB
  Start --> getResponsesOnUserInput["getResponsesOnUserInput()"]
  getResponsesOnUserInput --> |Get user conversion id and passed in watson with user input as an example| watson["getBotResponse()"]
  watson --> |Based on the watson triggered interaction id find interaction| findInteraction["db.models.interaction.find()"]
  findInteraction --> GetRes["Get response and add context in redis data"]
  GetRes --> |Preparing bot response content| prepareResponses["prepareResponses()"]
  prepareResponses --> |Create loop of bot response| resLoop["Loop of Responses"]
  resLoop --> |Check filter length| checkFilterLength{"Length > 0"}
  checkFilterLength --> |True| filterFun["Filter Function"]
  filterFun --> |Check filter return value| checkFilterRes{"FilterResponse"}
  checkFilterRes --> |If false then continue loop| resLoop
  checkFilterRes --> |If true| switchCase
  resLoop --> |Based on the response type prepare response type| switchCase["Switch case"]
  switchCase --> text["Text"]
  switchCase --> image["Image"]
  switchCase --> button["Button"]
  switchCase --> QA["Quick replies"]
  switchCase --> card["Card"]
  switchCase --> carousel["Carousel"]
  text --> Object["Object"]
  image --> Object["Object"]
  button --> Object["Object"]
  QA --> Object["Object"]
  card --> Object["Object"]
  carousel --> Object["Object"]
  Object --> message["Append Object data in messages"]
  message --> |While response length not reached| resLoop
  message --> |Send message using Socket.io| sendMsg["Send response messages using Socket"]
  sendMsg --> Stop
```

### Flow of filter function

```mermaid
graph TB
  Start --> |Filter function called| filterFun["filterResponse()"]
  filterFun --> |Create filter Loop| filterLoop["Filter loop"]
  filterLoop --> |Check filter type| checkType["Check filter type using switch case"]
  checkType --> |Attributes| checkAttribute["Check Attributes using function"]
  checkType --> |Lifespan| checkLifespan["Check Lifespan using function"]
  checkType --> |Score| checkScore["Check Score using function"]
  checkType --> |Resolved query| checkResolveQuery["Check Resolved query using function"]
  checkType --> |Trigger| checkTrigger["Check Trigger using function"]
  checkAttribute --> |Return response| res{"Check response"}
  checkLifespan --> |Return response| res
  checkScore --> |Return response| res
  checkResolveQuery --> |Return response| res
  checkTrigger --> |Return response| res
  res --> |If True then check next filter while filter length is not reached| filterLoop
  res --> |If false then Break loop and return false| return["Return True/False"]
  res --> |When all filters return true| return
  return --> Stop
```

## Prepare rules object for Config Object

```js
{
  "Equal" : "is", // String
  "Not equal" : "isNot", // String
  "Contains" : "contains", // String
  "Not contains" : "notContains", // String
  "Empty" : "empty", // Boolean
  "Greater than" : "greater", // Number
  "Less than" : "less", // Number
  "Greater than or equal" : "greaterOrEqual", // Number
  "Less than or equal" : "lessOrEqual", // Number
  "Longer than" : "longer", // Number
  "Shorter than" : "shorter" // Number
}
```
