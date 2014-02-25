Windows and OS X setup of the ThreadFix project development environment

##  Introduction

Environment setup for ThreadFix in a Windows environment with notes on Mac OS X setup. Linux environments should be similar to OS X, but has not been tested with this set of steps.

<wiki:toc max_depth="2" />

##  Setup and Configuration 

###  Downloads 

We recommend downloading 4 things (if you don't have them already, of course):

  * Java JDK
  * The latest Spring Source Tool Suite (3.1 as of this writing)
  * The latest Tomcat 7 server
  * The latest Git for Windows client (on Windows)

The Java JDK can be found here: 
http://www.oracle.com/technetwork/java/javase/downloads/index.html

Java 7 is recommended for all users as Java 6 has hit end-of-life.

The Spring Source Tool Suite download will be at their website: 
http://www.springsource.org/downloads/sts-ggts

STS requires a JDK upon installation.

Tomcat 7 is here:
http://tomcat.apache.org/download-70.cgi

and Git for Windows is here:
http://code.google.com/p/msysgit/downloads/list

Vanilla settings for all of these programs should work.

###  Importing the code to Spring 

In Spring Source Toolsuite: 
  * Click File/Import... and select Git / Projects from Git
  * Click Next, select URI, click Next
  * Enter https://code.google.com/p/threadfix/ into the URI field, then click Next
  * Select the 2.0final branch, then click Next
  * Pick a save directory that you will remember, then click Next
  * Wait for the progress bar to finish, then click Cancel
  * Pick File/Import... and then General/Existing Projects
  * Pick the repository from step 5, select the subfolder threadfix-main, then click Next
  * Click Finish

###  Set up the database 

* In Spring, select the file src/main/resources/threadfix-backup.script. Copy it. 
* Find the location on your filesystem where Spring is installed. On our Windows installation, it was C:\Program Files\springsource\sts-3.4.0.RELEASE. On our Mac OS X installation, it was /Applications/springsource/sts-3.4.0.RELEASE/STS.app/Contents/MacOS
* Create a folder named database in the sts-3.4.0.RELEASE folder.
* Copy the threadfix-backup.script file into that folder, then rename it to threadfix.script.

**If these steps don't work or you aren't on a Windows machine, try these steps:**

* Open src/main/resources/jdbc.properties
* Edit line 10 and replace “update” with “create”
* Start the server

You may need to edit the time limit for starting the server if it doesn’t finish. You’ll also want to change it back to update after this initial creation.

###  Importing / starting the server 

Only a few more steps:
* In the Server window on the bottom left, Right Click and and Select New Server
* Select Apache/Tomcat v7.0 Server, select Next
* Next Select the server and add to configured
* Then click Finish
* Select the Tomcat server and click the play button in the server bar.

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

----
### If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)