# Introduction

This Wiki describes the process involved in bringing up an All-in-One Contrail Cluster based on Openstack Docker Containers (Ocata). This Wiki is based on build 28 (branch R4.0) of Server Manager. Please refer to the "Known Issues" section below for any manual workarounds required for this build.

## Target Node Requirements for Ocata Containers
* Ubuntu 16.04.2
* /etc/apt/sources.list should contain the default upstream repositories for Ubuntu Xenial.
  If the node was re-imaged using SM or if "preconfig.py" was run for any reason, please revert the sources.list file manually and do "apt-get update" before continuing.

## Server Manager Node Requirements for Provisioning Ocata Containers
* Ubuntu 16.04.2 or Ubuntu 14.04.5
 
The steps involved is exactly same as described in [this page ](https://github.com/Juniper/contrail-server-manager/wiki/Provisioning-using-SM-for-an-all-in-one-single-node-configuration). The only change will be in the contents of the cluster JSON which now also holds parameters relevant to the Ocata Openstack provisioning in addition to the Contrail parameters. A sample cluster JSON is given below:


# Contrail (Container) Cluster JSON

    {
    "cluster" : [
        {
            "id": "single_node_kolla",
            "parameters" : {
                "domain": "sm-domain.com",
                "subnet_mask": "255.255.255.0",
                "gateway": "192.168.121.1",
                "provision": {
                    "contrail": {
                        "kernel_upgrade": false
                    },
                    "openstack":{
                        "region": "RegionOne",
                        "multi_tenancy": true,
                        "openstack_manage_amqp": true,
                        "enable_ceilometer": false,
                        "keystone" : {
                            "ip": "192.168.1.23",
                            "version": "v2.0",
                            "admin_password": "c0ntrail123",
                            "admin_token": "c0ntrail123",
                            "admin_user": "admin",
                            "admin_tenant": "admin",
                            "auth_protocol": "http",
                            "mysql_service_password": "c0ntrail123",
                            "auth_port": 35357
                        },
                        "neutron": {
                            "shared_secret": "c0ntrail123"
                        },
                        "ha": {
                            "internal_vip": "192.168.1.23",
                            "external_vip": "192.168.1.23"
                        }
                    },
                    "contrail_4": {
                        "global_config": {
                            "external_rabbitmq_servers": "192.168.1.23"
                        },
                        "rabbitmq_config": {
                            "user": "openstack",
                            "password": "c0ntrail123"
                        }
                    },
                    "kolla_globals": {
                        "metadata_secret": "c0ntrail123",
                        "keystone_admin_url": "{{ admin_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_admin_port }}",
                        "keystone_internal_url": "{{ internal_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_public_port }}",
                        "keystone_public_url": "{{ public_protocol }}://{{ kolla_external_fqdn }}:{{ keystone_public_port }}",
                        "kolla_base_distro": "ubuntu",
                        "openstack_release": "4.0.0",
                        "kolla_internal_vip_address": "192.168.1.23",
                        "enable_haproxy": "no",
                        "docker_registry": "192.168.1.1:4000",
                        "enable_nova": "yes",
                        "enable_nova_compute": "no",
                        "network_interface": "eth1",
                        "neutron_external_interface": "eth2",
                        "neutron_plugin_agent": "openvswitch",
                        "enable_neutron_opencontrail": "yes",
                        "contrail_api_interface_address": "192.168.1.23"
                    }
                }
            }
        }
    ]
}


For details on the parameters inside the "kolla_globals" section, please refer to [descriptions for each parameter in this file](https://github.com/Juniper/contrail-ansible/blob/master/kolla-ansible/etc/kolla/globals.yml.original)

# Known Issues
[Bug 1711236](https://launchpad.net/bugs/1711236)


%<------------------------- WORK IN PROGRESS 

This documents describes step by step instructions to provision contrail docker containers using server manager.
This WIKI describes provisioning all roles in one target node. A separate WIKI will cover the provisioning of roles across multiple nodes and including HA. The following steps are covered as part of the end-to-end deployment process. Some of the steps are needed to be done only once, some other steps would need to be repeated for every new provisioning and there are certain manual steps described below, which are primarily to work around issues present, which would be addressed either as part of bug fixes available in later builds or changes to the deployment process itself.

1. Installing Server Manager
2. Creating objects - clusters, servers, images, containers - in server manager database, using SM rest api calls.
3. Preparing target systems for provisioning
4. Provisioning Contrail

# Part 1: Installing Server Manager

Installing contrail server manager can be accomplished using standard SM installation process on a server running Ubuntu distribution of linux. 

1. First install the Server Manager installer wrapper package which is of the form contrail-server-manager-installer_[version~sku].deb
**`dpkg -i contrail-server-manager-installer_[version~sku].deb`**

2. Install server manager using the following command:
**`cd /opt/contrail/contrail_server_manager/; ./setup.sh --all --hostip=[IP Address of SM]`**
This will install server manager and all its dependent packages including docker-engine and cobbler.

3. After the install completes, modify the dhcp template located at /etc/cobbler/dhcp.template to have the details of the subnet you are trying to reimage/provision including DNS details. **Please note: the container hosts are expected to have internet connectivity to launch the containers as of now.** 

4. Now you can start server manager process
**`service contrail-server-manager start`**

For further details about installing Server Manager please refer to the Server Manager Install documentation here:
[Server Manager Install] (http://www.juniper.net/techpubs/en_US/contrail3.0/topics/task/installation/install-server-manager-vnc.html#jd0e93)

This will complete the server manager installation and we are ready to start using server-manager commands to proceed with container provisioning.

# Part 2: Creating objects

Once server manager is installed, create objects in SM database using following steps. For example purpose, we will use a 1 node target system, where on that node we install openstack components and also configured as controller, analytics, analyticsDB, and agent. The controller, analytics and analyticsDB services are all 
provisioned using contrail containers while the agent service is configured on the bare-metal target host. 

Sample JSONs for all the below objects can be found here: [Sample JSONs](https://github.com/Juniper/contrail-server-manager/wiki/Sample-JSONS-for-single-node-with-roles:-controller,-analytics,-analyticsdb,-bare-metal-compute-and-openstack)

<pre>
1. Configure different images needed for reimaging and provisioning purpose as follows:

        i. Add Ubuntu Image from JSON (Used for reimaging). 
        <b>server-manager add image –f image-ubuntu-14.04.04.json</b>

        ii. Add Contrail Debian Image and containers from JSON 

        <b>server-manager add image –f contrail_image.json</b>

        Note: The above command continues in the background and might take up to 5 minutes depending on 
        the CPU load/capability. For now, there is no command to track the status of the command other than to 
        tail the contents of /var/log/contrail-server-manager/debug.log. 
        Please wait for "Image add/Modify success" in the log before proceeding.
</pre>
<pre>
2. Configure cluster and server

        <b>server-manager add cluster -f all_in_one_cluster.json</b>

        Please note the keystone admin password if generated.

        <b>server-manager add server -f contrail_server.json</b>

</pre>

# Part 3: Preparing target systems for provisioning

<pre>
This would involve reimaging the target systems (both openstack server and contrail server) with base Ubuntu OS. Please use following steps to accomplish this.

        i. <b>server-manager reimage --server_id openstack_server ubuntu_image</b>
</pre>

# Part 4: Start provisioning

<pre>
        Use following command to start the provisioning.

        i. <b>server-manager provision —-cluster_id all_in_one_cluster combined_image_mainline</b>
   
        After this step, SM will first provision the "openstack" role using the traditional
        SM model involving puppet manifests and following that, it will start provisioning 
        contrail docker containers and computes.

        The provisioning logs can be monitored by following the 
        /var/log/contrail-server-manager/debug.log

</pre>
Provisioning is now complete. You can confirm this by creating VN and spawning VMs from the 
openstack node.
------------------------>%