## Introduction 

This page describes how to transition a ThreadFix installation from version 1.2 or earlier to the 2.0 release.

*Please file an issue if anything goes wrong and we'll work with you to address the problem.*

## Upgrade from 2.0 or later to 2.1M1 or later

* Download the new package
* Restart the old tomcat to flush database changes
* Shut down the old tomcat server.
* Copy database/threadfix.script from the old install to the new one. Keep the old folder as a backup.
* Start the new server. A successful upgrade will have lots of ScannerMappingUpdater messages in the logs.

## Upgrade from before 2.0 to 2.0 or later

* Download and unzip the new ThreadFix package.
* Restart the old tomcat to flush database changes.
* Shut down the old tomcat server.
* Copy database/threadfix.script from the old install to the new one. Keep the old folder as a backup.
* Run update.sh or update.bat, depending on the platform. *NOTE: Please don't start the Tomcat server before running update.sh or update.bat. Doing so will mess up the database and you'll have to start from Step 4.*
* Start the new server. All your data should be there. If you are able to log in then the upgrade was successful.


*Please file an issue if anything goes wrong and we'll work with you to address the problem.*

-----
###If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)
