This page Describes one method for getting a working copy of development ThreadFix.

# Disclaimer #

The code here has not gone through our full software testing process. These steps may produce an unstable build and could also produce databases that will be incompatible with future releases, so **please use at your own risk**. In the case of any unforeseen issues, **please make sure to backup copy your ThreadFix data prior to any upgrade**.

# Instructions 

## Setup ##

You will need to have Maven and Git installed and available. Downloads can be found at these links:
* [Maven] (http://maven.apache.org/download.cgi)
* [Git] (http://git-scm.com/downloads Git)

## Build the WAR 

Once those tools are installed, execute:

```
git clone https://github.com/denimgroup/threadfix.git -b 2.0M2
cd threadfix/threadfix-main/
mvn package –DskipTests
```

You will then have the new WAR file in threadfix/target/threadfix-0.0.1-SNAPSHOT.war. The name needs to be updated and will not change the 1.1 code inside. Rename threadfix-0.0.1-SNAPSHOT.war to threadfix.war.

## Update the Package 

  * Download the 2.0M1 zip [here] (https://code.google.com/p/threadfix/downloads/detail?name=ThreadFix_2_0M1.zip&can=2&q=#makechanges)
  * Unzip
  * Replace the war in the tomcat/webapps folder with the war we made earlier. If there's a threadfix folder, delete that too.
  * Follow the instructions for updating the database [DatabaseUpgradeInstructions here] under Zip Package Upgrade. *This step is not necessary if you are not importing data.*
  * Start tomcat with threadfix.bat / sh as usual.

## Conclusion ##

ThreadFix should now be running with the latest code at localhost, port 8080. Feedback on these instructions or bugs in development ThreadFix would be much appreciated. Please file bugs (with a revision number if possible) at https://github.com/denimgroup/threadfix/issues and we'll look at it as soon as we can.

-----
##If you're interested in another topic, here are some links:   
 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)