# Set Attributes
## Introduction

* Set attributes functionality allows application to change and allocate the attribute value in between conversation it includes change value of a variable, allocate new value of a variable, remove value of a variable there are two types of attributes application manages one is `default` or `system attributes` another one is `user attributes` or `custom attributes`. These can be useful to take user data

## How It Works

* The Application has following Default Attributes

Default Attribues Or System Attributes

||||||
|--|--|--|--|--|
||defaultId|defaultAvatar|defaultName| |
||defaultCity|defaultState|defaultCountry||
||defaultReferer|defaultGender|defaultLanguage||
||defaultIp|defaultTimezone|defaultUrl|
||defaultEmail|defaultRegion|defaultRealName|
|||||

* Mainly this module can be used while setting bot responses where fields names are like `name` : it consist name of the variable, `action` : **set or remove** user can either action set to set or remove it means set to assign a value to the attribute and **remove** to remove value from a variable. and `value`  assign any value to the variable it can be anything.

### Setting Bot Response As `Set-attributes`.

**Structure of response**

	[{ 
	    values: [],
		delay: 2000,
	    order: 1,
        responseType: 'set-attributes',
        filters: [],
        buttons: [],
        elements: [],
        attributes:
	       [{name:'' , action:'' , value: '' },
	       {name:'' , action:'' , value: '' }] 
    }]

Above is the structure of how request is sent.

* These same structure will be stored in `bot_responses` collection of company database 

* When the request is sent attribute name will be stored in `stories` collection. It will be compared with `config.defaultStoryParameters` if attributes names are same then do not save otherwise store in collection.

* This procedure will be followed in four APIs of interaction.js listed below:

1.  `api/interaction/default/:id` - default bot response update API.
2.  `api/interaction/:id` - update whole interaction API.
3.  `api/interaction/fallback/:id` - update fallback API.
4.  `api/interaction/reference/:id` - update reference of interaction API.

### Processing Response of `set-attributes` 

* First of all **prepareResponses()** function will select case from switch menu according to **responseType**. There are following types of responses : `text`, `image`, `button`, `quick-replies`, `webhook`, `set-attributes`, `goto`, `card`, `carousel` . 

* When `set-attributes`  response type is identified that case will be triggered. **setAttributes()** function will be called  where two processes will run.

1. Session-Data, Default-Data, id will fetched from redis from its key using `hmget()` and temporary stored in variables. now if data empty then new object created otherwise one loop will process the response. One condition will check that if action is equal to `set` then one object will be appended with a name of attribute and its value. If action is `remove` then else case will create same object but value field will have blank string

- Again it will have one more condition that will check attribute name is not default attributes if its a default attribute then other object will be appended. Then both objects will be inserted into session.

2. Then the object that has default attributes will be updated in **widget_users** collection and resources field will be overwritten.
