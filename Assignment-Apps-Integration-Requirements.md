We are excited that you will be integrating your app with the new Assignment Flow in Microsoft Teams! This makes it easier for educators to share your learning content with students.

The Assignment Integration is built on the **Channel Tabs Apps** in Teams. If you have already built this, you are almost there for supporting assignments. Since we are using a new functionality in Teams called Stage view, there are additional requirements for a JavaScript and Manifest version before enabling this in Assignments. Learn more below.

## Timeline
We are planning to roll this functionality for Partners Tenants by end of June. This allows you to try this out before we enable the feature for customers at the end of July.

## Requirements
Latest SDK JavaScript Version 
* The application needs to use SDK 1.9 or newer.  
* For SDK reference information see here 

Channel Tab App 
* Only Channel and Groups Tab Apps are supported for Assignments. 
* Find out more here on how to create Channel and Group Tab Apps. 

Mobile Support 
* The Assignment Apps will appear on Teams mobile clients. 
* The setSettings() configuration must have a value for the websiteUrl property. 
* To ensure optimal user experience, you must follow the guidance for tabs on mobile when creating your tabs. 
* Apps distributed through the Teams store have a separate approval process for mobile clients. 

Manifest Support 
* The Manifest Support for the application will need to be 1.6 or newer. 
* The developer updates the Manifest by resubmitting the app to the store with the updated manifest file. 

App Category in Manifest 
* The app categories that the App is published under, must include "Learning and Training" (Previously known as "Training and Tutorials").

## Stage View
When the application is launched from Assignments, it is launched in a new feature called Stage View. Stage View is a new UI component, which allows you to render the content that is opened in full screen in Teams. You can test your application in Stage view following the steps here [Tabs link unfurling and Stage View - Teams | Microsoft Docs](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/tabs-link-unfurling)

`**Tip**: You can use the Excel Workbook here [https://aka.ms/StageViewURL](https://aka.ms/StageViewURL) to generate a URL to quickly test your app in Stage View using your appid, contentURL and WebURL. ` 

## Best Experience 
To maximize the best user experience, this is what you need to do: 

Support SSO 
> Support [an authentication flow](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/authentication/auth-flow-tab?view=msteams-client-js-latest) for the application to allow for quick configuration for the educators creating the Assignment App and easy use for the Student using the Application inside Assignments. 

`**Note**: You need to support JavaScript 1.9 or newer in order to use SSO with Assignments.`

Support content selection in App Setup 
* When a teacher shares content with students to use, the educator selects a single quiz or piece of content to share. So instead of sharing a dashboard of quizzes, move to a model where a single quiz or content is selected. 
* To enable this, the educator should be able to select from his quiz/content as part of the installation process. 
* The configuration is done on the configuration page here [Create a configuration page - Teams | Microsoft Docs](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/create-tab-pages/configuration-page), where at the end you will get a content url that is shared with the student. 

Loading Indicator 
* If the main content of the page takes some time to load, consider using the Teams Loading Indicator to provide the user feedback. [Show a native loading indicator - Create a content page - Teams | Microsoft Docs](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/create-tab-pages/content-page#show-a-native-loading-indicator) 

