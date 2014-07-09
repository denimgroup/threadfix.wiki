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

To get started using the Sentinel integration, follow the steps below using your WhiteHat supplied API key.

https://www.whitehatsec.com/sentinel_services/sentinel_services.html

Once you have an API key, configure WhiteHat on the Remote Providers index page (accessible through the cog at the top right.) Once you save, a list of WhiteHat applications should appear in a table below. 

### WhiteHat and ThreadFix parsing styles (ThreadFix 2.1M2 and later)

When configuring WhiteHat, you will be able to choose between ThreadFix and WhiteHat parsing styles. The text from the tooltips is below.

ThreadFix: With this option selected, ThreadFix will parse the WhiteHat attack vectors as separate vulnerabilities. More data from WhiteHat improves ThreadFix's ability to present data, apply hybrid analysis, and merge WhiteHat findings with data from other sources.

WhiteHat: With this option selected, ThreadFix will attempt to match the numbers that WhiteHat displays in its web UI. Selecting this option can hinder ThreadFix's ability to present data, apply hybrid analysis, and merge WhiteHat findings with data from other sources.

The difference between the styles is that ThreadFix style parses WhiteHat vulnerabilities with multiple vectors as multiple vulnerabilities. This is because they have different vulnerability tuples. ThreadFix identifies vulnerabilities as a tuple of url, type (CWE), and parameter. WhiteHat style parses each WhiteHat vulnerability as one vulnerability. WhiteHat identifies some types of vulnerabilities as single vulnerabilities even if the vulnerability manifests on several URLs. 

Many WhiteHat vulnerabilities have only one attack_vector tag per vulnerability. These will be parsed the same way in both styles.

```xml
<vulnerability id="5834985" class="Cross Site Scripting" status="open" severity="4" threat="5" score="14" found="2011-06-01T21:43:00Z" opened="2011-06-01T21:43:00Z" url="moth.wh.lan/w3af/audit/eval/eval.php" href="/api/vuln/5834985" site="8250" retest_state="automatic_retest_available">
<attack_vectors>
<attack_vector id="34802204" state="open" tested="2014-05-07T20:34:14Z" found="2011-06-01T21:43:00Z">
<request method="GET" url="http://moth.wh.lan/w3af/audit/eval/eval.php?c=<whscheck>">
<param name="c">
<value>
<![CDATA[ <whscheck> ]]>
</value>
</param>
<headers>
<header name="Referer" value="http://moth.wh.lan/w3af/audit/eval/"/>
</headers>
</request>
<response status="200">
<headers>
<header name="Date" value="Mon, 06 Jun 2011 15:56:00 GMT"/>
<header name="Server" value="Apache/2.2.9 (Ubuntu) mod_jk/1.2.26 mod_mono/1.9 Phusion_Passenger/2.0.6 PHP/5.2.6-2ubuntu4.6 with Suhosin-Patch mod_python/3.3.1 Python/2.5.2 mod_ssl/2.2.9 OpenSSL/0.9.8g"/>
<header name="Vary" value="Accept-Encoding"/>
<header name="Content-Length" value="295"/>
<header name="Content-Type" value="text/html"/>
<header name="X-Powered-By" value="PHP/5.2.6-2ubuntu4.6"/>
</headers>
</response>
</attack_vector>
</attack_vectors>
</vulnerability>
```

Other vulnerabilities such as the following contain multiple attack vectors with different URLs. The following XML parses as 4 vulnerabilities in ThreadFix style and only 1 in WhiteHat style.

```xml
<vulnerability id="5834982" class="Directory Indexing" status="open" severity="3" threat="5" score="13" found="2011-06-01T19:52:22Z" opened="2011-06-01T19:52:22Z" url="moth.wh.lan" href="/api/vuln/5834982" site="8250" retest_state="automatic_retest_available">
<attack_vectors>
<attack_vector id="34805077" state="open" tested="2014-05-22T07:59:21Z" found="2011-06-01T19:52:22Z">
<request method="GET" url="http://moth.wh.lan/w3af/discovery/">
<headers>
<header name="Referer" value="http://moth.wh.lan/w3af/"/>
</headers>
</request>
<response status="200">
<headers>
<header name="Date" value="Mon, 06 Jun 2011 15:55:10 GMT"/>
<header name="Server" value="Apache/2.2.9 (Ubuntu) mod_jk/1.2.26 mod_mono/1.9 Phusion_Passenger/2.0.6 PHP/5.2.6-2ubuntu4.6 with Suhosin-Patch mod_python/3.3.1 Python/2.5.2 mod_ssl/2.2.9 OpenSSL/0.9.8g"/>
<header name="Vary" value="Accept-Encoding"/>
<header name="Content-Length" value="3483"/>
<header name="Content-Type" value="text/html;charset=UTF-8"/>
</headers>
</response>
</attack_vector>
<attack_vector id="34820288" state="open" tested="2014-05-22T07:59:21Z" found="2011-06-02T02:27:14Z">
<request method="GET" url="http://moth.wh.lan/php-ids/w3af/core/pdfParser/?C=javascript:whscheck//">
<headers>
<header name="Referer" value="http://moth.wh.lan/php-ids/w3af/core/pdfParser/"/>
</headers>
</request>
<response status="200">
<headers>
<header name="Date" value="Mon, 06 Jun 2011 16:25:50 GMT"/>
<header name="Server" value="Apache/2.2.9 (Ubuntu) mod_jk/1.2.26 mod_mono/1.9 Phusion_Passenger/2.0.6 PHP/5.2.6-2ubuntu4.6 with Suhosin-Patch mod_python/3.3.1 Python/2.5.2 mod_ssl/2.2.9 OpenSSL/0.9.8g"/>
<header name="Vary" value="Accept-Encoding"/>
<header name="Content-Length" value="1262"/>
<header name="Content-Type" value="text/html;charset=UTF-8"/>
</headers>
</response>
</attack_vector>
<attack_vector id="34803321" state="open" tested="2014-05-22T07:59:21Z" found="2011-06-01T19:52:27Z">
<request method="GET" url="http://moth.wh.lan/icons/">
<headers>
<header name="Referer" value="http://moth.wh.lan/"/>
</headers>
</request>
<response status="200">
<headers>
<header name="Date" value="Mon, 06 Jun 2011 15:55:08 GMT"/>
<header name="Server" value="Apache/2.2.9 (Ubuntu) mod_jk/1.2.26 mod_mono/1.9 Phusion_Passenger/2.0.6 PHP/5.2.6-2ubuntu4.6 with Suhosin-Patch mod_python/3.3.1 Python/2.5.2 mod_ssl/2.2.9 OpenSSL/0.9.8g"/>
<header name="Vary" value="Accept-Encoding"/>
<header name="Content-Length" value="69404"/>
<header name="Content-Type" value="text/html;charset=UTF-8"/>
</headers>
</response>
</attack_vector>
<attack_vector id="34820585" state="open" tested="2014-05-22T07:59:21Z" found="2011-06-02T02:27:14Z">
<request method="GET" url="http://moth.wh.lan/w3af/core/json/services/?C=javascript:whscheck//">
<headers>
<header name="Referer" value="http://moth.wh.lan/w3af/core/json/services/"/>
</headers>
</request>
<response status="200">
<headers>
<header name="Date" value="Mon, 06 Jun 2011 19:23:49 GMT"/>
<header name="Server" value="Apache/2.2.9 (Ubuntu) mod_jk/1.2.26 mod_mono/1.9 Phusion_Passenger/2.0.6 PHP/5.2.6-2ubuntu4.6 with Suhosin-Patch mod_python/3.3.1 Python/2.5.2 mod_ssl/2.2.9 OpenSSL/0.9.8g"/>
<header name="Vary" value="Accept-Encoding"/>
<header name="Content-Length" value="1834"/>
<header name="Content-Type" value="text/html;charset=UTF-8"/>
</headers>
</response>
</attack_vector>
<attack_vector id="34805087" state="open" tested="2014-05-22T07:59:21Z" found="2011-06-01T19:52:22Z">
<request method="GET" url="http://moth.wh.lan/w3af/core/">
<headers>
<header name="Referer" value="http://moth.wh.lan/w3af/core/maxFileSize/"/>
</headers>
</request>
<response status="200">
<headers>
<header name="Date" value="Mon, 06 Jun 2011 19:15:44 GMT"/>
<header name="Server" value="Apache/2.2.9 (Ubuntu) mod_jk/1.2.26 mod_mono/1.9 Phusion_Passenger/2.0.6 PHP/5.2.6-2ubuntu4.6 with Suhosin-Patch mod_python/3.3.1 Python/2.5.2 mod_ssl/2.2.9 OpenSSL/0.9.8g"/>
<header name="Vary" value="Accept-Encoding"/>
<header name="Content-Length" value="4275"/>
<header name="Content-Type" value="text/html;charset=UTF-8"/>
</headers>
</response>
</attack_vector>
</attack_vectors>
</vulnerability>

```

### Which style should I choose?

Choose ThreadFix style if you want to correlate WhiteHat results with results from other tools and you're comfortable with having more vulnerabilities in ThreadFix than in WhiteHat.

Choose WhiteHat style if it is necessary that ThreadFix numbers match WhiteHat numbers. This can cause problems when attempting to merge results from other tools.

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