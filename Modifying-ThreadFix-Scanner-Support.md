This page describes the process of adding to scanner support in ThreadFix.

## Why?

There are two main use cases for editing the ThreadFix scanner plugin. The first is adding new scanner support. For this you will need to write a parser, include mappings from the scanner's vulnerability types to CWE types, and add scan file recognition support. The second use case is updating existing scanner support, either to fix bugs or support a new version.

## First Steps

There are a few things you need to do before you can start to write or edit scanner support.

* Set up a development environment as described [here](Environment-Setup). 
* Obtain a scanner file with the required information: type, path, and parameter for dynamic scans, and type, file, and data flow elements for static scans. Most ThreadFix importers use the XML format because most scanners support the XML format. 

## Data Format

[This page](Vulnerability-Format) may help to understand the relationships between ThreadFix domain objects.

## Writing an Importer

The actual parsing code lives in an AbstractChannelImporter subclass. There are many examples in `threadfix-importers/src/main/java/com/denimgroup/threadfix/importer/impl/upload`.

To get started, you will need to define a new `ScannerType` in the `ScannerType` enum. Right now 

``` Java
public enum ScannerType {
    ACUNETIX_WVS("acunetix", "Acunetix WVS"),
    APPSCAN_DYNAMIC("appscan", "IBM Rational AppScan"),
    ARACHNI("arachni", "Arachni"),
    ...
    YOUR_NEW_SCANNER_TYPE("newType", "Your New Type's Full Name");
    ...
}
```

Copy an existing importer or create a new class and extend `AbstractChannelImporter`.

``` Java
class YourNewChannelImporter extends AbstractChannelImporter {
    public YourNewChannelImporter() {
        super(ScannerType.YOUR_NEW_SCANNER_TYPE);
    }
}
```

### XML Parsing

Common ThreadFix importers like Arachni use SAX parsing to deal with XML. SAX is more performant than DOM parsing, and we recommend it for ThreadFix integrations. For examples, take a look at http://www.mkyong.com/java/how-to-read-xml-file-in-java-sax-parser/ or any of the ThreadFix XML importers.

Let's take a look at some of the helpers that ThreadFix provides. 

```Java
  @Override
  public Scan parseInput() {
    return parseSAXInput(new YourScannerSAXParser());
  }
```

The ThreadFix convention is to have the SAX parser be nested inside the importer class so that it can access variables inside `AbstractChannelImporter`. This design allows helper methods like the one above. Pass the `parseSAXInput()` method an instance of your `DefaultHandler` subclass. ThreadFix also provides `HandlerWithBuilder`, a `DefaultHandler` subclass, which helps to collect text inside XML tags.

```Java
public abstract class HandlerWithBuilder extends DefaultHandler {
    protected StringBuilder builder = new StringBuilder();

    protected void addTextToBuilder(char ch[], int start, int length) {
        builder.append(ch, start, length);
    }
  
    protected String getBuilderText() {
        String toReturn = builder.toString();
        builder.setLength(0);
        return toReturn;
    }
}
``` 

The goal of the importer is to collect enough information to create `Finding` objects using one of the two methods below. Both of them do validation and lookups for you so that you can focus on getting Strings out of the XML. The resulting Findings need to be added to the `AbstractChannelImporter` field `saxFindingList`.

```Java

protected enum FindingKey {
    VULN_CODE, PATH, PARAMETER, SEVERITY_CODE, NATIVE_ID, CVE, CWE, VALUE, REQUEST, RESPONSE, DETAIL, RECOMMENDATION, RAWFINDING
}

// be sure to also set the nativeId and isStatic methods in the Finding object.
@Nullable
protected Finding constructFinding(String url, String parameter,
        String channelVulnerabilityCode, String channelSeverityCode, String cweCode) {


    Map<FindingKey, String> findingMap = new HashMap<>();
    findingMap.put(FindingKey.PATH, url);
    findingMap.put(FindingKey.PARAMETER, parameter);
    findingMap.put(FindingKey.VULN_CODE, channelVulnerabilityCode);
    findingMap.put(FindingKey.SEVERITY_CODE, channelSeverityCode);
    findingMap.put(FindingKey.CWE, cweCode);
    return constructFinding(findingMap);
}

// be sure to also set the nativeId and isStatic methods in the Finding object.
@Nullable
protected Finding constructFinding(Map<FindingKey, String> findingMap) {
    
    Finding newFinding = new Finding();

    // do validation and lookups
    // full code is in AbstractChannelImporter.java

    return finding;
}
```

Required fields:
* Path (url path or file path, if either are available)
* Parameter (if available)
* Vulnerability code. This must match a channel vulnerability entry from the database. 
* Severity code.

## Updating mappings

The mappings are all contained in the folder `threadfix-importers/src/main/resources/mappings`. The directory is full of CSV files with mapping information. To add mappings, look at an example file and copy it, making sure to get one with severity information too. checkmarx.csv is an example with all of the information that a new scanner needs.

These CSV files use the following format:

```
type.info,,,
{Scanner Name}, {Website}, {version}, {Instructions}
type.vulnerabilities,,,
{Full name}, {Code, or name in XML}, {CWE ID}
... More vulnerability rows ...
type.severities,,,
{Full name}, {Code, or name in XML}, {numeric severity 1-5, 1 being the lowest}
```

CWE IDs can be found on [this site](http://cwe.mitre.org).
