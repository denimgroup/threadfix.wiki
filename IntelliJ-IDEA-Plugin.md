[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

## First steps

In order to use the IntelliJ Plugin make sure to have the following requisites setup.
* 	Have a Team with an Application setup in ThreadFix
* 	Have source code for an Application linked in ThreadFix
* 	Have a vulnerability scan for the Application uploaded to ThreadFix

## Mac OS X Installation

*       Go to Applications
* 	Right Click on IntelliJ
* 	Choose "Show Package Contents" in the drop down menu 
* 	Locate the "plugins" folder 
* 	Drop the ThreadFix Folder into the plugins
*	Restart IntelliJ

"ThreadFix" will now show up in the menu bar at the top of the IntelliJ application

## Windows Installation

* 	Go to Program Files
* 	Double Click "JetBrains"
* 	Double Click IntelliJ Application folder
*	Locate the "plugins" folder
* 	Drop ThreadFix folder into the plugins
* 	Restart IntelliJ

"ThreadFix" will now show up in the menu bar at the top of the IntelliJ application

Click the menu and you should see

![intellijPlugin1.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/intellij_plugin/intellijPlugin1.png)

## Configure

In order to configure ThreadFix, click the ThreadFix Menu and Select Import Markers.

![intellijPlugin2.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/intellij_plugin/intellijPlugin2.png)

* 	Select the location ThreadFix is running at
* 	Use your API key to access ThreadFix
* 	Choose the application from the drop down menu that you have open in IntelliJ

![intellijPlugin3.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/intellij_plugin/intellijPlugin3.png)

## Tool Window

In order to see the Tool Menu, hit the ThreadFix Menu and select Show ThreadFix Tool Menu. A menu will pop up showing Vulnerabilities from ThreadFix similar to this:

![intellijPlugin4.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/intellij_plugin/intellijPlugin4.png)

**Markers**

Double click on a vulnerability in the tool window in order to bring up a marker on the source code

It will look similar to this:

![intellijPlugin5.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/intellij_plugin/intellijPlugin5.png)

If you happen to close IntelliJ, ThreadFix will run a query on startup of IntelliJ in order to keep vulnerability information up-to-date.