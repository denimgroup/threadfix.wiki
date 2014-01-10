We're really excited about some of the new features and are looking forward to the feedback you can provide. This document is meant to provide a starting point for those wishing to beta test and provide feedback on the new features in ThreadFix 2.0.

We have two types of plugins we've created for ThreadFix: **scanner plugins** and **IDE plugins**:

* **Scanner plugins** provide two main capabilities:

  * **Import application attack surface from ThreadFix** to seed spider/scan operations and hopefully allow the scanner to provide more thorough analysis. Please note that this requires the application to be configured in ThreadFix to allow for Hybrid Analysis Mapping (HAM) and is currently only available for Java/JSP and Java/Spring applications.

  * **Export the results of a scan directly into ThreadFix** This means that you do not have to save the file from the scanner to disk and then manually upload it to ThreadFix. This will work for any type of application you scan (independent of language or framework), although you have to pre-create the application in ThreadFix prior to scanning and uploading results.

* **IDE plugins** import results from ThreadFix and display markers at the lines of code where developers should look to start remediating identified vulnerabilities. Static scan results that are stored in ThreadFix come with built-in line-of-code information (because they were found by a static scanner). Dynamic scan results can also be mapped to source code locations by using the Hybrid Analysis Mapping (HAM) capabilities build into ThreadFix 2.0. Please note that HAM currently only supports Java/JSP and Java/Spring applications.

Currently scanner plugins are available for OWASP ZAP and for BurpSuite.

Currently IDE plugins are available for Eclipse and for IntelliJ.

