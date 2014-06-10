Here are instructions for setting up Microsoft TFS as a defect tracker in ThreadFix:

1) On the Application Page, under the Action button, click Edit /Delete

![1](https://cloud.githubusercontent.com/assets/6164841/3237276/7c95f5e0-f0e6-11e3-9c5f-13ac9d27cb7d.png)

2) Click Set Defect Tracker on the Edit Application popup

![2](https://cloud.githubusercontent.com/assets/6164841/3237237/0d95dee4-f0e6-11e3-9bf4-07d9397a359b.png)

3) Enter the [1] Defect Tracker name, [2] Defect Tracker URL, [3] select Microsoft TFS as the type, and then click Create Defect Tracker. ThreadFix validates the supplied URL

![3](https://cloud.githubusercontent.com/assets/6164841/3237302/da523e1e-f0e6-11e3-82e4-59cf462ebaa1.png)

4) Select the designated defect tracker from the drop down, enter your Microsoft TFS credentials, click Get Product Names

![4](https://cloud.githubusercontent.com/assets/6164841/3236910/264abf3a-f0e2-11e3-878a-ccf6487ff99c.jpg)

5) Once the list of project has populated, select the target project, and click Add Defect Tracker

![5](https://cloud.githubusercontent.com/assets/6164841/3236909/264073cc-f0e2-11e3-8bcc-e03897fa9a35.jpg)

6) Users will be taken back to the Application Page, were they can [1] select the vulnerabilities they would like to submit to TFS as issues, [2] click Action > Submit Defect. 

![6](https://cloud.githubusercontent.com/assets/6164841/3236911/2658c4b8-f0e2-11e3-9011-bab15be87201.jpg)

7) On the Submit Defect popup, you can designate different parameters [component type, priority, status] add a custom title, and context or notes via the description field, and click Submit Defect

![7](https://cloud.githubusercontent.com/assets/6164841/3236912/2658f06e-f0e2-11e3-85a3-77994d7eeb11.jpg)

8) Users can then view and access bug information direct inside ThreadFix. Once a day ThreadFix pings TFS for status update, once the status changes, the color of the label will change (i.e. red = open, green = closed, etc). Clicking the bug label will take a user directly to the issue inside your instance of Microsoft TFS

![8](https://cloud.githubusercontent.com/assets/6164841/3236913/26591652-f0e2-11e3-95fe-da5c61afddd6.jpg)