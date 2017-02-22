The following JSON definitions are tested on build 3040. Replace the IP Addresses, interface names and password strings below according to your topology.

The contents under the "inventory" section follows the JSON representation of [the contrail-ansible inventory here](https://github.com/Juniper/contrail-ansible/blob/master/playbooks/inventory/examples/multinode_inventory)

Key-value pairs under the "[all:vars]" section are passed directly to the contrail-ansible playbook used to provision the containers and compute. The compute can be a container or a bare-metal compute based on the value of the "contrail_compute_mode" flag. 

# Contrail Cluster JSON

    {
    "cluster": [
        {
            "id": "multi_node", 
            "parameters": {
                "provision": {
                    "containers": {
                        "inventory": {
                            "[contrail-controllers]": [
                                "10.84.22.142"
                            ],
                            "[contrail-analytics]": [
                                "10.84.22.143"
                            ],
                            "[contrail-analyticsdb]": [
                                "10.84.22.143"
                            ],
                            "[contrail-compute]": [
                                "10.84.22.143 vrouter_physical_interface=eth1"
                            ],
                            "[all:children]": [
                                "contrail-controllers",
                                "contrail-analytics",
                                "contrail-analyticsdb",
                                "contrail-compute"
                            ],
                            "[all:vars]": {
                                "keystone_config": {
                                    "ip": "5.5.5.12", 
                                    "admin_password": "contrail123",
                                    "admin_token": "contrail123",
                                    "admin_tenant": "admin"
                                },
                                "global_config": {
                                    "service_tenant_name": "services",
                                    "external_rabbitmq_servers": "['5.5.5.12']"
                                },
                                "contrail_compute_mode": "bare_metal"
                            }
                        }

                    },
                    "contrail": {
                        "kernel_upgrade": true,
                        "database": {
                            "minimum_diskGB": 32
                        },
                        "config" : {
                            "config_ip_list": ["5.5.5.12"],
                            "manage_neutron" : false
                        }
                    },
                    "openstack": {
                        "openstack_manage_amqp": true,
                        "keystone": {
                            "admin_token": "contrail123",
                            "admin_password": "contrail123"
                         }
                    }
                } 
            }
        }
    ]
    }


# Ubuntu 14.04 Image JSON

    {
        "image": [
            {
                "category": "image",
                "id": "ubuntu-14.04.04",
                "parameters": {
                    "kickseed": "/etc/contrail_smgr/kickstarts/contrail-ubuntu_trusty.seed",
                    "kickstart": "/etc/contrail_smgr/kickstarts/contrail-ubuntu_trusty.ks"
                },
                "path": "/path/to/ubuntu-image.iso",
                "type": "ubuntu",
                "version": "14.04.04"
            }
        ]
    }

# Consolidated Contrail Debian Image/Containers JSON

    {
        "image": [
            {
                "category": "package",
                "id": "combined_image_mainline",
                "path": "/root/nitishk/docker/contrail-install-packages_4.0.0.0-3039~ubuntu-14-04mitaka_all.deb",
                "type": "contrail-ubuntu-package",
                "version": "mainline",
                "parameters": { 
                   "containers": [  
                       {        
                           "role": "contrail-controller",
                           "container_path": "/root/nitishk/docker/containers/contrail-controller-u14.04-4.0.0.0-3039.tar.gz"
                       },       
                       {        
                           "role": "contrail-agent",
                           "container_path": "/root/nitishk/docker/containers/contrail-agent-u14.04-4.0.0.0-3039.tar.gz"    
                       },       
                       {            
                           "role": "contrail-lb",
                           "container_path": "/root/nitishk/docker/containers/contrail-lb-u14.04-4.0.0.0-3039.tar.gz"
                       },           
                       {        
                           "role": "contrail-analytics",
                           "container_path": "/root/nitishk/docker/containers/contrail-analytics-u14.04-4.0.0.0-3039.tar.gz"
                       },               
                       {                
                           "role": "contrail-analyticsdb",
                           "container_path": "/root/nitishk/docker/containers/contrail-analyticsdb-u14.04-4.0.0.0-3039.tar.gz"
                       }
                   ]                
                }                       
            }
        ]
    }


# Server JSONs

**Note:**
* Role "openstack" signifies provisioning of openstack using traditional SM puppet manifests
* Roles "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-lb", "contrail-agent" all signify that these roles will be supported from inside separate contrail docker containers for each role
* Role "contrail-compute" signfies provisioning a bare-metal compute on the host using Ansible scripts.
    
## Server-1

    {
    "server": [
        {
            "cluster_id": "multi_node",
            "domain": "contrail.juniper.net",
            "id": "server_1",
            "ipmi_address": null,
            "ipmi_username": null,
            "ipmi_password": null,
            "contrail": {
                "control_data_interface": "eth1"
            },
            "network": {
                "interfaces": [
                    {
                        "default_gateway": "10.84.22.254",
                        "ip_address": "10.84.22.142/24",
                        "mac_address": "52:54:DE:AD:AA:A2",
                        "dhcp": true,
                        "name": "eth0"
                    },
                    {
                        "ip_address": "5.5.5.12/24",
                        "mac_address": "52:54:DE:AD:AA:b2",
                        "name": "eth1"
                    }
                ],
                "management_interface": "eth0",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "roles": [
                "openstack", "contrail-controller"
            ],
            "parameters": {
                "partition": "/dev/vda"
            }
        }
    ]
    }

## Server-2

    {
    "server": [
        {
            "cluster_id": "multi_node",
            "domain": "contrail.juniper.net",
            "id": "server_2",
            "ipmi_address": null,
            "ipmi_username": null,
            "ipmi_password": null,
            "contrail": {
                "control_data_interface": "eth1"
            },
            "network": {
                "interfaces": [
                    {
                        "default_gateway": "10.84.22.254",
                        "ip_address": "10.84.22.143/24",
                        "mac_address": "52:54:DE:AD:AA:A3",
                        "dhcp": true,
                        "name": "eth0"
                    },
                    {
                        "ip_address": "5.5.5.13/24",
                        "mac_address": "52:54:DE:AD:AA:B3",
                        "name": "eth1"
                    }
                ],
                "management_interface": "eth0",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "roles": [
                "contrail-analytics", "contrail-analyticsdb", "contrail-compute"
            ],
            "parameters": {
                "partition": "/dev/vda"
            }
        }
    ]
    }