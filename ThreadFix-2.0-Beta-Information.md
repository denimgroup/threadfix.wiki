We're really excited about some of the new features and are looking forward to the feedback you can provide.

We have two types of plugins we've created for ThreadFix: scanner plugins and IDE plugins:

* Scanner plugins provide two main capabilities:
  * Import application attack surface from ThreadFix to see spider/scan operations and hopefully allow the scanner to provide more thorough analysis. Please note that this requires the application to be configured in ThreadFix to allow for Hybrid Analysis Mapping (HAM) and is currently only available for Java/JSP and Java/Spring applications.
  * Export the results of a scan directly into ThreadFix. This means that you do not have to save the file from the scanner to disk and then manually upload it to ThreadFix. This will work for any type of application you scan (independent of language or framework), although you have to pre-create the application in ThreadFix prior to scanning and uploading results.