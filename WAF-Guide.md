[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

# Getting Started with WAFs in ThreadFix

## What are WAFs and Why are They Useful?

When developing a web application with known security vulnerabilities, it can be useful, in some situations, to prevent those issues from arising using a Web Application Firewall (WAF) rather than fixing the code where the issue arises. A WAF works by taking data from known vulnerabilities and then creating a firewall which prevents requests/responses associated with the endpoints from each specific vulnerability.

ThreadFix allows you to generate WAF rules for a particular application using vulnerabilities from submitted scans. There are multiple WAF's which are supported by ThreadFix. For a current list, please see [WAF Types](https://github.com/denimgroup/threadfix/wiki/WAF-Types).

## Getting Started

First, make sure that you have an application with uploaded vulnerabilities. Then, navigate to the WAF index page using the cog in the top right corner. 

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/waf_guide/waf-link.png)

##### Creating a WAF

Click the 'Create WAF' button and then input a name for your WAF and select the type of WAF your are generating rules for.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/waf_guide/create-waf.png)

##### Attaching WAF to Application

Navigate to the application detail page for the application which you wish to generate WAF rules for. Click 'Action' -> 'Edit/Delete' -> 'Set WAF'.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/waf_guide/attach-waf.png) 

 Select the WAF you have created in the previous step or create a WAF if you wish to. Save your changes. 

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/waf_guide/select-waf.png)

##### Generating WAF Rules

Navigate back to the WAF index page and click the 'Rules' button for the desired WAF. You can select which team/application pair to generate rules for and also select the action the WAF will take when a WAF rule has been fired. 

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/waf_guide/generate-rules.png)

After your WAF rules have been generated, you can then save the WAF by either copying the text underneath the 'WAF Rules' section, or by hitting the 'Download Waf Rules' button. 

These rules can then be added to your WAF for use with your application. 

##### Uploading WAF Logs to ThreadFix

After you have generated WAF rules for an application, applied them to your WAF, and then have run the applications with the WAF attached to it, you can then upload a WAF log file to ThreadFix. As a result, ThreadFix will then provide data which shows how many times each rule has been fired according to the log. 

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/waf_guide/waf-log.png)