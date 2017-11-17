[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

## Setup

The important step in configuring HAM is to tell ThreadFix where the source code is. You can specify either the file path or the Git URL, branch, and authentication. You can adjust these settings at any time by going to the Application page, clicking Action, then clicking Edit/Delete. More information on configuring HAM can be found [here](https://github.com/denimgroup/threadfix/wiki/Hybrid-Analysis-Mapping-Configuration).

## Upload Scans

ThreadFix parses scan files from various scanners. These scans come into the HAM part of ThreadFix as collection of Finding objects. Findings contain partial information. For static Findings, the file name, line number, and data flow are available. For dynamic Findings, the path, parameter and HTTP method are available. Once we have this partial data, we can use HAM to find the rest of it.

## Running HAM

### Detect the framework

If the type has not been configured in the application edit modal, we need to figure out which parser to use. Given a source root, we need to figure out which framework it is. This involves looking for framework configuration files and various file extensions to determine which framework parsing library to use.

### Parse source code

First, we have to find all relevant framework files. For Spring this is Spring context files, @Controller files, and Entity files. For JSPs this is the .jsp files. Other frameworks use other files. Then we expand this information into Endpoint objects:

```java
public interface Endpoint extends Comparable<Endpoint> {

    @Nonnull
  Set<String> getParameters();

    @Nonnull
  Set<String> getHttpMethods();

    @Nonnull
  String getUrlPath();

    @Nonnull
  String getFilePath();
  
  int getStartingLineNumber();
  
  int getLineNumberForParameter(String parameter);
  
  boolean matchesLineNumber(int lineNumber);

  // more contents omitted

}
```

### Create and use EndpointDatabase

The EndpointDatabase interface is as follows:

```java
public interface EndpointDatabase extends EndpointGenerator {

    @Nullable
    Endpoint findBestMatch(EndpointQuery query);

    @Nonnull
    Set<Endpoint> findAllMatches(EndpointQuery query);

    @Nonnull
    FrameworkType getFrameworkType();
  
}
```

As you can see, we need to create EndpointQuery objects to use this class. We create EndpointQueries from Finding objects using ThreadFixInterface:

```java
public class ThreadFixInterface {

    private ThreadFixInterface(){}

    public static EndpointQuery toEndpointQuery(Finding finding) {
      // format copying 
    }
}
```

Once we have Findings and an EndpointDatabase, the `process(Finding)` method below is called for each Finding. This method attempts to find a relevant Endpoint parsed by the HAM system and copy its file path and URL path into the calculatedFilePath and calculatedUrlPath fields in the Finding object.

```java
class FullSourceFindingProcessor implements FindingProcessor {

    @Nullable
    private final EndpointDatabase database;

    @Nullable
    private final ParameterParser parameterParser;

    @Nonnull
    private final FindingProcessor noSourceProcessor;

    public FullSourceFindingProcessor(ProjectConfig config, Scan scan) {
        PathCleaner cleaner = PathCleanerFactory.getPathCleaner(
                config.getFrameworkType(), ThreadFixInterface.toPartialMappingList(scan));

        noSourceProcessor = new NoSourceFindingProcessor(cleaner);

        database = EndpointDatabaseFactory.getDatabase(config.getRootFile(),
                config.getFrameworkType(), cleaner);

        parameterParser = ParameterParserFactory.getParameterParser(config);

    }

    @Override
    public void process(@Nonnull Finding finding) {
        String parameter = null;
        Endpoint endpoint = null;

        if (parameterParser != null) {
            if (finding.getSurfaceLocation() != null) {
                parameter = parameterParser.parse(toEndpointQuery(finding));
                finding.getSurfaceLocation().setParameter(parameter);
            }
        }

        if (database != null) {
            endpoint = database.findBestMatch(toEndpointQuery(finding));
        }

        if (endpoint != null) {
            finding.setCalculatedFilePath(endpoint.getFilePath());
            finding.setCalculatedUrlPath(endpoint.getUrlPath());

            if (parameter != null) {
                finding.setEntryPointLineNumber(endpoint.getLineNumberForParameter(parameter));
            } else {
                finding.setEntryPointLineNumber(endpoint.getStartingLineNumber());
            }

        } else {

            // let's try without the parameter in order to degrade gracefully
            noSourceProcessor.process(finding);
        }
    }
}
```

Once each Finding has had file and url paths calculated using this class, the normal merge process continues. The relevant bits are shown below. The merge process is described in more detail [here](Vulnerability-Merging).

```java

public class FindingMatcher {

  public boolean doesMatch(Finding finding, Vulnerability vuln) {
    if (finding == null || vuln == null) {
      return false;
    }

    // iterate through the findings of the vulnerability and try to match
    // them to the finding
    for (Finding vulnFinding : vuln.getFindings()) {
      if (!finding.getIsStatic()) {
        if (!vulnFinding.getIsStatic()       && dynamicToDynamicMatch(finding, vulnFinding)) {
          return true;
        } else if (vulnFinding.getIsStatic() && dynamicToStaticMatch(finding, vulnFinding)) {
          return true;
        }
      } else {
        if (!vulnFinding.getIsStatic()       && dynamicToStaticMatch(vulnFinding, finding)) {
          return true;
        } else if (vulnFinding.getIsStatic() && staticToStaticMatch(finding, vulnFinding)) {
          return true;
        }
      }
    }

    return false;
  }

  private boolean staticToStaticMatch(Finding oldFinding, Finding newFinding) {
    return oldFinding != null && newFinding != null &&
        genericVulnsMatch(oldFinding, newFinding) &&
        compareSurfaceLocationParameter(oldFinding, newFinding) &&
        compareDataFlows(oldFinding, newFinding);
  }

  private boolean dynamicToStaticMatch(Finding dynamicFinding, Finding staticFinding) {
    return dynamicFinding != null && staticFinding != null &&
        genericVulnsMatch(dynamicFinding, staticFinding) &&
        compareStaticAndDynamicPaths(dynamicFinding, staticFinding) &&
        compareSurfaceLocationParameter(dynamicFinding, staticFinding);
  }

  private boolean dynamicToDynamicMatch(Finding newFinding, Finding oldFinding) {
    return newFinding != null && oldFinding != null &&
        genericVulnsMatch(oldFinding, newFinding) &&
        compareSurfaceLocationPaths(oldFinding, newFinding) &&
        compareSurfaceLocationParameter(oldFinding, newFinding);
  }

  // Use HAM stuff
  private boolean compareStaticAndDynamicPaths(Finding dynamicFinding,
      Finding staticFinding) {
    
    boolean dynamicMatch, staticMatch = false;
    
    dynamicMatch = comparePaths(staticFinding.getCalculatedUrlPath(),
        dynamicFinding.getCalculatedUrlPath());
    
    if (!dynamicMatch) {
      staticMatch = sourceFileNameCompare(dynamicFinding.getCalculatedFilePath(),
          staticFinding.getCalculatedFilePath());
    }
    
    return dynamicMatch || staticMatch;
  }

  // more method implementations in FindingMatcher.java
}

```

