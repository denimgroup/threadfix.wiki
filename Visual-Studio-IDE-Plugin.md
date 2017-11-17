[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

## First steps

In order to use the Visual Studio Plugin make sure to have the following requisites setup.
* 	Have a Team with an Application setup in ThreadFix
* 	Have source code for an Application linked in ThreadFix
* 	Have a vulnerability scan for the Application uploaded to ThreadFix

## Installation

*	Build or Download a release build of the ThreadFix plugin for Visual Studio
*	Double click threadfix-plugin.vsix file
*	Click install button on the installer
*	Restart Visual Studio

"ThreadFix" will now show up in the menu bar at the top of the Visual Studio application

Click the menu and you should see

![VisualStudioPlugin1.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/visual_studio_plugin/threadfix-plugin-menu.png)

## Configure
In order to configure ThreadFix, click the **Tools** menu in Visual Studio and select **Options**.

![VisualStudioPlugin2.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/visual_studio_plugin/threadfix-plugin-settings.png)

*	Find the ThreadFix settings in the Options menu.
*	Enter the API key used to access ThreadFix
*	Enter the location ThreadFix is running at (Api Url)

## Import Vulnerabilities

In the **ThreadFix** menu select **Import Markers**.

![VisualStudioPlugin3.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/visual_studio_plugin/threadfix-plugin-select-apps.png)

Choose the applications that you have open in Visual Studio from the list.

## Tool Window
The tool window is opened automatically after an import or by selecting the **ThreadFix** menu and clicking **Show Tool Window**. A window will pop up showing Vulnerabilities from ThreadFix similar to this:

![VisualStudioPlugin4.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/visual_studio_plugin/threadfix-plugin-tool-window.png)

The input box at the top of the window can be used to filter vulnerabilities by file name.

**Markers**

Double click on a vulnerability in the tool window in order to bring up a marker on the source code

It will look similar to this:

![VisualStudioPlugin5.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/visual_studio_plugin/threadfix-plugin-markers.png)