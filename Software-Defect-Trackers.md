[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This page outlines the ThreadFix Defect Tracker [tool] support

# Introduction 

ThreadFix currently supports five Defect Trackers:
 * [Bugzilla](http://www.bugzilla.org)
 * [HP Quality Center](http://www8.hp.com/us/en/software-solutions/quality-center-quality-management/)
 * [JIRA [On Premise, On Demand]](http://www.atlassian.com/software/jira/)
 * [Microsoft Team Foundation Server](http://www.microsoft.com/en-us/download/details.aspx?id=38185)
 * [Version One](http://www.versionone.com/)

This support currently includes two functions. The first is to bundle and export ThreadFix vulnerabilities into the Defect Tracker defect format. The second is to pull the current status of the defect from the Tracker and update the ThreadFix vulnerabilities.

For more information on how to use a ThreadFix Defect Tracker visit the [Configuration](https://github.com/denimgroup/threadfix/wiki/Getting-Started#configuring-a-defect-tracker), Export Bugs and [Import Defect Status](https://github.com/denimgroup/threadfix/wiki/Getting-Started#importing-defect-status-from-the-defect-tracker) sections in our [Getting Started Guide](https://github.com/denimgroup/threadfix/wiki/Getting-Started):

## Support Table 
| Scanner Name                            | Version | Under Development | Beta | Release | Vendor Certified |
| :-------------------------------------- |:-------:| :----------------:| :---:| :------:| :---------------:|
| [Bugzilla](#bugzilla)                   | 4.2.1   |                   |      |    ✔    |                  |
| [HP Quality Center](#hp-quality-center) | 11.52   |                   |      |    ✔    |                  |
| [Jira OnDemand](#jira)                  |         |                   |      |    ✔    |                  |
| [Jira OnPremise](#jira)                 |         |                   |      |    ✔    |                  |
| [Microsoft TFS](#microsoft-tfs)         | 2012    |                   |      |    ✔    |                  |
| [Version One](#version-one)             |         |                   |      |    ✔    |                  |

# [Bugzilla](http://www.bugzilla.org) 

Current Bugzilla support [4.2.1] was tested on both versions 3 and 4 and works for both of them, although feedback on real-world performance would be very valuable.

Note: The user in Bugzilla must be in the following groups:
* editbugs

# [JIRA](http://www.atlassian.com/software/jira/) 

Current JIRA support uses the JIRA REST interface and may not work with older JIRA installations. We tested it using an Atlassian-hosted instance.

Note: captcha cannot be enabled, and the JIRA user must have the following permissions:
* Browse Projects
* Create Issues
* Assign Issues

# [Microsoft TFS](http://www.microsoft.com/en-us/download/details.aspx?id=38185) 

ThreadFix [version 1.2 and newer] supports integration with Microsoft TFS 2012.

## Windows

Most of the time Windows will allow TFS to store data on the file system. If for some reason this doesn't work, the directory that TFS uses is `C:\Users\UserName\AppData\Local\Microsoft\Team Foundation\4.0`. It should be sufficient to create the Microsoft folder and make it writable by Java / Tomcat.

## Mac OS X 

Mac OS X also seems to allow TFS to write the files it needs by default. If not, creating the directory `{$USER_RUNNING_TOMCAT_HOME}/Library/Application Support/Microsoft/` should fix it.

## Linux 

On Ubuntu the directory `/usr/share/tomcat7/.microsoft` will need to be created. This directory will need to be accessible by the tomcat7 user. Run:

```bash
sudo chown tomcat7:tomcat7 .microsoft
```


# [Version One](http://www.versionone.com/) 

User must have the `team member` role in Version One.