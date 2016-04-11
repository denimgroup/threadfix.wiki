# Installing ThreadFix Manually
These instructions have been confirmed for Ubuntu 14.04

## Required and recommended software:
* Java 8 (Recommended) / Java 7 (Required)
* Tomcat 7  (Required)
* MySQL  (Optional, Highly Recommended) / 5.5.3 (Minimum Required) 

### Install Java 8:
Java 8 can be obtained from the official Oracle [download page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

Alternatively, you can install it via a PPA repository.  Open up a terminal and enter the following commands.
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```
### Install Tomcat 7:
Run the following command: `sudo apt-get install tomcat7`

After installing tomcat change the configuration to ensure tomcat is using the correct version of java and has enough memory. Open the 'tomcat7' file located `/etc/default/tomcat7` using a text editor and change the following lines.
* Uncomment the line `JAVA_HOME=/usr/lib/jvm/openjdk-6-jdk` and use the location of your Java 8 installation.
* Change the memory option on the line `JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweeGC"`. We recommend 8GB(`-Xmx8g`) minimum.
* If you wish to designate a specific location for ThreadFix's temporary scratch folder, simply add "`-Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>`", where "`<Path/to/Scratch/folder>`" is the location where temp files will be stored during scan uploads.  The full JAVA_OPTS will then be: `JAVA_OPTS="-Djava.awt.headless=true -Xmx8g -XX:+UseConcMarkSweeGC -Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>"`

To ensure ActiveMQ is capable of creating its necessary files and directories upon ThreadFix starting, run the following command: 
`sudo chown tomcat7:tomcat7 /var/lib/tomcat7/`

### Installing MySQL (Highly Recommended)
Run the following command: `sudo apt-get install mysql-server`

You will be prompted during installation to create a password for the 'root' user. Keep this password in a secure location.

Start up the MySQL command-line-interface by running the following:
* `mysql -u root -p`


**Update MySQL Character Set and Create the threadfix database:**

* MySQL does not, by default, support the full Unicode character set. ThreadFix requires the MySQL character set to be updated to utf8mb4. Running the following command will create the threadfix database and set the correct encoding:

CREATE DATABASE threadfix CHARACTER SET = utf8mb4 COLLATE = utf8mb4_unicode_ci;

**Create a new user by using the following commands.**  
* `CREATE USER ‘threadfix’@‘localhost’ IDENTIFIED BY ‘tfpass’;`  
* `CREATE USER ‘threadfix’@‘%’ IDENTIFIED BY ‘tfpass’;`  
* `GRANT ALL PRIVILEGES ON threadfix.* TO ‘threadfix’@‘localhost’ IDENTIFIED BY ‘tfpass’;`  
* `GRANT ALL PRIVILEGES ON threadfix.* TO ‘threadfix’@‘%’ IDENTIFIED BY ‘tfpass’;`  
* `FLUSH PRIVILEGES;`  

**Change 'threadfix' and 'tfpass' to a more secure username and password**  

More information on creating users and their permissions in MySQL can be found [here](http://dev.mysql.com/doc/refman/5.7/en/create-user.html). 

After you have finished creating a new user, or at any time, enter `exit` to exit the MySQL command-line-interface.

## Installing ThreadFix
Run the following command to stop Tomcat: `sudo service tomcat7 stop`.

* Note that it is important Tomcat has stopped before proceeding with the following steps.

Navigate to the directory where you have placed the ThreadFix zip file. After unzipping the ThreadFix zip file, copy the 'threadfix' folder to the 'webapps' folder of Tomcat.

* `cp -a threadfix /var/lib/tomcat7/webapps`

### ESAPI Configuration
Change the master key (`Encryptor.MasterKey`) and master salt (`Encryptor.MasterSalt`) in the ESAPI.properties file, located: `//CATALINA_HOME/webapps/threadfix/WEB-INF/classes/ESAPI.properties`. More information [here](https://github.com/denimgroup/threadfix/blob/e5c10d9ca524b3e11c6a49b108c03e30fd347bd7/threadfix-main/src/main/java/ESAPI.properties#L120). 

To generate a new master key and salt, make sure you are in the `//CATALINA_HOME/webapps/threadfix/WEB-INF/classes/` directory and run the following command:
  
`java -classpath ../lib/esapi-2.1.0-SNAPSHOT.jar;../lib/log4j-1.2.17.jar org.owasp.esapi.reference.crypto.JavaEncryptor`  

### For Enterprise Customers
After the WAR has been exploded navigate to the 'classes' folder, located: `/var/lib/tomcat7/webapps/threadfix/WEB-INF/classes`, and add your ThreadFix license. You can use a simple cp command (`cp <source> <destination>`) to copy the license quickly.

### Database Configuration
We need to change the database to create on the initial run of ThreadFix. We also need to modify credentials if you are using MySQL instead of HSQL. Use your preferred text editor and modify the `jdbc.properties` file

**After ThreadFix has started successfully change the create option back to update! If the create option is still in place the database will be scratched each time ThreadFix is started.**

HSQL:
* Use a text editor and open your 'jdbc.properties' file, located: `/var/lib/tomcat7/webapps/threadfix/WEB-INF/classes/jdbc.properties`
* Simply change the `hibernate.hbm2ddl.auto` option from 'update' to 'create'.

MySQL:
* Navigate to `/var/lib/tomcat7/webapps/threadfix/WEB-INF/classes/`
* Create a backup of the current properties file. `cp jdbc.properties jdbc.properties.bak`
* Copy the MySQL properties over the HSQL properties file. `cp jdbc.properties.mysql jdbc.properties`
* *Fields that need to be changed:*
  * jdbc.username (MySQL username)
  * jdbc.password (MySQL password)
  * hibernate.hbm2ddl.auto

SQL Server:
* See instructions on SQL Server configuration [here](https://github.com/denimgroup/threadfix/wiki/SQL-Server-Configuration).

### Logging Configuration
To change to the location of where ThreadFix logs, using your preferred text editor modify the correct parameter in the 'log4j.xml' file located: `/var/lib/tomcat7/webapps/threadfix/WEB-INF/classes`

* `<param name="file" value="LOG LOCATION" />`

## Running ThreadFix:
To start tomcat and ThreadFix use the command:

* `sudo service tomcat7 start`

To tail the log file that you have designated in your logging configuration, normally 'threadfix.log'.

* `tail -f <Path to log file>`

Wait for ThreadFix to start completely.

* `INFO: Server startup in X ms` will be your indicator

Now that ThreadFix has started open your web browser and navigate to [`http://localhost:8080/threadfix`](http://localhost:8080/threadfix)

The ThreadFix login page will appear.
* The default Username is: `user`
* The default Password is: `password`

**Change default login credentials as soon as possible**