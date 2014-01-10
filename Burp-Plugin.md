## Introduction 


This will be a walkthrough of the Threadfix Plugin for Burp Suite.

-----
If you're interested in another topic, here are some links:   
ThreadFix Plugins: [Zap Plugin](https://github.com/denimgroup/threadfix/wiki/Zap-Plugin)   
Importers supported by ThreadFix: [Dynamic Scanners](https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners](https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers)   
Types of Threadfix Defect Trackers: DefectTrackers   
WAFs supported by ThreadFix: [WafTypes](https://github.com/denimgroup/threadfix/wiki/Waf-Types)   
Description of ThreadFix vulnerability merging: [Vulnerability Merging](https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)   
Description of ThreadFix vulnerability format: [Threadfix Vulnerability Format](https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)

## First Steps

Download the latest build of Burp Suite application from http://portswigger.net/burp/   
Install and launch the application.

*PLACE HOLDER FOR IMG1*

## Install Threadfix Plugin

*PLACE HOLDER FOR IMG2*

Go to Extender tab > Add > choose threadfix-release-1.jar   
New ThreadFix tab will be presented and there are two buttons:
+ Threadfix: Import Endpoints   
+ Threadfix: Export Scan 

*PLACE HOLDER FOR IMG3*

## ThreadFix: Import Endpoints 
**Please ensure that the following are set up correctly in ThreadFix before continuing.**   
+ Team is setup and an Application is setup
+ The application is linked to its source code
+ API key is present  
If you are unsure about any of the above please visit the [Getting Started](https://github.com/denimgroup/threadfix/wiki/Getting-Started) page for more information.

*PLACE HOLDER FOR IMG4*

Choose ThreadFix: Import Endpoints   
The menu above should be displayed. Fill in the URL for ThreadFix and a corresponding API Key from ThreadFix. Choose the application from ThreadFix you would like to get endpoints from. Provide the URL for the application.  

*PLACE HOLDER FOR IMG5*

Burp will import endpoints from the source code, begin the spider by choosing Spider from Target tab.

*PLACE HOLDER FRO IMG6*

Burp will begin scanning, when the spider has finished scanning the host, and will show progress while scanning.   
Once the scan is complete you will be able to export this scan to ThreadFix.

## ThreadFix: Export Scan

Select ThreadFix(tab) -> Export Scan(button).  
Enter the correct URL and API key.  
Choose the application from those on ThreadFix.   
*PLACE HOLDER FOR IMG7*

A pop up should be displayed informing you that the export was successful.

*PLACE HOLDER FOR IMG8*

Check ThreadFix to verify that the scan was uploaded.

*PLACE HOLDER FOR IMG9* 