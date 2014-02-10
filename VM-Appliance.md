ThreadFix 1.2 is available as a pre-installed virtual machine (VM) image that can be used as an appliance to avoid hassles associated with deploying and configuring the various components of the system.

# Introduction 

To download the latest official version (1.2) of the ThreadFix VM appliance, click [here] (https://www.hightail.com/download/OGhmYURDOC9veE1UWThUQw).

For instructions on upgrading an existing VM to the latest production build 1.2, see [this page] (http://code.google.com/p/threadfix/wiki/DatabaseUpgradeInstructions this page).

The VM should now work with VMware Player, Fusion, and ESXi.

# Details 

More detailed installation instructions will be forthcoming. For the moment, know this:
  * The VM appliance is a VMWare image
  * You might get a couple of errors about missing disks - those are artifacts of the Vagrant script we use to build this and will be addressed shortly. This message houldn't impact the actual running system.
  * The default user and password are "tfuser" and "tfpassword" Obviously you should change these if this is going to be network-attached and you plan to store any sensitive info in there. We'll be releasing a more thorough "Getting Started" guide for the VM here shortly.
  * ThreadFix will be available on port 80 after following this guide, not port 8080 like the release package.

##  Importing to VMware Player and VMware Fusion 
  * Unzip and import the VMX file into your VMware host.
  * Change the network setting to "Bridged (Autodetect)" if on VMware Fusion

## Importing to ESXi 
  * Unzip the above download
  * Open the datastore (on Host, select the Summary tab, then right click on the desired datastore and click Browse Datastore)
  * Make a new folder and import the ThreadFix VMDK file
  * Exit the datastore menu
  * Click "New Virtual Machine"
  * Choose Custom configuration, then click Next
  * Pick a name for the VM, then click Next
  * On the datastore page, pick the datastore with the VMDK file in it, then click Next
  * On the VM Version page, pick version 7, then click next
  * On the Guest Operating System page, choose Ubuntu 32 bit Linux, then click Next
  * On the CPU page, pick one processor, then click Next
  * On the Memory page, select at least 2 gigs of memory, or 4 if available, then click Next
  * On the Network page, use the default and click Next
  * on the SCSI Controller page, use the default and click Next
  * On the Select a Disk page, select Use An Existing Disk and click Next
  * On the Select Existing Disk page, pick the VMDK file from step 3
  * On the Advanced page, use the defaults and click Next
  * Click Finish

## After Importing   
  * Log in with the default credentials "tfuser" and "tfpassword"
  * Run "bash configure.sh" to finish the VM configuration.
  * Check your IP with ifconfig to find out the IP that the VM is using.
  * If you are unable to reach ThreadFix in a web browser you may need to change the IP of the VM, which can be done with the ifconfig command: sudo ifconfig eth0 {desired IP} netmask {desired netmask}.

## Debugging Issues 
  * ThreadFix application and Tomcat logs can be found in /var/log/tomcat7/ These can be used for application debugging and to provide context when submitting bug reports

----
## If you're interested in another topic, here are some links:   

Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)

Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)

Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)

ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   

Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)

Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)