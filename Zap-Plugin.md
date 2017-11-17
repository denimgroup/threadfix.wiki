[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This will be a walkthrough of the ThreadFix Plugin for OWASP ZAP. To get the most out of the OWASP ZAP plugin, you must first configure applications in ThreadFix for Hybrid Analysis Mapping. For more information about configuring applications for HAM, see the [HAM configuration page](https://github.com/denimgroup/threadfix/wiki/Hybrid-Analysis-Mapping-Configuration)

-----

# First Steps 

Download the latest build of OWASP ZAP application from https://github.com/zaproxy/zaproxy/wiki/Downloads

Install and Launch

![1_zapMain.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/1_zapMain.png)

# Install ThreadFix Plugin 

  1. Go to File > Load Add-On File > choose threadfix-release-1.zap.  **Note:** The plugin file **must** be named _threadfix-release-#.zap_, where "#" is some number.  This should be the default name when you download/grab the plugin.

    ![9_zaploadon.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/9_zaploadon.png)

  2. Notice under the Tools menu there are two new ThreadFix options:
    * ThreadFix: Export Scan
    * ThreadFix: Import Endpoints

    If ThreadFix menus are not present, restart Zap.

    ![10_zaptools.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/10_zaptools.png)

---------------------------------------

# ThreadFix: Import Endpoints 

In order to continue make sure of the following:
 * A Team with an Application is set up
 * The Application is linked to its source code
 * API key is present

If these things are not set up, check the [getting started](https://github.com/denimgroup/threadfix/wiki/Getting-Started#configuring-a-team) guide in order to get the Team and Application set up.

  1. Choose ThreadFix: Import Endpoints. This will bring up the menu below, fill in the URL for ThreadFix and an API key from ThreadFix

    ![2_zapimportEnd.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/2_zapimportEnd.png)

  2. Choose the Application in ThreadFix you would like to get endpoints from.

  3. Provide the URL for the application. Zap will import endpoints from the source code, begin the spider by pressing play.

    ![3_zapimportSuccess.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/3_zapimportSuccess.png)

  4. Once the spider is done choose the Active Scan tab and select the site you would like to scan, click play. Zap will begin the scan and the bar indicator will show you the progress of the scan

    ![4_zaprunEndpointscan.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/4_zaprunEndpointscan.png)

Once it is complete you can [export the scan to ThreadFix](#threadfix-export-scan).

# ThreadFix: Export Scan 

  1. In order to export the scan done by Zap go to Tools > ThreadFix: Export Scan.
  2. Fill out the URL and API key fields.
  3. Choose the application from ThreadFix.

    ![5_zapexportScan.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/5_zapexportScan.png)

  4. ThreadFix will take the scan from Zap and upload it.

   ![7_zapscanUpload.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/7_zapscanUpload.png)

  5. The finished product.

   ![8_zapshowscan.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/zap_plugin/8_zapshowscan.png)

## Additional Notes
 * The OWASP Zap log file can usually be found in Users/{User Name}/OWASP ZAP/zap.txt
 * Run OWASP Zap as administrator or make sure it has the necessary permissions to avoid any issues. 

