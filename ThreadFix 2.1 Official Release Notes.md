[[/img/ThreadFix_logo_col.gif]]

# ThreadFix 2.1 Official Release Notes

[**Click here to download ThreadFix 2.1 Official Community Edition**](http://www.threadfix.org/download/)

**Highlights**
The ThreadFix team is proud to announce the release of ThreadFix 2.1 Community Edition. Our 2.1 release is jam-packed full system enhancements, a handful of new features and integrations, and we've also identified and fixed over 190 bugs.

Check out the [full list](https://github.com/denimgroup/threadfix/issues?q=milestone%3A%222.1+Milestone+1%22+milestone%3A%222.1+Milestone+2%22+milestone%3A%222.1+Release+Candidate+1%22+is%3Aclosed) of updates and fixes. 

Here are a few of the highlights:

**New Integrations:** in efforts to continue to expanding our comprehensive coverage of industry leading tools and technologies, ThreadFix now integrates with the following five [5] additional software assurance technologies:

| ID | Description |
| :-------------: |:-------------|
| [210](https://github.com/denimgroup/threadfix/issues/210) | Support for HP Quality Center |
[ 61](https://github.com/denimgroup/threadfix/issues/61) | Support for Version One |
[ 23](https://github.com/denimgroup/threadfix/issues/23) | Support for Cenzic/Trustwave Hailstorm |
[433](https://github.com/denimgroup/threadfix/issues/433) | Support for Checkmarx |
[569](https://github.com/denimgroup/threadfix/pull/569) | ThreadFix Community Contribution: Support for Riverbed ‘Stingray’ WAF |

**New Features:** to improve upon the ThreadFix experience, we’ve added the following new features and functionality:

| ID | Description |
| :-------------: |:-------------|
|[261](https://github.com/denimgroup/threadfix/issues/261) | Vulnerability Filtering |
| [281](https://github.com/denimgroup/threadfix/issues/281) | Expose Vulnerability Search through the REST API to enable advanced remote queries |
| [354](https://github.com/denimgroup/threadfix/issues/354) | Add the option for Saved Vulnerability Filters |

**System Enhancements:** we’ve taken the current features and improved upon them with several great system enhancements to existing functionality and integrations:

| ID | Description |
| :-------------: |:-------------|
|[511](https://github.com/denimgroup/threadfix/issues/511) | Ability to configure Remote Provider synchronization frequency |
|[525](https://github.com/denimgroup/threadfix/issues/525) | Ability to configure Remote Provider issue status update frequency |
|[585](https://github.com/denimgroup/threadfix/issues/585) | Improvements to the Zed Attack Proxy Importer |
|[584](https://github.com/denimgroup/threadfix/issues/584) | Improvements to the Qualys WAS Importer |
|[326](https://github.com/denimgroup/threadfix/issues/326) , [341](https://github.com/denimgroup/threadfix/issues/341) | Improvements to the Dependency Check Importer |
|[615](https://github.com/denimgroup/threadfix/issues/615) | Improvements to the Nessus Importer |
|[362](https://github.com/denimgroup/threadfix/issues/362) | Improvements to the WhiteHat Importer |
|[386](https://github.com/denimgroup/threadfix/issues/386) | Dynamic Defect Submission Form for HP Quality Center |
|[389](https://github.com/denimgroup/threadfix/issues/389) | Dynamic Defect Submission Form for Jira |
|[392](https://github.com/denimgroup/threadfix/issues/392) | Dynamic Defect Submission Form for Version One |
|[291](https://github.com/denimgroup/threadfix/issues/291) | Toggle Vulnerability Merging ON/OFF |
|[293](https://github.com/denimgroup/threadfix/issues/293) | Add Ability to Export to CSV and JSON |
|[343](https://github.com/denimgroup/threadfix/issues/343) | Add Ability to edit/map unmapped findings |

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