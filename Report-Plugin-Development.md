[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This is a walkthrough on how to implement your own report plugin for ThreadFix.

## Getting Started
We have included a skeleton of the report plugin module in the ThreadFix git repository. The skeleton module's name is `report-plugin`. In it you will find the following files:

* `PluginNameReport.java` *
* `report-plugin.js` *
* `reportPlugin.jsp` *
* `web-fragment.xml`
* `pom.xml`

Of these files, you will need to rename those marked here with an asterisk. Rename the files to match the purpose/goal of your report. For instance, if your report's purpose is to show vulnerabilities closed over time, you might rename these files as such: `ClosedVulnerabilitiesReport.java`, `closed-vulnerabilities-report.js`, `closedVulnReport.jsp`.

## File Descriptions

### `PluginNameReport.java`
This file is an empty annotated class, the annotation containing all the metadata necessary to build your plugin. The following are those pieces of metadata:

#### `jsRelFilePath`
* This is the relative file path to the javascript file that contains any and all js your report depends on
* Rename the javascript file based on the name/description of report

#### `jspRelFilePath`
        
* This is the relative file path to the jsp file that contains any and all html the report plugin needs for rendering
* Rename the jsp file based on the name/description of report

#### `shortName`
* This serves as the unique short name of the report
* Rename this property based on the name/description of report

#### `displayName`
* This is the name that is displayed in System Settings in reference to the report plugin
* Rename this property based on the name/description of report

#### `locations`
* All the places where this report can be displayed in ThreadFix
* Available locations are found in the ReportLocation enum
 * `locations = { ReportLocation.TEAM, ReportLocation.APPLICATION }`

### `report-plugin.js`

Found in `/resources/META-INF/resources/scripts`

This file will contain any and all javascript your report depends on. Any angular controllers, directives, factories, any svg implementations--all of it will reside here. This file will programmatically be included in a script tag on the page where you choose your report to be displayed.

### `reportPlugin.jsp`

Found in `/resources/META-INF/resources/WEB-INF/views/application/widgets`

This jsp file is the parent jsp that will contain any and all html and angular references your report will need for rendering. You can create additional jsps to be included in this parent jsp as you see fit. The rendered report can be of any reasonable height, but must be constrained to a width of no more than 300px.

### `web-fragment.xml`
According to this [eclipse documentation](http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.jst.j2ee.doc.user%2Ftopics%2Ftwebfragproj.html), a web fragment is a logical partitioning of the web application in such a way that the frameworks being used within the web application can define all the artifacts without requiring you to edit or add information in the web.xml. We include the web-fragment.xml here for that convenience. Read more about web fragments [here](https://blogs.oracle.com/swchan/entry/servlet_3_0_web_fragment).

You will need to change the name property found under the `<name>` tag to something based on the name/description of your report.

### `pom.xml`
File that contains a project's dependencies. The provided `pom.xml` has some basic dependencies, namely spring and threadfix related for any controllers, services, or entities you may want to write/access. Add or delete dependencies as you see fit.

## Data Access
Relevant dependencies to have defined in your `pom.xml`:
* `threadfix-service-interfaces`
* `threadfix-entities`
* `threadfix-data-access`

In order to access ThreadFix data, like scans, vulnerabilities, etc, you can use the service methods we've written. You can find these service interfaces in the `threadfix-service-interfaces` module. You can find the data entities the service methods return defined in the `threadfix-entities` module. If you plan to write some of your own services and you need DAO access, make sure to include the `threadfix-data-access` module in your `pom.xml`. To find examples on how we handle data access in ThreadFix application, check out some of the controllers in the threadfix-main module (e.g. `TeamDetailPageController.java`).

## How To Contribute
Interested in contributing a report to ThreadFix? Email us at [support@threadfix.it](mailto:support@threadfix.it) for how to submit.