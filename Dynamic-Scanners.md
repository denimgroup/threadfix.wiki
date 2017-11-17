[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

This page describes the currently supported dynamic scanners.

<wiki:toc max_depth="2" />

# Introduction 

A dynamic or black-box scanner does not have access to the source code of the target application. Instead, it finds vulnerabilities by interacting with the program as a user would and conducting various tests.

See also: [Static Scanners](https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers), [Component Lifecycle Management Tools](Component-Lifecycle-Management-Tools)

## Support Table 

| Scanner Name                    | Version | Under Development | Beta | Release | Vendor Certified |
|:--------------------------------|:-------:|:-----------------:|:----:|:-------:| :---------------:|
| [Acunetix](#acunetix-wvs)       | 9.5     |                   |      |    ✔    |                  |
| [Arachni](#arachni)             | 1.0.6   |                   |      |    ✔    |                  |
| [Burp Suite](#burp-suite)       | 1.6.12  |                   |      |    ✔    |                  |
| [Hailstorm](#cenzictrustwave-hailstorm)   | SaaS    |         |      |    ✔    |                  |
| Contrast                        | SaaS    |                   |      |    ✔    |                  |
| [HP WebInspect](#hp-webinspect) | 10.3    |                   |      |    ✔    |                  |
| [IBM AppScan](#ibm-rational-appscan) | 9.0.1.1 |              |      |    ✔    |                  |
| [IBM AppScan Enterprise](#ibm-rational-appscan-enterprise) | 8.7 | | |    ✔    |                  |
| [Netsparker](#mavituna-security-netsparker) | 3.5        |    |      |    ✔    |                  |
| NTO Spider                      | 6.2     |                   |      |    ✔    |                  |
| [OWASP ZAProxy](#owasp-zed-attack-proxy)  | 2.3.1        |    |      |    ✔    |                  |
| [Skipfish](#skipfish)           | 2.08    |                   |      |    ✔    |                  |
| [Nessus](#tenable-nessus)       | 6.2.1   |                   |      |    ✔    |                  |
| [Qualys WAS](#qualys-was)       | SaaS    |                   |      |    ✔    |                  |
| [Veracode](#veracode)           | SaaS    |                   |      |    ✔    |                  |
| [WhiteHat Sentinel](#whitehat-sentinel) | SaaS    |           |      |    ✔    |                  |
| [w3af](#w3af)                   | 1.6.0.5 |                   |      |    ✔    |                  |

# Scanners 

## [Acunetix WVS](http://www.acunetix.com/vulnerability-scanner/) 

The Acunetix WVS importer has been improved by working with Acunetix to assemble a good list of vulnerability types and ironing out issues with the XML parsing. It is fairly good but may still contain bugs.

The Acunetix importer accepts the XML output of Acunetix WVS, which is available from the command line only with the /exportxml command.

## [Arachni](https://github.com/Zapotek/arachni)

The Arachni importer is fairly well supported. By parsing the source code 38 vulnerability types were found, most of them with mappings. There could be more somewhere in the project that we haven't seen.

The Arachni importer accepts the XML output. It works with the .4 release of Arachni.

## [Burp Suite](http://portswigger.net/burp/) 

The Burp importer current supports all of the vulnerability types that Burp can output thanks to help from PortSwigger. It was built with scans from the 1.4 release of Burp.

The Burp importer accepts the XML output as input. After you are done scanning, navigate to scanner -> results, then highlight the results in the left panel that you want to include, then right click and select “report selected issues.” In that menu pick XML and keep the default options.

## [Cenzic/Trustwave Hailstorm](https://www.trustwave.com/Products/Application-Security/App-Scanner-Family/)
For more information on support for importing data from Hailstorm, please see the Cenzic/Trustwave Hailstorm section on the [Remote Providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers#cenzictrustwave-hailstorm) wiki page.

## [HP WebInspect](https://download.hpsmartupdate.com/webinspect/) 

We have made a list of 4291 WebInspect vulnerabilities, most of them with mappings. This set has been sufficient for all of the test scans that we have, but newer vulnerabilities introduced by WebInspect updates may not be included.

This importer was built using results from the 9.10 version of WebInspect.

The WebInspect importer accepts the XML output as input. Click Export -> Details -> Full to get the right format.

## [IBM Rational AppScan](http://www-01.ibm.com/software/info/esd/esdsearch/index2.jsp)

We have made a list of 2002 AppScan vulnerabilities. It should be a complete set but may not include any vulnerabilities from AppScan updates. It was sufficient for the scan files that we have but may need to be expanded.

The AppScan importer works with results from the 8.0-8.7 versions of AppScan.

The AppScan importer accepts the XML output as input. Click File -> Export -> Scan Results as XML.

## [IBM Rational AppScan Enterprise](http://www-01.ibm.com/software/awdtools/appscan/enterprise/)

IBM Rational AppScan Enterprise was released with Release Candidate 2 and contains a full list of vulnerabilities. 

To import into ThreadFix, be sure to export in the Application Security Issues format.

*Note: This scanner does not support date importing (the information is not present in the XML) so be careful not to upload scans out of order.*

## [Mavituna Security Netsparker](http://www.mavitunasecurity.com/)

We have a fairly complete list of Netsparker vulnerability types. We currently have 160 types, but there may be more that we couldn't find, especially from older Netsparker installations.

The Netsparker importer accepts the XML output as input.

## [OWASP Zed Attack Proxy](http://code.google.com/p/zaproxy/) 

We have tried to build a complete list of vulnerabilities from the XML files in the ZAP project. This list was good for our sample files but may not be sufficient for all ZAP files. There are currently 102 ZAP channel vulnerabilities. The 1.3.2 version of the ZAP importer was used during development.

The ZAP importer accepts the XML output as input. To export XML from ZAP, click Generate XML Report in the Reports menu.

## [Skipfish](http://code.google.com/p/skipfish/)

The 67 Skipfish channel vulnerabilities were reverse engineered from the list of types and corresponding names that Skipfish gives in the index file of its output. It should include all possible Skipfish output but there's a chance that the parameter will be incorrectly parsed out of the HTTP request or that mappings to generic vulnerabilities could be incorrect.

The Skipfish importer accepts a zipped version of the Skipfish output (version 2.08) folder as input. For an example of how the folders should be arranged take a look at the sample Skipfish output in the release package.

## [Tenable Nessus](http://www.tenable.com/products/nessus) 

For the Nessus channel vulnerabilities, only about 45 of the plugins that Nessus uses are recognized. Nessus finds a lot of product-specific flaws that don't make sense in the ThreadFix context, so the importer focuses on generic web application flaws. Many bugs will not show up. We didn't take an exhaustive look at all the possible Nessus plugins and their output so there could be some relevant plugins that are being ignored. 

Nessus gives its information about path and parameter in a variety of formats inside text fields instead of a more easily parsed attribute in a tag, so there could be formats that we haven't seen that will not parse correctly. The only way to get over this problem is to hit the importer with a lot of scans and make sure it can handle all of them or ask Tenable for a list of formats.

The Nessus importer was built with the 4.4 version of the importer.

The Nessus importer accepts the .nessus format, which is really XML under the hood.

## [Qualys WAS](http://www.qualys.com/products/qg_suite/was/)

For more information on support for importing data from Qualys WAS, please see the QualysGuard WAS section on the [Remote Providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers#qualysguard-was) wiki page.

## [Veracode](http://www.veracode.com/) 

For more information on support for importing data from Veracode, please see the Veracode section on the [Remote Providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers#veracode) wiki page.

## [WhiteHat Sentinel](https://www.whitehatsec.com/sentinel_services/sentinel_services.html)

For more information on support for importing data from WhiteHat, please see the WhiteHat Sentinel section on the [Remote Providers](https://github.com/denimgroup/threadfix/wiki/Remote-Providers#whitehat-sentinel) wiki page.

## [w3af](http://w3af.sourceforge.net/)

In beta version 2, we scanned through all the w3af plugin files to try to find all of the vulnerability text. We got a lot of them, but not all of the text is stored as static strings, so this list might need to be improved. We currently have 41 w3af vulnerability types.

To get ThreadFix-compatible XML from w3af, specify XML as an output option in the configuration file. More information can be found on the site.