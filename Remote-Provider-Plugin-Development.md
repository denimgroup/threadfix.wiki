[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This is a walkthrough on how to implement your own Remote Provider plugin for ThreadFix. Much of the information presented here is similar to the creation of a scanner plugin.

## Getting Started

### Setup

There are a few things you need to do before you can start to write or edit Remote Provider support.

* Set up a development environment as described [here](https://github.com/denimgroup/threadfix/wiki/Development-Environment-Setup). 
* Download a sample scan file from your Remote Provider with the required information: type, path, and parameter for dynamic scans, and type, file, and data flow elements for static scans. Most ThreadFix importers use the XML format because most scanners support the XML format. 

### Data Format

[This page](Vulnerability-Format) may help you to understand the relationships between ThreadFix's different data types.

### Sample Files

We have included a sample Remote Provider plugin implementation in the [`threadfix-plugin-examples/remote-provider`](https://github.com/denimgroup/threadfix/tree/master/threadfix-plugin-examples) directory found in the ThreadFix git repository. In it you will find the following files:

* `SampleRemoteProvider.java`
* `SampleRemoteProviderMappingsUpdater.java`
* `SampleRemoteProviderUpdater`
* `mappings.csv`
* `provider.csv`
* `pom.xml`

When implementing your Remote Provider plugin, remember to rename these files to match the name of the Remote Provider you will be writing this implementation for.

## File Descriptions

### `SampleRemoteProvider.java`

Found in `com/denimgroup/threadfix/importer/impl/remoteprovider`

This file should be an AbstractRemoteProvider subclass. This is the file that will handle fetch the application scan files being hosted by the Remote Porvider as well as the actual parsing of the scan files. Below you'll find explanations for the core pieces of the Remote Provider class:

#### `@RemoteProvider`
This is a Spring annotation that details the metadata for the scanner. Currently, its only component is the Remote Provider's name.

#### getScans()
This method is where the remote calls are made and parsed into ThreadFix data types.

#### fetchApplications()
This method is used to retrieve the applications from the Remote Provider that have scanner data attached to them.

#### XML Parsing

Common ThreadFix importers like Arachni use SAX parsing to deal with XML. SAX is more performant than DOM parsing, and we recommend it for ThreadFix integrations. A discussion of SAX parsing is beyond the scope of this article, but here are a couple helpful links:

  * [Simple API for XML](http://en.wikipedia.org/wiki/Simple_API_for_XML)
  * [Mkyong tutorial](http://www.mkyong.com/java/how-to-read-xml-file-in-java-sax-parser/)

The ThreadFix convention is to have the SAX parser be nested inside the importer class so that it can access variables inside `AbstractChannelImporter`. This design allows helper methods like the `parseInput()`. Pass the `parseSAXInput()` method an instance of your `DefaultHandler` subclass. ThreadFix also provides `HandlerWithBuilder`, a `DefaultHandler` subclass, which helps to collect text inside XML tags.

The goal of the importer is to collect enough information to create `Finding` objects using one of the two `constructFinding()` methods found in this sample importer file. Both of them do validation and lookups for you so that you can focus on getting Strings out of the XML. The resulting Findings need to be added to the `AbstractChannelImporter` field `saxFindingList`.

Required fields:
* Path (url path or file path, if either are available)
* Parameter (if available)
* Vulnerability code. This must match a channel vulnerability entry from the database. 
* Severity code.

### `SampleRemoteProviderMappingsUpdater.java`

Found in `com/denimgroup/threadfix/importer/update/impl/`

This class adds the Remote Provider to the database so it is available to the other parts of ThreadFix. You can leverage the existing method in ChannelVulnerabilityUpdater to do all the actual work; having this file in the JAR and supplying the path in getFolder() is enough for ThreadFix to update correctly.

#### `getFolder()`

The result of this method is used to look in the resources folder of the JAR for candidate CSV files

### `SampleRemoteProviderUpdater.java`

Found in `com/denimgroup/threadfix/importer/update/impl/`

### `mappings.csv`

Found in `/resources/custom/mappings`

This file is a csv file. The format for the scan information section is Name, URL, Version Number, Instructions for downloading a scan file. The Name section must match the name given in the `@RemoteProvider` annotation.

The format for the vulnerabilities section is Name, Code, CWE ID. CWEs can be found at [this site](http://cwe.mitre.org/). The name is the display name for the vulnerability, and the code is how it appears in the XML file.

The format for the severities section is Name, Code, ThreadFix Severity ID. The ThreadFix severities are as follows:

  1. Information
  2. Low
  3. Medium
  4. High
  5. Critical

### `pom.xml`
File that contains a project's dependencies. The provided `pom.xml` has some basic dependencies, namely spring and threadfix related for any controllers, services, or entities you may want to write/access. Add or delete dependencies as you see fit.

## How To Contribute
Interested in contributing a Remote Provider plugin to ThreadFix? Email us at [support@threadfix.it](mailto:support@threadfix.it) for how to submit.