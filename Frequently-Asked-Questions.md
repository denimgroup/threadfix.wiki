[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

Here are some frequently asked questions about ThreadFix

 * [What is ThreadFix?](#what-is-threadfix)
 * [How does vulnerability merging work?](#how-does-vulnerability-merging-work)
 * [What tools does ThreadFix integrate with?](#what-tools-does-threadfix-integrate-with)
 * [How is ThreadFix deployed?](#how-is-threadfix-deployed)
 * [Which databases does ThreadFix work with?](#which-databases-does-threadfix-work-with)
 * [What are the System Requirements?](#what-are-the-system-requirements)
 * [Is ThreadFix available for purchase?](#is-threadfix-available-for-purchase)
 * [How do I schedule a demo?](#how-do-i-schedule-a-demo)
 * [Where do I download the software?](#where-do-i-download-the-software)
 * [Is there an Open Source version of ThreadFix?](#is-there-an-open-source-version-of-threadfix)
 * [What exactly is Hybrid Analysis Mapping (HAM)?](#what-exactly-is-hybrid-analysis-mapping-ham)
 * [Can I customize ThreadFix?](#can-i-customize-threadfix)
 * [What kinds of resources do you offer to help my organization get started using ThreadFix?](#what-kinds-of-resources-do-you-offer-to-help-my-organization-get-started-using-threadfix)
 * [Can ThreadFix authenticate via LDAP or Active Directory?](#can-threadfix-authenticate-via-ldap-or-active-directory)
 * [How can I stay informed on latest ThreadFix news/development?](#how-can-i-stay-informed-on-latest-threadfix-newsdevelopment)
 * [Where do I ask questions?](#where-do-i-ask-questions)
 * [Where do I file bugs?](#where-do-i-file-bugs)
 * [What if I find a security issue?](#what-if-i-find-a-security-issue)
 * [How can I become a ThreadFix Community contributor?](#how-can-i-become-a-threadfix-community-contributor)
 * [Can ThreadFix really map dynamic scan results to code locations in IDEs?](#can-threadfix-really-map-dynamic-scan-results-to-code-locations-in-ides)
 * [Can ThreadFix pre-seed Dynamic Scanners?](#can-threadfix-pre-seed-dynamic-scanners)

#### What is ThreadFix?
ThreadFix is an application vulnerability management platform that provides a window into the state of your application security program and helps bridge the communications gap between security and software development teams.

#### How does vulnerability merging work?
Vulnerability data is normalized to an internal data format to identify duplicated static and duplicated dynamic scan results. For certain platforms we can also consolidate static and dynamic mapping results based on our Hybrid Analysis Mapping (HAM) technology. Our format uses the MITRE Common Weakness Enumeration (CWE) as its vulnerability type taxonomy, and also incorporates elements of vulnerability attack surface location and/or path through the source code.

#### What tools does ThreadFix integrate with?
ThreadFix currently support over 20 popular commercial and open source static and dynamic scanning technologies as well as major application security SaaS providers. The good news is we’re building out new tool integrations all the time. If there’s a specific scanning tool, defect tracker or WAF that you’re looking to integrate with, please let us know.

#### How is ThreadFix deployed?
ThreadFix is currently deployed as an on premise web application. ThreadFix Community Edition is available via a self-contained .ZIP download containing a Tomcat web & servlet engine along with an HSQL database. Most production installations of ThreadFix use a MySQL database for scalability and instructions are provided to [upgrade the database from HSQL to MySQL](https://github.com/denimgroup/threadfix/wiki/Data-Migration-Tool). Because ThreadFix uses Hibernate for data access, other database engines can also be supported. Please contact us if you are interested in running ThreadFix with another database back-end.

#### Which databases does ThreadFix work with?
ThreadFix Community Edition comes packaged with an HSQL database. Most production installations of ThreadFix use MySQL database for scalability. Documentation is available for [migrating the ThreadFix database to use MySQL](https://github.com/denimgroup/threadfix/wiki/Data-Migration-Tool). Because ThreadFix uses Hibernate for data access, other database engines can also be supported. Please contact us if you are interested in running ThreadFix with another database back-end.

#### What are the System Requirements?
ThreadFix currently runs on most modern Windows, Mac, and Linux platforms. ThreadFix is a [Java EE](http://en.wikipedia.org/wiki/Java_Platform,_Enterprise_Edition) based application using the Java Spring framework and Hibernate. ThreadFix requires Java 8, and is most thoroughly tested with the Tomcat 7 servlet engine.  

##### Recommended Minimum Application Server Specifications:  
* Windows Server 2012 R2 or Ubuntu 12+ (most supported Linux Distribution)
* 80GB disk space  
* 16GB RAM 

##### Recommended Minimum Database Server Specifications:
* Windows Server 2012 R2 or Ubuntu 12+ (most supported Linux Distribution)
* 250GB disk space  
* 8GB RAM 

_Note these specifications are for Enterprise level deployments_

#### Is ThreadFix available for purchase?
The Community Edition is freely available under the Mozilla Public License (MPL) 2.0. ThreadFix Enterprise is a commercial product with expanded features intended for multi-user deployments. Visit our [website](http://www.threadfix.it/features/) to view features.

#### How do I schedule a demo?
Contact Denim Group to schedule a demo [here](http://www.threadfix.org/product-tour/schedule-a-demo/).

#### Where do I download the software?
Most users start out with the ThreadFix Community Edition. A ZIP download is available on our [download page](http://www.threadfix.org/download/). For development purposes, or if you’d like to track the progress of development, visit our [ThreadFix Community GitHub project page](https://github.com/denimgroup/threadfix/).

#### Is there an Open Source version of ThreadFix?
Yes, our ThreadFix Community Edition is open source and is available under a Mozilla Public License (MPL) 2.0. You can track development progress on the [ThreadFix Community GitHub project page](https://github.com/denimgroup/threadfix/). If you are interested in contributing to the ThreadFix open source project, please send a project contributor request to [support@threadfix.org](mailto:support@threadfix.org). We will email you a software contributor agreement. Please review, sign, and email back to [support@threadfix.org](mailto:support@threadfix.org).

#### What exactly is Hybrid Analysis Mapping (HAM)?
Hybrid Analysis Mapping (HAM) enables ThreadFix to merge vulnerabilities from static application scans with vulnerabilities from dynamic application scans. Currently ThreadFix supports Hybrid Analysis Mapping for Java applications using JSPs as well as Java applications using the Spring frameworks. Support for additional frameworks are planned for later this year. HAM technology in ThreadFix resulted from a project funded by the U.S. Department of Homeland Security’s (DHS) Small Business Innovation Research (SBIR) program.

#### Can I customize ThreadFix?
Yes. ThreadFix Community source code is available via the [ThreadFix Community GitHub project page](https://github.com/denimgroup/threadfix/) under a Mozilla Public License (MPL) 2.0. You are welcome to begin with our code and build out your own implementation; please visit our online documentation to view our [getting started guide](https://github.com/denimgroup/threadfix/wiki/Getting-Started), and [environment setup instructions](https://github.com/denimgroup/threadfix/wiki/Development-Environment-Setup). In addition, we offer professional services to help organizations customize ThreadFix to your organization's unique requirements using the ThreadFix Community Edition code base.

#### What kinds of resources do you offer to help my organization get started using ThreadFix?
Please visit our online documentation to view our [getting started guide](https://github.com/denimgroup/threadfix/wiki/Getting-Started), and [environment setup instructions](https://github.com/denimgroup/threadfix/wiki/Development-Environment-Setup). We also offer a ThreadFix Kickstart program where we can send our consultants onsite to expedite the setup and configuration of ThreadFix within your organization. At the end of the engagement, you will be left with a fully functional production-ready deployment of ThreadFix. Please [contact us](http://www.threadfix.org/contact-us) for additional details or to obtain a quote.

#### Can ThreadFix authenticate via LDAP or Active Directory?
Yes, ThreadFix Enterprise allows for role-based user management and offers authentication via LDAP or Active Directory.

#### How can I stay informed on latest ThreadFix news/development?
There a few different ways to stay informed: 
 1. Follow the [ThreadFix blog](http://www.threadfix.org/news/threadfix-blog-feed)
 2. Sign up here for the (ThreadFix Newsletter)[http://www.threadfix.org/news/newsletters]
 3. Become a member of the [ThreadFix Google Group](https://groups.google.com/d/forum/threadfix). We'll send you updates to let you know about product updates (new releases/bug fixes and enhancements), product roadmap details, including planned features and integrations with new tools and technologies.

#### Where do I ask questions?
Please join the [ThreadFix Google Group](https://groups.google.com/d/forum/threadfix) and post questions to that list. If you have questions that are sensitive in nature, please email Dan Cornell at [dan@denimgroup.com](mailto:dan@denimgroup.com) and those items will be addressed offline.

#### Where do I file bugs?
Please file them in the [GitHub issue tracker](https://github.com/denimgroup/threadfix/issues). If there are sensitivity concerns, please email [Dan Cornell](mailto:dan@denimgroup.com) directly and those items will can be addressed offline.

#### What if I find a security issue?
Obviously, with ThreadFix, we take security very seriously. Any security issues should be reported directly to [Dan Cornell](dan@denimgroup.com) and those items will be handled promptly.

#### How can I become a ThreadFix Community contributor?
First of all – you’re our new favorite person. Second, if you are interested in contributing to the ThreadFix open source project, please review and complete our software contributor agreement and send a copy to [support@threadfix.org](mailto:support@threadfix.org). Our document is similar to contributing to MySQL or OpenStack. We’d love for you to join our growing [ThreadFix Development Community](https://github.com/denimgroup/threadfix/wiki/ThreadFix-Development-Community).

#### Can ThreadFix really map dynamic scan results to code locations in IDEs?
You bet. Most commercial static analysis tools make Integrated Development Environment (IDE) plugins available to their users that can highlight the code location of vulnerabilities found by the scanner. This is easy because static analysis tools have ready access to source code (including filenames and line numbers). However, with the application models created by our Hybrid Analysis Mapping (HAM) engine, we can now take the application attack surface locations provided by dynamic scanners and map those back to code locations. What that means is that we can link any vulnerability (static or dynamic) stored in ThreadFix to its code location in an IDE. ThreadFix currently integrates with [IntelliJ IDEA](https://github.com/denimgroup/threadfix/wiki/IntelliJ-IDEA-Plugin) and [Eclipse](https://github.com/denimgroup/threadfix/wiki/Eclipse-IDE-Plugin) IDEs.

#### Can ThreadFix pre-seed Dynamic Scanners?
Another interesting benefit of our Hybrid Analysis Mapping technology is that ThreadFix can perform lightweight static analysis of an application and use that to calculate the application’s entire attack surface. This can help scanners identify more vulnerabilities by providing better coverage than a standard web application crawl. For example, this attack surface calculation can identify hidden landing pages and unused debug parameters that would be invisible to a scanner when operating without this pre-seeded attack surface information. Currently, ThreadFix plugins are available for [OWASP ZAP](https://github.com/denimgroup/threadfix/wiki/Zap-Plugin) and [BurpSuite](https://github.com/denimgroup/threadfix/wiki/Burp-Plugin).