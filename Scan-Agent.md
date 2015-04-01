This page walks you through getting started with the ThreadFix Scan Agent, a new feature available in ThreadFix Enterprise Edition.

# Introduction 

This is an introduction to the Scan Agent feature in ThreadFix Enterprise. Below are details describing the basics of getting started and what is required for the feature. 

# Requirements
 * Running instance of ThreadFix Enterprise (2.0 or newer)
  * Setup instructions can be found in our [Getting Started Guide](https://github.com/denimgroup/threadfix/wiki/Getting-Started)
  * Application with URL set
  * API key generated
 * ThreadFix Scan Agent jar
 * Supported scanner
 * `.scanagtcfg` file for scanner

# Supported Scanners

 * [IBM Security AppScan Standard](http://www-03.ibm.com/software/products/en/appscan-standard/)
 * [Burp Suite](http://portswigger.net/burp/)
 * [OWASP Zed Attack Proxy](https://code.google.com/p/zaproxy/)
 * [Acunetix Web Vulnerability Scanner](http://www.acunetix.com/vulnerability-scanner/)
 * Support for additional scanners will be available later this year, sign up for our ThreadFix Newsletter [here](http://www.threadfix.org/news/newsletters/) to stay up to date on all the latest news and new features. 

# Details

The scan agent zip contains three components:
 * `scanagent.jar`
 * `scanagent.properties`
 * `zapStarter.jar`

_Note: All three components must be in the same directory for the scan agent to work properly._

#Usage

## Configure ThreadFix

`java -jar scanagent.jar -s`

![scan_agent_tf_config2.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan_agent_tf_config2.png)

 * ThreadFix API Key can be generated in ThreadFix.
 * "Input working directory" refers to the directory that the scans will be written to.

This process will udpate the 'scanagent.properties' file in your working directory to included the entered configuration information. If the file does not exist, it will be generated. There are additional properties which can be set or altered. For further information, consult the comments in the 'scanagent.properties' file, or see the bottom of this page under 'Settings'.

## Configure Scanners

### Creating `.scanagtcfg` file

This file is created in order for the scanner to have access to an appropriate login sequence, and other relevant data for scanning an application.

##### Base Setup for Each Scanner

 1. Connect scanner to application URL (ZAP and Burp require proxy setup). 
 2. Configure login sequence for URL if necessary.
 3. Crawl/Spider the site. Let this process finish. Make sure that the endpoints look correct.
 4. If scanner automatically kicks off crawling/scanning, pause/stop the scanner once the scanning process has  begun.
 5. Save the state of the scanner as `scanner.scanagtcfg`, where scanner can be one of the following: zap, burp, appscan, or acunetix.  
  _Note: ZAP will output a series of files. These files should be compressed into a .zip file. Then the zip should be renamed to `zap.scanagtcfg`._
 6. Upload the `.scanagtcfg` file under the 'Files' tab on the application page in your active ThreadFix instance. 

### OWASP Zed Attack Proxy

`java -jar scanagent.jar -cs zap`

![scan_agent_zap_config.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan_agent_zap_config.png)
 * When prompted "Input OWASP Zed Attack Proxy port" enter the port that is located at Tools->Options->Local Proxy. 

### Acunetix

`java -jar scanagent.jar -cs acunetix`

![ScanAgentAcunetixConfig.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/ScanAgentAcunetixConfig.png)

## Queue Scan

Navigate to the application in ThreadFix that a scan should be queued up for.

![EmptyScanQueueTab.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/EmptyScanQueueTab.png)

Click the scan queue tab and click add new

![QueueZapScanAgent.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/QueueZapScanAgent.png)
![QueueAcunetixScanAgent.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/QueueAcunetixScanAgent.png)

Choose the scanner type

![QueuedScanAgent.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/QueuedScanAgent.png)

## Run scan agent

`java -jar scanagent.jar -r`

#Settings

In addition to the properties set during configuration, the `scanagent.properties` file contains additional fields that can be set by manually editing the file.

### Additional Scan Agent Properties
  * `scanagent.pollInterval`: time in seconds to wait between polling for new tasks
  * `scanagent.maxTasks`: max number of tasks that can be executed each time the scan agent is run

### Additional ZAP properties
  * `zap.maxSpiderWaitInSeconds`: time in seconds to wait for ZAP spider to complete
  * `zap.maxScanWaitInSeconds`: time in seconds to wait for ZAP scans to complete
  * `zap.spiderPollWaitInSeconds`: time in seconds between checks for the ZAP spider's progress
  * `zap.scanPollWaitInSeconds`: time in seconds between checks for the ZAP scan's progress
  * `zap.zapStartupWaitTime`: time in seconds to wait for ZAP to start