[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This page covers the functionality and some sample use cases of ThreadFix's "Policies" feature.

# Introduction

Policies are a powerful feature introduced in ThreadFix 2.3.  They leverage the flexibility of ThreadFix's filter system to allow users to define important criteria for applications.  Users can then browse the status of their applications against these pre-definied metrics in order to gain a better view of their overall progress.  We'll start out by getting a quick overview of how the process works, and then we'll walk through the steps.

# Overview

You begin your policy set-up by creating a filter that finds vulnerabilities that would cause your policy to _fail_.  For example, if your policy's goal is to not have any open vulnerabilities of critical severity, you would create a filter for "Status: Open" and "Severity: Critical".  

When you create your policy, you would set this as the corresponding filter.  Lastly, you attach this policy to an application.

Now, if this application has any open critical vulnerabilities, its policy status will show as "Failing".  This can provide a clear indicator to your team that a specific application is not quite at the level you expect it to be.  As your team closes out vulnerabilities, you'll ideally move closer and closer to your goal.  When no more open critical vulnerabilities exist for that application, the policy status will pass and the badge on the Application Detail Page will show as "Passing".

# Walkthrough

The Policies Page can be accessed by navigating to the cog menu in the top right, then hovering over "Customize", and lastly clicking "Policies".

![Navigation](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/policies/navigation.PNG)

## Filter Creation

The first step is to create a relevant filter for your policy.  This will define the criteria in which your application is _failing_ its policy.  Using the example from the overview, we will make a policy where our application is failing if it has any currently open vulnerabilities of severity "critical".

The easiest way to create a new filter from this page is to go to the Filters tab.  Any filters that you have made for sorting through vulnerabilities in the past will carry over to this menu.

![Filters Tab](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/policies/filters.PNG)

To create a new filter, select the options from the dropdowns on the left.  For this example, we'll expand "Field Controls", then select "Critical" in the Severity category, and "Open" in the Status category (this should be selected by default).  We will then enter a filter name in the field on the right, and click the "Save" button.

![Create Filter](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/policies/filtercreate.PNG)

## Policy Creation

Next, we will create the actual policy.  Go to the "Policies" tab and click the "Create Policy" button.  From here, you will enter the name of your policy and the associated filter that we just created.  (Note the "Create Filter" button in the top right.  Even if we hadn't created the filter first, you can easily access the filters section by clicking here.)  Lastly, click "Create Policy".

![Create Policy](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/policies/policycreate.PNG)

## Policy Settings

Now that we've created a policy, we can see the policy's name, associated filter, and overall status.

### Notifications

Policies can be configured to send emails to specific addresses when the policy's status changes.  This can be enable by switching the Notifications button to "On" and adding emails or email lists via the "Add Emails" button.  These notifications can be set at the policy level or at the application level.

### Attaching to Applications

From this page, you can also click the dropdown arrow, then search for an application to attach the policy to.  Find one and hit the "Add" button to start using a specific policy for that application.

The sample application in the screenshot below contained two critical open vulnerabilities, so the status initially shows as "FAIL".

![Attached Policy](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/policies/policylist.PNG)

This also shows up on the application detail page.

![Attached Policy](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/policies/policyapppage.PNG)

## Policy Updates

Now let's say our team has been closing out vulnerabilities and they've managed to eliminate the two critical vulnerabilities in our application.  Once these are closed, our application detail page will now reflect the "Passing" status.

As will our Policies Page.
