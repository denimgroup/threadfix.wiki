Describes how to implement a custom Defect Tracker and add it to ThreadFix

<wiki:toc max_depth="3" />

# Integrating a Custom Defect Tracker to ThreadFix 

## **There are 3 steps to Defect Tracker integration.**

### Implementing the Java class 

The easiest way to develop an extension is inside the normal ThreadFix environment. Code completion will work and there are other handy examples of Defect Trackers. Instructions to set this up are here: [Environment Setup] (Environment-Setup)

After the environment is set up, copy the code at the bottom of the page, change its name, and start implementing! The code will compile and run in ThreadFix but won't do much. The comments and sample code should help with each method that you can implement.

### Exporting the JAR 

Right click on the class name in the Package Explorer, select Export, select JAR file under the Java folder, and click Finish.

For the package, drop the JAR in ThreadFix root\tomcat\webapps\threadfix\WEB-INF\lib. 

You will need to use SCP, a shared folder, or some other file transfer method to get it into the VM. Once you have the JAR somewhere on the VM filesystem, copy it to /home/vagrant/artifacts/{timestamp}/threadfix/WEB-INF/lib

###  Adding an entry to the database 

We don't have a front-end method for this right now, but thankfully neither database that ThreadFix is packaged with is hard to update.

### Release Package - HSQL 

With ThreadFix shut down, go to ThreadFix root/database and open up threadfix.script. Find the line "INSERT INTO DEFECTTRACKERTYPE VALUES(2,'com.denimgroup.threadfix.service...", then copy it and change the full name to be your class name and the third parameter to be the name you want in the UI. Save and quit.

You can also use a SQL interface if you have one set up for HSQL. Look below for the MySQL SQL.

### VM - MySQL 

If you haven't changed the MySQL password (and you should change the MySQL password if you care about security) then login with threadfix and tfpassword like normal: mysql -uthreadfix -p and then type tfpassword. Once inside, execute:

```
use threadfix;
INSERT INTO DefectTrackerType (fullClassName, name) VALUES ('com.denimgroup.threadfix.service.defects.CustomDefectTracker', 'Custom');
```

With your custom values. Then restart tomcat

`sudo service tomcat6 restart`

and you should be able to use your new Defect Tracker code.

To get a copy of the VM, use the link on the [ThreadFixVMAppliance] page.

# Sample Code 
```
package com.denimgroup.threadfix.service.defects;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import com.denimgroup.threadfix.data.entities.Defect;
import com.denimgroup.threadfix.data.entities.Vulnerability;

public class CustomDefectTracker extends AbstractDefectTracker {

  /*
   * You can implement only parts of this class and have functional integration.
   * 
   * If you assume valid input, return true from all three hasValid... methods.
   * 
   * If you don't care about error messages when submission fails, return a string literal from getTrackerError()
   * 
   * Static options can be used in getProjectMetadata, just expand on the code that's already there. 
   * Not all of the fields need to be implemented.
   * 
   * You could also get away with returning string literals from getProductNames() and getProjectIdByName() if they 
   * don't change often or you are tracking only certain applications.
   * 
   * getBugUrl is purely for convenience when viewing the defect page.
   * 
   * createDefect() is obviously the most important. If you only need to export, just implement that.
   * 
   * getMultipleDefectStatus is only necessary if you want changes to appear in ThreadFix.
   * 
   */
  
  @Override
  public String createDefect(List<Vulnerability> vulnerabilities,
      DefectMetadata metadata) {   
    String id = "TEST-1";
    
    log.info("Creating Defect.");
    
    // In this method, you'll want to construct whatever message you want in the Defect Tracker
    // using information from the vulnerabilities 
        
    StringBuilder message = new StringBuilder();
    
    message.append(metadata.getPreamble());
    
    for (Vulnerability vulnerability : vulnerabilities) {
      message.append("Found vulnerability with type " + 
              vulnerability.getGenericVulnerability().getName() + 
              " at location " + vulnerability.getSurfaceLocation().getPath() +
              " with parameter " + vulnerability.getSurfaceLocation().getParameter());
    }
        
    // Then you'll want to construct your request to your tracker using the metadata bean
    // something like this, although probably not all of these will apply
    Map<String, String> bugHash = new HashMap<String, String>();
    bugHash.put("title", metadata.getDescription());
    bugHash.put("details", message.toString());
    bugHash.put("severity", metadata.getSeverity());
    bugHash.put("component", metadata.getComponent());
    bugHash.put("product", getProjectId());
    bugHash.put("priority", metadata.getPriority());
    bugHash.put("version", metadata.getVersion());
    bugHash.put("status", metadata.getStatus());
    
    // Submit to your tracker using whatever method you need. 
    // XML-RPC and JSON REST examples are in BugzillaDefectTracker and JiraDefectTracker respectively.
    
    // Return the resulting id from the tracker
    return id;
  }

  @Override
  public String getBugURL(String endpointURL, String bugID) {
    // Here you want to return the URL that points to the bug page. Something like
    // return endpointURL + "/xmlrpc.cgi?bugId=" + bugID;
    
    log.info("Returning the Bug URL.");
    
    return null;
  }

  @Override
  public Map<Defect, Boolean> getMultipleDefectStatus(List<Defect> defectList) {
    Map<Defect, Boolean> statusMap = new HashMap<Defect, Boolean>();
    
    log.info("Updating bug statuses.");
    
    // Find the open or closed status for each defect.
    for (Defect defect : defectList) {
      if (defect != null) {
        // do whatever to get the status
        statusMap.put(defect, true); // whether the defect is open or closed
        defect.setStatus("Actual Status"); // ASSIGNED / RESOLVED / CLOSED / etc. 
        // This will be displayed as the status for the defect
      }
    }
    
    return statusMap;
  }

  @SuppressWarnings("unused")
  @Override
  public String getProductNames() {
    log.info("Getting list of product names.");
    
    // In this method you will have a username and password that the user configured as well as
    // the endpoint URL that was previously configured. These can be accessed with
    
    String usernameToSubmit = getUsername();
    String passwordToSubmit = getPassword();
    String urlToUse = getUrl();
    
    // Do whatever to get the product names, then concatenate them together with commas separating them
        
    // If you use the setLastError method and return null, 
    // the user will be presented with the passed string as an error message.
    setLastError("The request for product names failed because the credentials are incorrect.");
    
    return "Comma,Separated,Product Names";
  }

  @Override
  public String getProjectIdByName() {
    // In this method, in addition to getUsername(), getPassword(), and getUrl(), 
    // getProjectName() should return a valid product name.
    // Your job is to use this information to find the corresponding ID.
    // If you do not have separate names and IDs, just use the name.
    
    // maybe do web requests
    
    log.info("Finding id for project " + getProjectName());
    
    return "internal ID";
  }

  @Override
  public ProjectMetadata getProjectMetadata() {
    log.info("Collecting project metadata");
    
    // This method is a little trickier than the previous ones.
    // You will have username, password, url, projectname, and projectid.
    // either make a request or populate lists in code and return a ProjectMetadata object.
    // The values you present here are options that the user will select that will then come back
    // in the defectmetadata object for createDefect().
    
    List<String> statuses = new ArrayList<String>();
    List<String> components = new ArrayList<String>();
    List<String> severities = new ArrayList<String>();
    List<String> versions = new ArrayList<String>();
    List<String> priorities = new ArrayList<String>();
        
    
    // Something like this should get you off the ground
    // if you want to dynamically populate these there are examples for JIRA and Bugzilla in those classes.
    statuses.add("New");
    statuses.add("Confirmed");
    
    components.add("TestComponent");
    components.add("ThreadFix");
    
    severities.add("Critical");
    severities.add("Medium");
    
    versions.add("1");
    versions.add("2");
    
    priorities.add("P1");
    priorities.add("P2");
    
    return new ProjectMetadata(components, versions, 
        severities, statuses, priorities);
  }

  @Override
  public String getTrackerError() {
    // When a defect submission fails, this method is used to update the JobStatus with the correct
    // error message. Not absolutely necessary.
    log.info("Returning the error from the tracker.");
    return "The tracker failed to export a defect.";
  }

  @Override
  public boolean hasValidCredentials() {
    // getUrl(), getPassword(), and getUsername will work here.
    // Given those, check the credentials for validity.
    log.info("Checking credentials.");
    return true;
  }

  @Override
  public boolean hasValidProjectName() {
    // getProjectName() as well as credentials and the URL are available here.
    // this is used to check server-side that the user picked a valid option from the drop-down.
    log.info("Checking Project Name.");
    return true;
  }

  @Override
  public boolean hasValidUrl() {
    // Given only getUrl(), make sure that there is a valid endpoint that you can use.
    log.info("Checking URL.");
    return true;
  }

}

```
-----

## If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)