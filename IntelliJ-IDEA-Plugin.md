**ThreadFix IntelliJ Plugin**

-----

**First steps**

In order to use the IntelliJ Plugin make sure to have the following requisites setup.
* 	Have Team/Application setup in ThreadFix
* 	Have source code for an Application linked in ThreadFix
* 	Have a vulnerability scan for the Application in ThreadFix

**In order to install on mac:**

*       Go to: Applications
* 	Right Click on IntelliJ 
* 	Choose “Show Package Contents” in the drop down menu 
* 	Locate the “plugins” folder 
* 	Drop the ThreadFix Folder into the plugins
*	Restart IntelliJ

“ThreadFix” will now show up in the menu bar at the top of the IntelliJ application

**In order to install on windows:**

* 	Go to: Program Files
* 	Double Click “JetBrains”
* 	Double Click IntelliJ Application folder
*	Locate the “plugins” folder
* 	Drop ThreadFix folder into the plugins
* 	Restart IntelliJ

“ThreadFix” will now show up in the menu bar at the top of the IntelliJ application

Click the menu and you should see


![intellijPlugin1.png](http://wiki.threadfix.googlecode.com/git/intellijPlugin1.png)

**Configure:**

In order to configure ThreadFix click the ThreadFix Menu and Select Import Markers.

![intellijPlugin2.png](http://wiki.threadfix.googlecode.com/git/intellijPlugin2.png)

* 	Select the location ThreadFix is running at
* 	Use your API key to access ThreadFix
* 	Choose the application from the drop down menu that you have open in IntelliJ

![intellijPlugin32.png](http://wiki.threadfix.googlecode.com/git/intellijPlugin32.png)

**Tool Window:**

In order to see the Tool Menu hit the ThreadFix Menu and select Show ThreadFix Tool Menu

A menu will pop up showing Vulnerabilities from ThreadFix similar to this:

![intellijPlugin4.png](http://wiki.threadfix.googlecode.com/git/intellijPlugin4.png)

**Markers**

Double click on Vulnerability in the tool window in order to bring up a marker on the source code

It will look similar to this:

![intellijPlugin5.png](http://wiki.threadfix.googlecode.com/git/intellijPlugin5.png)

*If you happen to close IntelliJ ThreadFix will get a query on startup of IntelliJ in order to keep vulnerability information up to date. 

-----
##If you're interested in another topic, here are some links:   
 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)