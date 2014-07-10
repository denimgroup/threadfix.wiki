This page outlines the ThreadFix Defect Tracker [tool] support

# Introduction 

ThreadFix currently supports five Defect Trackers: HP Quality Center, Jira [On Premise, On Demand], Microsoft TFS, Version One, and Bugzilla.

This support currently includes two functions. The first is to bundle and export ThreadFix vulnerabilities into the Defect Tracker defect format. The second is to pull the current status of the defect from the Tracker and update the ThreadFix vulnerabilities.

For more information on how to use a ThreadFix Defect Tracker visit the Configuration, Export Bugs and Import Defect Status from the Tracker sections of our [Getting Started Guide] (Getting-Started):

## Support Table 
| Scanner Name | Version | Under Development | Beta | Release | Vendor Certified |
| :----------- |:-------:| :----------------:| :---:| :------:| :---------------:|
| HP Quality Center | 11.52 | |  | ✔ | |
| Version One | | |  | ✔ | |
| Bugzilla | 4.2.1 | |  | ✔ | |
| Jira OnDemand | | |  | ✔ | |
| Jira OnPremise | | |  | ✔ | |
| Microsoft Team Foundation Server | 2012 | |  | ✔ | |


# Bugzilla 

Current Bugzilla support [4.2.1] was tested on both versions 3 and 4 and works for both of them, although feedback on real-world performance would be very valuable.

When ThreadFix asks for a Defect Tracker URL, be sure to give it a working RPC Bugzilla URL. This should look something like this:

http://bugzillaserveraddress:8080/bugzilla/xmlrpc.cgi

Here is the Bugzilla page:

http://www.bugzilla.org/

# Jira 

Current Jira support uses the Jira REST interface and may not work with older Jira installations. We tested it using an Atlassian-hosted instance.

Here is the Jira page:

http://www.atlassian.com/software/jira/

# Microsoft TFS 

ThreadFix [version 1.2 and newer] supports integration with Microsoft TFS 2012.  Click [**here**] (https://github.com/denimgroup/threadfix/wiki/Microsoft-TFS-Integration) to view step by step instructions for configuring Microsoft TFS as an associated defect tracker inside ThreadFix.

## Microsoft Windows 

Most of the time Windows will allow TFS to store data on the file system. If for some reason this doesn't work, the directory that TFS uses is C:\Users\UserName\AppData\Local\Microsoft\Team Foundation\4.0. It should be sufficient to create the Microsoft folder and make it writable by Java / Tomcat.

## Mac OS X 

Mac OS X also seems to allow TFS to write the files it needs by default. If not, creating the directory {$USER_RUNNING_TOMCAT_HOME}/Library/Application Support/Microsoft/ should fix it.

## Linux 

On Ubuntu the directory /usr/share/tomcat7/.microsoft will need to be created. This directory will need to be accessible by the tomcat7 user (sudo "chown tomcat7:tomcat7 .microsoft" should do it).

----
## If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)