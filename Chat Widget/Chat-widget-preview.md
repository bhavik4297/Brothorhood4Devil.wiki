# Chat widget preview

## Index

1. [Description](#description)
2. [Flow diagram of preview window work](#Flow-diagram-of-preview-window-work)


## Description

- This window only used for show preview of configuration in the chat window.
- This window show the actual preview of the widget window.

## Flow diagram of preview window work

```mermaid
graph TB
    Start -->|Menu > Plugins > Chat widget > Chat widget customization | customization["Edit widget"]
    customization -->|Save changed configuration in redis for the preview data| saveConfig["Save configuration"]
    saveConfig -->|Reload the iframe of widget window| reloadIframe["Reload iframe"]
    reloadIframe -->|Load preview|loadPreview["Update chat widget window"]
    loadPreview --> Stop

    Preview["Preview iframe"] -->|Onload of window|customFunction["Create instance for<br>previewCustomFunction class<br>of preview.custom.js file"]
    reloadIframe -.-> Preview
    customFunction -->|Called constructor| init["inti()"]
    init -->|Called the eventListerFunction| eventListerFunction["eventListerFunction()"]
    eventListerFunction -->|This will create event lister for iframe window| checkPreview{"Check<br>preview widget<br>flag is<br>true"}
    checkPreview -->|If true| getWidgetPreviewInformation["getWidgetPreviewInformation()"]
    getWidgetPreviewInformation -->|"Called API for get configuration"| getConfig["GET : /api/get-preview"]
    getConfig -->|"If successfully ajax will return data"| setConfiguration["setConfiguration()"]
    setConfiguration -.->|Based on the<br>widget preview screen<br>change UI elements| loadPreview
```

  - Above diagram we can see the flow of chat widget preview window iframe.
  - When user logged in the web application and go to customization screen of edit widget then change the configuration. It will save the preview in the redis data on change event of configuration elements.
  - After this reload the frame for the preview screen.
  - When iframe reload then it load `preview.custom.js` file class in the iframe window.
  - Then after called the functions in following list type.

  - **init()**
    - This function is constructor of custom functions class.
    - In this function create event lister for iframe window.
  
  - **eventListerFunction()**
    - This function get event data and based on the event data action perform in iframe.
    - If data has previewWidget field value is not undefined/null then  `getWidgetPreviewInformation()` function call.

  - **getWidgetPreviewInformation()**
    - This function called the get preview API details form the redis data and also get the quick tiles data from the story then create update the preview of window.
    - This function is called the `GET` ajax on the following path.
    
      ```
      http://<domain>/api/get-preview
      ```
    
    - Ajax called with the following headers.
      
      |Key| Description |
      |---|---|
      |Authorization| Get token from the local storage data |
    
    - Check response of ajax if response type is success then called **setConfiguration()**.
    - After this check the `widgetPreviewScreen` parameter value.
      - If value is `button`
        - Prepare UI for the widget buttons based on the widget screen.
      - If value is `welcomeScreen`
        - Prepare UI for the widget welcome screen.
      - If value is `chatContent`
        - Prepare UI for the chat content.
        - Prepare message content with current date and time value for the message.
        - For prepare current date and time called `getDateAndTime()` function.
        - Then called `loadConfiguration()` function.
        - Display input box.
    - If return error by ajax then return false.

  - **setConfiguration()**
    - Set configuration has following part of check conditions.
      * Button type
        - There are two type of buttons in widget configuration.
          - Square button
          - Circle button
        - First of all check button type, if square button then show only square button and hide circle button and add title between of button tag for square button.
        - If button is circle then hide square button and show circle button.

      * Add global values :
        - Add value of bot name, description, bot-status from configuration.

      * Check theme
        - There are two type of theme in widget configuration
          - Dark 
          - Light
        - If user set theme dark and then conversion screen background color is dark and welcome screen's body part background color set dark. Same things done for light theme.

      * Check Theme color
        - User can set any color from color platter for set background colour for widget button, user says message, top-bar of conversion screen and cover-image-div of welcome screen.
        - Every screen text color based on the theme color automatically selected and set in UI.

      * Check avatar enabled
        - IF bot avatar is enabled then show avatar of bot in welcome screen and with every message of bot response in conversion screen else remove image from welcome screen and image not added in every message.
        
      * Check Cover Image enabled
        - IF bot cover image is enabled then show cover image of bot in welcome screen else remove cover image from welcome screen.
        
      * Check white label
        - Check White label is enabled then show powered by link else remove powered by link.
        
      * Check quick tiles
        - Check quick tiles length is above of 0 then prepare the tiles html content based on the length. after this append in the welcome screen of widget window.
  
  - **loadConfiguration()**
    - This function is set configuration for bot response and add in web page variable.
    - It will check avatar is enabled and avatar value is found in configuration of widget then create html content.
  
  - **getDateAndTime()**
    - This function is used for get current date and time using moment calender function.
    