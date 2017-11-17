[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

Describes the ThreadFix REST interface

##  Introduction 

The ThreadFix REST interface includes a subset of the full ThreadFix functionality intended to allow scripting of some simple tasks. It uses Jackson serialization to return JSON representations of ThreadFix objects. It does not use HTTP verbs such as PUT and DELETE like some REST interfaces, instead using the URL to communicate the desired action.

The REST methods return either an error message or a JSON representation of a relevant object or array of relevant objects.

The ThreadFix REST interface is available in all versions beginning with ThreadFix 2.1. Any future API changes are guaranteed to be backwards compatible with the ThreadFix 2.1 API; Denim Group will make any future additions or changes of functionality by adding new methods.

We would love to hear any feedback!

## Basic Information 

All of these paths are meant to be added to your ThreadFix installation path. For instance, with an installation at

[http://localhost:8080/threadfix/] (http://localhost:8080/threadfix/)

the path for the Team index is at

[http://localhost:8080/threadfix/rest/teams/] (http://localhost:8080/threadfix/rest/teams/)

Also, it is important to remember to:
 1. Add the `Accept=application/json` header to each request
 2. Add your API Key as a parameter to every request using apiKey for the name. API Keys are generated in config/API Keys
 3. Add any files as Multipart files

See also: [CommandLineInterface] (Command-Line-Interface)

## Library

The threadfix-cli module contains a developer-friendly API in the class `ThreadFixRestClient`. We will put this artifact in Maven soon, but for now the only way to get it is to compile from source. Assuming Git and Maven are installed, this can be accomplished with the following steps:

```
git clone https://github.com/denimgroup/threadfix
cd threadfix
mvn clean install
```

The resulting JAR will be in the folder `threadfix-cli/target`. Add the JAR to your classpath and get an instance of the client using the `ThreadFixRestClientImpl(String url, String apiKey)` constructor. All of the methods return `RestResponse<T>` objects, which contain:

* A boolean success field
* A String message field containing the error message if there is one
* A `T` object field containing the target object if the call succeeded. For instance, the search application method would be of type `RestResponse<Application>` and the object field would be of type Application.

##  Method Matrix 

The JSON returned from these methods can be found at https://github.com/denimgroup/threadfix/wiki/Command-Line-Interface.

| Method Name        | Action                                                                                   |
| :----------------- | :--------------------------------------------------------------------------------------- |
| [Create Team](#create-team)                   | Returns newly created Team with the supplied name             |
| [Get Team](#get-team)                         | Returns requested Team                                        |
| [Get All Teams](#get-all-teams)               | Returns array of active Teams                                 |       
| [Create Application](#create-application)     | Returns new Application with the supplied Team, Name, and URL |
| [Get Application](#get-application)           | Returns requested Application                                 |
| [Set Application Parameters](#set-parameters) | Sets Framework Type and Repository URL fields for App         |
| [Set Application WAF](#set-waf)               | Sets the WAF of the specified Application                     |
| [Set Application URL](#set-url)               | Sets the `url` field for an Application                       |
| [Upload Scan](#upload-scan)                   | Scan generated from parsing the given file in the channel     |
| [Create WAF](#create-waf)                     | Returns new WAF with the given name and WAF type              |
| [Get WAF](#get-waf)                           | Returns requested WAF                                         |
| [Get All WAFs](#get-all-wafs)                 | Returns array of existing WAFs                                |
| [Get WAF Rules](#get-waf-rules)               | Array of WAF Rules for requested WAF                          |
| [Upload WAF Log](#upload-waf-log)             | List of parsed Security Events from Log                       |
| [Add Manual Finding](#add-manual-finding)     | Adds a finding to the application                             |
| [Vulnerability Search](#vulnerability-search) | Returns a list of vulnerabilities based on search criteria    |

## API Key

Every request must pass a valid API key as a GET or POST parameter. The API key can be generated on the API Key page. Navigate to the API Key page by expanding your menu and clicking on 'API Keys'. See image below:  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/API_KEY_COG.png)  

After navigating to the API Keys page simply click the 'Create New Key' button. See image below:  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/CREATE_API_KEY.png)   

You should get an authentication error like the following for incorrect or missing API keys: [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

Any of the calls that have the ability to write to the ThreadFix database can be restricted by editing the API key accessing those calls to be a 'Restricted' API key. You should get the following error if you make a restricted call to the API with a 'Restricted' API key: [Restricted API Call Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#restricted-api-call-error)


## `RestResponse`

The objects returned by all of these methods are wrapped in ThreadFix's `RestResponse` class. The code is here: [`RestResponse.java`](https://github.com/denimgroup/threadfix/blob/2.1-rest-standardization/threadfix-cli/src/main/java/com/denimgroup/threadfix/remote/response/RestResponse.java)

Code parsing ThreadFix REST responses can parse this object to know whether the response was successful and then access the object or the error message. The JSON format for this class is:

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": {
        "name": "sampleObject"
    }
}
```

# Official API

These API methods are guaranteed to stay the same between versions. Additions or changes in functionality will be accomplished by adding new methods, ensuring forward compatibility with third-party extensions.

## Teams

### Create Team

#### `/rest/teams/new`

| Descriptor         | Value                                                    |
|:-------------------|:---------------------------------------------------------|
| HTTP Method        | `POST`                                                   |
| Description        | Creates a team with the given name and returns its JSON. |
| Restricted         | True                                                     |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                        |
|:----------|:---------|:---------|:---------------------------------------------------|
| `Accept`  | `String` | yes      |  A value of `application/json` must be provided.   |

##### Request `POST` Data Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `name`    | `String` | yes      | The name of the new team that is being created. |

##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' -X POST --data 'name=TEST123' https://host.com:8443/threadfix/rest/teams/new?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example team creation](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success)

##### Possible Failures
  * [Name Param Missing](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#name-param-missing)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)
  * [Restricted API Call Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#restricted-api-call-error)

### Get Team

#### `/rest/teams/{teamId}`

| Descriptor         | Value                                      |
|:-------------------|:-------------------------------------------|
| HTTP Method        | `GET`                                      |
| Description        | Retrieves a team using the given `teamId`. |
| Restricted         | False                                      |

##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |


##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/teams/3?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example team retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-1)

##### Possible Failures
  * [Invalid Team ID](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-team-id)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)


#### `/rest/teams/lookup?name={name}`

| Descriptor         | Value                                    |
|:-------------------|:-----------------------------------------|
| HTTP Method        | `GET`                                    |
| Description        | Retrieves a team using the given `name`. |
| Restricted         | False                                    |

##### Request Header Parameters

| Parameter | Value    | Required | Description                                      |
|:----------|:---------|:---------|:-------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided.  |

##### Request Query Parameters

| Parameter | Value    | Required | Description                           |
|:----------|:---------|:---------|:--------------------------------------|
| `name`    | `String` | yes      | The name of the team to be retrieved. |

##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/teams/lookup?name=TEST%20123&apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example team retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-1)

##### Possible Failures
  * [Invalid Team Name](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-team-name)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

### Get All Teams

#### `/rest/teams/`

| Descriptor         | Value                    |
|:-------------------|:-------------------------|
| HTTP Method        | `GET`                    |
| Description        | Retrieves all the teams. |
| Restricted         | False                    |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |


##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/teams?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example teams retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-2)

##### Possible Failures
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

## Applications

### Create Application

#### `/rest/teams/{teamId}/applications/new`

| Descriptor         | Value                                                            |
|:-------------------|:-----------------------------------------------------------------|
| HTTP Method        | `POST`                                                           |
| Description        | Creates an application under the given team with id of `teamId`. |
| Restricted         | True                                                             |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                        |
|:----------|:---------|:---------|:---------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided.    |


##### Request `POST` Data Parameters

| Parameter | Value    | Required | Description                                            |
|:----------|:---------|:---------|:-------------------------------------------------------|
| `name`    | `String` | yes      | The name of the new application that is being created. |
| `url`     | `String` | no       | The url of where the application being assesed lives.  |

##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' -X POST --data 'name=Test%20App%201&url=http://example.com' https://host.com:8443/threadfix/rest/teams/1/applications/new?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example application creation](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-3)

##### Possible Failures
  * [Application Name Param Missing](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#application-name-param-missing)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

### Get Application

#### `/rest/applications/{appId}`

| Descriptor         | Value                                                |
|:-------------------|:-----------------------------------------------------|
| HTTP Method        | `GET`                                                |
| Description        | Retrieves up an application using the given `appId`. |
| Restricted         | False                                                |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                        |
|:----------|:---------|:---------|:---------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided.    |


##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/applications/1?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example application retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-4)

##### Possible Failures
 * [Invalid App ID / Name](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses##invalid-application-id--name)
 * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)


#### `/rest/applications/{teamName}/lookup?name={appName}`

| Descriptor         | Value                                                              |
|:-------------------|:-------------------------------------------------------------------|
| HTTP Method        | `GET`                                                              |
| Description        | Retrieves an application using the given `teamName` and `appName`. |
| Restricted         | False                                                              |

##### Request Header Parameters

| Parameter | Value    | Required | Description                                      |
|:----------|:---------|:---------|:-------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided.  |

##### Request Query Parameters

| Parameter  | Value    | Required | Description                                  |
|:-----------|:---------|:---------|:---------------------------------------------|
| `name`     | `String` | yes      | The name of the application to be retrieved. |

##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/applications/TEST123/lookup?apiKey={apiKey}&name=Example+App
```

#### Responses 
##### Success
  * [Example application retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-4)

##### Possible Failures
  * [Invalid App ID / Name](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses##invalid-application-id--name)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

### Set Parameters

#### `/rest/applications/{appId}/setParameters`

| Descriptor         | Value                                                                    |
|:-------------------|:-------------------------------------------------------------------------|
| HTTP Method        | `POST`                                                                   |
| Description        | Sets parameters for the Hybrid Analysis Mapping ThreadFix functionality. |
| Restricted         | False                                                                    |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                        |
|:----------|:---------|:---------|:---------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided.    |


##### Request `POST` Data Parameters

| Parameter       | Value    | Required | Description                                                        | Values                                        |
|:----------------|:---------|:---------|:-------------------------------------------------------------------|:----------------------------------------------|
| `frameworkType` | `String` | yes      | The web framework the app was built on.                            | `"NONE"`, `"DETECT"`, `"JSP"`, `"SPRING_MVC"` |
| `repositoryUrl` | `String` | yes      | The git repository where the source code for the app can be found. | N/A |


##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' -X POST --data 'frameworkType=NONE&repositoryUrl=http://repo.example.com' https://host.com:8443/threadfix/rest/applications/4/setParameters?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example set parameters](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-5)

##### Possible Failures
 * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

### Notes
The range of possible frameworkType values will increase over time as more frameworks are added to ThreadFix. If you are interested in ThreadFix support for a new framework, please let us know! User feedback can help us to prioritize features. Email us at [support@threadfix.it](mailto:support@threadfix.it).

### Set WAF

#### `/rest/applications/{appId}/setWaf`

| Descriptor         | Value                                                        |
|:-------------------|:-------------------------------------------------------------|
| HTTP Method        | `POST`                                                       |
| Description        | Sets the application's WAF to the WAF with the specified ID. |
| Restricted         | True                                                         |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                        |
|:----------|:---------|:---------|:---------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided.    |


##### Request `POST` Data Parameters

| Parameter | Value    | Required | Description                                        |
|:----------|:---------|:---------|:---------------------------------------------------|
| `wafId`   | `Integer` | yes      | waf identifier   |


##### Sample Call

```bash
curl --insecure -H 'Accept: application/json' -X POST --data 'wafId=1' https://host.com:8443/threadfix/rest/applications/3/setWaf?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Example set parameters](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-6)

##### Possible Failures
 * [Invalid WAF ID](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-waf-id)
 * [Invalid Application ID](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-application-id-waf)
 * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)
 * [Restricted API Call Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#restricted-api-call-error)

### Set URL

#### `/rest/applications/{appId}/addUrl`

| Descriptor         | Value                       |
|:-------------------|:--------------------------- |
| HTTP Method        | `POST`                      |
| Description        | Sets the application's URL. |
| Restricted         | False                       |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |

##### Request `POST` Data Parameters

| Parameter | Value    | Required | Description                                    |
|:----------|:---------|:---------|:-----------------------------------------------|
| `url`     | `String` | yes      | The url you want to assign to the application. |

##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' -X POST --data 'url=http://www.example-url.com'
https://host.com:8443/threadfix/rest/applications/1/addUrl?apiKey={apiKey}`
```

#### Responses 
##### Success
  * [Example set application URL](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-7)

##### Possible Failures
  * [Invalid Application Id](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-application-id-app-url)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

## Scan upload

### Upload Scan

#### `/rest/applications/{appId}/upload`

| Descriptor         | Value                           |
|:-------------------|:--------------------------------|
| HTTP Method        | `POST`                          |
| Description        | Uploads and processes the scan. |
| Restricted         | False                           |

##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |

##### Request `POST` Form Parameters

| Parameter | Value    | Required | Description                                                  |
|:----------|:---------|:---------|:-------------------------------------------------------------|
| `file`     | `File`  | yes      | The scan you want to upload to the application in ThreadFix. |

##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' -X POST --form file=@path/to/file/www_example-url_com_zap-scan.xml
https://host.com:8443/threadfix/rest/applications/3/upload?apiKey={apiKey}`
```

#### Responses 
##### Success
  * [Example upload scan](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-8)

##### Possible Failures
  * [Invalid Application Id](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-application-id-app-url)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

## WAF

### Create WAF

#### `/rest/wafs/new`

| Descriptor         | Value                              |
|:-------------------|:-----------------------------------|
| HTTP Method        | `POST`                             |
| Description        | Creates a WAF with the given type. |
| Restricted         | True                               |

##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |

##### Request `POST` Form Parameters

| Parameter | Value    | Required | Description      | Values                                                                                    |
|:----------|:---------|:---------|:-----------------|:------------------------------------------------------------------------------------------|
| `name`    | `String` | yes      | Name of the WAF. | N/A                                                                                       |
| `type`    | `String` | yes      | WAF type.        | `"mod_security"`, `"Snort"`, `"Imperva SecureSphere"`, `"F5 BigIP ASM"`, `"DenyAll rWeb"` |


##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' -X POST --data 'name=Example%20WAF&type=mod_security'
https://host.com:8443/threadfix/rest/wafs/new?apiKey={apiKey}`
```

#### Responses 
##### Success
  * [Example WAF creation](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-9)

##### Possible Failures
  * [Invalid Name / WAF Type](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-name-waf-type)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)
  * [Restricted API Call Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#restricted-api-call-error)

### Get WAF

#### `/rest/wafs/{wafId}`

| Descriptor         | Value                                  |
|:-------------------|:---------------------------------------|
| HTTP Method        | `GET`                                  |
| Description        | Retrieves waf using the given `wafId`. |
| Restricted         | False                                  |
  
##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |

##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/wafs/2?apiKey={apiKey}`
```

#### Responses 
##### Success
  * [Example WAF retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-10)

##### Possible Failures
  * [Invalid WAF ID](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-waf-id-1)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

By Name: 
#### `/rest/wafs/lookup?name={name}`

| Descriptor         | Value                                       |
|:-------------------|:--------------------------------------------|
| HTTP Method        | `GET`                                       |
| Description        | Retrieves waf using the given `name` param. |
| Restricted         | False                                       |

##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |

##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/wafs/lookup?name=Example-WAF&apiKey={apiKey}`
```

#### Responses 
##### Success
  * [Example WAF retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-10)

##### Possible Failures
  * [Invalid WAF ID](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#invalid-waf-id-1)
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

### Get All WAFs

#### `/rest/wafs`

| Descriptor         | Value                         |
|:-------------------|:------------------------------|
| HTTP Method        | `GET`                         |
| Description        | Retrieves all WAFs in system. |
| Restricted         | False                         |
  
##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |


##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/wafs?apiKey={apiKey}`
```

#### Responses 
##### Success
  * [Example WAFs retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-11)

##### Possible Failures
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)

### Get WAF Rules

#### `/rest/wafs/{wafId}/rules/app/{appId}`

| Descriptor         | Value                         |
|:-------------------|:------------------------------|
| HTTP Method        | `GET`                         |
| Description        | Returns the WAF rule text for one or all of the applications in a WAF. If the appId is -1, it will get rules for all apps. If the appId is a valid application ID, rules will be generated for that application. |
| Restricted         | True                          |
  
##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |


##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/wafs/1/rules/app/-1?apiKey={apiKey}`
```

#### Responses 
##### Success
  * [Example WAFs retrieval](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-11)

##### Possible Failures
  * Invalid Application ID
  * Invalid WAF ID
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)
  * [Restricted API Call Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#restricted-api-call-error)  

### Upload WAF Log  

#### `/rest/wafs/{wafId}/uploadLog`  

| Descriptor         | Value                           |
|:-------------------|:--------------------------------|
| HTTP Method        | `POST`                          |
| Description        | Uploads WAF log.                |
| Restricted         | True                            |

##### Request Header Parameters  

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |

##### Request `POST` Form Parameters

| Parameter | Value    | Required | Description                                             |
|:----------|:---------|:---------|:--------------------------------------------------------|
| `file`     | `File`  | yes      | The WAF log you want to upload to the WAF in ThreadFix. |

##### Sample Call

```bash
`curl --insecure -H 'Accept: application/json' -X POST --form file=@path/to/file/sample_waf_log
https://host.com:8443/threadfix/rest/wafs/{wafId}/uploadLogs?apiKey={apiKey}`
```

#### Responses 
##### Success  
  * [Upload WAF Log](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-13)

##### Possible Failures
  * Invalid WAF ID
  * File does not exist.
  * [API Auth Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#api-auth-error)
  * [Restricted API Call Error](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#restricted-api-call-error)   

### Add Manual Finding

#### `/rest/applications/{appId}/addFinding`

| Descriptor         | Value                                                        |
|:-------------------|:-------------------------------------------------------------|
| HTTP Method        | `POST`                                                       |
| Description        | Creates a manual finding with given properties.              |
| Restricted         | True                                                         |


##### Request Header Parameters

| Parameter | Value    | Required | Description                                        |
|:----------|:---------|:---------|:---------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided.    |


##### Request `POST` Data Parameters

| Parameter         | Value    | Required | Description                                                     |
|:------------------|:---------|:---------|:----------------------------------------------------------------|
| `isStatic`        | `Boolean`| no       | Whether the finding is static or manual.                        |
| `vulnType`        | `String` | yes      | Name of CWE vulnerability.                                      |
| `longDescription` | `String` | yes      | General description of the issue.                               |
| `severity`        | `Integer`| yes      | Severity level from 0-                                        |
| `nativeId`        | `String` | no       | Specific identifier for vulnerability.                          |
| `parameter`       | `String` | no*      | Request parameter for vulnerability.                            |
| `filePath`        | `String` | no*      | (Static only)Location of source file.                           |
| `column`          | `Integer`| no       | (Static only)Column number for finding vulnerability source.    |
| `lineText`        | `String` | no       | (Static only)Specific line text to finding vulnerability.       |
| `lineNumber`      | `Integer`| no       | (Static only)Specific source line number to find vulnerability. |
| `fullUrl`         | `String` | no       | (Dynamic only)Absolute URL to the page with the vulnerability.  |
| `path`            | `String` | no       | (Dynamic only)Relative path to vulnerability page.              |

*Static manual findings require either parameter or filePath to be present.

##### Sample Call

Static Finding
```bash
curl --insecure -H 'Accept: application/json' -X POST --data 'isStatic=true&vulnType=Location&longDescription=This%20should%20be%20addressed.&severity=3&nativeId=24&parameter=store&filePath=C%3A%5CsampleCode%5Chome&column=2&lineText=findStore()&lineNumber=234' http://localhost:8080/threadfix/rest/applications/1/addFinding?apiKey={apiKey}
```

Dynamic Finding
```bash
curl --insecure -H 'Accept: application/json' -X POST --data 'isStatic=false&vulnType=Location&longDescription=This%20should%20be%20addressed.&severity=3&nativeId=24&parameter=store&fullUrl=www.samplewebsite.com%2Fstore%2F3&path=%2Fstore%2F3' http://localhost:8080/threadfix/rest/applications/1/addFinding?apiKey={apiKey}
```

#### Responses 
##### Success
  * [Submitting Static Finding](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-13)
  * [Submitting Static Finding](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-14)

##### Possible Failures
  * [Description Param Missing](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#description-param-missing)
  * [Vulnerability Type Param Missing](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#vulntype-param-missing)

### Vulnerability Search

#### `/rest/vulnerabilities`

| Descriptor         | Value                                     |
|:-------------------|:------------------------------------------|
| HTTP Method        | `POST`                                    |
| Description        | Returns filtered list of vulnerabilities. |
| Restricted         | false                                     |
  
##### Request Header Parameters

| Parameter | Value    | Required | Description                                     |
|:----------|:---------|:---------|:------------------------------------------------|
| `Accept`  | `String` | yes      | A value of `application/json` must be provided. |

##### Request `POST` Data Parameters

| Parameter                 | Value     | Required | Description                                              |
|:--------------------------|:----------|:---------|:---------------------------------------------------------|
| `genericVulnerabilities`  | `List`    | no       | Serialized list of generic vulnerability IDs.            |
| `teams`                   | `List`    | no       | Serialized list of team IDs.                             |
| `applications`            | `List`    | no       | Serialized list of application IDs.                      |
| `channelTypes`            | `List`    | no       | Serialized list of scanner names.                        |
| `genericSeverities`       | `List`    | no       | Serialized list of generic severity values.              |
| `numberVulnerabilities`   | `Integer` | no       | Number of vulnerabilities to return.                     |
| `parameter`               | `String`  | no       | Application input that the vulnerability affects.        |
| `path`                    | `String`  | no       | Path to the webpage where the vulnerability was found.   |
| `startDate`               | `Date`    | no       | Lower bound on scan dates.                               |
| `endDate`                 | `Date`    | no       | Upper bound on scan dates.                               |
| `showOpen`                | `Boolean` | no       | Flag to show all open vulnerabilities.                   |
| `showClosed`              | `Boolean` | no       | Flag to show all closed vulnerabilities.                 |
| `showFalsePositive`       | `Boolean` | no       | Flag to show any false positives from vulnerabilities.   |
| `showHidden`              | `Boolean` | no       | Flag to show all hidden vulnerabilities.                 |
| `numberMerged`            | `Integer` | no       | Number of vulnerabilities merged from different scans.   |
| `showDefectPresent`       | `Boolean` | no       | Flag to show any vulnerabilities with a defect.          |
| `showDefectNotPresent`    | `Boolean` | no       | Flag to show any vulnerabilities without a defect.       |
| `showDefectOpen`          | `Boolean` | no       | Flag to show any vulnerabilities with open defects.      |
| `showDefectClosed`        | `Boolean` | no       | Flag to show any vulnerabilities with closed defects.    |

##### Sample Calls

* Requesting all critical, high and medium vulnerabilities with up to 200 returned
    ```bash
    curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/vulnerabilities?apiKey={apiKey} -X POST --data 'genericSeverities%5B0%5D.intValue=3&genericSeverities%5B1%5D.intValue=4&genericSeverities%5B2%5D.intValue=5&numberVulnerabilities=200&showOpen=false&showClosed=false&showFalsePositive=false&showHidden=false'
    ``` 

* Requesting vulnerabilities for Team ID 7 and Application ID 3:

    ```bash
    curl --insecure -H 'Accept: application/json' https://host.com:8443/threadfix/rest/vulnerabilities?apiKey={apiKey} -X POST --data 'teams%5B0%5D.id=7&applications%5B0%5D.id=3&showOpen=false&showClosed=false&showFalsePositive=false&showHidden=false'
    ```

#### Responses 
##### Success
  * [Example Vuln Search Results](https://github.com/denimgroup/threadfix/wiki/ThreadFix-REST-Interface-Responses#success-14)

### Notes
The Vulnerability Search feature exposes lots of filtering functionality through the REST interface. 

In the backend, ThreadFix binds the POST parameters to the [`VulnerabilitySearchParameters`](https://github.com/denimgroup/threadfix/blob/stable/threadfix-entities/src/main/java/com/denimgroup/threadfix/data/entities/VulnerabilitySearchParameters.java) object using the x-www-url-form-encoded format of paramName=paramValue&nextParam=nextValue&etc. The ThreadFix CLI client provides a Java library to allow easier integration. The relevant code for transforming the various input parameters is [here](https://github.com/denimgroup/threadfix/blob/stable/threadfix-cli/src/main/java/com/denimgroup/threadfix/remote/ThreadFixRestClientImpl.java#L301). For a description of the available input parameters, refer to the [CLI Wiki Page](https://github.com/denimgroup/threadfix/wiki/Command-Line-Interface#vulnerability-search).

By default the search returns only 10 results. 