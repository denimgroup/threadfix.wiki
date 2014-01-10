This page description ThreadFix support of WAFs

#  Introduction 

ThreadFix currently has support for five types of WAFs. All have had their generated rules tested in our lab environment, but there may be errors that we aren't seeing. Please let us know if there are any problems.

To test the rule generation, we created a small network with an Ubuntu box running Snort and mod_security sitting between a computer with the scanners w3af and skipfish and ThreadFix installed and a computer with the PHP Demo Site running. The Demo Site is in the source tree. The other WAFs were configured in a similar manner, using either reverse proxies or bridges.

Once we had the environment running, the testing loop was as follows:

  # Scan the site with w3af and skipfish
  # Upload the results to Threadfix and generate WAF rules
  # Put those WAF rules into the WAF and restart it
  # Scan the site again with the same scanners
  # Upload the second round  of scans to ThreadFix and (hopefully) close out the vulnerabilities that had WAF rules generated.

Links:

[GettingStarted#Configuring_an_Application WAF Configuration]

[GettingStarted#Generating_WAF_Rules Generate WAF Rules]

[GettingStarted#Uploading_WAF_Log Upload WAF Log]

##  Support Table 

| Scanner Name  | Version       | Under Development | Beta | Release | Vendor Certified |
| ------------- |:-------------:| -----------------:| ----:| -------:| ----------------:|
| Acunetix      |               |                   |      |    ✔    |                  |
|| Scanner Name || Version || Beta || Release || Vendor Certified ||
|| DenyAll rWeb || || || ✔ || ||
|| F5 BIG-IP ASM || || || ✔ || ||
|| Imperva SecureSphere || || || ✔ || ✔ || 
|| mod_security || 2.6.1 || || ✔ || ||
|| Snort || || || ✔ || ||

# DenyAll rWeb 

DenyAll rWeb was configured as a reverse proxy for the test environment. The ThreadFix rWeb rule generator has been put through an automated test environment similar to the ones used for mod_security and Snort.

To use the rules, access the rWeb CLI, find the ID of the filter you want to add custom rules to using `security_blacklist show`, and replace all of the `{id}` portions of the ThreadFix rules with that ID. Then you can issue them as commands into the same CLI interface.

Any rules should be checked before they are put into production!

http://www.denyall.com/decision-maker/products/rweb_en

# F5 BIG-IP ASM 

The F5 BIG-IP ASM is a complex technology that "delivers comprehensive, flexible protection from attacks for web applications deployed in physical, virtual, or private cloud environments." It accepts rule uploads in the form of a security policy for its ASM module.

The BIG-IP policy generator now generates entire security policies. The policy generation is based on the process that BIG-IP uses to construct policies from AppScan scans.

The policy is generated in ThreadFix using the same procedure that the other WAFs use to generate rules, but the policy is only useful as a whole file. To upload the policy, select Application Security / Security Policies / Import... and select the ThreadFix result file.

http://www.f5.com/products/big-ip/application-security-manager.html

#  Imperva SecureSphere 

The Imperva SecureSphere platform includes a WAF. ThreadFix currently generates a policy file that imports correctly and creates SecureSphere vulnerabilities. These vulnerabilities can then be mitigated into SecureSphere rules. For more about this integration, visit [http://code.google.com/p/threadfix/wiki/ImpervaSupport this page].

http://www.imperva.com/products/ssp_securesphere-platform-overview.html

#  mod_security 

mod_security was run in reverse proxy mode for the test environment. The mod_security Core Rule Set is already effective for a lot of cases, but Threadfix works differently and in a more targeted way. It is important to make an informed decision about which rules to run.

More discussion about the CRS and ThreadFix rules can be found in this presentation:

http://blog.denimgroup.com/denim_group/2011/09/the-self-healing-cloud-slides-online.html

Here's the mod_security website:

http://www.modsecurity.org/

# Snort 

Snort is a stand-alone IDS/IPS. With application-level rules from ThreadFix, Snort can be used to perform a lot of the same functions that mod_security can.

http://www.snort.org/

----
## If you're interested in another topic, here are some links:   

Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)

Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)

ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   

Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)

Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)