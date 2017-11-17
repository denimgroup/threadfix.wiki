[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This is a walkthrough of the ThreadFix Plugin for Burp Suite.

-----

## First Steps

Download the latest build of Burp Suite application from http://portswigger.net/burp/  
 
Install and launch the application.

## Install ThreadFix Plugin

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_1.png)

### Go to Extender tab > Add > choose threadfix-release-2.jar   

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_2.png)  

### A new ThreadFix tab will be presented with two buttons:
+ ThreadFix > Import Endpoints   
+ ThreadFix > Export Scan 

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_3.png)

## Import Endpoints 
**Please ensure that the following are set up correctly in ThreadFix before continuing.**   
+ A Team with an Application is setup
+ The Application is linked to its source code
+ You've created an API key and it is accessible

If you are unsure about any of the above please visit the [Getting Started](https://github.com/denimgroup/threadfix/wiki/Getting-Started) page for more information.

 1. **Choose the Threadfix tab then click Import Endpoints. The menu below should be displayed.**
 2. **Fill in the URL for ThreadFix and a corresponding API Key from ThreadFix.**

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_4.png)

 3. **Choose the application from ThreadFix you would like to get endpoints from.**

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_5.png)  

 4. **Provide the URL for the application.**
![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_6.png)  

Burp will import endpoints from the source code. Begin the spider by choosing Spider from the Target tab.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_7.png)

Burp will then begin scanning and will show its progress. Once the scan is complete you will be able to export this scan to ThreadFix.

## Export Scan

 1. Select ThreadFix(tab) -> Export Scan(button).  
 2. Enter the correct URL and API key.  
 3. Choose the application for you wish to export a scan to Threadfix.   

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_5.png)

 4. A pop up should be displayed informing you that the export was successful.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_8.png)

 5. Check ThreadFix to verify that the scan was uploaded.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/burp_plugin_9.png) 