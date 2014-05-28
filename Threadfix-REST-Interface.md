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

The JSON returned from these methods can be found at https://github.com/denimgroup/threadfix/wiki/Command-Line-Interface. We are actively working to finalize the method return format for ThreadFix 2.1, so the returned JSON may change. 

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

In the backend, ThreadFix binds the POST parameters to the [VulnerabilitySearchParameters](https://github.com/denimgroup/threadfix/blob/2.1M1/threadfix-entities/src/main/java/com/denimgroup/threadfix/data/entities/VulnerabilitySearchParameters.java) object using the x-www-url-form-encoded format of paramName=paramValue&nextParam=nextValue&etc. The ThreadFix CLI client provides a Java library to allow easier integration. The relevant code for transforming the various input parameters is [here](https://github.com/denimgroup/threadfix/blob/2.1M1/threadfix-cli/src/main/java/com/denimgroup/threadfix/remote/ThreadFixRestClientImpl.java#L279). For a description of the available input parameters and returned vulnerability JSON format, refer to the [CLI wiki page](https://github.com/denimgroup/threadfix/wiki/Command-Line-Interface#vulnerability-search).

----
## If you're interested in another topic, here are some links:   

  * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
  * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
  * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
  * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
  * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
  * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)