Describes switching the ThreadFix database from [the default] HSQL to MySQL

#  Introduction 

To switch ThreadFix to use MySQL instead of HSQL, you'll need to have a couple things ready:

 * A ThreadFix instance [available here] (http://www.threadfix.org/download/)
 * A MySQL instance [available here] (http://www.mysql.com/downloads/)

Once you have these things, you can start with the instructions in the next section.

These instructions refer to the latest ThreadFix Community zip package, although they should be easy to adapt for other environments.

# ThreadFix Configuration 

First, if ThreadFix doesn't have a folder in tomcat/webapps, unzip the threadfix.war file to a folder named threadfix. Starting the server will unzip the WAR automatically.

  * Go to tomcat/webapps/threadfix/WEB-INF/classes.
  * Delete the file jdbc.properties.
  * Rename jdbc.properties.mysql to jdbc.properties.
  * Edit lines 15 and 16 or jdbc.properties to reflect your username and password.
  * If your MySQL instance is on another machine, you will need to edit line 14 and replace localhost with the name of the other machine.

Now everything is done on the ThreadFix side. You still need to import data into MySQL.

# ThreadFix Configuration 

## Create the Tables 

If the ThreadFix MySQL user does not have permissions to create databases (it is not recommended to run as root, for example) create a database named threadfix in MySQL.

At this point, start ThreadFix and verify that it starts. This will create tables in MySQL. 

##  Import Mapping Data 

Once these tables exist, let's import the ThreadFix mapping data. From inside the MySQL shell, execute:

```
source ${ThreadFix_Package_Base}\tomcat\webapps\threadfix\WEB-INF\classes\import.sql
```

Substitute ${ThreadFix_Package_Base} with the file path to the ThreadFix package base.