# Introduction 

This will be a walkthrough on configuring application in ThreadFix to take advantage of ThreadFix's Hybrid Analysis Mapping (HAM) capabilities. This allows for interactions such as:
* Better static-dynamic vulnerability merging
* Allowing scanners (OWASP ZAP and BurpSuite) to import application attack surface from ThreadFix prior to starting a spider/scan for increased coverage
* Allowing IDEs to import dynamic scan results as well as likely code locations into Integrated Development Environments (IDEs) (Eclipse and IntelliJ)

ThreadFix Hybrid Analysis Mapping (HAM) currently works for Java/JSP and Java/Spring applications. Support for additional languages and frameworks is planned. Source code can be imported from public git repositories or from local or network folder locations with additional source code access methods planned.

If you're interested in another topic, here are some links:

------------------------------------------

Setting up an application to take advantage of HAM involves pointing ThreadFix toward the source code and (optionally) telling ThreadFix what language and framework the application uses:
[[/docs/wiki/img/ThreadFix_HAM_Configuration.png]]