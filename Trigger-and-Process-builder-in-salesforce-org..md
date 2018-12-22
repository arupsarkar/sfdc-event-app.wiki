## * _Salesforce is the publisher and sfdc-event-app is the listener._

### Use case 1: Whenever an asset Status is "Obsolete" publish an event using process builder.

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

## * _Salesforce is the listener and the sfdc-event-app is the publisher._
### Use case 2: Create a lead in sfdc-event-app, it will create a lead record in salesforce.

   * Create a platform event which will will be utilized by the sfdc-event-app to publish a message and create the lead.

![Lead Platform Event](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+10.12.14+PM.png)

   * Create a trigger in salesforce on the platform event object after insert.

`trigger GenerateLeadFromExternalSystem on Lead_Generation_Bus__e (after insert) {

    List<Lead> newLeads = new List<Lead>();
    integer counter = 0;
    for(Lead_Generation_Bus__e newLead : trigger.new){
        counter++;
        System.debug(LoggingLevel.DEBUG, counter);
        newLeads.add(new Lead(
                            Company = newLead.Company__c , 
                            Email = newLead.Email__c , 
                            MobilePhone  = newLead.Mobile__c,
                            Status = newLead.Status__c,
                            FirstName = newLead.First_Name__c,
                            LastName = newLead.Last_Name__c)
                    );
    }    
    //save the result in database.
    Database.SaveResult[] srList = Database.insert(newLeads, false);
    // Iterate through each returned result
    for (Database.SaveResult sr : srList) {
        if(sr.isSuccess()){
            System.debug(LoggingLevel.DEBUG, '---> Successfully inserted Leads. New Lead Id - ' + sr.getId());
        }else{
            // Operation failed, so get all errors 
            for(Database.Error err : sr.getErrors()) {
                System.debug(LoggingLevel.ERROR, 'The following error has occurred.');   
                System.debug(LoggingLevel.ERROR, err.getStatusCode() + ': ' + err.getMessage());
                System.debug(LoggingLevel.ERROR, 'Lead fields that affected this error: ' + err.getFields());
            }
                
        }
    }
}`

   * Click on the above platform event in the sfdc-event-app. Fill in all the details and click Save.

![Event detail component](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+10.15.18+PM.png)

   * If it is a success, then check the lead getting created in salesforce, also verify the message broker with the following message.

`{"id":"e01xx0000000001AAA","success":true,"errors":[]}`

and

`{"schema":"NAoixzdiMFifSpMIXf0Ouw","payload":{"CreatedById":"005f4000003PsbbAAC","CreatedDate":"2018-12-22T03:23:09Z","Mobile__c":"9991112345","First_Name__c":"John","Status__c":"Open - Not Contacted","Company__c":"Sigma Inc","Last_Name__c":"Smith","Email__c":"jsmith@gmail1234.com"},"event":{"replayId":24}}`

![Lead in salesforce](https://s3.amazonaws.com/sfdc-event-app/salesforce/Screen+Shot+2018-12-21+at+10.30.21+PM.png)