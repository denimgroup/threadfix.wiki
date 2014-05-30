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

The actual parsing code lives in an AbstractChannelImporter subclass. There are many examples in threadfix-importers/src/main/java/com/denimgroup/threadfix/importer/impl/upload.

### XML Parsing

Common ThreadFix importers like Arachni use SAX parsing to deal with XML. SAX is much more performant than DOM parsing, and we recommend it for ThreadFix integrations. For examples, take a look at (this site)[http://www.mkyong.com/java/how-to-read-xml-file-in-java-sax-parser/] or any of the ThreadFix XML importers.

Let's take a look at some of the helpers that ThreadFix provides. 

```Java
  @Override
  public Scan parseInput() {
    return parseSAXInput(new YourScannerSAXParser());
  }
```

The ThreadFix convention is to have the SAX parser be nested inside the importer class. It can be run against uploaded XML using the code above. As long as you put Finding objects into saxFindingList and you had enough information, 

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


The goal of the parser is to collect enough information to create Finding objects using one of these two methods. Both of them do validation and lookups for you so that you can focus on getting Strings out of the XML. The resulting Findings need to be added to the AbstractChannelImporter field saxFindingList.


## Updating mappings

The mappings are all contained in the folder threadfix-importers/src/main/resources/mappings. The directory is full of CSV files with mapping information.