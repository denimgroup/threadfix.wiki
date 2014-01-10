## Introduction 


This will be a walkthrough of the Threadfix Plugin for Burp Suite.

-----
If you're interested in another topic, here are some links:   

Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)

Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)

Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)

ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   

Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)

Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)

## First Steps

Download the latest build of Burp Suite application from http://portswigger.net/burp/   
Install and launch the application.

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin1.JPG]]

## Install Threadfix Plugin

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin2.JPG]]

Go to Extender tab > Add > choose threadfix-release-1.jar   
New ThreadFix tab will be presented and there are two buttons:
+ Threadfix: Import Endpoints   
+ Threadfix: Export Scan 

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin3.JPG]]

## ThreadFix: Import Endpoints 
**Please ensure that the following are set up correctly in ThreadFix before continuing.**   
+ Team is setup and an Application is setup
+ The application is linked to its source code
+ API key is present  
If you are unsure about any of the above please visit the [Getting Started](https://github.com/denimgroup/threadfix/wiki/Getting-Started) page for more information.

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin4.JPG]]

Choose ThreadFix: Import Endpoints   
The menu above should be displayed. Fill in the URL for ThreadFix and a corresponding API Key from ThreadFix. Choose the application from ThreadFix you would like to get endpoints from. Provide the URL for the application.  

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin5.JPG]]

Burp will import endpoints from the source code, begin the spider by choosing Spider from Target tab.

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin6.JPG]]

Burp will begin scanning, when the spider has finished scanning the host, and will show progress while scanning.   
Once the scan is complete you will be able to export this scan to ThreadFix.

## ThreadFix: Export Scan

Select ThreadFix(tab) -> Export Scan(button).  
Enter the correct URL and API key.  
Choose the application from those on ThreadFix.   
[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin7.JPG]]

A pop up should be displayed informing you that the export was successful.

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin8.JPG]]

Check ThreadFix to verify that the scan was uploaded.

[[https://raw2.github.com/denimgroup/threadfix/2.0M2/docs/wiki/img/burp-plugin9.JPG]] 