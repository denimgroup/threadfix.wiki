Describes switching the ThreadFix database to MySQL

#  Introduction 

*These instructions apply to version 2.0M2 and 1.2 of ThreadFix only. They are likely to change in later releases.*

To switch ThreadFix to use MySQL instead of HSQL, you'll need to have a couple things ready:

 * A ThreadFix instance [available here] (http://code.google.com/p/threadfix/downloads/list)
 * A MySQL instance [available here] (http://www.mysql.com/downloads/)

Once you have these things, you can start with the instructions in the next section.

These instructions refer to the ThreadFix 2.0M2 zip package, although they should be easy to adapt for other environments.

# ThreadFix Configuration 

First, if ThreadFix doesn't have a folder in tomcat/webapps, unzip the threadfix.war file to a folder named threadfix. Starting the server will unzip the WAR automatically.

  * Go to tomcat/webapps/threadfix/WEB-INF/classes.
  * Delete the file jdbc.properties.
  * Rename jdbc.properties.mysql to jdbc.properties.
  * Edit lines 15 and 16 or jdbc.properties to reflect your username and password.
  * If your MySQL instance is on another machine, you will need to edit line 14 and replace localhost with the name of the other machine.
  * *Only for 1.0.1 users!* Download and copy the MySQL JDBC driver JAR file into the ThreadFix lib folder (at ThreadFix\tomcat\webapps\threadfix\WEB-INF\lib).

Now everything is done on the ThreadFix side. We still need to import data into MySQL.

# ThreadFix Configuration 

## Create the Tables 

If the ThreadFix MySQL user does not have permissions to create databases (it is not recommended to run as root, for example) create a database named threadfix in MySQL.

At this point, start ThreadFix and verify that it starts. This will create tables in MySQL if done correctly. You can verify that tables have been created by entering the MySQL shell and executing the commands

{{{
use threadfix;
show tables;
}}}

Number of results depend on version.
  * 68 results (version 2.0M1)
  * 61 results (version 1.1)
  * 57 results (version 1.0.x)

All the tables will be empty at this point.

##  Import Mapping Data 

Once these tables exist, let's import the ThreadFix mapping data. From inside the MySQL shell, execute:

{{{
source ${ThreadFix_Package_Base}\tomcat\webapps\threadfix\WEB-INF\classes\import.sql
}}}

----
## If you're interested in another topic, here are some links:   

* Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
* Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
* Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
* ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
* Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
* Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)