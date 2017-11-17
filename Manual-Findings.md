[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

Importing vulnerabilities from scanner files is quick and convenient, but ThreadFix also allows you to easily add manual vulnerabilities to your applications for tracking.  This guide details the process for creating static or dynamic findings and how can you interact with these vulnerabilities once you have created them.

#Creating Manual Findings

The first thing you will want to do is navigate to your application's detail page.  Click 'Teams', then your application's name.  Once on the application detail page, click the 'Action' dropdown next to your application's name and select 'Add Manual Finding'.  Here, you choose whether your manual finding is 'Static' or 'Dynamic' and fill out the appropriate fields.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/nav.png)

Here is what adding a 'Dynamic' finding looks like:

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/dynamic.PNG)

And a 'Static' finding:

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/static.PNG)

The 'CWE' is the vulnerability category that best represents the threat that you have discovered.  'Description' provides helpful information about the specific vulnerability detected.  The rest of the fields allow you to specify where exactly the threat was observed.

Click the 'Submit Finding' button.  You will see a success message stating that a manual finding has been added to the application.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/createsuccess.PNG)

#Viewing Manual Findings

Now that you have created a manual finding, you will be able to view in the vulnerability tree towards the bottom of your application's detail page.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/vulntree.PNG)

The icons indicated in the picture will allow you to (from left to right) view comments, supporting file attachments, and attack paths for the finding.

Clicking 'View More' will bring you to a Vulnerability Details page that gives you options for editing your manual finding, adding comments to it, or attaching supporting files.  This page also provides a good overview of the finding and its associated vulnerability type.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/findingoptions.png)

The 'View Finding' link will bring you to a page with information specifically about your manual finding.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/findingdetails.PNG)

Additionally, any manual findings that you add to an application on a given day will also be collected under the 'Scans' tab on your application's detail page as a manual scan.

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/manual_findings/manualscan.png)