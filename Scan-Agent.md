This page walks you through getting started with the ThreadFix Scan Agent, a brand new feature available in our ThreadFix Enterprise Edition.

# Introduction 

This is a brief introduction to the new feature, Scan Agent, for ThreadFix Enterprise. Below are details describing the basics of getting started and what is required for the feature. 
 _This will be updated as development continues. Check back here for updates pertaining to Scan Agent_

# Requirements
 * ThreadFix
  * Setup guide can be found [Getting Started] (Getting-Started]
  * Application with URL set
  * API key generated
 * Scan Agent v2.0M1
 * Supported Scanner

# Supported Scanners

 * [IBM Security AppScan Standard] (http://www-03.ibm.com/software/products/en/appscan-standard/)
 * [Burp Suite] (http://portswigger.net/burp/)
 * [OWASP Zed Attack Proxy] (https://code.google.com/p/zaproxy/)
 * [Acunetix Web Vulnerability Scanner] (http://www.acunetix.com/vulnerability-scanner/)
 * Support for additional scanners will be available later this year, sign up for our ThreadFix Newsletter [here] () to stay up to date on all the latest news and new features. 

# Details

The scan agent zip contains three components:
 * scanagent.jar
 * scanagent.properties
 * zapStarter.jar
_Note: All three components must be in the same directory for the scan agent to work properly._

#Usage

## Configure Threadfix

*{{{java -jar scanagent.jar -s}}}*

![scan_agent_tf_config2.png](http://wiki.threadfix.googlecode.com/git/scan_agent_tf_config2.png)

 * ThreadFix API Key can be generated in ThreadFix.
 * "Input working directory" refers to the directory that the scans will be written to.

## Configure Scanners

### OWASP Zed Attack Proxy

*{{{java -jar scanagent.jar -cs zap}}}*

![scan_agent_zap_config.png](http://wiki.threadfix.googlecode.com/git/scan_agent_zap_config.png)
 * When prompted "Input OWASP Zed Attack Proxy port" enter the port that is located at Tools->Options->Local Proxy. 

### Acunetix

*{{{java -jar scanagent.jar -cs acunetix}}}*
![ScanAgentAcunetixConfig.PNG]( http://wiki.threadfix.googlecode.com/git/ScanAgentAcunetixConfig.PNG)

## Queue Scan

Navigate to the application in ThreadFix that a scan should be queued up for.

![EmptyScanQueueTab.PNG](http://wiki.threadfix.googlecode.com/git/EmptyScanQueueTab.PNG)

Click the scan queue tab and click add new

![QueueZapScanAgent.PNG](http://wiki.threadfix.googlecode.com/git/QueueZapScanAgent.PNG)
![QueueAcunetixScanAgent.PNG](http://wiki.threadfix.googlecode.com/git/QueueAcunetixScanAgent.PNG)

Choose the scanner type

![QueuedScanAgent.PNG](http://wiki.threadfix.googlecode.com/git/QueuedScanAgent.PNG)

## Run scan agent

java -jar scanagent.jar -r

#Settings

In addition to the properties set during configuration, the scanagent.properties file contains additional fields that can be set by manually editing the file.

### Additional Scan Agent Properties
  * *scanagent.pollInterval*: time in seconds to wait between polling for new tasks
  * *scanagent.maxTasks*: max number of tasks that can be executed each time the scan agent is run

### Additional ZAP properties
  * *zap.maxSpiderWaitInSeconds*: time in seconds to wait for ZAP spider to complete
  * *zap.maxScanWaitInSeconds*: time in seconds to wait for ZAP scans to complete
  * *zap.spiderPollWaitInSeconds*: time in seconds between checks for the ZAP spider's progress
  * *zap.scanPollWaitInSeconds*: time in seconds between checks for the ZAP scan's progress
  * *zap.zapStartupWaitTime*: time in seconds to wait for ZAP to start

----
## If you're interested in another topic, here are some links:   
 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)