[[/img/ThreadFix_logo_col.gif]]

# Introduction 

We're really excited about some of the new features in ThreadFix 2.0.  Most of the plugins are available via our ThreadFix Community Edition, the scan agent plugin is available with our ThreadFix Enterprise Edition.  To compare features, please visit our [pricing page](http://www.threadfix.org/pricing). This document is meant to provide a starting point for those looking to implement and provide feedback on the new features in ThreadFix 2.0 Community/Enterprise Editions. [**CLICK HERE TO DOWNLOAD THREADFIX 2.0 COMMUNITY EDITION TODAY**](http://www.threadfix.org/download/)

Exciting new features included in ThreadFix 2.0 Community Edition:
 * **[Hybrid Analysis Mapping] (Hybrid-Analysis-Mapping-Configuration)**
 * **[Scanner plugins] (/Plugin-Downloads)**
 * **[IDE plugins] (/Plugin-Downloads)**

Exciting new features included in ThreadFix 2.0 Enterprise Edition:
 * **[Scan agent] (Scan-Agent)**
  * Current Supported Scanners include
    * IBM Security AppScan Standard
    * Burp Suite
    * OWASP Zed Attack Proxy
    * Acunetix Web Vulnerability Scanner

There are two types of plugins we've created for ThreadFix: **scanner plugins** and **IDE plugins**:

* **Scanner plugins** provide two main capabilities:

  * **Import application attack surface from ThreadFix** to seed spider/scan operations and hopefully allow the scanner to provide more thorough analysis. Please note that this requires the application to be configured in ThreadFix to allow for Hybrid Analysis Mapping (HAM) and is currently only available for Java/JSP and Java/Spring applications.

  * **Export the results of a scan directly into ThreadFix** This means that you do not have to save the file from the scanner to disk and then manually upload it to ThreadFix. This will work for any type of application you scan (independent of language or framework), although you have to pre-create the application in ThreadFix prior to scanning and uploading results.

* **IDE plugins** import results from ThreadFix and display markers at the lines of code where developers should look to start remediating identified vulnerabilities. Static scan results that are stored in ThreadFix come with built-in line-of-code information (because they were found by a static scanner). Dynamic scan results can also be mapped to source code locations by using the Hybrid Analysis Mapping (HAM) capabilities build into ThreadFix 2.0. Please note that HAM currently only supports Java/JSP and Java/Spring applications.

Currently scanner plugins are available for [**OWASP ZAP**](https://github.com/denimgroup/threadfix/wiki/Zap-Plugin) and for [**BurpSuite**] (Burp-Plugin).

Currently IDE plugins are available for [**Eclipse**](https://github.com/denimgroup/threadfix/wiki/Eclipse-IDE-Plugin) and for [**IntelliJ IDEA**](https://github.com/denimgroup/threadfix/wiki/Intellij-IDEA-Plugin).

# Housekeeping / FAQ

Here are some important notes and links (please keep an eye on this space as we may move some things around as the beta develops):

* **Where do I download the software?** Currently downloads are hosted at the old [Google Code downloads page](https://code.google.com/p/threadfix/downloads/list). In a week or so these will be moving to a new download facility, but for now this is where they live. We will have the latest/greatest for the main ThreadFix server and the associated plugins and the file naming should indicate the version. Currently the "2.0M1" builds are up there, but we will start releasing more frequent (daily or weekly) builds to reflect changes based on folks' feedback.

* **Where do I ask questions?** Please join the [ThreadFix Google Group](https://groups.google.com/forum/?fromgroups#!forum/threadfix) and post questions to that list. If you have questions that are sensitive in nature, please email Dan Cornell directly (dan@denimgroup.com) and those items will can be addressed offline. 

* **Where do I file bugs?** Please file them in the [GitHub issue tracker](https://github.com/denimgroup/threadfix/issues?state=open). Again - if there are sensitivity concerns, please feel free to email Dan Cornell directly (dan@denimgroup.com) and those items will can be addressed offline

* **But I want to build the software myself and submit pull requests!** First of all - you're my new favorite person. Thanks so much for your commitment to the [ThreadFix community](https://github.com/denimgroup/threadfix/wiki/Contributing-Organizations). Second of all, there is a little bit of housekeeping because we need to get a contributor agreement in place for folks contributing code (similar to contributing to MySQL or OpenStack). This is hopefully a pretty non-controversial document, but makes sure that everything is on the up and up so folks don't run into trouble later. Shoot me an please email Dan Cornell directly (dan@denimgroup.com) and we can address any questions/concerns and get you set up. We have some documentation about [how to set up the ThreadFix server development environment](https://github.com/denimgroup/threadfix/wiki/Environment-Setup) and are working on more. And if you have questions about environment setup please post them to the [Google Group](https://groups.google.com/forum/?fromgroups#!forum/threadfix).

# Setup Instructions

Here are instructions on how to set up and get started with various parts of ThreadFix. We will be evolving and improving these documents as we go along so if you have questions or suggestions please post them to the Google Group. If you get stuck on something please let us know because that is most likely a bug or a failure on our part to create good documentation. Feedback is the breakfast of champions.

* [**ThreadFix Server**](Getting-Started)
* [**Scan Agent**](Scan-Agent)
* [**Command-line HAM Client**](Endpoint-CLI)
* **Scanner Plugins**
  * [_OWASP ZAP Plugin_](Zap-Plugin)
  * [_Burp Plugin_] (Burp-Plugin)
* **IDE Plugins**
 * [_Eclipse_](Eclipse-IDE-Plugin)
 * [_IntelliJ IDEA_](https://github.com/denimgroup/threadfix/wiki/Intellij-IDEA-Plugin)

----
## If you're interested in another topic, here are some links:   
 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)
