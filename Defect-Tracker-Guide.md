[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

#Defect Tracker Guide (Using JIRA)  
## Setup Defect Tracker  
There are two steps that you must complete before submitting a defect from ThreadFix. First, create a defect tracker within ThreadFix. Second, attach that newly created defect tracker to an application of your choice.  The following instructions will be a guide covering those steps.  
  
### Create a Defect Tracker  

To set up Jira up as a defect tracker in ThreadFix navigate to the Defect Tracker page (see image below).  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_1.png)  

To create a defect tracker click the "Create New Tracker" button shown below.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_2.png)  

A **New Defect Tracker** modal will appear.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_3.png)

* The name field can be filled with any unique string under 50 characters.  
* The url will be checked upon creation. If the URL is malformed you will receive a “_URL is invalid_” error message. If the ThreadFix is unable to communicate with the Jira instance from a mistyped URL you will receive a “_URL is not associated with selected defect tracker_” message.  
* Ensure that the defect tracker type selected matches the type of the defect tracker you wish to create.  

### Attach Defect Tracker  
Now that a defect tracker has been created in ThreadFix, attach said defect tracker to an application using the following instructions.  

Navigate to the specific application detail page that you wish to attach your newly created defect tracker to. Once on the application detail page open the edit modal.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_4.png)  

Click the “Set Defect Tracker” button. This will open the “Add Defect Tracker Modal” (shown below).  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_5.png)  

Enter your Jira credentials here. After you credentials have been checked a new field of product names will be available to chose from (shown below). Select the appropriate product and click “Add Defect Tracker”.  

_NOTE: The Jira user associated with the above Jira credentials must have the following permissions in order to successfully submit defects._  
* Browse Projects   
* Create Issues  
*  Assign Issues  
* If the project doesn't allow non-assigned issues, at least one user must have the "Assignable User" permission.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_6.png)  

After the defect tracker has been added simply save your changes by clicking the “Save Changes” button in the Edit Application modal.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_7.png)  

## Submitting Defects  
In order to submit a defect to your newly created, and attached, defect tracker simply select the vulnerability and from the bottom “Action” menu select “Submit Defect”.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_8.png)  

A Submit Defect modal will appear.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_9.png)  
_Note: the above image my not reflect your submission modal as the fields are dynamically created._  

After you have filled in all the required and desired fields click “Submit Defect”. A success notification will appear at the top of the screen and if you expand the vulnerability again you should see a tag indicating that defect has been created.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_10.png)  
If you click on the defect link another window will open to the defect in Jira.  
![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_11.png)  

If the issue is closed in Jira you can request an update for the defects in ThreadFix on the application Detail page.  
![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_12.png)  

After the page has been refreshed you will see that the status of the defect is now closed.  
![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dt_jira_13.png)  