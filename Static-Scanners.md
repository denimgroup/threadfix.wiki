[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This page describes the currently supported static scanners.

<wiki:toc max_depth="2" />

# Introduction 

Static or white-box scanners analyze the code of an application and attempt to diagnose vulnerabilities that way.

See also: [Dynamic Scanners](Dynamic-Scanners), [Remote Providers](Remote-Providers), [Component Lifecycle Management Tools](Component-Lifecycle-Management-Tools)

## Support Table 

| Scanner Name                | Version  | Under Development | Beta  | Release | Vendor Certified |
|:--------------------------- |:--------:|:-----------------:|:-----:|:-------:| :---------------:|
| [Brakeman](#brakeman)       | 3.0.2    |                   |       |    ✔    |                  |
| Checkmarx                   | 7.8      |                   |       |    ✔    |                  |
| [Clang](#clang)             | 3.5      |                   |   ✔   |         |                  |
| [Cppcheck](#cppcheck)       | 1.67     |                   |   ✔   |         |                  |
| [FindBugs](#findbugs)       | 3.0.1    |                   |       |    ✔    |                  |
| [HP Fortify](#hp-fortify)   | 4.0      |                   |       |    ✔    |                  |
| [IBM Security AppScan Source](#ibm-rational-appscan-source-edition) | 8.6  |  |  | ✔ |          |
| [Microsoft CAT.NET](#microsoft-catnet) | 1.1.1.9 |        |       |    ✔    |                   |
| PMD                         |          |                   |   ✔   |         |                  |
| [Veracode](#veracode)       | SaaS     |                   |       |    ✔    |                  |
| Virtual Forge Code Profiler | 3.7.0    |                   |       |         |       ✔          |
| [WhiteHat](#whitehat)       | SaaS     |                   |       |    ✔    |                  |

# Scanners 

##  [Brakeman](https://github.com/presidentbeef/brakeman) 
Brakeman is a static analysis tool for Ruby on Rails projects. The ThreadFix importer was built around one scan, but recognizes all of the vulns that the files in the /lib/brakeman/checks folder can generate. The tested version was 3.0.2.

The ThreadFix Brakeman importer accepts the JSON output of Brakeman as its input.

## [Clang](http://clang-analyzer.llvm.org/)
The Clang Static Analyzer is a source code analysis tool that finds bugs in C, C++, and Objective-C programs. The ThreadFix importer was built using clang version 3.5 (checker-276).  The importer accepts the Clang-Archive.ZIP file as input, then the importer searches the ZIP archive and parses the “report-*.HTML” files for the findings.

## [Cppcheck](http://cppcheck.sourceforge.net/)
Cppcheck is a static analysis tool for C/C++ code. The ThreadFix importer was built using a scan from Cppcheck version 1.67.  Cppcheck can generate the output in XML format. There is an old XML format (version 1) and a new XML format (version 2). The ThreadFix importer was written to accept the new version of the CPPCheck XML output as input.

## [FindBugs](http://findbugs.sourceforge.net/) 

The FindBugs importer only imports the 9 bugs that are in the Security category. All other bugs will be ignored. This importer is fairly simple and shouldn't run into any problems, but also hasn't been tested extensively.

This importer was built with scans from 1.3.9 but the format of 2.0 is the same.

The FindBugs importer accepts the FindBugs XML output as input.

## [HP Fortify](https://www.fortify.com/) 

The Fortify importer has a complicated system for parsing the web parameters out of FPR result files and probably still contains bugs for some cases. It also only has vulnerability types that we have seen before and vulnerabilities from the outdated list here:

https://www.fortify.com/vulncat/en/vulncat/index.html

There are probably vulnerability types that we have not seen. If this importer misses anything please let us know and we'll patch the importer until it performs correctly.

This importer works with scans from the Fortify 4.0 FPR format.

ThreadFix accepts the Fortify FPR format as input.

## [IBM Rational AppScan Source Edition](http://www-03.ibm.com/software/products/en/appscan-source) 

The IBM Rational AppScan Source Edition importer is an alpha-level importer. We are actively looking to work with more result files to improve our support for the format.

## [Microsoft CAT.NET](http://www.microsoft.com/download/en/details.aspx?id=19968)

The CAT.NET importer is constructed from one scan. There are only 8 types found by CAT.NET and we have support for all of them, but the parameter and path parsing could break on newly seen input.

The CAT.NET version works with scans from the 1.1.1.9 release of CAT.NET.

ThreadFix accepts the CAT.NET XML format as input.

## [Veracode](http://www.veracode.com/) 

For more information on support for importing data from Veracode, please see the [Remote Providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers#veracode) wiki page.


## Virtual Forge Code Profiler

Virtual Forge Code Profiler is a static analysis tool for testing the security of SAP ABAP code. For more information, see the [Code Profiler page](https://www.virtualforge.com/en/portfolio/codeprofiler.html)