This will be a walkthrough of the Threadfix Plugin for OWASP ZAP. To get the most out of the OWASP ZAP plugin, you must first configure applications in ThreadFix for Hybrid Analysis Mapping. For more information about configuring applications for HAM, see the [HAM configuration page](https://github.com/denimgroup/threadfix/wiki/Hybrid-Analysis-Mapping-Configuration)

-----

# First Steps 

Download the latest build of OWASP ZAP application from https://sourceforge.net/projects/zaproxy/files/

Install and Launch

![1_zapMain.png](http://wiki.threadfix.googlecode.com/git/1_zapMain.png)

# Install Threadfix Plugin 


![9_zaploadon.png](http://wiki.threadfix.googlecode.com/git/9_zaploadon.png)

Go to File > Load Add-On File > choose threadfix-release-1.zap

Notice under the Tools menu there are two new Threadfix options:
 * Threadfix: Export Scan
 * Threadfix: Import Endpoints

If Threadfix menus are not present, restart Zap.

![10_zaptools.png](http://wiki.threadfix.googlecode.com/git/10_zaptools.png)


---------------------------------------

# Threadfix: Import Endpoints 

In order to continue make sure of the following:
 * Team is setup and an Application is setup
 * The application is linked to its source code
 * API key is present 

If not check the [getting started](https://github.com/denimgroup/threadfix/wiki/Getting-Started) document in order to get the application setup.

![2_zapimportEnd.png](http://wiki.threadfix.googlecode.com/git/2_zapimportEnd.png)

Choose Threadfix: Import Endpoints

This will bring up the menu above, fill in the URL for Threadfix and an API key from Threadfix

Choose the Application in Threadfix you would like to get endpoints from

Provide the URL for the application

![3_zapimportSuccess.png](http://wiki.threadfix.googlecode.com/git/3_zapimportSuccess.png)

Zap will import endpoints from the source code, begin the spider by pressing play


![4_zaprunEndpointscan.png](http://wiki.threadfix.googlecode.com/git/4_zaprunEndpointscan.png)


Once the spider is done choose the Active Scan tab and select the site you would like to scan, click play

Zap will begin the scan and the bar indicator will show you the progress of the scan

Once it is complete you can export the scan to Threadfix


# Threadfix: Export Scan 

![5_zapexportScan.png]( http://wiki.threadfix.googlecode.com/git/5_zapexportScan.png)

In order to export the scan done by Zap go to Tools > Threadfix: Export Scan

Fill out the URL and API key fields

Choose the application from Threadfix

![7_zapscanUpload.png](http://wiki.threadfix.googlecode.com/git/7_zapscanUpload.png)

Threadfix will take the scan from Zap and upload it.

![8_zapshowscan.png](http://wiki.threadfix.googlecode.com/git/8_zapshowscan.png)

The finished product

----
## If you're interested in another topic, here are some links:   
 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)