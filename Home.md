## How to test
[Your developer tenant (is in Ring 3.6 now)](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/dev-preview/developer-preview-intro#enable-developer-preview) is now enabled with the ability to add Apps to Assignments, you can attach the app by

Teacher

![](/microsoft/edu-assignments-apps-sample/blob/main/documentation/assignmentsappsample.gif)

Student

![](/microsoft/edu-assignments-apps-sample/blob/main/documentation/assignmentsappstudent.gif)

## Known issues
The below issues are shared for your awareness:

•	**Closing Stage View** - We open the Assignment in Teams Stage View. The current version will open the Stage View in a Teams Window, and when closed the student will have to select the Assignments again. We are rolling out a new Stage View functionality that will take the student back to the Assignment View to turn in the assignments.

•	**Device Approval** - If your app needs to use a Microphone or Camera, and you are testing this in the Web Version of Teams, you are currently not able to approve the access to those tools. We are rolling out a device approval for Stage View.

•	**Personal / Teams App** - We recommend you test out your application by first selecting a Team and then select the Assignments Apps from the General Channel. We are rolling out a fix for this to start directly from the Assignment app.
