To add integration with a new tool to ThreadFix, there are only two files you need to add. Right now this guide only covers scanners with XML output. All other scanners require more changes to the code, specifically `ScanTypeCalculationServiceImpl`.

## 1. Importer class
Implement an `AbstractChannelImporter` subclass with the `@ScanImporter` annotation. A basic example is given below. This version does not parse a file, but does show the various options you have for creating `Finding`s. Note that this file must be in the package `com.denimgroup.threadfix.importer.impl.upload`. The correct folder is `threadfix-importers/src/main/java/com/denimgroup/threadfix/importer/impl/upload`.

```java
package com.denimgroup.threadfix.importer.impl.upload;

import com.denimgroup.threadfix.annotations.ScanFormat;
import com.denimgroup.threadfix.annotations.ScanImporter;
import com.denimgroup.threadfix.data.ScanCheckResultBean;
import com.denimgroup.threadfix.data.ScanImportStatus;
import com.denimgroup.threadfix.data.entities.DataFlowElement;
import com.denimgroup.threadfix.data.entities.Finding;
import com.denimgroup.threadfix.data.entities.Scan;
import com.denimgroup.threadfix.importer.impl.AbstractChannelImporter;

import javax.annotation.Nonnull;
import javax.annotation.Nullable;
import java.util.Calendar;
import java.util.List;
import java.util.Map;

import static com.denimgroup.threadfix.CollectionUtils.list;
import static com.denimgroup.threadfix.CollectionUtils.newMap;

/**
 * Created by mac on 9/26/14.
 */
@ScanImporter(
        scannerName = "SampleScanner", // This name must match the name in the CSV file
        format = ScanFormat.XML,
        startingXMLTags = { "SampleScanFile", "Vulnerabilities" } // this is used when determining the scan type
)
public class SampleScanFileImporter extends AbstractChannelImporter {

    // public 0-arg constructor is mandatory so we can instantiate by reflection
    public SampleScanFileImporter() {
        super("SampleScanner");
    }

    @Nullable
    @Override
    public Scan parseInput() {

        // your code to populate the scan goes here
        // inputStream will contain the stream for your scan file
        // SAX parsers are preferred for parsing XML

        Scan scan = new Scan();

        // You will create multiple maps as follows with content from the uploaded file
        // this class won't parse anything, but will describe the various options available in the map.

        Map<FindingKey, String> findingKeyStringMap = newMap();

        // the URL path
        findingKeyStringMap.put(FindingKey.PATH, "/login.jsp");

        // the HTTP parameter
        findingKeyStringMap.put(FindingKey.PARAMETER, "username");

        // whatever you use as a code in your CSV file for vulnerabilities
        findingKeyStringMap.put(FindingKey.VULN_CODE, "XSS");

        // whatever you use as a code in your CSV file for severities
        findingKeyStringMap.put(FindingKey.SEVERITY_CODE, "Low");

        // If you have the CWE then this can be used to automatically create mappings
        findingKeyStringMap.put(FindingKey.CWE, "79");

        // Recommendations from the scanner about how to fix the issue
        findingKeyStringMap.put(FindingKey.RECOMMENDATION, "Properly encode all strings that are added to a page.");

        // (Dynamic only) Request the scanner used when conducting the attack
        findingKeyStringMap.put(FindingKey.REQUEST, "HTTP 1.1 ....");

        // (Dynamic only) Response from the webapp showing the vulnerability
        findingKeyStringMap.put(FindingKey.RESPONSE, "<script>alert('xss')</script>");

        // entire XML representing the vulnerability
        findingKeyStringMap.put(FindingKey.RAWFINDING, "<vulnerability>...</vulnerability>");

        // If your scanner keeps track of vulnerabilities then this field can be used
        // to make sure there is a 1:1 relationship with the scanner.
        // Otherwise it will be automatically generated.
        findingKeyStringMap.put(FindingKey.NATIVE_ID, "246n23b3");

        // String containing information from the scanner about the vulnerability type
        findingKeyStringMap.put(FindingKey.DETAIL, "XSS occurs when content is not properly escaped...");

        Finding finding = super.constructFinding(findingKeyStringMap);

        // be careful, constructFinding can return null if not given enough information
        if (finding == null) {
            throw new IllegalStateException("XML was invalid or we didn't parse out enough information");
        }
        
        finding.setNativeId("test");

        // for static findings

        // each element represents a location in the code, so it needs the file, line number, and line text
        DataFlowElement element = new DataFlowElement();
        element.setLineNumber(3);
        element.setLineText("model.setAttribute(\"username\", username);");
        element.setSourceFileName("/path/to/files/Controller.java");

        List<DataFlowElement> dataFlowElements = list(element);
        finding.setIsStatic(true); // you'll need to do this for static findings; it affects the merge process
        
        finding.setDataFlowElements(dataFlowElements);
        
        // end static finding section
        

        List<Finding> findingList = list(finding);

        scan.setFindings(findingList);

        return scan;
    }

    @Nonnull
    @Override
    public ScanCheckResultBean checkFile() {

        // Do checks to determine the correct ScanImportStatus to return
        // this is where duplicate scan checking happens
        // the Calendar should be the scan date

        return new ScanCheckResultBean(ScanImportStatus.SUCCESSFUL_SCAN, Calendar.getInstance());
    }
}
```

## 2. Mappings file.
This file is a csv file and must go in the `threadfix-importers/src/main/resources/mappings/scanner` folder. The contents should be as follows:

```CSV
9/26/2014 3:50:00
type.info,,,
SampleScanner,http://www.sample.com,1.0 VersionNumber,Instructions on how to get the scan file
type.vulnerabilities,,,
Cross-Site Scripting,XSS,79,
type.severities,,,
Information,Information,1,1
High,High,4,4
Medium,Medium,3,3
Low,Low,2,2
```

The format for the scanner information section is Name, URL, Version Number, Instructions to obtain a scan file. The Name section must match the name given in the `@ScanImporter` annotation.

The format for the vulnerabilities section is Name, Code, CWE ID. CWEs can be found at [this site](http://cwe.mitre.org/). The name is the display name for the vulnerability, and the code is how it appears in the XML file.

The format for the severities section is Name, Code, ThreadFix Severity ID. The ThreadFix severities are as follows:

1. Information
2. Low
3. Medium
4. High
5. Critical

## Sample Scan

```XML
<SampleScanFile>
  <Vulnerabilities>
    <Vulnerability>
      <Path>login.jsp</Path>
      <Parameter>username</Parameter>
      <Type>XSS</Type>
      <Severity>High</Severity>
    </Vulnerability>
  </Vulnerabilities>
</SampleScanFile>
```

When the above files are added to the specified directories and ThreadFix is restarted, you should be able to upload the XML given above to ThreadFix and see results.


## SAX Parsing

Most ThreadFix parsers use SAX parsing to retrieve `Finding`s from XML. A discussion of SAX parsing is beyond the scope of this article, but here are a couple helpful links:

[Wikipedia link](http://en.wikipedia.org/wiki/Simple_API_for_XML)
[Mkyong tutorial](http://www.mkyong.com/java/how-to-read-xml-file-in-java-sax-parser/)

Here is a version of our SampleScanner class that uses SAX parsing to retrieve a `Finding` from the above XML.

