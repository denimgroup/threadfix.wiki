[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This is a walkthrough on how to implement your own Defect Tracker plugin for ThreadFix.

## Getting Started

### Setup

There are a few things you need to do before you can start to write or edit defect tracker support.

* Set up a development environment as described [here](https://github.com/denimgroup/threadfix/wiki/Development-Environment-Setup). 
* Set up a Team with an Application with at least one scan file uploaded containing vulnerabilities. If you're not sure about how to do that, check out our [getting started guide](https://github.com/denimgroup/threadfix/wiki/Getting-Started#demo).

### Sample Files

We have included a sample Defect tracker plugin implementation in the [`threadfix-plugin-examples/defect-tracker`](https://github.com/denimgroup/threadfix/tree/master/threadfix-plugin-examples) directory found in the ThreadFix git repository. In it you will find the following files:

* `SampleTracker.java`
* `SampleTrackerUpdater.java`
* `example.csv`
* `pom.xml`

When implementing your defect tracker plugin, remember to rename these files to match the name of the defect tracker you will be writing this implementation for.

## File Descriptions

### `SampleTracker.java`

Found in `com/denimgroup/threadfix/plugin/`

This file should be an AbstractDefectTracker subclass. This is the file that will handle the actual submitting defects to the defect tracker and updating the status of defects currently on the ThreadFix server. 

Notes
  * You could get away with returning string literals from getProductNames() and getProjectIdByName() if they don't change often or you are tracking only certain applications.
  * If you assume valid input, return true from all three hasValid... methods.

Below you'll find explanations for the core pieces of the Tracker class:

#### `createDefect()`

This method bundles together all the vulnerabilities chosen to be submitted to the Defect Tracker of choice into a Defect object and facilitates the submission of that defect. It returns an id for the Defect object stored within ThreadFix. If you only need to export, this is the only method you need to implement.

#### `getMultipleDefectStatus()`

This method is only necessary if you want changes made to defect on the Defect Tracker to appear in ThreadFix.

#### `getBugUrl()`

This method is to provide the defect url for linking to the defect's page on the Defect Tracker.

#### `getProjectMetadata()`

This method grabs all project metadata required to create the defect on the defect tracker. Static options can be used in getProjectMetadata. Not all of the fields need to be implemented.

#### `hasValidCredentials()`

This method is used to check if username, password and url are valid for connection to target Defect Tracker.

#### `hasValidProjectName()`

This method is used to check the Defect Tracker server-side whether a valid project has been selected for a Defect.

#### `hasValidUrl()`

Given only getUrl(), make sure that there is a valid endpoint that you can use.

### `SampleTrackerUpdater.java`

Found in `com/denimgroup/threadfix/importer/update/impl/`

 This class adds the defect tracker to the database so it is available to the other parts of ThreadFix. You can leverage the existing method in DefectTrackerUpdater to do all the actual work; having this file in the JAR and supplying the path in getFolder() is enough for ThreadFix to update correctly.

#### `getFolder()`

The result of this method is used to look in the resources folder of the JAR for candidate CSV files.

### `example.csv`

Found in `/resources/custom/`

The format for the WAF information section is just Name. The format for the directives section is just to list the types of directives the WAF accepts.

### `pom.xml`
File that contains a project's dependencies. The provided `pom.xml` has some basic dependencies, namely spring and threadfix related for any controllers, services, or entities you may want to write/access. Add or delete dependencies as you see fit.

## How To Contribute
Interested in contributing a scanner plugin to ThreadFix? Email us at [support@threadfix.it](mailto:support@threadfix.it) for how to submit.