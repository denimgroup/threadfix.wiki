Eclipse Plugin Walkthrough

# Introduction 

This page is a simple demo that walks through basic Eclipse IDE Plugin for Threadfix. To get the most out of the Eclipse IDE plugin, you must first configure applications in ThreadFix for Hybrid Analysis Mapping. For more information about configuring applications for HAM, see the [HAM configuaration page](https://github.com/denimgroup/threadfix/wiki/Hybrid-Analysis-Mapping-Configuration)

----------------------------------------

# First steps 

In order to use the Eclipse Plugin make sure to have the following requisites setup.
 * Have Team/Application setup in Threadfix
 * Have source code for an Application linked in Threadfix
 * Have a scan for the Application in Threadfix 
 * Have the Applications scan linked to a Defect Tracker

*Note for this walkthrough we will be using Bodgeit as our target Application and Bugzilla as our Defect Tracker

*Check the [GettingStartedV2 getting started] document in order to get the application setup

------------------------------------------

# Installing Threadfix Eclipse Plugin 

## For Windows:

![1_eclipseLoadPlug.png](http://wiki.threadfix.googlecode.com/git/1_eclipseLoadPlug.png)

To install the Threadfix Plugin Navigate to your IDE's location in the file system. The location depends on where you install Eclipse. Locate the Plugins folder and move the Eclipse Plugin Jar file into this folder

## For Macs: 

![1_eclipseLoadPlug.png](http://wiki.threadfix.googlecode.com/git/1_eclipseLoadPlug.png)

To install the Threadfix Plugin navigate to your IDE's location in your file system, Right Click the IDE in the applications > Options > Show In Finder

Move the Threadfix Eclipse Plugin Jar file into the Plugins Folder

![2_eclipseMenu.png](http://wiki.threadfix.googlecode.com/git/2_eclipseMenu.png)

Startup Eclipse and you should see a Threadfix Menu containing:
 * Configure 
 * Clear Threadfix Warnings
 * Import Threadfix Results
 * Show View

---------------------------------------------

# Configure 

![3_eclipseConfig.png](http://wiki.threadfix.googlecode.com/git/3_eclipseConfig.png)

In order for Threadfix to communicate with Eclipse we need to configure it, do so by going to Threadfix > Configure and type in the URL location of Threadfix and an API key from Threadfix

Once that is done select the Team and Application you are working on 

-----------------------------------------------

# Import Vulnerabilities 

![4_eclipseImport.png](http://wiki.threadfix.googlecode.com/git/4_eclipseImport.png)

Now we are ready to import vulnerabilities for the application you selected. Make sure the application is in your workspace and go to Threadfix > Import Threadfix Results

Eclipse will ask you to verify the URL and API key, once that is done it will prompt you letting you know it is importing Threadfix findings
![5_eclipseImportDone.png]( http://wiki.threadfix.googlecode.com/git/5_eclipseImportDone.png)

Threadfix will display the vulnerability information from the application you selected and if you have the applications scan defects sent to a defect tracker, the URL will show as well

![6_eclipseSymbol.png](http://wiki.threadfix.googlecode.com/git/6_eclipseSymbol.png)

You can double click on a vulnerability and it will take you to a "DG" marker in your source code where the vulnerability occured

-----

## If you're interested in another topic, here are some links:   

Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)

Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)

Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)

ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   

Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)

Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)