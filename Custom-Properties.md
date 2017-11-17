[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

You can set certain custom properties by modifying the `custom.properties` file located in `threadfix/threadfix-main/src/main/resources/`, or for WAR deployments, in `tomcat/webapps/threadfix/WEB-INF/classes/`.

## VersionOne
ThreadFix allows you to override the default behavior for creating defects in VersionOne.  If you set `versionOne.includeAll=true`, ThreadFix will only query and display VersionOne fields that are required to submit defects.  This can significantly improve load times, especially on VersionOne instances with large amounts of data.

![Only Required Fields](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/custom_properties/VersionOneModal.PNG)

You can also designate specific fields to be included in the VersionOne defect form.  Add the names of these fields to the `versionOne.includedFields` property.

## CSV Export Fields
ThreadFix users can designate which fields are included in exported CSV files.  The available fields are:
* CWE ID
* CWE Name
* Path
* Parameter
* Severity
* Open Date
* Description
* Defect ID
* Application Name
* Team Name
* Payload
* Attack Surface Path

For example, `csvExportFields=CWE ID, Path, Parameter` will only include those three fields in the exported file.  These changes are reflected in CSV reports generated in the Analytics section, such as the "OWASP Top 10" and "Vulnerability Search" reports.

![CSV with Custom Fields](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/custom_properties/CsvFields.PNG)  


## Scratch Space
ThreadFix will use the scratch space defined here to temporarily store reports during parsing.