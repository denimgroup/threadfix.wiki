[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

If you decide to use a MySQL database for ThreadFix, there are numerous configuration options. We will show two common options below.
# Configurations 
Supported DBS:  
* [MySQL Configuration Guide](https://github.com/denimgroup/threadfix/wiki/Using-MySQL)  
  
Supported Operating Systems for Application Servers:  
* [Windows R2 Installation Guide](https://github.com/denimgroup/threadfix/wiki/Windows-R2-Installation-Guide)  
* [Ubuntu & Debian Installation Guide](https://github.com/denimgroup/threadfix/wiki/Ubuntu-and-Debian-Installation-Guide)
 
## Everything On One Server  
If resources are limited, MySQL can be deployed on the same server as the application.  

![dbs_app_together](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dbs_application_configuration/dbs_app_together.png)

## Separate Application & Database Servers (Recommended)  
If you are able, we recommend that the Application and the Database be deployed on separate machines. Besides the added security, performance is improved as well.  

![dbs_app_separte](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/dbs_application_configuration/dbs_app_seperate.png)  
_Note: Ensure that the ThreadFix user connecting to the Database in this configuration has the correct remote privileges. More information [here](https://dev.mysql.com/doc/refman/5.1/en/connection-access.html)._