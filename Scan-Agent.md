[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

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
 * Config file for scanner

# Supported Scanners

 * [IBM Security AppScan Standard](http://www-03.ibm.com/software/products/en/appscan-standard/)
 * [Burp Suite](http://portswigger.net/burp/)
 * [OWASP Zed Attack Proxy](https://code.google.com/p/zaproxy/)
 * [Acunetix Web Vulnerability Scanner](http://www.acunetix.com/vulnerability-scanner/)
 * [WebInspect](http://www8.hp.com/us/en/software-solutions/webinspect-dynamic-analysis-dast/)
 * [Nessus](http://www.tenable.com/products/nessus-vulnerability-scanner)
 * [AppSpider](https://www.rapid7.com/products/appspider)
 * Support for additional scanners will be available soon. Sign up for our ThreadFix Newsletter [here](http://www.threadfix.org/news/newsletters/) to stay up to date on all the latest news and new features. 

#Usage

## Configure ThreadFix

`java -jar scanagent.jar -s`

![scan_agent_tf_config2.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan_agent_tf_config2.png)

 * ThreadFix API Key can be generated in ThreadFix.
 * "Input working directory" refers to the directory that the scans will be written to.

This process will udpate the 'scanagent.properties' file in your working directory to included the entered configuration information. If the file does not exist, it will be generated. There are additional properties which can be set or altered. For further information, consult the comments in the 'scanagent.properties' file, or see the bottom of this page under 'Settings'.

## Configure Scanners

### Creating config file

This file is created in order for the scanner to have access to an appropriate login sequence, and other relevant data for scanning an appl9ication.

##### Base Setup for Each Scanner (Except Nessus)

 1. Connect scanner to application URL (ZAP and Burp require proxy setup). 
 2. Configure login sequence for URL if necessary.
 3. Crawl/Spider the site. Let this process finish. Make sure that the endpoints look correct.
 4. If scanner automatically kicks off crawling/scanning, pause/stop the scanner once the scanning process has  begun.
 5. Save the state of the scanner. There are two ways to name a config file.
	* `<scanner>.scanagtcfg`, where <scanner> can be one of the following: zap, burp, appscan, acunetix, or webinspect. **The name must be all lower-case or ThreadFix will not recognize the file.**
	* In the next version of ThreadFix, any file name can be used. The user will be able to select any document attached to the application as the configuration file.

  _Note: ZAP will output a series of files. These files should be compressed into a .zip file. Then if you want, you can rename to `zap.scanagtcfg`._  
  _For an Acunetix configuration file, choose the 'Save Scan Results' option and change the name of the resulting file to `acunetix.scanagtcfg`._
 6. Upload the config file under the 'Files' tab on the application page in your active ThreadFix instance. 

##### Setup for Nessus

1. Create a text configuration file with any name, such as `config.txt`.
2. The file only needs to contain the following line, `scanName=<The name of the Scan in Nessus>`.
3. Upload the config file under the 'Files' tab on the application page in your active ThreadFix instance.

### Configuring Scanner
There are two ways to setup scanners:

	* `java -jar scanagent.jar -cs`, then Scan Agent will display a dialog for you to choose Scanner.

![scan-agent-nessus-config1.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan-agent-nessus-config1.png)
	
	* `java -jar scanagent.jar -cs <Scanner Name>`. Below are details for each scanner.
 
### OWASP Zed Attack Proxy

`java -jar scanagent.jar -cs zap`

![scan_agent_zap_config.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan_agent_zap_config.png)
 * When prompted "Input OWASP Zed Attack Proxy port" enter the port that is located at Tools->Options->Local Proxy. 

### Acunetix

`java -jar scanagent.jar -cs acunetix`

![ScanAgentAcunetixConfig.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/ScanAgentAcunetixConfig.png)

### IBM Security AppScan Standard

`java -jar scanagent.jar -cs appscan`

![scan_agent_appscan_config.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan_agent_appscan_config.png)

### Burp Suite

`java -jar scanagent.jar -cs burp`

![scan_agent_burp_config.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan_agent_burp_config.png)

### WebInspect

`java -jar scanagent.jar -cs webinspect`

![scan_agent_webinspect_config.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan_agent_webinspect_config.png)

### Nessus

`java -jar scanagent.jar -cs nessus`

![scan-agent-nessus-config2.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/scan-agent-nessus-config2.png)

## Queue Scan

Navigate to the application in ThreadFix that a scan should be queued up for.

![EmptyScanQueueTab.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/EmptyScanQueueTab.png)

Click the scan agent task tab and click add new task

![QueueWebInspectScanAgent.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/QueueWebInspectScanAgent.png)

Choose the scanner type

![QueueWebInspectScanAgent2.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/QueueWebInspectScanAgent2.png)

Choose or upload new the scanner config file. This step will not be necessary if you uploaded config file with name format `scanner.scanagtcfg`, ThreadFix will automatically attach this config file to Scan Queue Task for you.

![QueuedScanAgent.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/QueuedScanAgent.png)

## Schedule Scan

Navigate to the application in ThreadFix that a scan should be scheduled up for. This will tell ThreadFix to create new Scan Queue Task everyday or every week.

![EmptyScanScheduleTab.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/EmptyScanScheduleTab.png)

Click the scheduled scan tab and click schedule new scan

![ScheduleWebInspectScanAgent.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/ScheduleWebInspectScanAgent.png)

Choose the scanner type

![ScheduleWebInspectScanAgent2.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/ScheduleWebInspectScanAgent2.png)

Choose or upload new the scanner config file. This step will not be necessary if you uploaded config file with name format `scanner.scanagtcfg`, ThreadFix will automatically attach this config file to Scan Queue Task for you.

![ScheduledScanAgent.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/scan_agent/ScheduledScanAgent.png)

## Run scan agent

`java -jar scanagent.jar -r`

#Settings

In addition to the properties set during configuration, there are other fields in `scanagent.properties` that can be modified by manually editing the file.

### Additional Scan Agent Properties
  * `scanagent.pollInterval`: time in seconds to wait between polling for new tasks
  * `scanagent.maxTasks`: max number of tasks that can be executed each time the scan agent is run

### Additional ZAP properties
  * `zap.maxSpiderWaitInSeconds`: time in seconds to wait for ZAP spider to complete
  * `zap.maxScanWaitInSeconds`: time in seconds to wait for ZAP scans to complete
  * `zap.spiderPollWaitInSeconds`: time in seconds between checks for the ZAP spider's progress
  * `zap.scanPollWaitInSeconds`: time in seconds between checks for the ZAP scan's progress
  * `zap.zapStartupWaitTime`: time in seconds to wait for ZAP to start