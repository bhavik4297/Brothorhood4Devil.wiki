# Assign values to attributes

## Introduction

* In this documentation we understand about how we assign values to attributes during conversations based on matched entity from Watson.
* We're doing this process on file `/common/controller.chat.conversion.js`. This file has function named `updateParamsInRedis`, inside this function we're checking and assigning value to attributes.
* We're storing this attributes in our Redis database as session data of user and inside mongodb we're storing attributes in chat-history collection.

## How it works

* When we process user input on Watson, it'll return matched entity based on user input.

* We're checking first that watson returned any entity or not. If watson return matched entity then we'll go for assign value to attributes.

* Watson entity format is as per following :

```
"entities": [
    {
        "entity": "Vehicles",
        "location": [
            0,
            5
        ],
        "value": "Bikes",
        "confidence": 1
    }
]
```

* Here `entity` is name of entity detected in user input and `value` is detected entity's matched value.

* At the time of using entity for interaction we're storing data in our interaction as per following :

 ```
"parameters" : [
    {
        "entity" : "Vehicles",
        "alias" : "vehicle-attr"
    }
]
```

* Here entity is name of `entity` to be used for interaction and `alias` is a name of attribute to store value of entity.


* Now we're checking first that detected interaction on user input has used entity or not, If used then we'll get `parameters` field from interaction.

* After that we're processing this `parameters` field and find entity from this field which is returned by Watson. If we get matched entity in `parameters` field then we'll assign matched entity's value to `alias` field of `parameters`.

* For example watson returned entity `Vehicles` and we found `Vehicles` entity in `parameters` field then we'll assign value `Bikes` to alias `vehicle-attr`.

* We're storing this attributes in our Redis database for each widget-user session.