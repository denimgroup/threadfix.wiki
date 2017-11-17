[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This is a walkthrough on how to implement your own scanner plugin for ThreadFix.

## Getting Started

### Setup

There are a few things you need to do before you can start to write or edit scanner support.

* Set up a development environment as described [here](https://github.com/denimgroup/threadfix/wiki/Development-Environment-Setup). 
* Obtain a scanner file with the required information: type, path, and parameter for dynamic scans, and type, file, and data flow elements for static scans. Most ThreadFix importers use the XML format because most scanners support the XML format. 

### Data Format

[This page](Vulnerability-Format) may help you to understand the relationships between ThreadFix domain objects.

### Sample Files

We have included a sample scanner plugin implementation in the [`threadfix-plugin-examples/importer`](https://github.com/denimgroup/threadfix/tree/master/threadfix-plugin-examples/importer) directory found in the ThreadFix git repository. In it you will find the following files:

* `SampleImporter.java`
* `SampleImporterUpdater.java`
* `sample.csv`
* `pom.xml`

When implementing your scanner plugin, remember to rename these files to match the name of the scanner you will be writing this implementation for.

## File Descriptions

### `SampleImporter.java`

Found in `com/denimgroup/threadfix/importer/impl/upload`

This file should be an AbstractChannelImporter subclass. This is the file that will handle the actual parsing of the scan file. Below you'll find explanations for the core pieces of the Importer class:

#### `@ScanImporter`

This is a Spring annotation that details the metadata for the scanner. It has seven possible components:

  * `scannerName`: 
       Name of the scanner. Must match value in `sample.csv`.
  * `format`:
  	   File format of the scan result. File types include `XML, ZIP, JSON, HTML, OTHER`. Default format is `XML`.
  * `jsonStructure`: 
      If scan results are in JSON, this enum details what type of structure to be expected `OBJECT, LIST_OF_OBJECTS, NONE`. Default is `NONE`.
  * `jsonProperties`:
  	  An array of JSON properties. Default is `{}`.
  * `startingXMLTags`:
      An array detailing the scan result's startingXMLTags. Default is `{}`.
  * `startingXMLTagSets`: A set of arrays detailing the scan result's possible startingXMLTags. Default is `{}`.
  * `zipItems`:
      An array of the zip items if the scan result format is `ZIP`. Default is `{}`. 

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


### `SampleImporterUpdater.java`

Found in `com/denimgroup/threadfix/importer/update/impl/`

This class adds the importer to the database so it is available to the other parts of ThreadFix. You can leverage the existing method in ChannelVulnerabilityUpdater to do all the actual work; having this file in the JAR and supplying the path in getFolder() is enough for ThreadFix to update correctly.

#### `getFolder()`

The result of this method is used to look in the resources folder of the JAR for candidate CSV files

### `sample.csv`

Found in `/resources/custom/`

This file is a csv file. The format for the scanner information section is Name, URL, Version Number, Instructions to obtain a scan file. The Name section must match the name given in the `@ScanImporter` annotation.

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
Interested in contributing a scanner plugin to ThreadFix? Email us at [support@threadfix.it](mailto:support@threadfix.it) for how to submit.