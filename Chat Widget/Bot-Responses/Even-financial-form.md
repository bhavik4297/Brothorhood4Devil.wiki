# Even financial form

## Introduction

- When user has company related to loan then they want to integrated this form in story for get better facility to its client.
- This form filled form of client and based on the client data it will return best offer of loan in response data.
- If user want to used even-financial-form then they want enabled the plugin of even financial.

## How it works?

- When current triggered interaction's bot responses has `even-financial-form` type response then we're processing like [Flow diagram of Even financial form plugin](#flow-diagram-of-even-financial-form-plugin).
- There are the following options are used in even-financial-form.  
  - [pluginInComplete](pluginInComplete)
    - This flag is stored plugin is complete or not in session data while even-financial-form type bot responses occurred it become a true else always false until the even-financial-from is not reach or not completed. This flag is used for identifying that plugins form is processed during conversion.
  - [currentBotResponse](currentBotResponse)
    - This flag stored current bot responses id in session data. Once form's all the question are completed then using this id we get other bot responses from bot responses collection.
  - [currentLifespan](currentLifespan)
    - This flag is stored users current lifespan.
  - [currentScore](currentScore)
    - This flag is stored users current watson score.
  - [pluginFormResponseInx](pluginFormResponseInx)
    - This flag stored current bot response index in session data. When this plugin form completed then based on the bot responses id and this index id we will fetch other bot responses and return them.
  - [pendingFormQuestions](pendingFormQuestions)
    - This flag is stored pending question of even-financial-form.
  - [currentFormQuestion](currentFormQuestion)
    - This flag is stored current question of even-financial-form which is asked to user.
  - [formDetails](formDetails)
    - This flag is stored other form details like error's messages, bot response type, result response.
  - [filledFormData](filledFormData)
    - This flag is stored information of user which are filled by user in answers of questions.
- On `even-financial-form` flow, first we're calling [manageQuestionFieldsInRedis()](#manageQuestionFieldsInRedi()s) function of plugin-forms-response class from function `prepareResponses` of file `controller.chat.conversion.js`.
- Before the [manageQuestionFieldsInRedis()](#manageQuestionFieldsInRedis()) function called we check `pluginInComplete` flag is `true` then return error else we check plugin data using type of bot response. If plugin is in active then return error message else form question order and section of order set Then the [manageQuestionFieldsInRedis()](#manageQuestionFieldsInRedis()) function called.
- Then after of this response other responses are not send and first question send to user.
- When user input get in server side then check `pluginInComplete` flag. If true then called function [handleQuestionFieldOfForm()](#handleQuestionFieldOfForm)

## manageQuestionFieldsInRedis()

- This function is used for get next question and remove selected question from `pendingFormQuestions` of user's session.
- First of all this function create loop through each questions and find first question to ask user. Then get remaining questions elements after get current question from forms fields list array using slice.
- After this update current question and remaining question queue in Redis for current session user with following fields value and break the loop.
  - pluginInComplete
  - currentBotResponse
  - currentLifespan
  - currentScore
  - pluginFormResponseInx
  - pendingFormQuestions
  - currentFormQuestion
  - formDetails
  - filledFormData
- If any error occurring while this process then reject the promise and create log in file.

## handleQuestionFieldOfForm()

- This function handles the questions fields and based on the response it will send message to the client. This function return new promise.
- When this function is called it will send messages to client messages of responses from the processed data.
- In this function, first of all it will prepare default options object which and clone data in related instances.
- Then after check current form question available or not in session data. If false then called [getNextBotResponse()](#getNextBotResponse()) function and response data added in old `Messages` array else called [validateUserAnswer()](#validateUserAnswer()) function.
- After validate user answer check value of valid key of response. If valid false then add  validation error message and current question in old `Messages` array.
- If user answer validate then check the current question field is `tcpaLanguage` then user answer value replace with current question title.
- After this add user answer in session data using [addAnsInSessionDataForPostAPI()](#addAnsInSessionDataForPostAPI()) function.
- Called [manageQuestionFieldsInRedis()](#manageQuestionFieldsInRedis()) function and get next question from pending form fields array. Then stored in `nextQuestionData` instance.
- Then check `nextQuestionData` instance is not undefined or null then [prepareQuestionMessage()](#prepareQuestionMessage()) funcation. If null oe undefined then remove `currentFormQuestion` key from session data and called [processForFormSubmitAndFetchResponse()](#processForFormSubmitAndFetchResponse()) function.
- Which will called the even financial API and return message of even-financial result response or error message.
- All the response message of [processForFormSubmitAndFetchResponse()](#processForFormSubmitAndFetchResponse()) function assign to result and push result in `Messages` array.
- Then  check result has `noResult` flag true then called [getNextBotResponse()](#getNextBotResponse()) function and contact with `Messages` array.
- After of all these we will called [sendMessage()](./../Bot-Responses.md#sendMessage()).
- This function send all the prepared messages to client.

## getNextBotResponse()
- This function used for get other remaining responses based on the session data while plugin process complete or plugin API return error.
- When this function called then first of get all the function of `controller.chat.conversion.js` files and create object of class of this file.
- Using object of `controller.chat.conversion.js` file class get bot responses and prepared its messages.
- Remove the following fields from session data.
  - pluginInComplete
  - currentBotResponse
  - currentLifespan
  - currentScore
  - pluginFormResponseInx
  - pendingFormQuestions
  - currentFormQuestion
  - formDetails
  - filledFormData
- Prepared bot responses are returned in resolve function of promise.

## addAnsInSessionDataForPostAPI()
- This function is used for add answer of the question in forms data of session data based on the section and fields.
- In this function, first of all we add answer value in filled form data using section and field based.
- After add value in session data and resolve the promise.
- If any error occurring during this process then reject the promise and add log of error in file.

## processForFormSubmitAndFetchResponse()
- This function will send post request on the API of plugin with filled form data of plugins form and get responses if plugin is active else return error message.
- When function called we prepared array of message with default message as a error message in `messages` variable. Where error message is provided in plugin-form's response.
- After this get plugin information using type of plugin and stored in `pluginData`. Also get plugin information from `config` variable and stored in `pluginInfo`.
- Now, check current question is `tcpaLanguage` and user answer is `flase` then resolve promise with `noResult` as a true and message array with error and plugin failed while `widgetUserData.formDetails.error.notAgreedTerms.type` is `text` else called [gotoAction()](#gotoAction) and return value concat with old message responses and resolve promise with concat messages.
- If current question is not `tcpaLanguage` then check plugin is active using status key of `pluginData` object.
- When plugin is in active then return error message that is inside of `pluginData`.
- While plugin is active then we called [postDataOnExternalAPI()](#postDataOnExternalAPI()) function if `postAPI` is available in plugin form data.
- After called [requestForPlugins()](#requestForPlugins()) function with `options` data and widget json data of filled form data.
- If [requestForPlugins()](#requestForPlugins()) return response of plugin's API then based on the type called function.
- When plugin type is `even-financial` then called [processForEvenFinancialResponse()](#processForEvenFinancialResponse()) function with result of [requestForPlugins()](#requestForPlugins()) function, widget user data, plugin's type and process message options. Then after this function response added in `result` variable and resolve function with result.
- While [requestForPlugins()](#requestForPlugins()) function responses any error occurring then catch block handle error. It will in active the plugin and add error message with time. Also add error message in `messages` variable. then after all the process it will resolve promise with `messages` and `noResult` with true value.
-  While plugin is in active then resolve promise with `messages` and `noResult` with true value.
- Reject promise with error if error occurring during whole process of in this function.

## processForEvenFinancialResponse()
- This function is used for processing on the responses of even financial plugin  and prepared messages for user.
- In this function, first of all we check loan result like the following conditions.
  - If Loan result has more then 0 loan offers
    - Sort loan result's loan offers in best to low offer using [sortBestOffer()](#sortBestOffer()) function and stored in `loans` variable.
  - If Loan result has more then 0 special offers
    - Sort loan result's special offers in best to low offer using [sortBestOffer()] (#sortBestOffer()) function and stored in `loans` variable.
  - If Loan result has more then 0 pending Responses offers
    - Sort loan result's pending Responses offers in best to low offer using [sortBestOffer()](#sortBestOffer()) function and stored in `loans` variable.
  - Else
    - Then resolve promise with no offer found message as a error message and plugin form response executed successful.
- Then after check `loans` variable is not null or undefined. If false then resolve promise with no offer found message as a error message and plugin form response executed successful.
- If `loans` variable is not undefined then check length of `resultResponse` in plugin's form bot response is greater then 0. If false then resolve promise with no offer found message as a error message and plugin form response executed successful.
- If `resultResponse` length is greater than 0, Then start loop of resultResponses and based on the type generate loan result and using `prepareResponses()` function prepare message of loan offers for user.
- After this resolve promise with prepared messages of loan and `noResult` with true value.
- Resolve promise with with no offer found message as a error message and `noResult` with true value, if error occurring during whole process of in this function. 

## gotoAction()
- This function is used for perform goto type action when user click on the "Not agree" button in terms message and its response is goto action in even-financial-form type bot response.
- In this function, first of all get functions of `controller.chat.conversion.js` files and stored in `ChatConversationObject` variable.
- Then get interaction details using story and interaction id and stored `interactionDetails` variable using `ChatConversationObject.getInteractionFromDb()` function.
- After this add `gotoCalled` flag in session data of widget user and get bot responses using `ChatConversationObject.getResponseFromDb()` function.
- Called `ChatConversationObject.prepareResponses()` function and prepare messages of bot responses then concat with old message.
- Prepared message return in resolve promise.

## sortBestOffer()
- This function sorting loan result in best to low offer.
- In this function, first of all we get max amount and stored in `max_amount` variable.
- Then get minimum monthly payment from loan result and stored in `min_monthly_payment` variable.
- After this filter the value based on the comparing value of amount with `max_amount` and value of meanMonthlyPayment with `min_monthly_payment`.
- Then after resolve promise with loan offer values.

## postDataOnExternalAPI()
- This function is used for send filled form data of plugin on the post URL of plugin form's details of bot response.
- In this function, first of all required node module of `request-promise`.
- Create object type variable with name as a `options` and object value is following.
  - url
    - Post api url from form data of plugin type bot response.
  - json
    - Default value is true.
  - body
    - Filled form data of plugin.
- Called the post function of `request-promise` node module with `options`. This function get response of API and add log in log file.
- if any error occurring then add log in log file.
- After this resolve promise without any value.

## prepareQuestionMessage()
- This function is used for prepare response message.
- First of all in this function create common `message` object with type, delay and date.
- After this based on the type add value in `message`. Then resolve promise with `message`
- Any error occurring while this process reject promise with error.

## validateUserAnswer()
- This function is used for validating the answer for the question using answer's rules of question.
- First of all, In this function create variable name `valid` with value false. Default return value of validation is false.
- Then after get validation rules and stored in `rules` variable based on the plugin type, section and filed from `plugin-forms-validations.md` file.
- First of all check rules and answer value is not undefined or not a null.
- After this based on the type from `rules` object and validate the value.
  - String
    - Check validation rule masking on the answer value then update the answer value.
    - Check validation for enum
    - Check type of answer is string
  - Number
    - When validation rule is for number then check number type and based on the number type check range of number
    - If number type is int32 then check answer is between from 0 to 4294967295
    - Check type of answer is number
  - Date
    - When validation rule is for date then check test format
- Then after resolve promise with valid and answer value.
- Any error occurring while this process reject promise with error.

## Flow diagram of Even financial form plugin

```mermaid

graph TD

Start --> receiveUserInput["Received User Input"]
receiveUserInput --> checkPluginInComplete{"Check pluginInComplete Flag"}
checkPluginInComplete --> |True| handleQuestionFieldOfForm("handleQuestionFieldOfForm()")
checkPluginInComplete --> |false| prepareResponses("prepareResponses()")
prepareResponses --> |Find even-financial-form responses type from bot responses| findAndProcessResponse["Find and Process Responses"]
findAndProcessResponse --> |When reach even-financial-form type bot response| checkPluginInCompleteFlag{"check pluginInComplete flag"}
checkPluginInCompleteFlag --> |True| trueCheckPluginInCompleteFlag("Return multiple time same response type is not allow message in single interaction")
checkPluginInCompleteFlag --> |False| getPluginDetails{"Get plugins details"}
getPluginDetails --> |True| pluginActive("Plugin is active")
getPluginDetails --> |False| pluginInActive("Plugin is in-active")
pluginInActive --> |Return error message| pluginFailed("Plugin failed with error message")
pluginActive -->|Sort forms fields based on the question and section order| sort("Sort forms fields") 
sort -->|Called the manageQuestionFieldsInRedis function which return current message| manageQuestionFieldsInRedis("manageQuestionFieldsInRedis()")
manageQuestionFieldsInRedis--> |Then prepareQuestionMessage function which return prepared response message| prepareQuestionMessage("prepareQuestionMessage()")
prepareQuestionMessage --> messages
handleQuestionFieldOfForm --> prepareDefaultData("Prepare default options data and create")
prepareDefaultData -->|Check current question found in session data| currentFormQuestion{"Check current form question"}
currentFormQuestion --> |If found Validate the user answer| validateUserAnswer("validateUserAnswer()")
currentFormQuestion --> |Else get all other remaining messages| getNextBotResponse("getNextBotResponse()")
validateUserAnswer --> |Check validate function response| checkResOfValidateAns{"Check response of validate answer"}
checkResOfValidateAns --> |If valid then add answer in session data| AddAnsInSessionData("addAnsInSessionDataForPostAPI()")
checkResOfValidateAns --> |Send current messages which was last asked| prepareQuestionMessage
AddAnsInSessionData --> |Get next question field from form data and replace with current message| manageQuestionFieldsInRedis
manageQuestionFieldsInRedis --> |check next question found then send | nextQuestionData{"Next question"}
nextQuestionData --> |If next question found then added in messages array| messages("Array of message")
messages --> |Send message to client with default defined delay in config| socketIoSendMessage("SocketIO.sendMessage()")
nextQuestionData --> |Else remove `currentFormQuestion` flag| removeCurrentFormQuestionFlag("Remove `currentFormQuestion` flags")
removeCurrentFormQuestionFlag --> |When this function called that time even-financial-form is completed| processForFormSubmitAndFetchResponse("processForFormSubmitAndFetchResponse")
processForFormSubmitAndFetchResponse --> |Send filled form data on the external API| postDataOnExternalAPI("Called postDataOnExternalAPI() function")
processForFormSubmitAndFetchResponse --> |Process on the even financial plugin's response| processForEvenFinancialResponse("Called processForEvenFinancialResponse() function")
processForEvenFinancialResponse --> |Send prepared messages of loan result are send to client|messages
processForFormSubmitAndFetchResponse --> |Check noResult key of response is true| getNextBotResponse
getNextBotResponse --> |Append messages in old messages Array and return| messages
socketIoSendMessage --> Stop
```