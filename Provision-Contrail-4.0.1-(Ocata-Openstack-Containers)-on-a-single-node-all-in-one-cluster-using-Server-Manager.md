# Introduction

This Wiki describes the process involved in bringing up an All-in-One Contrail Cluster based on Openstack Docker Containers (Ocata). This Wiki is based on [Build 20](http://cs-build.contrail.juniper.net:8080/job/CB-R4.0-ubuntu16-ocata/20/) (branch R4.0) of Server Manager. Please refer to the "Known Issues" section below for any manual workarounds required for this build.

### Target Node Requirements for Ocata Containers
* Ubuntu 16.04.2
* Two or more interfaces - neutron_server hijacks the interface that is given as neutron_external_interface.
* /etc/apt/sources.list should contain the default upstream repositories for Ubuntu Xenial.
  If the node was re-imaged using SM or if "preconfig.py" was run for any reason, please revert the sources.list file manually and do "apt-get update" before continuing.

### SM Node Requirements for Provisioning Ocata Containers
* Ubuntu 16.04.2 or Ubuntu 14.04.5
 
The steps involved is exactly same as described in [this page ](https://github.com/Juniper/contrail-server-manager/wiki/Provisioning-using-SM-for-an-all-in-one-single-node-configuration). The only change will be in the contents of the cluster JSON which now also holds parameters relevant to the Ocata Openstack provisioning in addition to the Contrail parameters. A sample cluster JSON is given below:


### Contrail (Container) Cluster JSON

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
                            "shared_secret": ""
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
                        "keystone_admin_url": "{{ admin_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_admin_port }}",
                        "keystone_internal_url": "{{ internal_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_public_port }}",
                        "keystone_public_url": "{{ public_protocol }}://{{ kolla_external_fqdn }}:{{ keystone_public_port }}",
                        "kolla_base_distro": "ubuntu",
                        "openstack_release": "4.0.0",
                        "kolla_internal_vip_address": "192.168.1.23",
                        "enable_haproxy": "no",
                        "docker_registry": "192.168.1.1:5100",
                        "enable_nova": "yes",
                        "enable_nova_compute": "no",
                        "network_interface": "eth1",
                        "neutron_external_interface": "eth2",
                        "neutron_plugin_agent": "openvswitch",
                        "enable_neutron_opencontrail": "yes",
                        "contrail_api_interface_address": "192.168.1.23",
                        "keystone_admin_user": "admin"
                    }
                }
            }
        }
    ]
    }


For details on the parameters inside the "kolla_globals" section, please refer to [descriptions for each parameter in this file](https://github.com/Juniper/contrail-ansible/blob/master/kolla-ansible/etc/kolla/globals.yml.original)

When provision is successful, the openstack environment variables can be found in /etc/kolla/admin_openrc file on the open stack node. This file needs to be sourced before open stack commands can be executed.


[Sample JSONs for a Multi-Node Contrail-HA cluster](https://github.com/Juniper/contrail-server-manager/wiki/Sample-JSONs-for-Multi-node)


# Known Issues
* [Bug 1713399](https://launchpad.net/bugs/1713399)
* [Bug 1713559](https://launchpad.net/bugs/1713559)
* [Bug 1712856](https://launchpad.net/bugs/1712856)