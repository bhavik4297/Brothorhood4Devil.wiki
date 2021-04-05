# Lifespan Variable Management

## Introduction

* It may happen that our chatbot doesn’t understand the user’s inquiry. Users can misspell words or use unpredicted words. We can set the value of lifespan to control the number of allowed failed matches. 

* We're doing this process on file `/common/controller.chat.conversion.js`. This file has function named `getResponsesOnUserInput`, inside this function we're managing value of `lifespan` variable.

## How it works

* On start of conversation, we're fetching lifespan value from company database and storing `lifespan` variable in our Redis database. We're storing lifespan value in other variable too named `defaultLifespan`. This variable hold default lifespan value which is set by company in their setting. We're doing this process on `chat-conversion` route's `widget-user/save` post API.

* When we process user input on Watson it returns matched intent. If user input not match with any interaction then we're decrementing a lifespan variable with 1. Every time user input goes to fallback we're decrementing a lifespan variable with 1.

* When user input match with any interaction then we're reset the lifespan value with its default value. We're setting lifespan default value from field `defaultLifespan`.

* As of now we're using this lifespan variable in bot response filter.
