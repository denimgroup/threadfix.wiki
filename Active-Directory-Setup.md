[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

### Setup  

_Note: Active Directory (AD) authentication support is an Enterprise feature. For more information visit the [ThreadFix](http://www.threadfix.org/) website._   

Setting up ThreadFix to authenticate with AD can be done through the System Settings page. Once navigated to the System Settings page expand the “LDAP Settings” section. In order for an AD user to successfully authenticate the four fields, shown below, need to be filled with valid credentials.  

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/ldap_settings.png)

1. Search Base  
This the domain you are searching. For example if the domain was `www.google.com` the search base would be DC=www, DC=google, DC=com. Searching an entire tree might not be necessary and might also cause timeout issues. If you only need to search a particular organizational unit (OU) simply preface the search base with the OU.  For example, if you the only unit that requires access to ThreadFix is named ‘tfusers', then preface the search base with OU=tfusers. The new search base would then be OU=tfusers, DC=www, DC=google, DC=com.  

2. sAMAccountName  
This account should have the privilege of Domain Administrator.  

3. Password  
Simply the password credential associated with the account named above.  

4. URL  
The URL for the AD server.  If you are connecting using LDAPS make sure the URL has the appropriate port: `ldaps://my-ldap-server:636/` and ensure that any certificates are valid and in their appropriate locations. 