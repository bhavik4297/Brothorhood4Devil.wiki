# Process User Input On Watson

## Introduction

* In this documentation we understand about how we process user input on Watson, what watson will return and how we process watson response during a chat conversations.


## How it works

* When user start conversation by clicking on start conversation button we receive request at server side to start session of that user in Watson.
* First we start user's fresh session in Watson by triggering default welcome dialog. Default welcome dialog will be trigger when we pass blank message without any context.
* We're storing intent wise context in Redis. Whenever we got matched intent in Watson response we're storing context for matched intent along with matched intent's parent intent. If matched intent has no parent intent in that case we've set `$default.welcome` as parent.
* Now next time when we process user input on watson we'll send previous context along with user input. Based on user input watson will return matched intent,entities,dialogs, and context in response as per following example.

```
{
    "intents": [
        {
            "intent": "entity-intent-vehicle",
            "confidence": 0.8536424160003662
        }
    ],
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
    ],
    "input": {
        "text": "honda"
    },
    "output": {
        "generic": [
            {
                "response_type": "text",
                "text": "vehicle entity got"
            }
        ],
        "text": [
            "vehicle entity got"
        ],
        "nodes_visited": [
            "node_7_1568358272209" // Matched dialog id 
        ],
        "nodes_visited_details": [
            {
                "dialog_node": "node_7_1568358272209",
                "title": "vehicle entity",
                "conditions": "#entity-intent-vehicle"
            }
        ],
        "log_messages": []
    },
    "context": {
        "conversation_id": "cfa20cfe-03e7-42f2-92eb-f811d5b200c4",
        "system": {
            "initialized": true,
            "dialog_stack": [
                {
                    "dialog_node": "root"
                }
            ],
            "dialog_turn_counter": 1,
            "dialog_request_counter": 1,
            "_node_output_map": {
                "node_7_1568358272209": [
                    0
                ]
            },
            "branch_exited": true,
            "branch_exited_reason": "completed"
        }
    }
}
```

* From response we're taking `nodes_visited` array's first element which is id of dialog that watson triggered during conversations.
* Node visited id is dialog id of Watson and we've set that dialog id when we are create interaction. And we save bot responses with that id.
* We're finding bot responses for matched dialog id in our database. We've checked if we get data from database then process that data otherwise send blank message at client side.
* From database result of bot response we've checked condition, that matched bot response is not `anything_else(it means not fallback)` then send bot response at client side.
* If we get `anything_else` from bot response condition then first we've checked that watson returned matched intent then find context of matched intent's parent intent context from Redis that we've previously stored. Otherwise find default welcome intent's context from Redis and again send request to watson of user input with that context.
* After this request's checked watson returned dialog id in our database and if again we get `anything_else` in bot response result it means user input again goes to fallback dialog and send actual fallback interaction response to user otherwise send matched intent response to user.

* Following is the flow diagram for processing user input on Watson.

    **Flow Diagram processing user input on Watson**

    ```mermaid
    graph TD
    Start --> startSession{"User Exists Or Not"}
    startSession{"User Exists Or Not"} --> |No - Start session on Watson by sending blank message| StartSessionOnWatson["Start Session On Watson"]
    StartSessionOnWatson --> |Store Welcome Context In Redis| StoreContextInRedis["Store Context In Redis"]
    startSession{"User Exists Or Not"} --> |Yes| ReceivedUserInput["Received User Input"]
    ReceivedUserInput --> ProcessUserInputOnWatson("Process User Input On Watson")
    ProcessUserInputOnWatson --> ReceivedResponseFromWatson["Received Response From Watson"]
    ReceivedResponseFromWatson --> GetBotResponseFromDatabase["Get Bot Response From Database"]
    GetBotResponseFromDatabase --> botResponseDecision{"Found Bot Response"}
    botResponseDecision{"Found Bot Response"} --> |No| SendBlankMessage["Send Blank Message"]
    botResponseDecision{"Found Bot Response"} --> |Yes| fallbackDecision{"Fallback Response"}
    fallbackDecision{"Fallback Response"} --> |Immediately Goes To Fallback| SendFallbackResponse["Send Fallback Response"]
    fallbackDecision{"Fallback Response"} --> |No| SendBotResponse[Send Bot Response]
    SendBotResponse --> |Store Triggered Intent Context In Redis| StoreContextInRedis
    fallbackDecision{"Fallback Response"} --> |Yes| FundIntentFromWatson{"Found Intent From Watson"}
    SendBotResponse --> Stop
    SendBlankMessage["Send Blank Message"] --> Stop
    FundIntentFromWatson --> |No| SendFallbackResponse["Send Fallback Response"]
    SendFallbackResponse --> Stop
    FundIntentFromWatson --> |Yes| foundParentIntentContext{"Found Parent Intent Context"}
    foundParentIntentContext{"Found Parent Intent Context"} --> |No| getDefaultContext["Get Default Welcome Context"]
    foundParentIntentContext{"Found Parent Intent Context"} --> |Yes| getParentIntentContext["Get Parent Intent Context"]
    getDefaultContext["Get Default Welcome Context"] --> ProcessWithNewContext["Send User Input WIth New Context"]
    getParentIntentContext["Get Parent Intent Context"] --> ProcessWithNewContext["Send User Input On Watson With New Context"]
    ProcessWithNewContext["Send User Input On Watson With New Context"] --Send user input again in watson with new context--> ProcessUserInputOnWatson
    ```

    