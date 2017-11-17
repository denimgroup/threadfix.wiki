[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

## Introduction 
Below is a basic introductory walkthrough of the CLI Importers artifact. More detailed walkthroughs will be added as development continues.

The ThreadFix CLI Importers artifact parses a scan file using the ThreadFix parsers and prints the results.

## Usage

`java -jar threadfix-cli-importers-2.2-SNAPSHOT.jar <scanFile>`

scanFile: path to scan file

```
$ java -jar threadfix-cli-importers-2.2-SNAPSHOT.jar w3af/w3af-demo-site.xml 
.... startup logging omitted ....
189673510aa4e0033a1a1190743c598c,LDAP injection vulnerability,LDAP injection vulnerability,Improper Neutralization of Special Elements used in an LDAP Query ('LDAP Injection'),90,High,null,/demo/LDAPInjection2.php,username,null,
2755f80a305e6897b708660c45f7017d,XPATH injection vulnerability,XPATH injection vulnerability,Improper Neutralization of Data within XPath Expressions ('XPath Injection'),643,Medium,null,/demo/XPathInjection2.php,password,null,
615894e518a1514843288fb23973af2e,Format string vulnerability,Format string vulnerability,Uncontrolled Format String,134,Medium,null,/demo/FormatString2.php,name,null,
6b689bcc7e473e60f859d3ebfca19bf0,Permanent cross site scripting vulnerability,Permanent cross site scripting vulnerability,Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting'),79,High,null,/demo/XSS-cookie.php,cookie,null,
6e7150c33a7450e2db647f59db3b24a1,Potentially interesting file,Potentially interesting file,Direct Request ('Forced Browsing'),425,Info,null,/demo/PredictableResource.php.bak,,null,
70729a13c08ec2be98fedf7903f63ae2,Cross site scripting vulnerability,Cross site scripting vulnerability,Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting'),79,Medium,null,/demo/EvalInjection2.php,command,null,
766f606f9e293342f98fe53e704d2875,XPATH injection vulnerability,XPATH injection vulnerability,Improper Neutralization of Data within XPath Expressions ('XPath Injection'),643,Medium,null,/demo/XPathInjection2.php,username,null,
7773a04b7d8ef4127831d67103684e89,Potentially interesting file,Potentially interesting file,Direct Request ('Forced Browsing'),425,Info,null,/demo.zip,,null,
7defd04bac3089120e2187d1c28fccb3,OS commanding vulnerability,OS commanding vulnerability,Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection'),78,High,null,/demo/OSCommandInjection2.php,fileName,null,
8cada145eb977785d17b985571e26783,Blind SQL injection vulnerability,Blind SQL injection vulnerability,Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection'),89,High,null,/demo/SQLI2.php,username,null,
b0f20dd0cf08dbea8da5744fcbdd1ebf,SQL injection vulnerability,SQL injection vulnerability,Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection'),89,High,null,/demo/SQLI2.php,username,null,
b7332f6bfad9240f7bc712b3b3579a9f,Unhandled error in web application,Unhandled error in web application,Information Exposure Through an Error Message,209,Medium,null,/demo/,,null,
c91ace44a5d00ce5c6b7de3419a69934,Cross site scripting vulnerability,Cross site scripting vulnerability,Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting'),79,Medium,null,/demo/XSS-cookie.php,cookie,null,
d70b1edbc4b34ad47aa02374fcdbb41c,Cross site scripting vulnerability,Cross site scripting vulnerability,Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting'),79,Medium,null,/demo/XSS-reflected2.php,username,null,
f79fc85f14b5738d714fe862345285c,eval() input injection vulnerability,eval() input injection vulnerability,Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection'),95,High,null,/demo/EvalInjection2.php,command,null,
```