This page describes the ThreadFix command line interface. 

----
The backend can be included as a library by copying the code in util/command-line-interface/ and using the methods in ThreadFixRestClient.java.

The compiled version is included with the zip distribution under command-line-interface and its use is described below.

# Details 

In order to use most of the methods, you must set your API key and potentially your URL too, if you aren't using

http://localhost:8080/threadfix/

In order to do that, issue these commands, substituting your ThreadFix API key and URL:

`java -jar tfcli.jar --set key <apikey>`

`java -jar tfcli.jar --set url <url>`

Be sure to include /rest at the end of the URL, or it will not work. 

All of the rest of the commands should be prefaced with **java -jar tfcli.jar**.

##  Create 

  * `-ct, --create-team <Team Name>`
Use the name you want for your team.

    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --create-team TeamName2
    INFO [main] CommandLineParser.main(84) | Creating a Team with the name TeamName2.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"name":"TeamName2","createdDate":"Mar 11, 2014 2:39:07 PM","modifiedDate":"Mar 11, 2014 2:39:07             PM","active":true,"id":21}
    ```

  * `-ca, --create-app <Team ID> <Application Name> <Application Url>`
Get the Team ID either by looking at the returned JSON from the create team method, your browser's URL after organization/ or by using the search-team method.

    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --create-app 21 Application2 http://test.com
    INFO [main] CommandLineParser.main(101) | Creating an Application with the name Application2.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output
{"name":"Application2","frameworkType":"DETECT","sourceCodeAccessLevel":"DETECT","url":"http://test.com","applicationCriticality":{"name":"Low","id":1},"createdDate":"Mar 11, 2014 2:51:17 PM","modifiedDate":"Mar 11, 2014 2:51:17 PM","active":true,"id":13}
    ```


  * `-cw, --create-waf <name> <type name>`
Type name should be one of "mod_security", "Snort", "Imperva SecureSphere", "DenyAll rWeb", or "BIG-IP ASM"

    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --create-waf mod_sec1 mod_security
    INFO [main] CommandLineParser.main(92) | Creating a Waf with the name mod_sec1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"name":"mod_sec1","wafType": {"name":"mod_security","initialId":100000,"id":2},"currentId":100000,"canDelete":true,"createdDate":"Mar 11, 2014 2:53:06 PM","modifiedDate":"Mar 11, 2014 2:53:06 PM","active":true,"id":1}
    ```

## Search 
These methods allow team lookup by id or name.
  * `-st, --search-team id <Team ID>`
  * `-st, --search-team name <Team Name>`

    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --search-team id 21
    INFO [main] CommandLineParser.main(205) | Searching for team with the id 21.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"name":"TeamName2","applications":[{"name":"Application2","frameworkType":"DETECT","sourceCodeAccessLevel":"DETECT","url":"http://test.com","applicationCriticality":{"name":"Low","id":1},"createdDate":"Mar 11, 2014 2:55:26 PM","modifiedDate":"Mar 11, 2014 2:55:26 PM","active":true,"id":13}],"createdDate":"Mar 11, 2014 2:55:26 PM","modifiedDate":"Mar 11, 2014 2:55:26 PM","active":true,"id":21}
    ```

These methods allow application lookup by id or name.
  * `-sa, --search-app id <Application ID>`
  * `-sa, --search-app name <Application Name> <Team Name>`

    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --search-app name Application2 TeamName2
    INFO [main] CommandLineParser.main(246) | Searching for application with the name Application2 of team    TeamName2
    {"name":"Application2","frameworkType":"DETECT","sourceCodeAccessLevel":"DETECT","url":"http://test.com","applicationCriticality":{"name":"Low","id":1},"createdDate":"Mar 11, 2014 3:04:44 PM","modifiedDate":"Mar 11, 2014 3:04:44 PM","active":true,"id":13}
    ```


These methods allow WAF lookup by id or name.
  * `-sw, --search-waf id <WAF ID>`
  * `-sw, --search-waf name <WAF Name>`


    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --search-waf id 1
    INFO [main] CommandLineParser.main(220) | Searching for WAF with the id 1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"name":"mod_sec1","wafType":`{"name":"mod_security","initialId":100000,"id":2},"currentId":100000,"canDelete":true,"createdDate":"Mar 11, 2014 3:06:09 PM","modifiedDate":"Mar 11, 2014 3:06:09 PM","active":true,"id":1}
    ```

## Upload  
This method allows the upload of a scan file to an application.
  * `-u, --upload <Application ID> <File Path>`
   
    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --upload 1 /Users/denimgroup/Desktop/threadpak/ThreadFix/test-scans/w3af-demo-site-2.xml
    INFO [main] CommandLineParser.main(193) | Uploading /Users/denimgroup/Desktop/threadpak/ThreadFix/test-scans/w3af-demo-site-2.xml to Application 1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    {"importTime":{"year":2013,"month":8,"dayOfMonth":16,"hourOfDay":9,"minute":30,"second":39},"numberClosedVulnerabilities":0,"numberNewVulnerabilities":1,"numberOldVulnerabilities":0,"numberResurfacedVulnerabilities":0,"numberTotalVulnerabilities":1,"numberHiddenVulnerabilities":0,"numberRepeatResults":0,"numberRepeatFindings":0,"numberInfoVulnerabilities":0,"numberLowVulnerabilities":0,"numberMediumVulnerabilities":0,"numberHighVulnerabilities":1,"numberCriticalVulnerabilities":0,"numberOldVulnerabilitiesInitiallyFromThisChannel":0,"findings":[{"channelVulnerability":{"channelType":{"name":"w3af","url":"http://w3af.sourceforge.net/","version":"1.0-rc6","exportInfo":"The w3af importer needs a configured XML output plugin. The w3af standard scripts contain one called script-xml_output.w3af which generates a valid xml configuration for ThreadFix.","id":19},"name":"Unhandled error in web application","code":"Unhandled error in web application","id":4010},"nativeId":"b7332f6bfad9240f7bc712b3b3579a9f","channelSeverity":{"name":"Medium","code":"Medium","numericValue":3,"id":27},"surfaceLocation":{"path":"/demo/","port":0,"id":45},"numberMergedResults":2,"entryPointLineNumber":-1,"isStatic":false,"isFirstFindingForVuln":false,"isMarkedFalsePositive":false,"calculatedUrlPath":"/","createdDate":"Mar 11, 2014 4:10:51 PM","modifiedDate":"Mar 11, 2014 4:10:51 PM","active":true,"id":45},{"channelVulnerability":{"channelType":{"name":"w3af","url":"http://w3af.sourceforge.net/","version":"1.0-rc6","exportInfo":"The w3af importer needs a configured XML output plugin. The w3af standard scripts contain one called script-xml_output.w3af which generates a valid xml configuration for ThreadFix.","id":19},"name":"OS commanding vulnerability","code":"OS commanding vulnerability","id":3993},"nativeId":"7defd04bac3089120e2187d1c28fccb3","channelSeverity":{"name":"High","code":"High","numericValue":4,"id":29},"surfaceLocation":{"parameter":"fileName","path":"/demo/OSCommandInjection2.php","port":0,"id":46},"numberMergedResults":1,"entryPointLineNumber":-1,"isStatic":false,"isFirstFindingForVuln":false,"isMarkedFalsePositive":false,"calculatedUrlPath":"/OSCommandInjection2.php","createdDate":"Mar 11, 2014 4:10:51 PM","modifiedDate":"Mar 11, 2014 4:10:51 PM","active":true,"id":46}],"id":3}
    ```

## Rules 
This method allows the retrieval of rules corresponding to a WAF.
  * `-r, --rules <WAF ID>`

    **Example:**
    ```
    denimgroup$ java -jar tfcli.jar --rules 1
    INFO [main] CommandLineParser.main(258) | Downloading rules from WAF with ID 1.
    INFO [main] CommandLineParser.printOutput(287) | Operation successful, printing JSON output.
    ```

# Notes 
All commands except for set can be reduced to their first letter, and all object names can as well. Application Channel is reduced to `ac` to prevent collision with `a` from Application. The following commands are both valid.
  * `java -jar tfcli.jar -ct TestTeam`
  * `java -jar tfcli.jar -u 3 results.xml`

If you wish to create a team that has the name "Big Team", or any team that is comprised of multiple words make sure that you enclose the team name in single quotes.
  * `java -jar tfcli.jar -ct New Team` , this will create a team called "New"
  * `java -jar tfcli.jar -ct 'New Team'` , this will create a team called "New Team"

For the help menu and the full list of commands simply type:
  * `java -jar tfcli.jar -help`

# Scripting 

A common task may be to automate a scan at a specific time each day and then upload the results to ThreadFix. This can be accomplished by finding the ID of the correct Application and using it with the upload method. To find the ID of your Application, either look at the JSON as you create the object from the command line, or search by type name using the search application method.

----
### If you're interested in another topic, here are some links:   
  * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
  * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
  * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
  * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
  * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
  * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)