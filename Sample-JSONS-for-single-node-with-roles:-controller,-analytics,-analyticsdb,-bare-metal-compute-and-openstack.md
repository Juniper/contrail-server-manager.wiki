The following JSON definitions are tested on build 3040. Replace the IP Addresses, interface names and password strings below according to your topology.

The contents under the "inventory" section follows the JSON representation of [the contrail-ansible inventory here](https://github.com/Juniper/contrail-ansible/blob/master/playbooks/inventory/examples/multinode_inventory)

Key-value pairs under the "[all:vars]" section are passed directly to the contrail-ansible playbook used to provision the containers and compute. The compute can be a container or a bare-metal compute based on the value of the "contrail_compute_mode" flag. 

# Contrail (Container) Cluster JSON

    {
        "cluster": [
            {
                "id": "<ID>",
                "parameters": {
                    "provision": {
                        "containers": {
                            "inventory": {
                                "[contrail-controllers]": [
                                    "<Management IP>"
                                ],
                                "[contrail-analytics]": [
                                    "<Management IP>"
                                ],
                                "[contrail-analyticsdb]": [
                                    "<Management IP>"
                                ],
                                "[contrail-compute]": [
                                    "<Management IP> vrouter_physical_interface=[Control Data Inft NAME]"
                                ],
                                "[all:children]": [
                                    "contrail-controllers",
                                    "contrail-analytics",
                                    "contrail-analyticsdb",
                                    "contrail-compute"
                                ],
                                "[all:vars]": {
                                    "keystone_config": {
                                        "ip": "<Control Data IP>",
                                        "admin_password": "<Password Value>",
                                        "admin_token": "<Password Value>",
                                        "admin_tenant": "admin"
                                    },
                                    "global_config": {
                                        "service_tenant_name": "services",
                                        "external_rabbitmq_servers": "['<Control Data IP>']"
                                    },
                                    "contrail_compute_mode": "bare_metal"
                                }
                            }
                        },
                        "contrail": {
                            "kernel_upgrade": false,
                            "database": {
                                "minimum_diskGB": 32
                            },
                            "config" : {
                                "config_ip_list": ["<Control Data IP of Openstack>"],
                                "manage_neutron" : false
                            }
                        },
                        "openstack": {
                            "openstack_manage_amqp": true,
                            "keystone": {
                                "admin_token": "<Password Value>",
                                "admin_password": "<Password Value>"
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


# Server JSON

**Note:**
* Role "openstack" signifies provisioning of openstack using traditional SM puppet manifests
* Roles "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-lb", "contrail-agent" all signify that these roles will be supported from inside separate contrail docker containers for each role
* Role "contrail-compute" signfies provisioning a bare-metal compute on the host using Ansible scripts.
    

        {
        "server": [
            {
                "cluster_id": "<Cluster ID>",
                "domain": "<Domain name>",
                "id": "<HOSTNAME>",
                "ipmi_address": "<IPMI Address>",
                "ipmi_username": "ADMIN",
                "ipmi_password": "ADMIN",
                "contrail": {
                    "control_data_interface": "<Control Data Intf NAME>"
                },
                "network": {
                    "interfaces": [
                        {
                            "default_gateway": "<Default GW>",
                            "ip_address": "IP/Mask",
                            "dhcp": true,
                            "mac_address": "<Management Intf MAC>",
                            "name": "<Management Inft Name>"
                        },
                        {
                            "default_gateway": "<Default GW>",
                            "ip_address": "IP/Mask",
                            "mac_address": "<Control Data Inft MAC>",
                            "name": "<Control Data Intf NAME>"
                        }
                    ],
                    "management_interface": "<Management Inft Name>",
                    "provisioning": "kickstart"
                },
                "password": "<Password>",
                "roles": [
                    "openstack", "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-compute"
                ],
                "parameters": {
                }
            }
        ]
        }