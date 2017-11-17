[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

## Introduction 

This page is a simple demo that walks through basic Eclipse IDE Plugin for ThreadFix. To get the most out of the Eclipse IDE plugin, you must first configure applications in ThreadFix for Hybrid Analysis Mapping. For more information about configuring applications for HAM, see the [HAM configuration page](https://github.com/denimgroup/threadfix/wiki/Hybrid-Analysis-Mapping-Configuration).

----------------------------------------

## First steps 

In order to use the Eclipse Plugin make sure to have the following requisites setup.
 * Have Team/Application setup in ThreadFix
 * Have source code for an Application linked in ThreadFix
 * Have a scan for the Application in ThreadFix 
 * Have the Applications scan linked to a Defect Tracker

Note for this walkthrough we will be using Bodgeit as our target web application and Bugzilla as our Defect Tracker.

Check the [GettingStartedV2 getting started] document in order to get the application set up.

------------------------------------------

## Installing the ThreadFix Eclipse Plugin 

### For Windows:

![1_eclipseLoadPlug.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/eclipse_plugin/1_eclipseLoadPlug.png)

To install the ThreadFix plugin navigate to your IDE's location in the file system. The location depends on where you install Eclipse. Locate the plugins folder and move the Eclipse plugin JAR file into this folder.

### For Macs: 

![1_eclipseLoadPlug.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/eclipse_plugin/1_eclipseLoadPlug.png)

To install the ThreadFix plugin navigate to your IDE's location in your file system, right click the IDE in the applications > Options > Show In Finder

Move the ThreadFix Eclipse plugin JAR file into the plugins folder.

![2_eclipseMenu.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/eclipse_plugin/2_eclipseMenu.png)

Startup Eclipse and you should see a ThreadFix menu containing:
 * Configure 
 * Clear ThreadFix Warnings
 * Import ThreadFix Results
 * Show View

---------------------------------------------

## Configure 

![3_eclipseConfig.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/eclipse_plugin/3_eclipseConfig.png)

In order for ThreadFix to communicate with Eclipse we need to configure it, do so by going to ThreadFix > Configure and type in the URL location of ThreadFix and an API key from ThreadFix.

Once that is done select the Team and Application you are working on .

-----------------------------------------------

## Import Vulnerabilities 

![4_eclipseImport.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/eclipse_plugin/4_eclipseImport.png)

Now we are ready to import vulnerabilities for the application you selected. Make sure the application is in your workspace and go to ThreadFix > Import ThreadFix Results.

Eclipse will ask you to verify the URL and API key, once that is done it will prompt you letting you know it is importing ThreadFix findings.

![5_eclipseImportDone.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/eclipse_plugin/5_eclipseImportDone.png)

ThreadFix will display the vulnerability information from the application you selected and if you have the applications scan defects sent to a defect tracker, the URL will show as well.

![6_eclipseSymbol.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/eclipse_plugin/6_eclipseSymbol.png)

You can double click on a vulnerability and it will take you to a "DG" marker in your source code where the vulnerability occurred.