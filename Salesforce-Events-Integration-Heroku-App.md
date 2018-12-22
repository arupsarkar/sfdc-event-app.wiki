### Salesforce platform events integration app.

***


## Purpose: 

Creating a platform event in salesforce is very easy just like creating a custom object, but behind the scene an event bus gets created. An event bus by nature is bidirectional, it is the responsibility of the application to play the role of a listener or publisher or both.

Over a period of time creating POC's or development from different orgs I was getting frustrated remembering the JSON's and api names of each platform event object, not to mention the datatypes, required or not. I thought there must be a better way to do it, after all it is all metadata driven.

I created this app from the fact that there is no need to remember JSON's or api's of any platform event anymore.

## Features

* OAuth is used to login to a salesforce org.
* Once the user is logged in, list of platform events available in the org is listed.
* Upon clicking on any platform event, it starts listening which shows up in the message broker component. User can also fill in data of that PE and click save to publish the event. Each field has the label and hint in sequence a) Required b) Datatype c) Length. Any business process which creates a platform event message, salesforce application sends 2 acknowledgements, they are as follows.

First Acknowledgement:

`{"id":"e00xx0000000001AAA","success":true,"errors":[]}`

Second Acknowledgement:

`{"schema":"Ff69dlZxVU_eEz8P-oyhHg","payload":{"Device_Id__c":"T123","CreatedById":"005f4000003PsbbAAC","Message__c":"Device is working well.","CreatedDate":"2018-12-22T00:33:46Z","Status__c":"Working","Some_Column__c":"This is a test message"},"event":{"replayId":153}}`

* Message broker component: The purpose of this component is to show all communication between this application and salesforce, it is more educational (if there is a question from customers show us the integration) to show the traffic. User can clear the log anytime by clicking on the Clear button.

## Usage (Who is it for?)

Anyone who is doing a POC can use this app to quickly listen or publish messages to platform events.



