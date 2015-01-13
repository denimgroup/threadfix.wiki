## Introduction 

This page describes how to transition a ThreadFix installation from version 1.2 or earlier to the 2.1 release.

*Please file an issue if anything goes wrong and we'll work with you to address the problem.*

## Upgrading to 2.1.x from version 2.0

* Download the new package
* Restart the old tomcat to flush database changes
* Shut down the old tomcat server.
* Copy database/threadfix.script from the old install to the new one. Keep the old folder as a backup.
* Start the new server. A successful upgrade will have lots of ScannerMappingUpdater messages in the logs.

## Upgrade to 2.1.x from any version older than 2.0

* Download and unzip the new ThreadFix package.
* Restart the old tomcat to flush database changes.
* Shut down the old tomcat server.
* Copy database/threadfix.script from the old install to the new one. Keep the old folder as a backup.
* Run update.sh or update.bat, depending on the platform. *NOTE: Please don't start the Tomcat server before running update.sh or update.bat. Doing so will mess up the database and you'll have to start from Step 4.*
* Start the new server. All your data should be there. If you are able to log in then the upgrade was successful.


*Please file an issue if anything goes wrong and we'll work with you to address the problem.*