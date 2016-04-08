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
Run the command: `sudo apt-get install tomcat7`

After installing tomcat change the configuration to ensure tomcat is using the correct version of java and has enough memory. Open the 'tomcat7' file located `/etc/default/tomcat7` using a text editor and change the following lines.
* Uncomment the line `JAVA_HOME=/usr/lib/jvm/openjdk-6-jdk` and use the location of your Java 8 installation.
* Change the memory option on the line `JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweeGC"`. We recommend 8GB(`-Xmx8g`) minimum.
* If you wish to designate a specific location for ThreadFix's temporary scratch folder, simply add "`-Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>`", where "`<Path/to/Scratch/folder>`" is the location where temp files will be stored during scan uploads.  The full JAVA_OPTS will then be: `JAVA_OPTS="-Djava.awt.headless=true -Xmx8g -XX:+UseConcMarkSweeGC -Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>"`

To ensure ActiveMQ is capable of creating its necessary files and directories upon ThreadFix starting, run the following command: 
`sudo chown tomcat7:tomcat7 /var/lib/tomcat7/`

### Installing MySQL (Highly Recommended)
Run the command: `sudo apt-get install mysql-server`

You will be prompted during installation to create a password for the 'root' user. Keep this password in a secure location.

Start up the MySQL command-line-interface by running the following:
* `mysql -u root -p`


*Update MySQL Character Set and Create the threadfix database:*
* MySQL does not, by default, support the full Unicode character set. ThreadFix requires the MySQL character set to updated to utf8mb4. Running the following command that will create the threadfix database and set the correct encoding:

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

# Installing ThreadFix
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
We need to change the database to create on the initial run of ThreadFix. We also need to modify credentials if you are using MySQL instead of HSQL. Use your preferred text editor and modify the file "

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

Now that ThreadFix is started open your web browser and navigate to [`http://localhost:8080/threadfix`](http://localhost:8080/threadfix)

The ThreadFix login page will appear.
* Username: `user`
* Password: `password`
**Change default login credentials as soon as possible**

# Installing With A Debian Package
The Debian package installer has been tested on Ubuntu 14.04 and Debian 7.8.0.

## Download and install the Debian package
You can download the package [here](http://)(link coming soon). The package depends on both Java 8 and Tomcat 7, so these should be automatically installed with the package if they are not present already. There are many methods of installing a Debian package and you can use your preferred method. Below are instructions for a few ways depending on your environment.

### Installing in Ubuntu with a GUI
In Ubuntu, double clicking the package will open it in Ubuntu Software Center. From there you can click the `Install` button.

### Installing in Debian with a GUI
In Debian, you can right click the file and click `Open With GDebi Package Installer`. In the Package Installer window you can click the `Install Package` button.

### Installing from the command line
Using gdebi makes installing a downloaded package much easier. If it is not already installed, run this command:

    sudo apt-get install gdebi-core

When gdebi is installed you can run the following command to install ThreadFix and it's dependencies:

    sudo gdebi <path/to/threadfix/debian/package>

## Configuring Tomcat 7
You may need to change the configuration to ensure Tomcat is using the correct version of Java and has enough memory. To make these changes to Tomcat, open `/etc/default/tomcat7` using a text editor with super user privelages.

### Use Java 8
You will need to ensure that Tomcat is using Java 8.  On Ubuntu, if you installed via the PPA repository, you can simply run this command:

`sudo apt-get install oracle-java8-set-default`

On Debian 7.8.0, Tomcat 7 uses Java 6 by default. Uncomment out this line:

    #JAVA_HOME=/usr/lib/jvm/openjdk-6-jdk

and change the location to your Java 8 installation, which will probably be located in `/usr/lib/jvm`. It should look something like this:

    JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

### Increase memory
You should also change the Java memory settings for Tomcat. Change the memory option on this line:

    JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweeGC"

We recommend 8GB (`-Xmx8g`) minimum.

### Temporary scratch folder
By default, ThreadFix will store temporary files in `/etc/threadfix/scratch`. If you would like to use another directory for ThreadFix's temporary scratch folder, simply add `-Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>`, where `<Path/to/Scratch/folder>` is the location where temp files will be stored during scan uploads. The full JAVA_OPTS will then be:

    JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweepGC -Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>"

### Restart Tomcat
After making any changes to `/etc/default/tomcat7` you will need to restart Tomcat

    sudo service tomcat7 restart

### Open ThreadFix

After Tomcat has restarted you can open your web browser and navigate to [`http://localhost:8080/threadfix`](http://localhost:8080/threadfix). It may take a little while for the page to load the first time.

You can log in using the default user:
* Username: `user`
* Password: `password`**Change these default login credentials as soon as possible**

## Logging Configuration
ThreadFix uses `/var/log/tomcat7/threadfix-app-log.log` for logging. You change to location of this log file by using your preferred text editor to modify `/usr/share/threadfix/threadfix/WEB-INF/classes/log4j.xml`. Change `/var/log/tomcat7/threadfix-app-log.log` to the file path you would like to use on this line:

    <param name="file" value="/var/log/tomcat7/threadfix-app-log.log" />

## Install and Configure MySQL
The default database used by ThreadFix is HSQL. We highly recommend that you install MySQL and configure ThreadFix to use it.

### Installing MySQL
Run these commands:

    sudo apt-get install mysql-server
    sudo apt-get install mysql-client

You will be prompted during installation to create a password for the 'root' user. Do not forget this.

### Create a MySQL user for ThreadFix
Start up the MySQL command-line-interface by running the following:

    mysql -u root -p

You will be prompted for the password which you assigned to the root user. To create a new user, specifically for Threadfix, run [these commands](https://github.com/denimgroup/threadfix/wiki/Using-MySQL#mysql-configuration) while in the the MySQL command-line-interface.

When you are done, enter `Ctrl + C` to exit the MySQL command-line-interface.

### Database Configuration
We need to switch ThreadFix to use MySQL instead of HSQL. We also need to supply it with the credentials for the account you created in the last step. Run these commands:

    cd /usr/share/threadfix/threadfix/WEB-INF/classes
    sudo cp jdbc.properties jdbc.properties.hsql
    sudo cp jdbc.properties.mysql jdbc.properties

Use your preferred text editor and open `/usr/share/threadfix/threadfix/WEB-INF/classes/jdbc.properties`. Edit these lines to use the username and password you specified when creating a ThreadFix user in MySQL:

    jdbc.username=threadfix
    jdbc.password=tfpassword

Edit this line to change the word `update` to `create`:

    hibernate.hbm2ddl.auto=update

After making these changes you will need to restart Tomcat

    sudo service tomcat7 restart

Navigate to [`http://localhost:8080/threadfix`](http://localhost:8080/threadfix) and confirm that ThreadFix is running. It may take a little while for the page to load since it is creating a fresh database. You can log in using the default user:
* Username: `user`
* Password: `password`**Change these default login credentials as soon as possible**

**After ThreadFix has started successfully change the create option back to update! If the create option is still in place the database will be scratched each time ThreadFix is started.** Use your preferred text editor and open `/usr/share/threadfix/threadfix/WEB-INF/classes/jdbc.properties` again. Change the `create` option back to `update` on this line:

    hibernate.hbm2ddl.auto=create