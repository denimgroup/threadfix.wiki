This page is a simple demo that walks through basic ThreadFix functionality and initial setup.

## First steps 

After downloading the zip file, getting ThreadFix running is easy. Simply click on the Threadfix.bat icon in Windows, or, if you are on a UNIX-based (Linux, OS X, etc) system, navigate to the folder and execute "bash threadfix.sh"

If you are already running a server on port 8080, you can edit the port Threadfix uses by going into the server.xml file in the tomcat distribution (it’s at /tomcat/conf/server.xml) and editing the port parameter in the Connector tag.

### SSL Certificate 

Once Threadfix is up and running, go to http://localhost:8080/threadfix in a web browser. You will be presented with a warning screen about the SSL certificate. The certificate is generated the first time you run the Threadfix server, and is unique to your installation. You need to add the certificate to your list of trusted certificates in order to continue. 

![firefox-untrusted-connection.PNG](http://wiki.threadfix.googlecode.com/git/firefox-untrusted-connection.PNG)

### For Firefox : 
**Click “I understand the risks,” click “Add Exception…”, click “Confirm Security Exception”**

![ie-untrusted-connection.PNG](http://wiki.threadfix.googlecode.com/git/ie-untrusted-connection.PNG)

### For Internet Explorer : 
**Click “Continue to this website.” There will be a red address bar but you can ignore it.**

![chrome-untrusted-connection.PNG](http://wiki.threadfix.googlecode.com/git/chrome-untrusted-connection.PNG)

### For Chrome: 
**Click “Proceed Anyway” and ignore the red line through https.**

## Create a new User 

Once you get past the SSL certificate, you can log in with the username “user” and the password “password”. Your first step should be to delete this user and create a new user account with a name and password of your choice. To add a new user, click the “Configuration” link in the header bar, then “Manage Users,” then “Add User,” pick a name and password, and submit the form. To delete the user “user”, click the “Configuration” link in the header bar, then “Manage Users,” then the name in table “user,” then “Delete.”

![0CreateanewUser.png](http://wiki.threadfix.googlecode.com/git/0CreateanewUser.png)
# Demo 

In this demo, we’ll walk through a simulated use of Threadfix, using the scans included in the zip distribution. The scans came from the PHP demo site, which was developed as an intentionally vulnerable web application to test automated patching.

## ThreadFix Configuration

We will start by setting up an Application with a WAF and a Defect Tracker. The Defect Tracker portion of the demo requires a defect tracker installation, but if you don’t have one, you can skip that part. After the Application is set up, we’ll upload scans that were conducted without a WAF in place. Then we’ll generate WAF rules and upload a sample log to the WAF, and upload scans that were conducted with the WAF rules in place. If the Defect Tracker was set up, we’ll also package and export a bug to the tracker, then edit the tracker and import the current bug status back to Threadfix.

### Configuring a WAF

To set up a WAF, click “WAFs” in the header bar, then “Add WAF”. Fill out a name and pick “mod_security” for the type, then click “Add WAF”.

![1Waf.png](http://wiki.threadfix.googlecode.com/git/1Waf.png)

### Configuring a Defect Tracker 

To set up a Defect Tracker, click “Configuration” in the header bar, then “Defect Trackers”, then “Add New Defect Tracker”. Fill out the form and click “Create Defect Tracker”.

![2defectTracker.png](http://wiki.threadfix.googlecode.com/git/2defectTracker.png)

### Configuring a Team 

Next we need to set up a Team. Click “Applications” in the header bar, then “Add Team”, then fill out a name and click “Add Team”.

![3addTeam.png](http://wiki.threadfix.googlecode.com/git/3addTeam.png)

### Configuring an Application 

We are finally ready to create the Application. Click “Add Application”. Fill in the name, URL, Criticality, Application Type, Source Code URL and the Source Code Folder if they exist. 

![4addapp.png](http://wiki.threadfix.googlecode.com/git/4addapp.png)
Next click on the Application you created, then click on the “Action” drop down menu and choose “Edit / Delete”

![5editapp.png](http://wiki.threadfix.googlecode.com/git/5editapp.png)
This will bring up a way to edit the Application, configure a Defect Tracker, and a WAF.

![6editapp.png](http://wiki.threadfix.googlecode.com/git/6editapp.png)
For the Defect Tracker, pick the correct name from the drop-down, then fill in a valid username and password. Click “Test Connection”. If all goes well, the text “Connection Successful” should appear next to the “Test Connection” link, and the drop-down for “Product” should populate with the products in the Defect Tracker.

![7appdefector.png](http://wiki.threadfix.googlecode.com/git/7appdefector.png)

Pick one, then pick the WAF from the WAF drop down, and submit the form.

![8appwaf.png](http://wiki.threadfix.googlecode.com/git/8appwaf.png)
*Note that Bugzilla requires the selected product to have a component. Information about adding a component to a project can be found [here for version 3.6] (http://www.bugzilla.org/docs/3.6/en/html/components.html) and [here for version 4.4] (http://www.bugzilla.org/docs/4.4/en/html/products.html#comps-vers-miles-products).*

## Uploading First Round of Scans 

Now that we have an Application, we need to add some Application Channels so that we can upload the scans. To do this, click “Action” drop down menu and choose “Upload Scan”. Threadfix not longer needs you to specify a channel and will auto detect the correct channel. Click the “Browse…” button and choose skipfish-demo-site.zip from the “test-scans” folder. Then click “Upload Scan”.

![9uploadscan.png](http://wiki.threadfix.googlecode.com/git/9uploadscan.png)
You should be redirected to the Application page with a notice about the scan processing. Now it’s time to upload the first w3af scan. The process is identical. Click “Upload Scan”, then “Add Another Channel” link to add the w3af channel, then pick w3af-demo-site.xml and “Upload Scan”. Once that scan is also uploaded, the Application page should look like this:

![9.5.png](http://wiki.threadfix.googlecode.com/git/9.5.png)

## Generating WAF Rules

Now let’s generate some WAF rules. Click the Configuration in the header bar. Click the WAF selection, pick a WAF directive and click “Rules”. Alert or pass are the least intrusive options, but drop and deny will block requests that match the rule instead of allowing them to get to your application. Refer to the Defect Tracker section for more information. Once you’ve decided on one, click “Generate WAF Rules”. 

![10.5.png] (http://wiki.threadfix.googlecode.com/git/10.5.png)
After the rules generate, the “WAF Rules:” section should look like this. To put these rules into a WAF rules file, copy and paste the text, or click the “Download WAF Rules” button.

![10.75.png] (http://wiki.threadfix.googlecode.com/git/10.75.png)

## Uploading WAF Log 

Next we will upload the sample WAF log. This is a log the WAF keeps of incoming requests that match rules. It has a lot of information in it. Threadfix reads the default log format for Snort and mod_security, any other formats might produce strange results. Click the “Browse…” button by the Log File: label and pick the file mod-security-log.txt. Click “Upload File” and you should get a screen like this:

![10.99generateWafrules.png](http://wiki.threadfix.googlecode.com/git/10.99generateWafrules.png)
At the bottom there is a “Continue” button which will take you back to the WAF. From the WAF page, you can look at the results of the upload in a more compact format. Click one of the links under the “WAF Rule Statistics” heading and you will be able to browse the log entries for that rule, and look at individual entries by clicking on the links.

![11securityEventDetails.png](http://wiki.threadfix.googlecode.com/git/11securityEventDetails.png)
## Second Round of Scans 

Let’s assume that the WAF rules have been put into place with blocking directives and we’ve run scans again with w3af and skipfish. Let’s upload those results. Navigate to your Application page and upload skipfish-demo-site-2.zip and w3af-demo-site-2.xml. Your Application page should look like this:

![12apppage.png](http://wiki.threadfix.googlecode.com/git/12apppage.png)
## Uploading to the Defect Tracker 

18 of those vulnerabilities were no longer picked up by the scanner. However, we still have a CSRF vulnerability present. Let’s export this as a bug into Bugzilla (or Jira, if you’ve set up Jira instead). Click “Submit Defects” under the Vulnerabilities table. There are a variety of options here. Write a short summary for the bug, then use the filter and “Select All” checkbox to select just the CSRF bugs.

![12submitDefect.png](http://wiki.threadfix.googlecode.com/git/12submitDefect.png)
Once you have the CSRF vulns selected, click “Add Defect”. Then head over to your Defect Tracker (or find the Defect link on the Application page and click the auto-generated link there) and confirm that the defect has exported successfully. 

![13.png](http://wiki.threadfix.googlecode.com/git/13.png)
Head back to your Application page and check the IDs.

![12.5.png](http://wiki.threadfix.googlecode.com/git/12.5.png)
Click one of the Vulnerabilities attached to the Defect. It should have a date in the “Submitted to Defect Tracker” field. 

![15.png](http://wiki.threadfix.googlecode.com/git/15.png)
## Importing Defect Status from the Defect Tracker 

Threadfix can also import the closed or open status of the defect from the Defect Tracker. Let’s close the bug in our tracker.

![14.png](http://wiki.threadfix.googlecode.com/git/14.png)
To import changes, click “Update Defect Status” from the Application page.

This link redirects to the Open Jobs page. Click back to the Application and back to one of the Vulnerabilities with a defect. Once the sync finishes, the “Marked closed by Tracker” field should be populated with a date.

![16.png](http://wiki.threadfix.googlecode.com/git/16.png)
## Conclusion

That was a walkthrough of most of the basic functionality of Threadfix. There were a few areas that weren’t shown:
* Reporting
* [Threadfix REST interface] (https://github.com/denimgroup/threadfix/wiki/Threadfix-REST-Interface)
* [User management] (https://github.com/denimgroup/threadfix/wiki/Permission-System) 

-----
##If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)