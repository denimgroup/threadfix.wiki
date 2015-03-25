This page describes the currently supported static scanners.

<wiki:toc max_depth="2" />

# Introduction 

Static or white-box scanners analyze the code of an application and attempt to diagnose vulnerabilities that way.

For information on importing data from SaaS providers such as Veracode please see the following page:

 * [Remote Providers] (Remote-Providers)

See also : [Dynamic Scanners] (Dynamic-Scanners)

## Support Table 

| Scanner Name                | Version | Under Development | Beta | Release | Vendor Certified |
|:--------------------------- |:-------:|:-----------------:|:----:|:-------:| :---------------:|
| [Brakeman](#brakeman)                    | 1.9.3   |                   |   ✔  |         |                  |
| Checkmarx                   | 7.8     |                   |      |    ✔    |                  |
| Clang                       |         |                   |      |         |                  |
| Cppcheck                    |         |                   |      |         |                  |
| Dependency Check            |         |                   |      |         |                  |
| [FindBugs](#findbugs)       | 1.3.9   |                   |      |    ✔    |                  |
| [HP Fortify](#hp-fortify)                  | 3.5     |                   |      |    ✔    |                  |
| [IBM Security AppScan Source](#ibm-rational-appscan-source-edition) | 8.6     |                   |      |    ✔    |                  |
| [Microsoft CAT.NET](#microsoft-catnet)           | 1.1.1.9 |                   |      |    ✔    |                  |
| [PMD]                         |         |                   |      |         |                  |
| [Veracode](#veracode)                    | SaaS    |                   |      |    ✔    |                  |
| [WhiteHat](#whitehat)                    | SaaS    |                   |      |    ✔    |                  |

# Scanners 

##  Brakeman 

Brakeman is a static analysis tool for Ruby on Rails projects. The ThreadFix importer was built around one scan, but recognizes all of the vulns that the files in the /lib/brakeman/checks folder can generate. The tested version was 1.6.0.

The ThreadFix Brakeman importer accepts the JSON output of Brakeman as its input.

https://github.com/presidentbeef/brakeman

## FindBugs 

The FindBugs importer only imports the 9 bugs that are in the Security category. All other bugs will be ignored. This importer is fairly simple and shouldn't run into any problems, but also hasn't been tested extensively.

This importer was built with scans from 1.3.9 but the format of 2.0 is the same.

The FindBugs importer accepts the FindBugs XML output as input.

http://findbugs.sourceforge.net/

## HP Fortify 

The Fortify importer has a complicated system for parsing the web parameters out of FPR result files and probably still contains bugs for some cases. It also only has vulnerability types that we have seen before and vulnerabilities from the outdated list here:

https://www.fortify.com/vulncat/en/vulncat/index.html

There are probably vulnerability types that we have not seen. If this importer misses anything please let us know and we'll patch the importer until it performs correctly.

This importer works with scans from the Fortify 3.5 FPR format.

ThreadFix accepts the Fortify FPR format as input.

https://www.fortify.com/

## IBM Rational AppScan Source Edition 

The IBM Rational AppScan Source Edition importer is an alpha-level importer. We are actively looking to work with more result files to improve our support for the format.

## Microsoft CAT.NET 

The CAT.NET importer is constructed from one scan. There are only 8 types found by CAT.NET and we have support for all of them, but the parameter and path parsing could break on newly seen input.

The CAT.NET version works with scans from the 1.1.1.9 release of CAT.NET.

ThreadFix accepts the CAT.NET XML format as input.

http://www.microsoft.com/download/en/details.aspx?id=19968

## Veracode 

For more information on support for importing data from Veracode, please see the [Remote Providers Veracode](https://github.com/denimgroup/threadfix/wiki/Remote-Providers#veracode) wiki page.