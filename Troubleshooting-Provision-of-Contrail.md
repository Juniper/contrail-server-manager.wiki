Table of Contents 
Section 1: Setup of Server Manager
Section 2: Reimaging a Node
Section 3: Upgrading Server Manager 
Section 4: Monitoring and Inventory 


Section 1: Setup of Server Manager

1. Removing Existing Server Manager

Follow the directions in the Server Manager Purge script below:

    docker rmi -f `docker images -a | grep -v registry | grep -v REPOSITORY | awk '{print $3}'`
    docker stop registry
    docker rm registry
    docker images -a | awk '{print $3}' | xargs docker rmi -f
    service contrail-server-manager stop
    service supervisor-webui-sm stop
    sleep 4
    dpkg -l | grep contrail | awk -F ' ' '{print $2}' | xargs dpkg -P
    dpkg -l | grep puppet | awk -F ' ' '{print $2}' | xargs dpkg -P
    dpkg -l | grep cobbler | awk -F ' ' '{print $2}' | xargs dpkg -P
    dpkg -l | grep passenger | awk -F ' ' '{print $2}' | xargs dpkg -P
    dpkg -l | grep docker | awk -F ' ' '{print $2}' | xargs dpkg -P
    dpkg -l | grep ansible | awk -F ' ' '{print $2}' | xargs dpkg -P
    rm -rf /etc/contrail_smgr/contrail-centos-repo /etc/contrail_smgr/contrail-redhat-repo /var/www/html/thirdparty_packages /opt/contrail/ /var/log/contrail /etc/cobbler/pxe /srv/www/cobbler/ /var/lib/cobbler/ /usr/src/contrail/contrail-web-core/webroot/img /etc/puppet/ /var/lib/puppet /usr/share/puppet /etc/contrail_smgr /etc/contrail /var/www/html/contrail/ /etc/ansible
    rm -rf /var/lib/cobbler /var/lib/puppet /etc/puppet /etc/cobbler /etc/contrail* /opt/contrail/contrail_server_manager
    rm -rf /var/lib/docker /etc/docker /run/docker
    rm -rf /usr/local/bin/ansible*
    rm -rf /etc/apt/sources.list.d/*.list

2. Cleanup of Puppet Certificates

If Puppet Certs are already present before Server Manager has been installed, they need to be deleted using:

rm –rf /var/lib/puppet/ssl/certs (on server manager machine and all intended targets)

3. Installing Server Manager on Multi-Interface Node

Ensure that /etc/hosts file has an entry for <IP Address of SMgr> <hostname>

Issue ./setup.sh –host-ip=<IP Address of Server Manager> during install

4. Checking existing Passenger Version

On Ubuntu 14.04, the Passenger Version installed with server manager is expected to be 4.0.59. If this is not the case, the following steps need to be run:

· gem uninstall –force –a passenger

· gem uninstall –force –a rack

· rm /etc/apache2/sites-available/puppetmaster.conf /etc/apache2/sites-enabled/puppetmaster.conf

After this, setup.sh needs to be run again, with the same arguments given the previous time.

5. Apache version issue on Ubuntu 14.04.3 -> needs to be version 2.4.7 (use apt-get upgrade apache2)

6. Issue: AH00526: Syntax error on line 9 of /etc/apache2/sites-enabled/puppetmaster.conf: Invalid command 'PassengerHighPerformance', perhaps misspelled or defined by a module not included in the server configuration Action 'configtest' failed. During install, ./setup.sh fails due to this error during puppetmaster-passenger install. Please check if passenger.conf and passenger.load and present in /etc/apache2/mods-

available and /etc/apache2/mods-enabled. If yes, please issue a2enmod passenger.

7. Checking status of services related to Server Manager

8. Checking templates used by Server Manager

9. During install if install fails due to package issue please check that the correct sources.list is in /etc/apt/sources.list

10. If SM fails in image add during first image add, it is most likely cobbler issue. Please check the dhcp.template and named.template.

11. If during cobbler sync, the issue rndc connection failure: 127.0.0.1:#953 is seen, please check the named.template used in /etc/cobbler. It should be similar to the named.template.u in /etc/contrail_smgr. Please use this file if different.

12. The file /etc/bind/named.conf.options must also be checked. The same is in /etc/contrail_smgr/cobbler

Section 2: Reimaging a Node

1. LVM Related Issues

2. If user sees issue where reimage stops to ask for input on ubuntu mirror to use, it is mostly a kickstart/kickseed issue. Please use t

he kickstarts/kickseeds in the /etc/contrail_smgr/kickstarts folder while adding image parameters.

Section 3: Provisioning a Node

1. Mismatch of Puppet Certificates

· Puppetmaster certificate hostname mismatch.

Puppetmaster sends a server certificate,The target verifies this certificate for hostname to match with puppet. When the puppetmaster send a certificate with hostname that does not have alt_dns_name = puppet an error is thrown.By default puppet.conf ensures that the certificate generated has alt_dns_names = puppet. Delete and re-generation of certs should take care of generation of certificate with "alt_dns_name = puppet", After re-generating the certificates , apache server needs to be restarted.

· Cannot verify SSL certs(NTP out of sync)

·

2. Failure of Puppet Certificates Exchange

3. NTP Related Issues

4. Kernel Upgrade Failure

5. Provisioning using wrong package

Section 4: Upgrading Server Manager

Section 5: Monitoring and Inventory

1. I find that Monitoring and Inventory features are not showing any data. Why?

The Monitoring and Inventory features may not be showing any data due to one

of the following reasons:

a. Make sure the 'sm-config.ini' file has the sections 'SERVER-MANAGER', '

MONITORING and 'INVENTORY' filled with appropriate values as given

in the techwiki under section 'Server Manager Configuration/ Configuring

ServerManager'.

b. If things don’t' work after step 'a' make sure the device has IPMI support and

you are able to ssh into the device in question from the node running

ServerManager.

2. I find that only partial data is shown in the GUI for monitoring and Inventory. Why is it so?

a. The existing images in the ServerManager db still point to the old kickstarts

files. Please delete and the same image which should point to the new

session type : IPMIv2/RMCP+ (Not supported version)

b. The ssh keys may not be copied properly. Make sure you have ssh root access

to the servers having this issue.

c. Make sure the server that is having the issue is either Quanta or SuperMicro.

We haven't tested other vendors and so you have some issue with them.