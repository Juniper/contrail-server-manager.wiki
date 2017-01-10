# Part 1: Installing Server Manager

First install the Server Manager installer wrapper package which is of the form contrail-server-manager-installer_[version~sku].deb

**`dpkg -i contrail-server-manager-installer_[version~sku].deb`**

Now go to the install directory that has been created and modify the install script to **change the docker port from 5100 to 5000** before initiating install command

**`cd /opt/contrail/contrail_server_manager/; ./setup.sh --all --hostip=[IP Address of SM]`**

This will install server manager and all its dependent packages including docker-engine and cobbler.
After the install completes, modify the dhcp template located at /etc/cobbler/dhcp.template to have the details of the subnet you are trying to reimage/provision including DNS details. Please note: the container hosts are expected to have internet connectivity to launch the containers as of now.



For further details about installing Server Manager please refer to the Server Manager Install documentation here:
http://www.juniper.net/techpubs/en_US/contrail3.0/topics/task/installation/install-server-manager-vnc.html#jd0e93
# Part 2: Configuring Openstack and Container Clusters
# Part 3: Provisioning Configured Clusters