[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

Describes setup and rule generation for Imperva SecureSphere.

<wiki:toc max_depth="2" />

# Introduction 

ThreadFix allows users to generate SecureSphere policies from any ThreadFix supported [static scanners](https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [dynamic scanners](https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), and [remote providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers). To get an instance of ThreadFix running in your environment, check out the [Running Threadfix](https://github.com/denimgroup/threadfix/wiki#running-threadfix) section on the wiki's index page. For more about the Imperva SecureSphere WAF, visit their site [here](http://www.imperva.com/products/wsc_web-application-firewall.html).

## ThreadFix Configuration 

ThreadFix needs the following items configured to generate a SecureSphere policy:

**NOTE:** Prior to configuring a WAF, please make sure you have configured at least 1 team, 1 application and uploaded at least 1 scan (with vulnerability data) to the target application, if not, please review our [getting started guide] (https://github.com/denimgroup/threadfix/wiki/Getting-Started) for step by step instructions for adding teams, applications, and uploading scan files. 

## Configuring a SecureSphere WAF 

In order to set up a SecureSphere WAF, please follow the steps outlined in the getting started guide under the ['Configuring a WAF'](https://github.com/denimgroup/threadfix/wiki/Getting-Started#configuring-a-waf) section.

## Rule Imports and Mitigation 

 1. Click "Download Rules" and save the file somewhere
 2. Open the SecureSphere web interface
 3. Navigate to Main / Risk Management / Web Scanner Integration. 
 4. Under "Path to local report" upload the file saved in step 1
 5. Click Save
 6. Click Actions / Run Now

 ![imperva-upload-success.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/imperva_support/imperva-upload-success.png)

 7. Click Risk Console / Vulnerability Management and make sure there are vulnerabilities there.
 8. Select the vulnerabilities that you want to create a policy for and click Mitigate.

 ![imperva-mitigated.png](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/imperva_support/imperva-mitigated.png)

## Conclusion 
If you run into any problems using this guide, please let us know [here] (https://github.com/denimgroup/threadfix/wiki/Report-Bugs-&-Feedback)!