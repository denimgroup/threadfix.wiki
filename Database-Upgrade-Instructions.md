This page describes instructions to upgrade existing installations to the latest version.

# Introduction 

This page currently describes how to transition a ThreadFix installation from 1.0.1 or a release candidate version to 1.2. It will be expanded as more releases are made.

*Please file an issue if anything goes wrong and we'll work with you to address the problem.*

# Details 

## Upgrading to ThreadFix? 1.2 

### Zip Package Upgrade 

* Download and unzip ThreadFix 1.2 package
* Restart your previous tomcat to flush database changes
* Shut down the old tomcat server. 
* Copy database/threadfix.script from the old install to the new one. Keep the old folder around in case anything goes wrong, but you probably won't ever need it again.
* Run update.sh or update.bat, depending on the platform. *NOTE: Please don't start the Tomcat server before running update.sh or update.bat, as it will mess up the database and you'll have to start from Step 4.*
* Start the new server. All of your data should be there. If you are able to log in then the upgrade was successful.

*Please file an issue if anything goes wrong and we'll work with you to address the problem.*

###  VM Upgrade 

* wget the upgrade package ( `wget http://threadfix.googlecode.com/files/ThreadFix_1_2_vm_upgrade.zip` )
* Unzip && cd into the folder
* Edit fabfile.py. Line 7 should reflect the file system location of the fabfile.py file, and lines 10 and 11 should contain your mysql credentials.
* Run 'fab deploy_new_war'
* If anything goes wrong, let us know. There is a mysqldump backup of your database in that folder with a .sql extension that you can use to restore the database if necessary with mysql -u {username} -p{password} threadfix < {file_name_with_timestamp.sql}. Note that it is cleaner to drop and recreate the database if you want to restore the backup. To recreate the database, start the mysql shell and run 'drop database threadfix; create database threadfix;'. You will also need to reset the symlink in /var/lib/tomcat7/webapps to point to the 1.0.1 WAR. To do this, cd to ~/artifacts, find the oldest folder (it should be /home/vagrant/artifacts/201301241907 on the VM), and execute `sudo ln -fs "$(pwd)/threadfix" /var/lib/tomcat7/webapps`.

-----
##If you're interested in another topic, here are some links:   

 * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
 * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
 * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
 * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
 * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
 * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)