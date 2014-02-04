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

  * `-ca, --create-app <Team ID> <Application Name> <Application Url>`
Get the Team ID either by looking at the returned JSON from the create team method, your browser's URL after organization/ or by using the search-team method.

  * `cw, --create-waf <name> <type name>`
Type name should be one of "mod_security", "Snort", "Imperva SecureSphere", "DenyAll rWeb", or "BIG-IP ASM"

## Search 
These methods allow team lookup by id or name.
  * `-st, --search-team id <Team ID>`
  * `-st, --search-team name <Team Name>`

These methods allow application lookup by id or name.
  * `-sa, --search-application id <Application ID>`
  * `-sa, --search-application name <Application Name> <Team Name>`

These methods allow WAF lookup by id or name.
  * `-sw, --search-waf id <WAF ID>`
  * `-sw, --search-waf name <WAF Name>`

## Upload  
This method allows the upload of a scan file to an application.
  * `-u, --upload <Application ID> <File Path>`

## Rules 
This method allows the retrieval of rules corresponding to a WAF.
  * `-r, --rules <WAF ID>`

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

A common task may be to automate a scan at a specific time each day and then upload the results to ThreadFix. This can be accomplished by finding the ID of the correct Application Channel and using it with the upload method. To find the ID of your Application channel, either look at the JSON as you create the object from the command line, or search by type and application id using the search application-channel method.

----
### If you're interested in another topic, here are some links:   

Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)

Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)

Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)

ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   

Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)

Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)