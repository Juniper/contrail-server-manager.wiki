# Part 1: Installing Server Manager

First install the Server Manager installer wrapper package which is of the form contrail-server-manager-installer_[version~sku].deb

**dpkg -i contrail-server-manager-installer_[version~sku].deb**

Now go to the install directory that has been created and modify the install script to change the docker port before initiating install

For further details about installing Server Manager please refer to the Server Manager Install documentation here:
http://www.juniper.net/techpubs/en_US/contrail3.0/topics/task/installation/install-server-manager-vnc.html#jd0e93
# Part 2: Configuring Openstack and Container Clusters
# Part 3: Provisioning Configured Clusters