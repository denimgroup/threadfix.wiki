Describes the ThreadFix REST interface

##  Introduction 

The ThreadFix REST interface includes a subset of the full ThreadFix functionality intended to allow scripting of some simple tasks. It uses Jackson serialization to return JSON representations of ThreadFix objects. It does not use HTTP verbs such as PUT and DELETE like some REST interfaces, instead using the URL to communicate the desired action.

This interface is still under development and may change at any time.

The REST methods return either an error message or a JSON representation of a relevant object or array of relevant objects.

We would love to hear any feedback!

## Basic Information 

All of these paths are meant to be added to your ThreadFix installation path. For instance, with an installation at

[http://localhost:8080/threadfix/] (http://localhost:8080/threadfix/)

the path for the Team index is at

[http://localhost:8080/threadfix/rest/teams/] (http://localhost:8080/threadfix/rest/teams/)

Also, it is important to remember to:
 1. Add the Accept=application/json header to each request
 2. Add your API Key as a parameter to every request. API Keys are generated in config/API Keys
 3. Add any files as Multipart files

See also: [CommandLineInterface] (Command-Line-Interface)

## Library

The threadfix-cli module contains a developer-friendly API in the class ThreadFixRestClient. We will put this artifact in Maven soon, but for now the only way to get it is to compile from source. Assuming Git and Maven are installed, this can be accomplished with the following steps:

```
git clone https://github.com/denimgroup/threadfix
cd threadfix
mvn clean install
```

The resulting JAR will be in the folder threadfix-cli/target. Add the JAR to your classpath and get an instance of the client using the `ThreadFixRestClientImpl(String url, String apiKey)` constructor. All of the methods return RestResponse<T> objects, which contain:

* A boolean success field
* A String message field containing the error message if there is one
* A T object field containing the target object if the call succeeded. For instance, the search application method would be of type RestResponse<Application> and the object field would be of type Application.

##  Method Matrix 

| Method Name | HTTP Method | Path | POST Parameters | Returns |
| :------------- |:-------------| :-----------------| :----| :-----------------|
| Team Index | GET|  /rest/teams/ | |Array of active Teams |
| New Team | POST | /rest/teams/new | name | Newly created Team with the supplied name |
| Team Detail | GET | /rest/teams/{team ID} | | Requested Team |
| New Application | POST | /rest/teams/{team ID}/applications/new | name, url | New Application with the supplied Team, Name, and URL |
| Application Detail | GET | /rest/teams/{team ID}/applications/{app ID} | | Requested Application |
| Upload Scan | POST | /rest/teams/{team ID}/applications/{app ID} | file | Scan generated from parsing the given file in the channel |
| Add Channel | POST | /rest/teams/{team ID}/applications/{app ID}/addChannel | channelName (Channel Type name) | The resulting Application Channel Object (adds a Channel to an Application) |
| Set WAF | POST | /rest/teams/{team ID}/applications/{app ID}/setWaf | wafId | Returns the WAF. Sets the WAF of the specified Application.|
| WAF Index | GET | /rest/wafs/ | | Array of existing WAFs |
| New WAF | POST | /rest/wafs/new | name, type (WAF type name) | New WAF with the given name and WAF type |
| WAF Detail | GET | /rest/wafs/{WAF ID} | | Requested WAF |
| Get WAF Rules | GET | /rest/wafs/{WAF ID}/rules | | Array of WAF Rules for requested WAF |
| Upload WAF Log | POST | /rest/wafs/{WAF ID}/uploadLog | file | List of parsed Security Events from Log |
| Add Manual Finding | POST | /rest/teams/{teamId}/applications/{appId}/addFinding | isStatic, vulnType, severity, nativeId, parameter, filePath, column, lineText, lineNumber, fullUrl, path | JSON for the new Finding |


## Vulnerability Search

The Vulnerability Search feature exposes lots of filtering functionality through the REST interface. 

The following section describes the arguments that the command line client accepts. Search is invoked from the command line using 

`java -jar tfcli.jar -search <arg1> <arg2> ...`

The arguments can be combined, so `genericVulnerabilityIds=23,67 numberResults=100 scannerNames=Arachni,w3af` will return up to 100 Arachni or w3af vulnerabilities with cwe 23 or 67.

### Vulnerability Type

`genericVulnerabilityIds=79,89`

Default: All types

This parameter allows filtering on the CWE type attached to the Vulnerability. CWE IDs can be found on the CWE website here: http://cwe.mitre.org.

### Team

`teamIds=1,2,3,4,5`

Default: All Teams

This parameter allows filtering on Teams. Single or multiple Team IDs are accepted. Team IDs can be obtained using the search team method. 

### Application

`applicaitonIds=1,2,3,4,5`

Default: All Applications

This parameter allows filtering on Applications. Single or multiple Application IDs are accepted. Application IDs can be obtained using the search application method.

### Scanner Type

`scannerNames=Arachni,IBM Rational Appscan`

Default: All Scanner Types

This parameter allows filtering on Scanner Types. Single or multiple scanner names are accepted. This parameter accepts spaces, so `tfcli.jar -search scannerNames=Fortify 360, IBM Rational Appscan applicationIds=1,3` will parse correctly. The scanner name that ThreadFix accepts can be found using the ThreadFix web UI. 

### Severity

`genericSeverityValues=2,4,5`

Default: All Severities

This parameter allows filtering based on the generic severity assigned to the Vulnerability. Single or multiple severity integer values are accepted. Integer values for the severities are as follows:

1 = Info
2 = Low
3 = Medium
4 = High
5 = Critical

### Number of Results

`numberVulnerabilities=245`

Default: 10

This parameter controls the number of results returned by the search.

### Parameter

`parameter=username`

Default: any parameter

This parameter will filter on parameters. Submitting `parameter=name` will match vulnerabilities with the parameter `username` or the parameter `firstName`.

### Path

`path=login.jsp`

Default: any path

This parameter will filter on path. Submitting `path=login.jsp` will match vulnerabilities with the path `/login.jsp` or the parameter `/demosite/login.jsp`.

### Start Date

`startDate=13-May-2009`

Default: any date

This parameter limits results to those whose first appearance was after the specified date. The value currently must match the pattern given above.

### End Date

`endDate=13-May-2009`

Default: any date

This parameter limits results to those whose first appearance was before the specified date. The value currently must match the pattern given above.

### Vulnerability status

`showOpen=true`
`showClosed=true`
`showFalsePositive=true`
`showHidden=true`

Default: showOpen is true, the others are false.

All four states can be toggled on and off. Specifying `showClosed=true showHidden=true` will show you only hidden and closed vulnerabilities.

### Number Merged

`numberMerged=3`

Default: No restriction on number merged

This method limits the results to only merged vulnerabilities. These are vulnerabilities with multiple scan findings.  The number is a lower bound, so `numberMerged=4` shows only vulnerabilities with four or more merged results.

### Returned Vulnerability Format

```json
{"message":"","success":true,"responseCode":-1,"object":[{"id":1457,"defect":{"id":5,"nativeId":"THREAD-244","status":"Closed","defectURL":"https://threadfix.atlassian.net/browse/THREAD-244","bugImageName":"icn_bug_grn_stroke.png"},"genericVulnerability":{"id":79,"name":"Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')","displayId":79},"genericSeverity":{"id":1,"intValue":5},"active":false,"isFalsePositive":false,"hidden":false,"documents":[],"path":"/demo/EvalInjection2.php","parameter":"command","team":{"id":8,"name":"Angular"},"vulnerabilityComments":[],"vulnId":"1457","channelNames":["IBM Rational AppScan","Arachni","w3af","WebInspect"],"app":{"id":17,"name":"PHP Demo"},"dependency":null},{"id":1546,"defect":null,"genericVulnerability":{"id":78,"name":"Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')","displayId":78},"genericSeverity":{"id":1,"intValue":5},"active":true,"isFalsePositive":false,"hidden":false,"documents":[],"path":"/demo/OSCommandInjection2.php","parameter":"fileName","team":{"id":8,"name":"Angular"},"vulnerabilityComments":[{"id":11,"comment":"Is this for real?","time":1400246313218,"username":"user"}],"vulnId":"1546","channelNames":["Arachni","w3af","WebInspect","WebInspect"],"app":{"id":17,"name":"PHP Demo"},"dependency":null},{"id":1551,"defect":{"id":3,"nativeId":"THREAD-242","status":"Open","defectURL":"https://threadfix.atlassian.net/browse/THREAD-242","bugImageName":"icn_bug_red_stroke.png"},"genericVulnerability":{"id":89,"name":"Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection')","displayId":89},"genericSeverity":{"id":1,"intValue":5},"active":false,"isFalsePositive":false,"hidden":false,"documents":[],"path":"/demo/SQLI2.php","parameter":"username","team":{"id":8,"name":"Angular"},"vulnerabilityComments":[],"vulnId":"1551","channelNames":["Arachni","w3af","w3af"],"app":{"id":17,"name":"PHP Demo"},"dependency":null},{"id":1669,"defect":null,"genericVulnerability":{"id":79,"name":"Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')","displayId":79},"genericSeverity":{"id":1,"intValue":5},"active":false,"isFalsePositive":false,"hidden":false,"documents":[],"path":"/demo/XSS-cookie.php","parameter":"cookie","team":{"id":8,"name":"Angular"},"vulnerabilityComments":[{"id":6,"comment":"teawtwa","time":1400099373042,"username":"user"}],"vulnId":"1669","channelNames":["w3af","w3af","WebInspect"],"app":{"id":17,"name":"PHP Demo"},"dependency":null},{"id":1452,"defect":{"id":5,"nativeId":"THREAD-244","status":"Closed","defectURL":"https://threadfix.atlassian.net/browse/THREAD-244","bugImageName":"icn_bug_grn_stroke.png"},"genericVulnerability":{"id":79,"name":"Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')","displayId":79},"genericSeverity":{"id":1,"intValue":5},"active":false,"isFalsePositive":false,"hidden":false,"documents":[],"path":"/demo/XSS-reflected2.php","parameter":"username","team":{"id":8,"name":"Angular"},"vulnerabilityComments":[],"vulnId":"1452","channelNames":["IBM Rational AppScan","Arachni","w3af","WebInspect"],"app":{"id":17,"name":"PHP Demo"},"dependency":null},{"id":330,"defect":null,"genericVulnerability":{"id":89,"name":"Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection')","displayId":89},"genericSeverity":{"id":1,"intValue":5},"active":true,"isFalsePositive":false,"hidden":false,"documents":[],"path":"/loginpage.aspx","parameter":"txtPassword","team":{"id":2,"name":"ThreadFix"},"vulnerabilityComments":[],"vulnId":"330","channelNames":["IBM Rational AppScan","IBM Rational AppScan","IBM Rational AppScan"],"app":{"id":9,"name":"ThreadFix Main"},"dependency":null},{"id":329,"defect":null,"genericVulnerability":{"id":89,"name":"Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection')","displayId":89},"genericSeverity":{"id":1,"intValue":5},"active":true,"isFalsePositive":false,"hidden":false,"documents":[],"path":"/loginpage.aspx","parameter":"txtUsername","team":{"id":2,"name":"ThreadFix"},"vulnerabilityComments":[],"vulnId":"329","channelNames":["IBM Rational AppScan","IBM Rational AppScan","IBM Rational AppScan"],"app":{"id":9,"name":"ThreadFix Main"},"dependency":null}]}
```

----
## If you're interested in another topic, here are some links:   

  * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
  * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
  * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
  * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
  * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
  * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)