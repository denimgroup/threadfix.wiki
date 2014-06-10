Here are instructions for setting up Microsoft TFS as a defect tracker in ThreadFix:

1) On the Application Page, under the Action button, click Edit /Delete

![1](https://cloud.githubusercontent.com/assets/6164841/3236881/df33b192-f0e1-11e3-8f83-bb96b45f3078.jpg)

2) Click Set Defect Tracker on the Edit Application popup

 

3) Enter the [1] Defect Tracker name, [2] Defect Tracker URL, [3] select Microsoft TFS as the type, and then click Create Defect Tracker. ThreadFix validates the supplied URL

 

4) Select the designated defect tracker from the drop down, enter your Microsoft TFS credentials, click Get Product Names

 

5) Once the list of project has populated, select the target project, and click Add Defect Tracker

 

6) Users will be taken back to the Application Page, were they can [1] select the vulnerabilities they would like to submit to TFS as issues, [2] click Action > Submit Defect. 

 

7) On the Submit Defect popup, you can designate different parameters [component type, priority, status] add a custom title, and context or notes via the description field, and click Submit Defect

 

8) Users can then view and access bug information direct inside ThreadFix. Once a day ThreadFix pings TFS for status update, once the status changes, the color of the label will change (i.e. red = open, green = closed, etc). Clicking the bug label will take a user directly to the issue inside your instance of Microsoft TFS