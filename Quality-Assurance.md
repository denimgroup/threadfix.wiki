[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

ThreadFix employs several useful tools and testing techniques when performing quality assurance testing on the application.  These processes are always expanding to meet the evolving needs of our project. 

## Table of Contents
* Continuous Integration
* Automated Testing Environment
* Automated Integration and Regression Testing
* Automated Unit Testing
* Manual Testing
* Deliverable Integrity Testing

## Continuous Integration

The ThreadFix team maintains a suite of automated build and testing jobs using the Jenkins continuous integration tools.  These jobs are sorted by their scheduling below.

#### Daily Tasks
* Run Nightly Regression Tests on Dev Code for Different Editions and DBMSs
    * MySQL and HSQL
    * Enterprise and Community Versions
* Run Checkmarx Security Scan

#### Weekly Tasks
* Run Weekly Regression Tests on Stable Code for Different Versions and DBMSs
    * MySQL and HSQL
    * Enterprise and Community Versions
    * Stabilization Branch as well
* Run Veracode Security Scan
* Deploy Fresh Instance of Open Source Test Application

#### Continuous Tasks
* Poll the Source Code Repo for Changes Every 10 Minutes to Trigger a Unit Test Run
    * Build from Latest Source Code
    * Run Full Unit Test Suite Against Latest Build
* Merge Dev Branches to QA Branches

#### Triggered Tasks
* Create Application Artifacts and Zip Packages from Latest Source Code
    * Dev, Stabilization, and Stable Branches

## Automated Testing Environment

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/qa_guide/test_env.png)

## Automated Integration and Regression Testing

ThreadFix currently uses a suite of over 400 automated integration tests to monitor the integrity of the ThreadFix application on a daily and weekly basis.  This suite employs the JUnit framework and uses Selenium for automated browser interactions.  These tests are maintained in the dev-qa, stabilization-qa, and stable-qa branches of the ThreadFix source repository.

Test classes have been developed to test the following areas of the application, grouped according to how the user interacts with the application:

* Community/General
    * Analytics – Remediation
    * Analytics – Snapshot
    * Analytics – Trending
    * Analytics – Vulnerability Search
    * API Keys
    * Application Detail Page
    * Application Detail Vulnerabilities
    * Application Vulnerabilities Filter
    * Application (General)
    * Base Data
    * CWE Updates
    * Dashboard Page
    * Defect Trackers
    * Document
    * Error Logs
    * Filters
    * Findings Detail
    * Login
    * Remote Providers
    * Scan Contents
    * Scan Detail
    * Tag Detail Page
    * Tag Index Page
    * Team Detail Page
    * Team Index Page
    * Teams
    * Team Vulnerabilities Filter
    * Users
    * Vulnerability Detail Page
    * WAFs
* Enterprise
    * Analytics
    * Application (General)
    * Roles
    * Scan Agent Tasks
    * Scheduled Scans
    * System Settings
    * Teams
    * Users
    * User Permissions
* Additional REST/API Utilities for Quality Assurance Testing

The ThreadFix regression testing pattern abstracts specific Selenium interactions into user-reproducible actions.  These methods are stored in classes ending in “Page” (e.g. `TeamIndexPage.java` ).  In the test classes, which end in “IT” for “integration test” (e.g. `DashboardIT.java`), the page methods are used to interact with the application and verify assertions using JUnit.  Base page and test classes also provide some core navigation functionality.

## Automated Unit Testing

In addition the automated integration suite, ThreadFix employs automated unit tests to ensure method-level integrity of its source code.  Our unit test suite also uses JUnit to support assertion checking, and a full unit test run is triggered on every new build after Jenkins detects a change to the source code repository.  

This suite is particularly integral to maintaining consistent performance for ThreadFix’s [Hybrid Analysis Mapping](https://github.com/denimgroup/threadfix/wiki/Hybrid-Analysis-Mapping-Configuration) functionality.

## Manual Testing

In addition to our automated testing suite, the ThreadFix team performs manual tests on the following features on a biweekly basis:

* Scan Agents
    * Configuration
    * Automated Dynamic Scanning of Projects
    * Automated Imports of Scan Results
* Remote Providers
    * Configuration
    * Scan Imports
    * Proxy Support
* Defect Trackers
    * Configuration
    * Vulnerability Submission
    * Vulnerability Status Updates
    * Proxy Support
* D3 Reports
    * Visual Representation
    * Variety of Scan Behaviors
    * Report Filters
    * Report Exports
* Proxy Support
    * General Feature Access
    * Log Verification
* Command Line Interface
    * Configuration
    * API Calls
* OS/Server Support
* Visual UI Testing

## Deliverable Integrity Testing

Lastly, the ThreadFix team performs several acceptance tests on the final build artifacts.  These tests:
* Submit Deliverable to Full Regression Testing Suite
* Verify that Zip Package Provides “Out of the Box” Functionality
* Verify that War Files Successfully Deploy
* Run Smoke Test Against Application After Migrating from an Older Stable Release
* Ensure that Artifacts Reflect Latest Version Enhancements and Features
* Ensure that Community and Enterprise Editions are Properly Represented After Artifact Build Process