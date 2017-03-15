The following JSON definitions are tested on build 3046. Replace the IP Addresses, interface names and password strings below according to your topology.

The contents under the "inventory" section follows the JSON representation of [the contrail-ansible inventory here](https://github.com/Juniper/contrail-ansible/blob/master/playbooks/inventory/examples/multinode_inventory)

Key-value pairs under the "[all:vars]" section are passed directly to the contrail-ansible playbook used to provision the containers and compute. The compute can be a container or a bare-metal compute based on the value of the "contrail_compute_mode" flag. 

# Contrail Cluster JSON

    {                                                                                                                                                                                                    
    "cluster" : [
        {  
            "id": "cluster1",
            "parameters" : {
                "domain": "sm-domain.com",
                "subnet_mask": "255.255.255.0",
                "gateway": "192.168.1.1",
                "provision": {
                    "containers": {
                        "inventory": {
                            "[all:vars]": {
                                "config_ip": "192.168.1.24",
                                "controller_ip": "192.168.1.24",
                                "analytics_ip": "192.168.1.24",
                                "keystone_config": {
                                    "ip": "192.168.10.25",
                                    "admin_password": "contrail123",
                                    "admin_token": "contrail123",
                                    "admin_tenant": "admin"
                                },
                                "global_config": {                                                                                                                                                   
                                    "config_username": "root",
                                    "config_password": "c0ntrail123",
                                    "service_tenant_name": "services",
                                    "external_rabbitmq_servers": "['192.168.10.25']"
                                }
                            }
                        }
                    },
                    "contrail": {
                        "kernel_upgrade": false,
                        "database": {
                            "minimum_diskGB": 32
                        },
                        "config": {
                            "config_ip_list": ["192.168.10.21", "192.168.10.22", "192.168.10.23"],
                            "manage_neutron": false
                        },
                        "ha": {
                            "contrail_internal_vip": "192.168.10.24",
                            "contrail_external_vip": "192.168.1.24"
                        }
                    },
                    "openstack":{
                        "openstack_manage_amqp": true,
                        "keystone" : {
                            "admin_password": "contrail123",
                            "admin_token": "contrail123"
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
            "id": "contrail",
            "path": "/sm-shared-folder/bin/contrail-install-packages.tgz",
            "type": "contrail-ubuntu-package",
            "version": "4.0.0-3046",
            "parameters": {
               "containers": [
                   {
                       "role": "contrail-controller",
                       "container_path": "/sm-shared-folder/bin/contrail-controller-u14.04-4.0.0.0-3046.tar.gz"
                   },
                   {
                       "role": "contrail-agent",
                       "container_path": "/sm-shared-folder/bin/contrail-agent-u14.04-4.0.0.0-3046.tar.gz"
                   },
                   {
                       "role": "contrail-lb",
                       "container_path": "/sm-shared-folder/bin/contrail-lb-u14.04-4.0.0.0-3046.tar.gz"
                   },
                   {
                       "role": "contrail-analytics",
                       "container_path": "/sm-shared-folder/bin/contrail-analytics-u14.04-4.0.0.0-3046.tar.gz"
                   },
                   {
                       "role": "contrail-analyticsdb",
                       "container_path": "/sm-shared-folder/bin/contrail-analyticsdb-u14.04-4.0.0.0-3046.tar.gz"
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


    {
    "server": [
        {
            "cluster_id": "cluster0",
            "domain": "sm-domain.com",
            "id": "server0",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:20",
                        "ip_address": "192.168.1.20/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:20",
                        "ip_address": "192.168.10.20/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "openstack", "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-compute"
                     ]
        },
        {
            "cluster_id": "cluster1",
            "domain": "sm-domain.com",
            "id": "server1",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:21",
                        "ip_address": "192.168.1.21/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:21",
                        "ip_address": "192.168.10.21/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "contrail-controller", "contrail-analytics", "contrail-analyticsdb"
                     ]
        },
        {
            "cluster_id": "cluster1",
            "domain": "sm-domain.com",
            "id": "server2",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:22",
                        "ip_address": "192.168.1.22/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:22",
                        "ip_address": "192.168.10.22/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "contrail-controller", "contrail-analytics", "contrail-analyticsdb"
                     ]
        },
        {
            "cluster_id": "cluster1",
            "domain": "sm-domain.com",
            "id": "server3",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:23",
                        "ip_address": "192.168.1.23/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:23",
                        "ip_address": "192.168.10.23/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "contrail-controller", "contrail-analytics", "contrail-analyticsdb"
                     ]
        },
        {
            "cluster_id": "cluster1",
            "domain": "sm-domain.com",
            "id": "server4",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:24",
                        "ip_address": "192.168.1.24/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:24",
                        "ip_address": "192.168.10.24/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "contrail-lb"
                     ]
        },
        {
            "cluster_id": "cluster1",
            "domain": "sm-domain.com",
            "id": "server5",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:25",
                        "ip_address": "192.168.1.25/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:25",
                        "ip_address": "192.168.10.25/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "openstack" ]
        },
        {
            "cluster_id": "cluster1",
            "domain": "sm-domain.com",
            "id": "server6",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:26",
                        "ip_address": "192.168.1.26/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:26",
                        "ip_address": "192.168.10.26/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "contrail-compute" ]
        },
        {
            "cluster_id": "cluster1",
            "domain": "sm-domain.com",
            "id": "server7",
            "parameters" : {
                "partition": "/dev/vda",
                "provision": {
                    "contrail": {
                        "compute": {
                            "dpdk": {
                                "core_mask": "",
                                "huge_pages": ""
                            }
                        }
                    }
                }
            },
            "contrail": {
                "control_data_interface": "eth2"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:27",
                        "ip_address": "192.168.1.27/24",
                        "default_gateway": "192.168.1.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:27",
                        "ip_address": "192.168.10.27/24",
                        "default_gateway": "192.168.10.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "contrail-compute" ]
        }
    ]
    }