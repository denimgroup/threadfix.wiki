[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This is a walkthrough on how to implement your own WAF plugin for ThreadFix.

## Getting Started

### Setup

There are a few things you need to do before you can start to write or edit WAF support.

* Set up a development environment as described [here](https://github.com/denimgroup/threadfix/wiki/Development-Environment-Setup). 
* Set up a Team with an Application with at least one scan file uploaded containing vulnerabilities. If you're not sure about how to do that, check out our [getting started guide](https://github.com/denimgroup/threadfix/wiki/Getting-Started#demo).

### Sample Files

We have included a sample WAF plugin implementation in the [`threadfix-plugin-examples/waf`](https://github.com/denimgroup/threadfix/tree/master/threadfix-plugin-examples/waf) directory found in the ThreadFix git repository. In it you will find the following files:

* `SampleWAF.java`
* `SampleImporterUpdater.java`
* `sample.csv`
* `pom.xml`

When implementing your WAF plugin, remember to rename these files to match the name of the scanner you will be writing this implementation for.

## File Descriptions

### `SampleWAF.java`

Found in `com/denimgroup/threadfix/service/waf/`

This class is a RealTimeProtectionGenerator subclass. This is the file that will handle generating WAF rules for your usage.

#### `getSupportedVulnerabilityTypes()`
Returns the vulnerability types that your WAF would be able to generate rules for.

#### `getVulnerabilitiesWithParameters()`
Returns the vulnerability types that normally deal with input paramters that your WAF would be able to generate rules for.

#### `generateRuleWithParameter()`
Uses the `getVulnerabilitiesWithParameters()` method to determine which vulnerabilities to creates a rules for and returns those rules. Normally occurs in `POST` requests.

#### `getVulnerabilitiesWithPayloadInUrl()`
Returns the vulnerability types that normally deal with payloads in the url that your WAF would be able to generate rules for. Normally occurs in `GET` requests.

#### `generateRuleWithPayloadInUrl()`
Uses the `getVulnerabilitiesWithPayloadInUrl()` method to determine which vulnerabilities to create a rule for and returns those rules.

#### `getVulnerabilitiesAtExactUrl()`
Returns the vulnerability types that normally deal with blocking all requests to a specific url that your WAF would be able to generate rules for.

#### `generateRuleForExactUrl()`
Uses the `getVulnerabilitiesAtExactUrl()` method to determine which vulnerabilities to create a rule for and returns those rules.

#### `makeRule()`
Develop your own WAF rules based on specific vulnerabilities in your Application.  

### `SampleImporterUpdater.java`

Found in `com/denimgroup/threadfix/importer/update/impl/`

This class adds the importer to the database so it is available to the other parts of ThreadFix. Having this file in the JAR and supplying the path in getFolder() is enough for ThreadFix to update correctly.

#### `getFolder()`

The result of this method is used to look in the resources folder of the JAR for candidate CSV files

### `sample.csv`

Found in `/resources/custom/`

The format for the WAF information section is just Name. The format for the directives section is just to list the types of directives the WAF accepts.

### `pom.xml`
File that contains a project's dependencies. The provided `pom.xml` has some basic dependencies, namely spring and threadfix related for any controllers, services, or entities you may want to write/access. Add or delete dependencies as you see fit.

## How To Contribute
Interested in contributing a scanner plugin to ThreadFix? Email us at [support@threadfix.it](mailto:support@threadfix.it) for how to submit.