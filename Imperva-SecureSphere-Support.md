Describes setup and rule generation for Imperva SecureSphere.

<wiki:toc max_depth="2" />

# Introduction 

ThreadFix allows users to generate SecureSphere policies from any ThreadFix supported [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners) [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners) and [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers).To get an instance of ThreadFix running in your environment, try the [Downloads](http://code.google.com/p/threadfix/downloads/list) page or the [ThreadFix VMAppliance] (https://github.com/denimgroup/threadfix/wiki/VM-Appliance).For more about the Imperva SecureSphere WAF, visit their site [here](http://www.imperva.com/products/wsc_web-application-firewall.html).

## ThreadFix Configuration 

ThreadFix needs the following items configured to generate a SecureSphere policy:

NOTE: prior to configuring a WAF, please make sure you have configured at least 1 team, 1 application and uploaded at least 1 scan (with vulnerability data) to the target application, if not, please review our [getting started guide] (https://github.com/denimgroup/threadfix/wiki/Getting-Started) for step by step instructions for adding teams, applications, and uploading scan files. 

## Configuring a SecureSphere WAF 

 1. Click the white Gear icon in the top navigation (next to your username)

 2. Select ‘WAF’ from the drop down menu

 3. Click the ‘Add WAF’ button

 ![Image1.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image1.jpg)

 4. In the ‘Create New WAF’ modal:
  * Input the name of the WAF
  * Select ‘Imperva SecureSphere’ from the Type drop down
  * Hit ‘Create WAF’

 ![Image2.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image2.jpg)

## Adding a SecureSphere WAF to an Application 

 1. From the Applications tab, select the target application.
 
 2. Near the top of the application page, next to the application name, please click the ‘Edit / Delete’ button.

 3. Next to WAF, hit the ‘Add’ button.

 ![Image3.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image3.jpg)

 4. In the ‘Add WAF’ modal, select the associate WAF from the drop down menu.

 ![Image4.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image4.jpg)

 5. After you have selected the target WAF, hit ‘Update Application.’

 6. Once you complete adding the WAF, the following success message banner will be displayed at the top of the application page: “The WAF (Name) has been added to the Application.’

 ![Image5.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image5.jpg)

## Rule Generation

 1. Near the top of the application page, next to the application name, please click the ‘Edit / Delete’ button. 

 2. Click the (WAFName) Hyperlink.

 ![Image6.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image6.jpg)

 3. Click the ‘Generate WAF Rules’ button

 ![Image7.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image7.jpg)

 4. The resulting WAF Rules Statistics (which will track how many times the rule has been triggered) and WAF Rules will both populate at the bottom of the page. It should look something like this:

 ![Image8.jpg](http://wiki.threadfix.googlecode.com/git/Imperva1.2_Image8.jpg)

## Rule Imports and Mitigation 

 * Click "Download Rules" and save the file somewhere
 * Open the SecureSphere web interface
 * Navigate to Main / Risk Management / Web Scanner Integration. 
 * Under "Path to local report" upload the file saved in step 1
 * Click Save
 * Click Actions / Run Now

 ![/imperva-upload-success.png](http://wiki.threadfix.googlecode.com/git/imperva-upload-success.png)

 * Click Risk Console / Vulnerability Management and make sure there are vulnerabilities there.
 * Select the vulnerabilities that you want to create a policy for and click Mitigate.

 ![imperva-mitigated.png](http://wiki.threadfix.googlecode.com/git/imperva-mitigated.png)

## Conclusion 

If you run into any problems using this guide, please let us know [here] (https://github.com/denimgroup/threadfix/wiki/Report-Bugs-&-Feedback)!

-----
## If you're interested in another topic, here are some links:   
 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)