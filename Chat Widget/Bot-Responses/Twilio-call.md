# Twilio call

## Index

- [Description](#Description)

## Description

- Twilio call type bot response is enable while `Twilio call` plugin added by admin in account. This type response is create buttons for the call-now action. When the user click on the button then used get the call from the number and when user pick up the phone then call connected with representative. Also user got the message of call connect and call completed in the conversion window.

## Limitations

- If user input the wrong number then user will not get any phone call and in the chat conversion he got the message that told that representative are busy.
- This response used in single interaction at single time.

## How its work?

- When the `twilio-call` type bot response found in the `prepareResponses()` function of the `controller.chat.conversion.js` file.
- First of we call the `checkTwilioCallPlugin()` function using user session data and response data. Its return true and false value for the validation of the `twilio-call` response and then added in `messageObject` object with `failed` as a key.
- After check the `failed` key value of the `messageObject` object. If true then `messageObject` pushed in the prepared responses messages and called `prepareCallNowButtons()` function with `response` object which returns object of button type response.
- If `failed` is false the add `failed` as a true and `error` as a the following message in the `messageObject` object. Then after pushed in the prepared responses messages.
  > Twilio call plugin may be disable or deleted so we can not process for twilio-call type bot response.
- If any error occurring then add `failed` as a true and `error` as a error in the `messageObject` object. Then after pushed in the prepared responses messages.

### checkTwilioCallPlugin()

- This function return new promise and it will accept the following parameters.

  |Parameter|Type|Description|
  |-----|-----|-----|
  |response|Object|Twilio-call type response|
  |sessionData|Object|User session data|

- Create try catch block in the promise function.
- Using the db connection of session data, Now get the representative information form the `representative_team` collection with `findOne()` function and populating data of plugin from the `plugins` collection.
- Returned responses of the `findOne()` function assigned to the result and get the plugin information from the result.
- Plugin information assigned to the `plugin` variable. Now check plugin is active or not.
- If active then resolve promise with false value. If in-active or plugin record not found then resolve the promise with true value.
- During above process if any error occurring then reject the promise with error.

### prepareCallNowButtons()

- This function return new promise and it will accept the `response` object as parameter.
- First of creates try-catch block.
- In try block, Create `responseObject` with the following fields.
  - **type** : 'button'
  - **data** : new date
  - **title** : Title of the `response` object
  - **delay** : Dalay of the `response` object
- After this create loop and prepare button object with the following keys and values.
  - **type** : 'posback'
  - **value** : Value of current button's title
  - **action** : Action of current button's action with encrypt string.
- Updated button array added in the `responseObject` with buttons as a key.
- After this resolve the promise with `responseObject` object.
- If any error occurring during this process the reject the promise with error.

## Response JSON

```json
{
  "values": [],
  "filters": [],
  "buttons": [
    {
      "action": {
        "type": "call-now",
        "representative": "5ed79a6ed6a4d34246ae7e21"
      },
      "title": "Please, Click here !!"
    }
  ],
  "elements": [],
  "attributes": [],
  "askQuestion": [],
  "form": [],
  "resultResponse": [],
  "delay": 2000,
  "order": 3,
  "responseType": "twilio-call",
  "title": "To call conneted with our representative team",
  "numberAttribute": "user_mobile"
}
```

## Call now action

- Call now action create call between user and representative using after the decrypt the action of clicked button.
- Call now action buttons object like the following as like normal button object.

```json
{
  "type": "button",
  "date": "2020-06-05T13:31:06.837Z",
  "title": "Click on the button for call conneted with our representative team",
  "delay": 2000,
  "buttons": [
    {
      "title": "Help-center",
      "action": "eyJ0eXBlIjoiY2FsbC1ub3ciLCJyZXByZXNlbnRhdGl2ZSI6IjVlZDc5YTZlZDZhNGQzNDI0NmFlN2UyMSIsInZhbHVlIjoidXNlclBob25lTnVtYmVyIn0=",
      "type": "postback",
      "value": "Help-center"
    }
  ]
}
```

- Call now action has the following information as a encrypted string.
  - **type** : "call-now"
  - **representative** : Selected representative's id
  - **value** : Attribute of User's phone number
- First of all, when user click on the button and then called `getResponsesOnUserInput()` function .
- It will based on the user input or action get the responses.
- While the click on the button and this button has action then decrypt the action.
- Now, check the action's type is `call-now` then called the `processForCallNowAction()` function with session data and `action` object and assign its response to `botResponses` object in the try-catch block.
- If any error occurring then create logs and add call-now action failed message in the responses of the `botResponses` Object.

### processForCallNowAction()

- This function returns new promise with responses or error. This function accept the following parameters.
  
  |Parameter|Type|Description|
  |-----|-----|-----|
  |action|Object|Call now action object|
  |options|Object|Its has session data, companyId etc.|

- In the promise function create try-catch block and create `responses` variable for send back responses array. This array has the following keys and values.
  - **responseType** : "call-now",
  - **order** : 0
  - **delay** : 0
  - **filter** : null array.
- After this get the representative information form the `representative_team` collection using the following filter conditions, populating the plugin and assigned number info and its response assign to `representative` variable.
  - **_id** : representative fields of the action parameter
  - **status** : "active"
  - **deleted** : "false"
- Now, Check representative details, If its undefined then resolve the promise with `call-now` action failed and the following text type response.
  > All representatives are currently busy, please try after some time.
- If representative details is not undefined then assign plugin information of the `representative` Object to `plugin` variable.
- Check the `plugin` variable, If its not undefined and `status` of the `plugin` object is `active` then get the attribute value from the session data of user.
  - Create `callerId` using the `ObjectId()` function of `mongoose` node module.
  - Create `auth` using `encrypt()` function with string json of the session id and company id fields.
  - After this create `callUserData` for create `call_history` record.
  - Now prepare the `callOption` for the outbound call.
  - Then after require the `twilio` node module with calling default constructor using parameters like account sid and account auth.
  - Create call using the called `create()` function of Twilio's calls.
  - After successfully call created then updated the `responses` array. Add the following call information in the responses array.
    - **representativeName** : Representative's name
    - **representativeNumber** : Representative's phone name
    - **fromNumber** : Twilio phone number which assigned to the representative
    - **toNumber** : User's phone number
  - After this create a record of the user in the `call_history` collection using `callUserData` object.
  - Resolve the promise Object with `responses` as a key and `responses` array as a value.
- If `plugin` variable is undefined then resolve the promise with `call-now` action failed and the following text type response.
  > All representatives are currently busy, please try after some time.
- If any error occurring during whole process then resolve the promise with `call-now` action failed and the following text type response.
  > All representatives are currently busy, please try after some time.
