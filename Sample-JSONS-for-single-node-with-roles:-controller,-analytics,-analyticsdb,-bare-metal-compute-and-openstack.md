The following JSON definitions are tested on build 3040. Replace the IP Addresses and password strings below according to your topology.

The contents under the "inventory" section follows the JSON representation of [the contrail-ansible inventory here](https://github.com/Juniper/contrail-ansible/blob/master/playbooks/inventory/examples/multinode_inventory)

Key-value pairs under the "[all:vars]" section are passed directly to the contrail-ansible playbook used to provision the containers and compute. The compute can be a container or a bare-metal compute based on the value of the "contrail_compute_mode" flag. 

# Contrail (Container) Cluster JSON

    {
        "cluster": [
            {
                "id": "all_in_one_cluster",
                "parameters": {
                    "provision": {
                        "containers": {
                            "inventory": {
                                "[contrail-controllers]": [
                                   "10.84.51.12"
                                ],
                                "[contrail-analytics]": [
                                    "10.84.51.12"
                                ],
                                "[contrail-analyticsdb]": [
                                    "10.84.51.12"
                                ],
                                "[contrail-compute]": [
                                    "10.84.51.12 vrouter_physical_interface=em1"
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
                                    "ansible_ssh_private_key_file": "~/.ssh/id_rsa",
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


# Server JSON

**Note:**
    +Role "openstack" signifies provisioning of openstack using traditional SM puppet manifests
    +Roles "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-lb", 
          "contrail-agent" all signify that these roles will be supported from inside separate 
          contrail docker containers for each role
    +Role "contrail-compute" signfies provisioning a bare-metal compute on the host using Ansible scripts.
    
    {
        "server": [
            {
                "cluster_id": "all_in_one_cluster",
                "domain": "contrail.juniper.net",
                "id": "server12",
                "ipmi_address": "10.84.6.62",
                "ipmi_username": "ADMIN",
                "ipmi_password": "ADMIN",
                "contrail": {       
                    "control_data_interface": "em1"
                },              
                "network": {        
                    "interfaces": [
                        {       
                            "default_gateway": "10.84.51.254",
                            "ip_address": "10.84.51.12/24",
                            "mac_address": "00:25:90:a9:1b:6c",
                            "dhcp": true,
                            "name": "p4p1"
                        },      
                        {           
                            "default_gateway": "5.5.5.254",
                            "ip_address": "5.5.5.12/24",
                            "mac_address": "00:25:90:a9:1b:6d",
                            "name": "em1"
                        }       
                    ],              
                    "management_interface": "p4p1",
                    "provisioning": "kickstart"
                },
                "password": "c0ntrail123",
                "roles": [          
                    "openstack", "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-compute"
                ],                      
                "parameters": {         
                }                   
            }                       
        ]
    }