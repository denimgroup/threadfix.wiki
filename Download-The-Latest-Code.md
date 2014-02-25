This walkthrough describes a method for getting a working copy of development ThreadFix.

## Disclaimer 

This code here has not gone through our full software testing process. These steps may produce an unstable build and produce databases that will be incompatible with future releases. **Use at your own risk**. To avoid losing data, **please make sure to back up your ThreadFix database before upgrading**.

## Instructions

### Setup 

You will need to have Maven and Git installed and available. Downloads are at these links: [Maven] (http://maven.apache.org/download.cgi) and [Git] (http://git-scm.com/downloads Git).

### Build the WAR

After installing those tools, execute:

{{{
git clone https://github.com/denimgroup/threadfix
cd threadfix
mvn clean install –DskipTests
}}}

You will then have the new WAR file in threadfix-main/target/threadfix-2.0FINAL-SNAPSHOT.war. Rename threadfix-2.0FINAL-SNAPSHOT.war to threadfix.war to maintain the /threadfix url.

### Update the Package 

* Download the 2.0 zip
* Unzip
* Replace the war in the tomcat/webapps folder with the war we made earlier. If there's a threadfix folder, delete that too.
* Follow the instructions for updating the database [DatabaseUpgradeInstructions here] under Zip Package Upgrade. *This step is not necessary if you are not importing data.*
* Start tomcat with threadfix.bat / sh as usual.

### Conclusion 

ThreadFix should now be running with the latest code at localhost, port 8080. Feedback on these instructions or bugs in development ThreadFix would be much appreciated. Please file bugs with the revision number at https://github.com/denimgroup/threadfix/issues and we'll take a look as soon as possible.

-----

### If you're interested in another topic, here are some links:   

Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)

Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)

Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)

ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   

Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)

Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)