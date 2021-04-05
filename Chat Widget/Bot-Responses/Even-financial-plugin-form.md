# Even financial form

## Introduction

- When user has company related to loan functionality then they want to integrated this form in story for get better facility to its user.
- This filled form of user and based on the user data it will return best offer of loan in response data.
- If user want to used even-financial-form then they want enabled the even financial plugin.

## How it works?

- When current triggered interaction's bot responses has `even-financial-form` type response then we're processing like [Flow diagram of Even financial form plugin](#flow-diagram-of-even-financial-form-plugin).
- There are the following options are used in even-financial-form.
  - `currentBotResponse`
    - This key stored current bot responses id in session data. Once form's all the question are completed then using this id we get other bot responses from bot responses collection.
  - `currentBotResponseInx`
    - This key stored current bot response index in session data. When this plugin form completed then based on the bot responses id and this index id we will fetch other bot responses and return them.
  - `currentPluginForm`
    - This key stored current returned section form data of even financial plugin. Based on this data validated the filled form data of user.
  - `pendingForms`
    - This key stored pending sections form of even financial plugin. Based on the this form array items fetch first form and return in `currentPluginForm` data.
  - `currentLifespan`
    - This key is stored users current lifespan.
  - `currentScore`
    - This key is stored users current watson score.
  - `currentPluginFormSectionInx`
    - This key is used for stored current section form index in session data. Using this index value we can fetch next form information from `pendingForms`.
  - `filledFormData`
    - This key is used for stored filled form data in session data. When all section forms are completed then this data used for called the even-financial API. And get loan offers based on this given information.
  - `currentInteraction`
    - This key is used for stored current triggered interaction id which return by watson assistance. This id used for get next bot responses after this response.
  - `inCompleteResponse`
    - This key is used for stored current uncompleted bot response type. For used to identifies current incomplete bot responses and its next process.

## Bot response Object

```json
{
    "error" : {
        "notAgreedTerms" : {
            "type" : "text",
            "value" : "Terms and Conditions are not accepted by you so we couldn't processed to next."
        },
        "validation" : "Please enter valid information",
        "plugin" : "No offer found for you"
    },
    "values" : [],
    "delay" : 0,
    "order" : 1,
    "responseType" : "even-financial-form",
    "filters" : [],
    "form" : [
        {
            "options" : [],
            "question" : "What is your first name?",
            "attribute" : "firstName",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 1,
            "responseType" : "text"
        },
        {
            "options" : [],
            "question" : "What is your last name?",
            "attribute" : "lastName",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 2,
            "responseType" : "text"
        },
        {
            "options" : [],
            "question" : "What is your email address?",
            "attribute" : "email",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 3,
            "responseType" : "text"
        },
        {
            "options" : [],
            "question" : "What is your current cell phone number ?",
            "attribute" : "workPhone",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 4,
            "responseType" : "text"
        },
        {
            "options" : [],
            "question" : "What is your date of birth?",
            "attribute" : "dateOfBirth",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 5,
            "responseType" : "date"
        },
        {
            "options" : [],
            "question" : "What is your social security number?",
            "attribute" : "ssn",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 6,
            "responseType" : "text"
        },
        {
            "options" : [],
            "question" : "What is your current postal address?",
            "attribute" : "address1",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 7,
            "responseType" : "text"
        },
        {
            "options" : [],
            "question" : "What is your city?",
            "attribute" : "city",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 8,
            "responseType" : "text"
        },
        {
            "options" : [{}],
            "question" : "What is your state?",
            "attribute" : "state",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 9,
            "responseType" : "options"
        },
        {
            "options" : [],
            "question" : "What is your current postal zipcode?",
            "attribute" : "zipcode",
            "section" : "personalInformation",
            "sectionOrder" : 1,
            "questionOrder" : 10,
            "responseType" : "text"
        },
        {
            "options" : [{}],
            "question" : "What is your property status?",
            "attribute" : "propertyStatus",
            "section" : "mortgageInformation",
            "sectionOrder" : 2,
            "questionOrder" : 1,
            "responseType" : "options"
        },
        {
            "options" : [{}],
            "question" : "What is your education level?",
            "attribute" : "educationLevel",
            "section" : "educationInformation",
            "sectionOrder" : 3,
            "questionOrder" : 1,
            "responseType" : "options"
        },
        {
            "options" : [{}],
            "question" : "What type of graduation degree you have ?",
            "attribute" : "graduateDegreeType",
            "section" : "educationInformation",
            "sectionOrder" : 3,
            "questionOrder" : 2,
            "responseType" : "options"
        },
        {
            "options" : [],
            "question" : "Which one university attended by you for graduation?",
            "attribute" : "universityAttended",
            "section" : "educationInformation",
            "sectionOrder" : 3,
            "questionOrder" : 3,
            "responseType" : "text"
        },
        {
            "options" : [{}],
            "question" : "What is your current employment status?",
            "attribute" : "employmentStatus",
            "section" : "financialInformation",
            "sectionOrder" : 4,
            "questionOrder" : 1,
            "responseType" : "options"
        },
        {
            "options" : [{}],
            "question" : "What is your employment pay frequency?",
            "attribute" : "employmentPayFrequency",
            "section" : "financialInformation",
            "sectionOrder" : 4,
            "questionOrder" : 2,
            "responseType" : "options"
        },
        {
            "options" : [],
            "question" : "What is your current estimated annual income?",
            "attribute" : "annualIncome",
            "section" : "financialInformation",
            "sectionOrder" : 4,
            "questionOrder" : 3,
            "responseType" : "text"
        },
        {
            "options" : [{}],
            "question" : "What is your purpose for loan?",
            "attribute" : "purpose",
            "section" : "loanInformation",
            "sectionOrder" : 5,
            "questionOrder" : 2,
            "responseType" : "options"
        },
        {
            "options" : [],
            "question" : "How much you want as a loan amount?",
            "attribute" : "loanAmount",
            "section" : "loanInformation",
            "sectionOrder" : 5,
            "questionOrder" : 3,
            "responseType" : "text"
        },
        {
            "options" : [{}],
            "question" : "What is your current estimated credit score?",
            "attribute" : "providedCreditRating",
            "section" : "creditInformation",
            "sectionOrder" : 6,
            "questionOrder" : 1,
            "responseType" : "options"
        },
        {
            "options" : [{}],
            "question" : "I agree to be contacted by <a href=\"https://evenfinancial.com/terms-of-service/\">Even Financial</a> and its partners at the telephone number(s) I have provided above to explore personal loan offers, including contact through automatic dialing systems, artificial or pre-recorded voice messaging, or text message. I understand my consent is not required as a condition to purchasing any goods or services from anyone.",
            "attribute" : "tcpaLanguage",
            "section" : "legalInformation",
            "sectionOrder" : 7,
            "questionOrder" : 1,
            "responseType" : "options"
        }
    ],
    "resultResponse" : [
        {
            "values" : [],
            "isImageUrl" : true,
            "elements" : [
                {
                    "buttons" : [
                        {
                            "type" : "postback",
                            "title" : "Select offer",
                            "value" : "true"
                        },
                        {
                            "type" : "postback",
                            "title" : "No, Thanks",
                            "value" : "false"
                        }
                    ]
                }
            ],
            "responseType" : "horizontal-card"
        }
    ],
    "postAPI" : "",
    "buttons" : [],
    "elements" : [],
    "attributes" : [],
    "askQuestion" : []
}
```

## Flow diagram of Even financial form plugin

```mermaid
graph TD

Start --> receiveUserInput["Received User Input"]
receiveUserInput --> checkInCompleteResponse("Check inCompleteResponse")
checkInCompleteResponse --> |Even financial plugin| manageFormSectionInRedis("manageFormSectionInRedis()")
checkInCompleteResponse --> |Else Based on the user input get bot response and send to user| prepareResponses("prepareResponses()")
prepareResponses --> |Find even-financial-form responses type from bot responses| findAndProcessResponse["Find and Process Responses"]
findAndProcessResponse --> |When reach even-financial-form type bot response| getPluginDetails{"Get plugins details"}
getPluginDetails --> |True| pluginActive("Plugin is active")
getPluginDetails --> |False| pluginInActive("Plugin is in-active")
pluginInActive --> |Return error message| pluginFailed("Plugin failed with error message")
pluginFailed --> socketIoSendMessage("SocketIO.sendMessage()")
pluginActive -->|Sort forms fields based on the question and section order| sort("Sort forms fields")
sort -->|Called the manageFormSectionInRedis function which return current message| manageFormSectionInRedis("manageFormSectionInRedis()")
manageFormSectionInRedis -->|Called the prepareFieldsOfForm function which prepare form message and return it| prepareFieldsOfForm("prepareFieldsOfForm()")
prepareFieldsOfForm--> socketIoSendMessage
manageFormSectionInRedis --> |Prepare default options data and default failure message objects| currentPluginForm{"Check current section form"}
currentPluginForm --> |If found Validate the user answer| validateFormField("validateFormField()")
currentPluginForm --> |Else get all other remaining messages| getNextBotResponse("getNextBotResponse()")
validateFormField --> |Check all validate forms input data| checkResOfValidateAns{"Check response of validate answer"}
checkResOfValidateAns --> |If valid then add answer in session data| AddAnsInSessionData("addAnsInSessionDataForPostAPI()")
checkResOfValidateAns --> |Send current form which was last send| manageFormSectionInRedis
AddAnsInSessionData --> |Get next section form data and replace with current form| manageFormSectionInRedis
AddAnsInSessionData --> |check next section from found then send | nextSectionForm{"Next section form"}
nextSectionForm --> |If next section form found then added in messages array| messages("Array of message")
messages --> |Send message to user with default defined delay in config| socketIoSendMessage
nextSectionForm --> |Else remove `currentPluginForm` flag| removeCurrentPluginFormFlag("Remove `currentPluginForm` flags")
removeCurrentPluginFormFlag --> |When this function called that time even-financial-form is completed| processForFormSubmitAndFetchResponse("processForFormSubmitAndFetchResponse")
processForFormSubmitAndFetchResponse --> |Send filled form data on the external API| postDataOnExternalAPI("Called postDataOnExternalAPI() function")
processForFormSubmitAndFetchResponse --> |Process on the even financial plugin's response| processForEvenFinancialResponse("Called processForEvenFinancialResponse() function")
processForEvenFinancialResponse --> |Send prepared messages of loan result are send to user|messages
processForFormSubmitAndFetchResponse --> |Check noResult key of response is true| getNextBotResponse
getNextBotResponse --> |Append messages in old messages Array and return| messages
socketIoSendMessage --> Stop
```

- Descriptions :
  - When this user send the message and this message response has even-financial plugin then first of all we check `inCompleteResponse` key of session data. If this key has `even-financial-form` as a value then called `handleEvenFinancialPluginForm()` function. Else based on the user input get bot response and send message.
  - In `handleEvenFinancialPluginForm()` function check current section form.
  - If current section form not found then get next bot response and return it else validate form input data using `validateFormField()` function which user filled in form.
  - After check `validateFormField()` function response. If valid key of response is true then add answer in session data and get next form data from `pendingForms`. Else prepare forms message using called `prepareFieldsOfForm()` function with `currentPluginForm` and plugin type then return it to user.
  - After validated form inputs added in filledForm of session data. Then check next bot response using `manageFormSectionInRedis()` function and updates keys data of session data related to this plugin.
  - Then after check next bot response value returned by `manageFormSectionInRedis()` function and `prepareFieldsOfForm()` function with next section form and plugin type then return it to user.
  - If next bot response value is null then called `processForFormSubmitAndFetchResponse()` function. and wait for its response value.
  - This function return messages that add with old messages array and send to the client.
  - If responses has even-financial-form type bot response while fetch responses based on the users inputs then get plugin information of story admin. If plugin is active then sort the forms and called `manageFormSectionInRedis()` function that return first section form  in response. Also called `prepareFieldsOfForm()` function that prepare message and send to the user.
  - If plugin is in-active then plugin failed and get next bot responses and send to the client.

## manageFormSectionInRedis()

- This function is used to manage plugin form's section as queue in Redis session data. Its return new Promise.
- First of all, create `currentFormFields` variable with null array value.
- Then get updated pending queue form's fields using `filter()` function of the `options.pendingForms` array.

  ```js
  // Get remaining fields element after get current fields of from and remaining fields of form
  let questionQueue = options.pendingForms.filter((field) => {
      if (field.sectionOrder == options.currentPluginFormSectionInx) {
          currentFormFields.push(field);
      } else {
          return field;
      }
  });
  ```

- In this filter function check condition that current filed's section order is equal to `currentPluginFormSection` then add in `currentFromFields` else return field.
- After this create Object with following keys and its values.
  - pendingForms
  - currentScore
  - currentLifespan
  - currentPluginForm
  - currentPluginFormSectionInx
- There are the following keys add in `updatedData` Object If `currentPluginFormSection` is `1`.
  - filledFormData
  - currentInteraction
  - inCompleteResponse
  - currentBotResponse
  - currentBotResponseInx
- After this this Object values added in session data using `Redis.hmset()` function with user's redis keys and updateData. Then resolve Promise with `currentFormFields`.
- If any errors occurs during this process then create error log in log file and reject the promise with error.

## handleQuestionFieldOfForm()

- This function handles the forms fields and based on the response it will send message to the client. This function return new promise.
- In this function, first of all it will prepare default options object which and clone data in related instances.
- Then after check current section form available or not in session data. If false then called [getNextBotResponse()](#getNextBotResponse()) function and response data added in old `Messages` array. Else called [validateFormField()](#validateFormField()) function in loop.
- After validate user all the form's input check value of valid key of response. If valid false then add validation error message and current section form in old `Messages` array.
- During validation process check the current form field is `tcpaLanguage` then user input value replace with current question title.
- After this add user answer in session data using [addFilledFormInputInSession()](#addFilledFormInputInSession()) function.
- Called [manageFormSectionInRedis()](#manageFormSectionInRedis()) function and get next question from pending form fields array. Then stored in `nextQuestionData` instance.
- Then check `nextQuestionData` instance is not undefined or null then [prepareFieldsOfForm()](#prepareFieldsOfForm()) function. If null or undefined then remove `currentPluginForm` key from session data and called [processForFormSubmitAndFetchResponse()](#processForFormSubmitAndFetchResponse()) function.
- Which will called the even financial API and return message of even-financial result response or error message.
- All the response message of [processForFormSubmitAndFetchResponse()](#processForFormSubmitAndFetchResponse()) function assign to result and push result in `Messages` array.
- Then  check result has `noResult` flag true then called [getNextBotResponse()](#getNextBotResponse()) function and contact with `Messages` array.
- After of all these we will called [sendMessage()](./../Bot-Responses.md#sendMessage()).
- This function send all the prepared messages to client.  

## validateFormField()

- This function is used for validate the values based on the user's input with validation rules. Its returns new Promise.
- First of all, In this function create variable name `valid` with value false. Default return value of validation is false.
- Then after get validation rules and stored in `rules` variable based on the plugin type, section and filed from `plugin-forms-validations.js` file.
- First of all check rules and answer value is not undefined or not a null.
- After this based on the type from `rules` object and validate the value.
  - String
    - Check validation rule masking on the answer value then update the answer value.
    - Check validation for enum
    - Check type of answer is string
  - Number
    - When validation rule is for number then check number type and based on the number type check range of number
    - If number type is int32 then check answer is between from `0` to `4294967295`
    - Check type of answer is number
  - Date
    - When validation rule is for date then check answer format
- Then after resolve promise with valid and answer value.
- Any error occurring while this process reject promise with error.

## prepareFieldsOfForm()

- This function is used for prepare response message of section form. It's return new Promise.
- First of all in this function create `section` variable with null value and `newFields` variable with null array.
- After this create loop of `fields` and get `field` one by one. In this loop create common `messageObj` object with type and date keys and its values.
- After this based on the type add value in `messageObj` and push this object in `newFields` array.
- After complete loop resolve promise with `newFields` array.
- Any error occurring while this process create error log in log file and reject promise with error.

## addAnsInSessionDataForPostAPI()

- This function is used for add user's filled form data of the current section forms in filled form data of session data.
- In this function, first of all we add user input value in filled form data using `Object.assign()` function.
- After add value in session data using `Redis.hmset()` and resolve the promise.
- If any error occurring during this process then reject the promise and add log of error in file.

## getNextBotResponse()

- This function is used for get next bot responses using sessionData, interaction Id, story id and current bot response index values.
- This function return new `Promise`. So that we can call this function in async process.
- First of all we get controller file required cause of using this file we get next responses with prepared bot responses.
- Then called `getResponseFromDb()` function of controller file with Database connection, story id and interaction id. This function return bot responses then slice this data with current response index and fetch other responses.
- Then prepare message data of other responses using `prepareResponses()` function.
- Then called `removeUnnecessaryFlagsFromSession()` function that remove unnecessary keys from session data.
- After this resolve promise with prepared messages data.
- If any error occurring during this process then add log in log file and reject promise with error.

## processForFormSubmitAndFetchResponse()

- This function will send post request on the API of plugin with filled form data of plugins form and get responses if plugin is active else return error message.
- When function called we prepared array of message with default message as a error message in `messages` variable. Where error message is provided in plugin-form's response.
- After this get plugin information using type of plugin and stored in `currentBotResponse`. Also get plugin information from `config` variable and stored in `pluginInfo`.
- Now, check current section form's filed is `tcpaLanguage` and user answer is `flase` then resolve promise with `noResult` as a true and message array with error plugin failed while `widgetUserData.currentBotResponse.error.notAgreedTerms.type` is `text` else called [gotoAction()](#gotoAction) and return value concat with old message responses and resolve promise with concat messages.
- If current question is not `tcpaLanguage` then check plugin is active using status key of `currentBotResponse` object.
- When plugin is in-active then return error message that is inside of `currentBotResponse`.
- While plugin is active then we called [postDataOnExternalAPI()](#postDataOnExternalAPI()) function if `postAPI` is available in plugin form data.
- After called [requestForPlugins()](#requestForPlugins()) function with `options` data and widget json data of filled form data.
- If [requestForPlugins()](#requestForPlugins()) return response of plugin's API then based on the type called function.
- When plugin type is `even-financial` then called [processForEvenFinancialResponse()](#processForEvenFinancialResponse()) function with result of [requestForPlugins()](#requestForPlugins()) function, widget user data, plugin's type and process message options. Then after this function response added in `result` variable and resolve function with result.
- While [requestForPlugins()](#requestForPlugins()) function responses any error occurring then catch block handle error. It will in active the plugin and add error message with time. Also add error message in `messages` variable. then after all the process it will resolve promise with `messages` and `noResult` with true value.
- While plugin is in active then resolve promise with `messages` and `noResult` with true value.
- Reject promise with error if error occurring during whole process of in this function.

## sortBestOffer()

- This function sorting loan result in best to low offer.
- In this function, first of all we get max amount and stored in `max_amount` variable.
- Then get minimum monthly payment from loan result and stored in `min_monthly_payment` variable.
- After this filter the value based on the comparing value of amount with `max_amount` and value of meanMonthlyPayment with `min_monthly_payment`.
- Then after resolve promise with loan offer values.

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
- If any error occurring then add log in log file.
- After this resolve promise without any value.

## removeUnnecessaryFlagsFromSession()

- This function remove the following keys from session data which are created during even-financial-form type bot response.
  - pendingForms
  - currentScore
  - currentLifespan
  - currentPluginForm
  - currentPluginFormSectionInx
  - filledFormData
  - currentInteraction
  - inCompleteResponse
  - currentBotResponse
  - currentBotResponseInx
- This function return promise.
- Using user's redis key deletes all above keys from session data using `Redis.hdel()` function.
- If any error occurring then add log in log file.
- After this resolve promise without any value.
