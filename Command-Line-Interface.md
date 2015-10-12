This page describes the ThreadFix Command Line Interface. 

----
The backend can be included as a library by copying the code in util/command-line-interface/ and using the methods in `ThreadFixRestClient.java`.

The compiled version is included with the [zip distribution](http://www.threadfix.org/download/) under command-line-interface and its use is described below.

# Details 

In order to use most of the methods, you must set your API key and potentially your URL too, if you aren't using http://localhost:8080/threadfix/.

In order to do that, issue these commands, substituting your ThreadFix API key and URL:

```bash
java -jar tfcli.jar --set key <apikey>
java -jar tfcli.jar --set url <url>
```

Here's an example:

```bash
java -jar tfcli.jar --set key 7xo58j2lnogk24k7r2kb4
java -jar tfcli.jar --set url http://localhost:8080/threadfix/rest
```
Be sure to include /rest at the end of the URL, or it will not work. 

All of the rest of the commands should be prefaced with **`java -jar tfcli.jar`**.

##  Create 

### Team
  * `-ct, --create-team <Team Name>`
  * Use the name you want for your team.

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --create-team TeamName2
    INFO [main] CommandLineParser.main(84) | Creating a Team with the name TeamName2.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"name":"TeamName2","createdDate":"Mar 11, 2014 2:39:07 PM","modifiedDate":"Mar 11, 2014 2:39:07 PM","active":true,"id":21}
    ```

### Application
  * `-ca, --create-app <Team ID> <Application Name> <Application Url>`
  * Get the Team ID either by looking at the returned JSON from the create team method, your browser's URL after `organization/` or by using the search-team method.

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --create-app 21 Application2 http://test.com
    INFO [main] CommandLineParser.main(101) | Creating an Application with the name Application2.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output
	{"name":"Application2","frameworkType":"DETECT","sourceCodeAccessLevel":"DETECT","url":"http://test.com","applicationCriticality":{"name":"Low","id":1},"createdDate":"Mar 11, 2014 2:51:17 PM","modifiedDate":"Mar 11, 2014 2:51:17 PM","active":true,"id":13}
    ```

### WAF
  * `-cw, --create-waf <name> <type name>`
  * `type name` should be one of "mod_security", "Snort", "Imperva SecureSphere", "DenyAll rWeb", or "BIG-IP ASM"

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --create-waf mod_sec1 mod_security
    INFO [main] CommandLineParser.main(92) | Creating a Waf with the name mod_sec1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"name":"mod_sec1","wafType": {"name":"mod_security","initialId":100000,"id":2},"currentId":100000,"canDelete":true,"createdDate":"Mar 11, 2014 2:53:06 PM","modifiedDate":"Mar 11, 2014 2:53:06 PM","active":true,"id":1}
    ```

### Tag
  * `-ctg, --create-tag <Tag Name> <[tagType]>`
  * User the name you want for new tag. `tagType` is optional , should be one of Application, Vulnerability, or Comment. By default ThreadFix will create Application tag.

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --create-tag newAppTagFromRest Application
    INFO [main] CommandLineParser.processTagRequest(324) | Creating a tag with the name newAppTagFromRest
INFO [main] CommandLineParser.printOutput(428) | Operation successful, printing JSON output.
{"message":"","success":true,"responseCode":-1,"object":{"id":32,"name":"newAppTagFromRest","tagForComment":false,"type":"APPLICATION"}}
    ```
	
## Search 

### Team
These methods allow team lookup by id or name.
  * `-st, --search-team id <Team ID>`
  * `-st, --search-team name <Team Name>`

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --search-team id 21
    INFO [main] CommandLineParser.main(205) | Searching for team with the id 21.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"name":"TeamName2","applications":[{"name":"Application2","frameworkType":"DETECT","sourceCodeAccessLevel":"DETECT","url":"http://test.com","applicationCriticality":{"name":"Low","id":1},"createdDate":"Mar 11, 2014 2:55:26 PM","modifiedDate":"Mar 11, 2014 2:55:26 PM","active":true,"id":13}],"createdDate":"Mar 11, 2014 2:55:26 PM","modifiedDate":"Mar 11, 2014 2:55:26 PM","active":true,"id":21}
    ```

### Application
These methods allow application lookup by id, name, or uniqueId.
  * `-sa, --search-app id <Application ID>`
  * `-sa, --search-app name <Application Name> <Team Name>`
  * `-sa, --search-app uniqueId <UniqueId> <Team Name>`

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --search-app name Application2 TeamName2
    INFO [main] CommandLineParser.main(246) | Searching for application with the name Application2 of team    TeamName2
{"name":"Application2","frameworkType":"DETECT","sourceCodeAccessLevel":"DETECT","url":"http://test.com","applicationCriticality":{"name":"Low","id":1},"createdDate":"Mar 11, 2014 3:04:44 PM","modifiedDate":"Mar 11, 2014 3:04:44 PM","active":true,"id":13}
    ```

### WAF
These methods allow WAF lookup by id or name.
  * `-sw, --search-waf id <WAF ID>`
  * `-sw, --search-waf name <WAF Name>`

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --search-waf id 1
    INFO [main] CommandLineParser.main(220) | Searching for WAF with the id 1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output
{"name":"mod_sec1","wafType":`{"name":"mod_security","initialId":100000,"id":2},"currentId":100000,"canDelete":true,"createdDate":"Mar 11, 2014 3:06:09 PM","modifiedDate":"Mar 11, 2014 3:06:09 PM","active":true,"id":1}
    ```

### Tag
You can lookup for all tags in system or lookup by id/name.
  * `-tg, --tags`
  * `-stg, --search-tag id <Tag ID>`
  * `-stg, --search-tag name <Tag Name>`  

    #### Example:
    ```bash
    INFO [main] CommandLineParser.processTagRequest(324) | Searching for tag with the id 22.
	INFO [main] CommandLineParser.printOutput(388) | Operation successful, printing JSON output.
	{"message":"","success":true,"responseCode":-1,"object":{"id":22,"name":"tagFromRest","enterpriseTag":false,"tagForComment":false,"defaultJsonFilter":null}}
    ```

## Upload  
This method allows the upload of a scan file to an application.
  * `-u, --upload <Application ID> <File Path>`
   
    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --upload 1 /Users/denimgroup/Desktop/threadpak/ThreadFix/test-scans/w3af-demo-site-2.xml
    INFO [main] CommandLineParser.main(193) | Uploading /Users/denimgroup/Desktop/threadpak/ThreadFix/test-scans/w3af-demo-site-2.xml to Application 1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"importTime":{"year":2013,"month":8,"dayOfMonth":16,"hourOfDay":9,"minute":30,"second":39},"numberClosedVulnerabilities":0,"numberNewVulnerabilities":1,"numberOldVulnerabilities":0,"numberResurfacedVulnerabilities":0,"numberTotalVulnerabilities":1,"numberHiddenVulnerabilities":0,"numberRepeatResults":0,"numberRepeatFindings":0,"numberInfoVulnerabilities":0,"numberLowVulnerabilities":0,"numberMediumVulnerabilities":0,"numberHighVulnerabilities":1,"numberCriticalVulnerabilities":0,"numberOldVulnerabilitiesInitiallyFromThisChannel":0,"findings":[{"channelVulnerability":{"channelType":{"name":"w3af","url":"http://w3af.sourceforge.net/","version":"1.0-rc6","exportInfo":"The w3af importer needs a configured XML output plugin. The w3af standard scripts contain one called script-xml_output.w3af which generates a valid xml configuration for ThreadFix.","id":19},"name":"Unhandled error in web application","code":"Unhandled error in web application","id":4010},"nativeId":"b7332f6bfad9240f7bc712b3b3579a9f","channelSeverity":{"name":"Medium","code":"Medium","numericValue":3,"id":27},"surfaceLocation":{"path":"/demo/","port":0,"id":45},"numberMergedResults":2,"entryPointLineNumber":-1,"isStatic":false,"isFirstFindingForVuln":false,"isMarkedFalsePositive":false,"calculatedUrlPath":"/","createdDate":"Mar 11, 2014 4:10:51 PM","modifiedDate":"Mar 11, 2014 4:10:51 PM","active":true,"id":45},{"channelVulnerability":{"channelType":{"name":"w3af","url":"http://w3af.sourceforge.net/","version":"1.0-rc6","exportInfo":"The w3af importer needs a configured XML output plugin. The w3af standard scripts contain one called script-xml_output.w3af which generates a valid xml configuration for ThreadFix.","id":19},"name":"OS commanding vulnerability","code":"OS commanding vulnerability","id":3993},"nativeId":"7defd04bac3089120e2187d1c28fccb3","channelSeverity":{"name":"High","code":"High","numericValue":4,"id":29},"surfaceLocation":{"parameter":"fileName","path":"/demo/OSCommandInjection2.php","port":0,"id":46},"numberMergedResults":1,"entryPointLineNumber":-1,"isStatic":false,"isFirstFindingForVuln":false,"isMarkedFalsePositive":false,"calculatedUrlPath":"/OSCommandInjection2.php","createdDate":"Mar 11, 2014 4:10:51 PM","modifiedDate":"Mar 11, 2014 4:10:51 PM","active":true,"id":46}],"id":3}
    ```

## Rules 
This method allows the retrieval of rules corresponding to a WAF.
  * `-r, --rules <WAF ID>`

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --rules 1
    INFO [main] CommandLineParser.main(258) | Downloading rules from WAF with ID 1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    ```

## Update Application

### Queue Scan
This method allows to queue a scan for the given applicationId with the given scanner type.
  * `-q, --queueScan <ApplicationId> <Scanner Name>`
  * `Scanner Name` is name of a scanner supported by [Scan Agent](https://github.com/denimgroup/threadfix/wiki/Scan-Agent), can be one of the following: Acunetix WVS, IBM Rational AppScan, Burp Suite, OWASP Zed Attack Proxy, or WebInspect. 

    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --queueScan 1 'Acunetix WVS'
    INFO [main] CommandLineParser.main(166) | Queueing a scan.
{"message":"","success":true,"responseCode":-1,"object":{"id":5,"active":true,"scanStatuses":[{"id":7,"active":true,"message":"Scan queued at: 03-06-15:16:07:77 -0500"}],"scanner":"'Acunetix","version":null,"createTime":1433365646077,"startTime":null,"endTime":null,"timeoutTime":1433408846077,"status":1,"scanAgentInfo":null,"secureKey":null,"scanConfig":null,"statusString":"QUEUED","taskStatus":"STATUS_QUEUED","scannerShortName":null}}

    ```

### Add Url
This method allows to add URL for the given ApplicationId. 
  * `-au, --addAppUrl <ApplicationId> <Application Url>`

    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --au 1 http://testfire.net/
    INFO [main] CommandLineParser.main(176) | Adding url to applicationId 1
	{"message":"","success":true,"responseCode":-1,"object":{"id":1,"name":"app","url":"http://testfire.net/","uniqueId":null,"applicationCriticality":{"id":2,"name":"Medium"},"grcApplication":null,"scans":[{"id":1,"importTime":1339512696000,"numberClosedVulnerabilities":0,"numberNewVulnerabilities":25,"numberOldVulnerabilities":0,"numberResurfacedVulnerabilities":0,"numberTotalVulnerabilities":25,"numberRepeatResults":0,"numberRepeatFindings":0,"numberInfoVulnerabilities":9,"numberLowVulnerabilities":4,"numberMediumVulnerabilities":6,"numberHighVulnerabilities":0,"numberCriticalVulnerabilities":6,"fileName":null,"originalFileName":"testaspnet.xml","scannerName":"Acunetix WVS"}],"infoVulnCount":9,"lowVulnCount":4,"mediumVulnCount":6,"highVulnCount":0,"criticalVulnCount":6,"totalVulnCount":25,"tags":[{"id":1,"name":"test","enterpriseTag":false,"tagForComment":false,"defaultJsonFilter":null}],"waf":null,"organization":{"id":1,"name":"team"}}}
    ```  

### Set Task Config File
This method allows to save the scan configuration for the given applicationId with the given scanner type.
  * `-stc, --setTaskConfig <ApplicationId> <Scanner Name> <file>`
  * `Scanner Name` can be short or full name of a scanner supported by [Scan Agent](https://github.com/denimgroup/threadfix/wiki/Scan-Agent) 
  * `file` File path to scanner config file

    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --setTaskConfig 1 webinspect \path\to\webinpsect_setting.xml
    INFO [main] CommandLineParser.main(185) | Setting task config
	{"message":"","success":true,"responseCode":-1,"object":"Scan configuration for scanner: webinspect saved for appId: 1"}
    ```  
  
### Set Parameters
This method allows to set scan parameters. Available parameters can be found with --printScanOptions.
  * `-sp, --setParameters <ApplicationId> <Framework Type> <[Repository Url]>`
  * `Repository Url` is optional. 
  
    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --setParameters 1 STRUTS
	INFO [main] CommandLineParser.main(143) | Setting parameters for application 1 to Framework Type: STRUTS
	INFO [main] CommandLineParser.printOutput(388) | Operation successful, printing JSON output.
	{"message":"","success":true,"responseCode":-1,"object":{"id":1,"name":"app","url":"http://testfire.net/","uniqueId":null,"applicationCriticality":{"id":2,"name":"Medium"},"grcApplication":null,"scans":[{"id":1,"importTime":1339512696000,"numberClosedVulnerabilities":0,"numberNewVulnerabilities":25,"numberOldVulnerabilities":0,"numberResurfacedVulnerabilities":0,"numberTotalVulnerabilities":25,"numberRepeatResults":0,"numberRepeatFindings":0,"numberInfoVulnerabilities":9,"numberLowVulnerabilities":4,"numberMediumVulnerabilities":6,"numberHighVulnerabilities":0,"numberCriticalVulnerabilities":6,"fileName":null,"originalFileName":"testaspnet.xml","scannerName":"Acunetix WVS"}],"infoVulnCount":9,"lowVulnCount":4,"mediumVulnCount":6,"highVulnCount":0,"criticalVulnCount":6,"totalVulnCount":25,"tags":[{"id":1,"name":"test","enterpriseTag":false,"tagForComment":false,"defaultJsonFilter":null}],"waf":null,"organization":{"id":1,"name":"team"}}}
    ```    

### Add Tag
This method allows to add Tag for the given applicationId.
  * `-aat, --addAppTag <Application ID> <Tag ID>`
  
    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --addAppTag 1 18
    INFO [main] CommandLineParser.processTagRequest(342) | Adding TagId 18 to ApplicationId 1.
	INFO [main] CommandLineParser.printOutput(388) | Operation successful, printing JSON output.
	{"message":"","success":true,"responseCode":-1,"object":{"id":1,"name":"app","url":"http://testfire.net/","uniqueId":null,"applicationCriticality":{"id":2,"name":"Medium"},"grcApplication":null,"scans":[{"id":1,"importTime":1339512696000,"numberClosedVulnerabilities":0,"numberNewVulnerabilities":25,"numberOldVulnerabilities":0,"numberResurfacedVulnerabilities":0,"numberTotalVulnerabilities":25,"numberRepeatResults":0,"numberRepeatFindings":0,"numberInfoVulnerabilities":9,"numberLowVulnerabilities":4,"numberMediumVulnerabilities":6,"numberHighVulnerabilities":0,"numberCriticalVulnerabilities":6,"fileName":null,"originalFileName":"testaspnet.xml","scannerName":"Acunetix WVS"}],"infoVulnCount":9,"lowVulnCount":4,"mediumVulnCount":6,"highVulnCount":0,"criticalVulnCount":6,"totalVulnCount":25,"tags":[{"id":1,"name":"test","enterpriseTag":false,"tagForComment":false,"defaultJsonFilter":null},{"id":18,"name":"appRest1","enterpriseTag":false,"tagForComment":false,"defaultJsonFilter":null}],"waf":null,"organization":{"id":1,"name":"team"}}}
    ```  

### Remove Tag	
This method allows to remove Tag for the given applicationId.
  * `-rat, --removeAppTag <Application ID> <Tag ID>`

    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --removeAppTag 1 18
    INFO [main] CommandLineParser.processTagRequest(353) | Removing TagId 18 from ApplicationId 1.
	INFO [main] CommandLineParser.printOutput(388) | Operation successful, printing JSON output.
	{"message":"","success":true,"responseCode":-1,"object":{"id":1,"name":"app","url":"http://testfire.net/","uniqueId":null,"applicationCriticality":{"id":2,"name":"Medium"},"grcApplication":null,"scans":[{"id":1,"importTime":1339512696000,"numberClosedVulnerabilities":0,"numberNewVulnerabilities":25,"numberOldVulnerabilities":0,"numberResurfacedVulnerabilities":0,"numberTotalVulnerabilities":25,"numberRepeatResults":0,"numberRepeatFindings":0,"numberInfoVulnerabilities":9,"numberLowVulnerabilities":4,"numberMediumVulnerabilities":6,"numberHighVulnerabilities":0,"numberCriticalVulnerabilities":6,"fileName":null,"originalFileName":"testaspnet.xml","scannerName":"Acunetix WVS"}],"infoVulnCount":9,"lowVulnCount":4,"mediumVulnCount":6,"highVulnCount":0,"criticalVulnCount":6,"totalVulnCount":25,"tags":[{"id":1,"name":"test","enterpriseTag":false,"tagForComment":false,"defaultJsonFilter":null}],"waf":null,"organization":{"id":1,"name":"team"}}}
    ```

## Others

### Update Tag
This method allows to update new name to a tag for the given tagId.
  * `-utg, --update-tag <tagId> <new name>`

    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --utg 33 newTagName
    INFO [main] CommandLineParser.processTagRequest(381) | Updating name of TagId 33 to newTagName.
INFO [main] CommandLineParser.printOutput(428) | Operation successful, printing JSON output.
{"message":"","success":true,"responseCode":-1,"object":{"id":33,"name":"newTagName","tagForComment":true,"type":"COMMENT"}}

    ```  

### Remove Tag
This method allows to remove a tag for the given tagId.
  * `-rtg, --remove-tag <tagId>`

    #### Example:
    ```bash
	denimgroup$ java -jar tfcli.jar --rtg 34
    INFO [main] CommandLineParser.processTagRequest(391) | Removing TagId 34.
INFO [main] CommandLineParser.printOutput(428) | Operation successful, printing JSON output.
{"message":"","success":true,"responseCode":-1,"object":"Tag deleted successfully"}

    ```  
# Notes 
All commands except for set can be reduced to their first letter, and all object names can as well. Application Channel is reduced to `ac` to prevent collision with `a` from Application. The following commands are both valid.
  * `java -jar tfcli.jar -ct TestTeam`
  * `java -jar tfcli.jar -u 3 results.xml`

If you wish to create a team that has the name "Big Team", or any team that is comprised of multiple words make sure that you enclose the team name in single quotes.
  * `java -jar tfcli.jar -ct New Team` , this will create a team called "New"
  * `java -jar tfcli.jar -ct 'New Team'` , this will create a team called "New Team"

For the help menu and the full list of commands use:
  * `java -jar tfcli.jar --help`

# Scripting 

A common task may be to automate a scan at a specific time each day and then upload the results to ThreadFix. This can be accomplished by finding the ID of the correct Application and using it with the upload method. To find the ID of your Application, either look at the JSON as you create the object from the command line, or search by type name using the search application method.

Another tool to address automation and scripting needs is the [ThreadFix REST Interface](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface).

# Vulnerability Search

The Vulnerability Search feature exposes lots of filtering functionality through the REST interface. 

The following section describes the arguments that the command line client accepts. Search is invoked from the command line using 

`java -jar tfcli.jar --search <arg1> <arg2> ...`

The arguments can be combined, so `genericVulnerabilityIds=23,67 numberResults=100 scannerNames=Arachni,w3af` will return up to 100 Arachni or w3af vulnerabilities with CWE 23 or 67.

## Vulnerability Type

 * `genericVulnerabilityIds`
 * **Default:** All types
 * This parameter allows filtering on the CWE type attached to the Vulnerability. CWE IDs can be found on the CWE website here: http://cwe.mitre.org.

    #### Example:
    ```bash
    denimgroup$ java -jar tfcli.jar --search genericVulnerabilityIds=79,89
    ```

## Team

 * `teamIds`
 * **Default:** All Teams
 * This parameter allows filtering on Teams. Single or multiple Team IDs are accepted. Team IDs can be obtained using the search team method.

    ```bash
    denimgroup$ java -jar tfcli.jar --search teamIds=1,2,3,4,5
    ```

## Application

 * `applicationIds`
 * **Default:** All Applications
 * This parameter allows filtering on Applications. Single or multiple Application IDs are accepted. Application IDs can be obtained using the search application method.

    ```bash
    denimgroup$ java -jar tfcli.jar --search applicationIds=1,2,3,4,5
    ```

## Scanner Type

 * `scannerNames`
 * **Default:** All Scanner Types
 * This parameter allows filtering on Scanner Types. Single or multiple scanner names are accepted. This parameter accepts spaces, so `tfcli.jar -search scannerNames=Fortify 360, IBM Rational Appscan applicationIds=1,3` will parse correctly. The scanner name that ThreadFix accepts can be found using the ThreadFix web UI.

    ```bash
    denimgroup$ java -jar tfcli.jar --search scannerNames=Arachni,IBM Rational Appscan
    ``` 

## Severity

 * `genericSeverityValues`
 * **Default:** All Severities
 * This parameter allows filtering based on the generic severity assigned to the Vulnerability. Single or multiple severity integer values are accepted. Integer values for the severities are as follows:
   * 1 = Info
   * 2 = Low
   * 3 = Medium
   * 4 = High
   * 5 = Critical


    ```bash
    denimgroup$ java -jar tfcli.jar --search genericSeverityValues=2,4,5
    ```

## Number of Results

 * `numberVulnerabilities`
 * This parameter controls the number of results returned by the search.

    ```bash
    denimgroup$ java -jar tfcli.jar --search numberVulnerabilities=245
    ```

## Parameter

 * `parameter`
 * **Default:** any parameter
 * This parameter will filter on parameters. Submitting `parameter=name` will match vulnerabilities with the parameter `username` or the parameter `firstName`.

    ```bash
    denimgroup$ java -jar tfcli.jar --search parameter=username
    ```

## Path

 * `path`
 * **Default:** any path
 * This parameter will filter on path. Submitting `path=login.jsp` will match vulnerabilities with the path `/login.jsp` or the parameter `/demosite/login.jsp`.

    ```bash
    denimgroup$ java -jar tfcli.jar --search path=login.jsp
    ```

## Start Date

 * `startDate`
 * **Default:** any date
 * This parameter limits results to those whose first appearance was after the specified date. The value currently must match the pattern given above.

    ```bash
    denimgroup$ java -jar tfcli.jar --search startDate=13-May-2009
    ```

## End Date

 * `endDate`
 * **Default:** any date
 * This parameter limits results to those whose first appearance was before the specified date. The value currently must match the pattern given above.

    ```bash
    denimgroup$ java -jar tfcli.jar --search endDate=13-May-2009
    ```

## Vulnerability status

 * `showOpen`
 * `showClosed=true`
 * `showFalsePositive=true`
 * `showHidden=true`
 * **Default:** showOpen is true, the others are false.
 * All four states can be toggled on and off. Specifying `showClosed=true showHidden=true` will show you only hidden and closed vulnerabilities.

    ```bash
    denimgroup$ java -jar tfcli.jar --search showClosed=true showHidden=true
    ```

## Number Merged

 * `numberMerged`
 * **Default:** No restriction on number merged
 * This method limits the results to only merged vulnerabilities. These are vulnerabilities with multiple scan findings.  The number is a lower bound, so `numberMerged=4` shows only vulnerabilities with four or more merged results.

    ```bash
    denimgroup$ java -jar tfcli.jar --search numberMerged=3
    ```

## Returned Vulnerability Format

```json
{
    "message": "",
    "success": true,
    "object": [{
        "id": 1457,
        "defect": {
            "id": 5,
            "nativeId": "THREAD-244",
            "status": "Open",
            "defectURL": "https://test.jira.com/browse/THREAD-244",
            "bugImageName": "icn_bug_grn_stroke.png"
        },
        "genericVulnerability": {
            "id": 79,
            "name": "Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')",
            "displayId": 79
        },
        "genericSeverity": {
            "id": 1,
            "intValue": 5
        },
        "active": false,
        "isFalsePositive": false,
        "hidden": false,
        "documents": [],
        "path": "/demo/EvalInjection2.php",
        "parameter": "command",
        "team": {
            "id": 8,
            "name": "Angular"
        },
        "vulnerabilityComments": [],
        "vulnId": "1457",
        "channelNames": ["IBM Rational AppScan", "Arachni", "w3af", "WebInspect"],
        "app": {
            "id": 17,
            "name": "PHP Demo"
        },
        "dependency": null
    }]
}
```