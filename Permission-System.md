This page explains how to use and configure the ThreadFix permissions system

#  Introduction 

ThreadFix 1.1 includes a new system that allows for finer-grained control of users and permissions. First we'll talk about global permissions, then explain team and application-level permissions.

_Note: Permissions are not present in 2.0 milestone 1_

#  Permissions Model 

##  Editing Global Default Permissions 

To edit default permissions, click Configuration, then Configure Defaults. There are two fields here. 

The first, the checkbox controls whether users will be able to see all teams and applications by default. If the box is unchecked, the user must be given explicit permissions on the user edit page.

The second is a role drop-down. If the checkbox is checked, this field controls the permissions that users will get by default. The defaults are Administrator, User, and no role. Administrators have all permissions, and Users by default have no permissions. These roles can be edited to contain any mix of permissions for threadfix functions, so if you want your users to only be able to upload scans, edit the user role and check the box next to "Upload Scans". You can also define any additional roles you may want, allowing the permissions model to be fairly flexible. If no role is selected, the user will have read-only access to all teams and applications in threadfix.

##  Common use-cases with step-by-step guides 

##  Case 1: Team Manager 

In this case, we'll walk through configuring a user to perform administrative functions, but only for a team and its associated applications.

* First, create a new role (we'll call it Team Manager). We probably don't want this user to be able to reconfigure the entire system, so we won't just use Administrator for this task.
* Check all the boxes you want.  Manage Users, Manage API Keys, View Error Logs, and Manage Roles should probably stay unchecked.
* Go to the user edit screen.
* Uncheck Global Access.
* Click Add Permissions.
* Select the desired team.
* Select Team Manager in the role drop-down.
* Click Add Mapping
* Click Update User.

##  Case 2: Single-Application Scan Uploader 

I want to configure a user that can only see and upload scans to a single application.

* Create a role (call it something like Upload Only) in the configure Roles screens. Check the box next to Upload Scans.
* Edit the user (Manage Users / Edit). 
* Uncheck Global Access.
* Click Add Permissions
* Select the Team containing the application in the Team drop-down.
* Uncheck the All Apps checkbox.
* Check the box next to the desired application.
* Under Role, select Upload Only.
* Click Add Mapping.
* Click Update User.


-----
##If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)