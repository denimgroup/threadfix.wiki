[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This page describes the ThreadFix data migration tool.

----
The data migration tool can be used to migrate an already existing ThreadFix HSQL database into a MySQL installation, which is the recommended ThreadFix configuration.

# Preparation

The data migration tool has been packaged as a command-line JAR file. There are two items whose paths will be needed as arguments for the execution of the data migration JAR:

`path/to/threadfix.script` and `path/to/jdbc.properties`

Before you run the data migration JAR, you must set your `jdbc.properties` files to use a MySQL installation as the default database for ThreadFix. This can be done by editing the `jdbc.properties` file in the following two possible ways. NOTE: It is recommended to make a backup of your current `jdbc.properties` files as `jdbc.properties.bak` before proceeding!

1. Copy the `jdbc.properties.mysql` contents into the `jdbc.properties` file.
2. Comment out the HSQLDB portion and uncomment the MySQL portion of the `jdbc.properties` file.

After completing either of these methods, you will need to add your MySQL credentials to the `jdbc.properties` file and change `hibernate.hbm2ddl.auto=update` to `hibernate.hbm2ddl.auto=create`.

Lastly, make sure that your MySQL server is started and that you have permission to access the database.

# How to Run

In the command line, navigate to the location of the `datamigration.jar` file and run the following command:

`java -jar datamigration.jar path/to/threadfix.script path/to/jdbc.properties`

If the data migration was successfully completed, you should see the following message:

`Migration finished in <insert integer here> ms`

----

For more information on using MySQL as your ThreadFix database, see ['Using MySQL'] (https://github.com/denimgroup/threadfix/wiki/Using-MySQL).

 
 