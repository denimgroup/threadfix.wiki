Windows and OS X setup of the ThreadFix project development environment

##  Introduction

Environment setup for ThreadFix in a Windows environment with notes on Mac OS X setup. Linux environments should be similar to OS X, but has not been tested with this set of steps.

<wiki:toc max_depth="2" />

##  Setup and Configuration 

###  Downloads 

We recommend downloading the following items:

  * Java JDK 7
  * Spring Source Tool Suite (3.5 as of this writing)
  * Tomcat 7 server
  * Git (Git for Windows client and Git Bash on Windows)
  * Maven

The Java JDK can be found here: 
http://www.oracle.com/technetwork/java/javase/downloads/index.html

Java 7 is recommended for all users as Java 6 has hit end-of-life.

The Spring Source Tool Suite download will be at their website: 
http://spring.io/tools

STS requires a JDK upon installation.

Tomcat 7 is here:
http://tomcat.apache.org/download-70.cgi

Git for Windows is here:
http://code.google.com/p/msysgit/downloads/list

Maven is here:
http://maven.apache.org/download.cgi

Vanilla settings for all of these programs should work.

###  Cloning the Git repository

From the command line (using Git bash if necessary), run the following command:

```
git clone https://github.com/denimgroup/threadfix.git
```

This will create a folder named threadfix in the current directory that contains ThreadFix source code.

## IntelliJ IDEA Setup Instructions

1.  *Import the ThreadFix project.*

    1.  From the "File" menu, select, "Import Project". Navigate to the root 
        `threadfix` directory, and select, "`pom.xml`". 

2.  *Configure the Tomcat deployment.*

    1.  From the "Run" menu, select, "Edit Configurations." 
    2.  Create a new Local Tomcat Server.
    3.  Click the "Configure" button to the right of the Application Server 
        dropdown.
    4.  Create a new Tomcat application server, and set Tomcat Home to the 
        location where you installed Tomcat. Click "OK".
    5.  Select the Tomcat application server you just configured in the 
        Application Server dropdown.
    6.  In the "Deployment" tab, add the `threadfix:war` artifact, and set the
        Application Context to `/threadfix`.

3.  *Configure the database.*

    1.  Open the `src/main/resources/jdbc.properties` file, located under the
        `threadfix-main` module.
    2.  Change the `hibernate.hbm2ddl.auto` property to "`create`".
    
4.  *Starting the server.*

    1.  From the "Run" menu, select, "Run...".
    2.  Select the Tomcat application server you created earlier.

###  Importing the code to Spring 

In Spring Source Toolsuite: 
  * Click File/Import... and select Maven / Existing Maven Projects
  * Click Next 
  * Select the "threadfix" folder from the previous step
  * Leave all of the checkboxes selected and click Finish

You will see a bunch of errors. Wait until the workspace builds.

### Compile with Maven

In Spring Source Toolsuite:

  * Right click the master-pom project and select Maven > Update Project
  * In the dialog that pops up, click OK and wait for the workspace to build.

###  Set up the database 

* In Spring, select the file src/main/resources/threadfix-backup.script. Copy it. 
* Find the location on your filesystem where Spring is installed. On our Windows installation, it was C:\Program Files\springsource\sts-3.5.0.RELEASE. On our Mac OS X installation, it was /Applications/springsource/sts-3.5.0.RELEASE/STS.app/Contents/MacOS
* Create a folder named database in the sts-3.5.0.RELEASE folder.
* Copy the threadfix-backup.script file into that folder, then rename it to threadfix.script.

**If these steps don't work or you aren't on a Windows machine, try these steps:**

* Open src/main/resources/jdbc.properties
* Edit line 10 and replace “update” with “create”
* Start the server

You may need to edit the time limit for starting the server if it doesn’t finish. You’ll also want to change it back to update after this initial creation.

###  Importing / starting the server 

Only a few more steps:
* In the Server window on the bottom left, click "No servers are available. Click this link to create a new server..."
* Select Apache / Tomcat v7.0 server
* Click Next
* Select the folder where tomcat is under Tomcat installation directory
* Click Next
* Select threadfix(threadfix-main) from the list on the left
* Click Add
* Click Finish
* Select the Tomcat server and click the play button in the server panel

##  Post-Configuration 

###  Log in and edit the user accounts 

In a web browser, navigate to 

http://localhost:8080/threadfix/login.jsp

If you don't see a login screen with the ThreadFix logo, something went wrong.

Try to log in with the credentials:

  * Username : user
  * Password : password

If you don't get an error message, then your database is also set up correctly and you have set up ThreadFix correctly. The first item of business is to delete the "user" account and create one for yourself and anyone else who is using the system. To add a new user, click the “Configuration” link in the header bar, then “Manage Users,” then “Add User,” pick a name and password, and submit the form. To delete the user “user”, click the “Configuration” link in the header bar, then “Manage Users,” then the name in table “user,” then “Delete." 

For more discussion on user management, see the PermissionsSystem article

###  Getting Started link 

Here's the Getting Started Guide Guide. Skip to the Demo header to skip the package configuration section.

[GettingStarted] (https://github.com/denimgroup/threadfix/wiki/Getting-Started) 

Good luck! Please log any bugs to the GitHub issue tracker:
https://github.com/denimgroup/threadfix/issues?state=open

And please join the ThreadFix Google Group to post issues and request technical support:
https://groups.google.com/forum/#forum/threadfix