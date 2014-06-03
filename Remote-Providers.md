This page describes the ThreadFix remote providers which allow import of scans.

# Introduction 

Remote Providers are an interface that ThreadFix uses to import scans from SaaS platforms such as QualysGuard WAS, Veracode, WhiteHat Sentinel. The interface is accessible through the Configuration menu under Remote Providers. More setup information is available below.

## Support Table 
| Scanner Name | Alpha | Beta | Stable | Vendor-supported |
| :----------- | :----- | :---- | :------ | :---------------- |
| QualysGuard WAS | | ✔ | | |
| WhiteHat Sentinel | ✔ | | | |
| Veracode | | ✔ | | |


# Scanners 

## QualysGuard WAS 

QualysGuard WAS integration has been improved and will now import all of the scans that the application has. The vulnerability mappings should also now be up to date.

To use the QualysGuard integration, follow the steps below using your QualysGuard username and password.

http://www.qualys.com/products/qg_suite/was/

## WhiteHat Sentinel 

When a request is made for a Sentinel update, the current state of the application's vulnerabilities will be imported as a new scan. In the future we will probably support more time-accurate vulnerability imports.

To use the Sentinel integration, follow the steps below using your WhiteHat supplied API key.

https://www.whitehatsec.com/sentinel_services/sentinel_services.html

## Veracode 

Veracode's SaaS platform supports both static and dynamic results, and the platform offers an XML API for retrieving vulnerability data. 

Veracode support works fairly well and we should have mappings for all of the vulnerabilities. Additionally, mitigated false positives are now imported as such.

http://www.veracode.com/

# Configuring QualysGuard 

 1. Click the Gear Icon   icon in the top navigation.
 2. Select 'Remote Providers' from the drop down menu.
 3. Click the 'Configure' button for QualysGuard.

     ![Image1.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image1.jpg)

 4. Input your QualysGuard username and password, select the appropriate region and click 'Save Changes.'

Two-factor authentication doesn't work with ThreadFix. Additionally, the account must have API access and access to the desired applications. The account may need ownership of the applications as well.

 * NOTE: If you enter invalid credentials, you will receive the following error message: "We were unable to retrieve a list of applications using these credentials. Please ensure that the credentials are valid and that there are applications available in the account." Verify your credentials are correct, re-enter, and save changes.

     ![Image2b.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image2b.jpg)

 5. Once you have successfully configured the target remote provider, you will receive an "Applications successfully updated" success message (shown below) and the page will populate with applications available from the associated remote provider account.

 ![Image3.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image3.jpg)

# Configuring Veracode 

 1. Click the Gear Icon   icon in the top navigation.
 2. Select 'Remote Providers' from the drop down menu.
 3. Click the 'Configure' button for Veracode.

  ![Image4.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image4.jpg)

 4. Input your Veracode username and password, select the appropriate region and click 'Save Changes'

  ![Image5.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image5.jpg)

NOTE: If you enter invalid credentials, you will receive the following error message: "We were unable to retrieve a list of applications using these credentials. Please ensure that the credentials are valid and that there are applications available in the account." Verify your credentials are correct, re-enter, and save changes. 

 5.Once you have successfully configured the target remote provider, you will receive an "Applications successfully updated" success message (shown below) and the page will populate with applications available from the associated remote provider account.

![Image6.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image6.jpg)

Linking application from your remote provider accounts to ThreadFix applications is accomplished in a few quick steps.

# Configuring WhiteHat 

 1. Click the Gear Icon   icon in the top navigation.
 2. Select 'Remote Providers' from the drop down menu.
 3. Click the 'Configure' button for WhiteHat Sentinel.

 ![Image7.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image7.jpg)

 4. Input your Veracode username and password, click 'Save Changes'

 ![Image8.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image8.jpg)

NOTE: If you enter an invalid API key, you will receive the following error message: "We were unable to retrieve a list of applications using these credentials. Please ensure that the credentials are valid and that there are applications available in the account." Verify your credentials are correct, re-enter, and save changes. 

 5.Once you have successfully configured the target remote provider, you will receive an "Applications successfully updated" success message (shown below) and the page will populate with applications available from the associated remote provider account.

![Image9.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image9.jpg)

# Linking Applications

 1. After configuring the target remote provider, click the 'Edit Mapping' button to select the target application to link to the corresponding application in ThreadFix.

 ![Image10.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image10.jpg)

 2. Select a Team and an Application, and then hit the 'Update Application' button.

 ![Image11.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image11.jpg)

 3. Once you update the application, the associated team and application will be shown next to the remote providers application (name / ID), as shown below:

 ![Image12.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image12.jpg)

#  Importing Scan Results from Remote Providers 

 1. Click Import. The results will be imported into the system (NOTE: this may take up to 20 seconds depending on the number of applications in your remote provider account), and you will be redirected to the application page for the associated application.

 ![Image13.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image13.jpg)

 ![Image14.jpg](http://wiki.threadfix.googlecode.com/git/RP1.2_Image14.jpg)

# Conclusion 

The Remote Provider interface has not been thoroughly tested with real-world data so please let us know if you encounter any problems.

-----
##If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)