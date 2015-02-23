This is a walkthrough of the ThreadFix Plugin for Burp Suite.

-----

## First Steps

Download the latest build of Burp Suite application from http://portswigger.net/burp/  
 
Install and launch the application.

## Install ThreadFix Plugin

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_1.png)

Go to Extender tab > Add > choose threadfix-release-1.jar   

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_2.png)  

New ThreadFix tab will be presented and there are two buttons:
+ ThreadFix: Import Endpoints   
+ ThreadFix: Export Scan 

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_3.png)

## ThreadFix: Import Endpoints 
**Please ensure that the following are set up correctly in ThreadFix before continuing.**   
+ Team is setup and an Application is setup
+ The application is linked to its source code
+ API key is present  
If you are unsure about any of the above please visit the [Getting Started](https://github.com/denimgroup/threadfix/wiki/Getting-Started) page for more information.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_4.png)

Choose ThreadFix: Import Endpoints   
The menu above should be displayed. Fill in the URL for ThreadFix and a corresponding API Key from ThreadFix. Choose the application from ThreadFix you would like to get endpoints from. Provide the URL for the application.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_5.png)  
![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_6.png)  

Burp will import endpoints from the source code, begin the spider by choosing Spider from Target tab.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_7.png)

Burp will begin scanning, when the spider has finished scanning the host, and will show progress while scanning.   
Once the scan is complete you will be able to export this scan to ThreadFix.

## ThreadFix: Export Scan

Select ThreadFix(tab) -> Export Scan(button).  
Enter the correct URL and API key.  
Choose the application from those on ThreadFix.   
![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_5.png)

A pop up should be displayed informing you that the export was successful.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_8.png)

Check ThreadFix to verify that the scan was uploaded.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_9.png) 