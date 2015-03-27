## Required and recommended software:  
* Java7 (Required)  
* Tomcat7  (Required)    
* MySQL  (Highly Recommended)

### Install Java7:  
Run the command: `sudo apt-get install openjdk-7-jre`  

If you already have Java installed make sure you are running Java 7. You can check which version of Java you are using by running the command: `java -version`  

### Install Tomcat7  
Run the command: `sudo apt-get install tomcat7`  

After installing tomcat change the configuration to ensure tomcat is using the correct version of java and has enough memory. Open the 'tomcat7' file located `/etc/default/tomcat7` using a text editor and change the following lines.  
* Uncomment out the line `JAVA_HOME=/usr/lib/jvm/openjdk-6-jdk` and use the location of your Java7 installation.  
* Change the memory option on the line `JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweeGC"`. We recommend 4GB(`-Xmx4096m`) minimum.
* If you wish to designate a specific location for ThreadFix's temporary scratch folder, simply add "-Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>", where "<Path/to/Scratch/folder>" is the location where temp files will be stored during scan uploads.  The full JAVA_OPTS will then be: `JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweeGC -Dthreadfix.scratchFolder=<Path/to/Scratch/Folder>"`

### Install MySQL (Highly Recommended)   
Run the command: `sudo apt-get install mysql-server` and `sudo apt-get install mysql-client`

You will be prompted during installation to create a password for the 'root' user. Do not forget this.

Start up the MySQL command-line-interface by running the following:
* `mysql -u root -p`

#### Create a MySQL user for ThreadFix  
You will be prompted for the password which you assigned to the root user. Then, create a new user, specifically for ThreadFix, in MySQL. To create a new user run the following commands while in the the MySQL command-line-interface:  
* `CREATE DATABASE threadfix;`
* `CREATE USER '<username>'@'localhost' IDENTIFIED BY '<password>';`  
* `CREATE USER '<username>'@'%' IDENTIFIED BY '<password>';`  
* `GRANT ALL PRIVILEGES ON threadfix.* TO '<username>'@'localhost' IDENTIFIED BY '<password>';`  
* `GRANT ALL PRIVILEGES ON threadfix.* TO '<username>'@'%' IDENTIFIED BY '<password>';`  
* `FLUSH PRIVILEGES;`  

Replace 'username' and 'password' with your desired credentials.  

After you have finished creating a new user, or at any time, enter `Ctrl + C` to exit the MySQL command-line-interface.

More information on creating users in MySQL can be found here: [Adding Users ](http://dev.mysql.com/doc/refman/4.1/en/adding-users.html)  

#### Update MySQL Character Set
MySQL does not, by default, support the full Unicode character set. ThreadFix requires the MySQL character set to updated to utf8mb4. Set by step instructions on that process can be found [here](https://mathiasbynens.be/notes/mysql-utf8mb4).  

# Installing ThreadFix  
Navigate to the directory where you have placed the ThreadFix WAR file. Copy 'threadfix.war' to the tomcat7 webapps folder. You can use a simple cp command.  
* `cp threadfix.war /var/lib/tomcat7/webapps`  

### WAR Relocation
If tomcat is running the war will be exploded automatically. However, if tomcat is not running you can manually unpack the war. Navigate to the 'webapps' folder, located: `/var/lib/tomcat7/webapps`. Run the following command to explode the WAR.  
* `unzip threadfix.war -d threadfix`  

**For Enterprise Customers**  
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

### Logging Configuration  
You change to location of where ThreadFix logs by using your preferred text editor and modifying the correct parameter in the 'log4j.xml' file. Located: `/var/lib/tomcat7/webapps/threadfix/WEB-INF/classes`  
* `<param name="file" value="LOG LOCATION" />` 

## Running ThreadFix:  
Tail the log file that you have designated in your logging configuration.  
* `tail -f <log file>`  
If tomcat is already running use the command:  
* `sudo service tomcat7 restart`  
If tomcat is not currently running use the command:  
* `sudo service tomcat7`  
Wait for ThreadFix to start completely.  
* `INFO: Server startup in X ms` will be your indicator  

Now that ThreadFix is started open your web browser and navigate to http://localhost:8080/threadfix  

The ThreadFix login page will appear.  
* Username: user  
* Password: password  
**Change default login credentials as soon as possible**