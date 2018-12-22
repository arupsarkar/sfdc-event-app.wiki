## * Salesforce is the publisher and the sfdc-event-app is the listener.

### Use case: Whenever an asset Status is "Obsolete" publish an event using process builder.

   * Login to the sfdc-event-app and click on the platform event which will be utilized by salesforce to publish an event. Clear the message broker component.

![List of PE](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+9.55.09+PM.png)

   * Create a platform event in salesforce org. You can name it anything which suits your use case. Screen shot below.

![Platform Event Configuration](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+8.18.09+PM.png)

   * Create a process builder to evaluate the condition in Asset object and then publish an event to the above platform event object.

![Process Builder Flow](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+9.12.09+PM.png)

   * Define Criteria.
![Define Criteria](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+9.13.48+PM.png)

   * Create an action.
![Create an PB action](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+9.18.09+PM.png)

   * After you activate the process builder, create an asset record, change the status to Obsolete, put in a description and save. It will fire the above PE (or whichever is selected in the process builder).

   * Toggle to the sfdc-event-app, messages will appear in the message broker as follows.

![Message broker](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+9.58.33+PM.png)

