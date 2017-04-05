The contrail-networking-docker package has been introduced where the the customers can have their own openstack solution and use the contrail-networking solution

The following are things that needs to be done for provisioning the contrail-networking docker image.

1. Add the container networking image using the networking json file

   # Contrail-networking-docker tgz Image json

    {
        "image": [
            {
                "category": "package",
                "id": "<ID>",
                "path": "< Path to contrail-cloud-docker tgz>",
                "type": "contrail-ubuntu-package",
                "version": "mainline",
                "parameters": {
                    "contrail-container-package": true
                }
            }
        ]
    }


1. Need an external Openstack. Create a separate cluster for provisioning Openstack. The cluster.json for provisioning only Openstack will look like this:

# Openstack cluster json

    { 
        "cluster": [
            {
                "id": "<ID>",
                "parameters": {
                    "provision": {
                        "contrail": {
                            "kernel_upgrade": false,
                            "database": {
                                "minimum_diskGB": 32
                            },
                            "config" : {
                                "config_ip_list": ["<Control Data IP of Config Node>"],
                                "manage_neutron" : false
                            }
                        },
                        "openstack": {
                            "openstack_manage_amqp": true,
                             "keystone": {
                                "admin_password": "<password-value>"
                             }
                        }
                    }
                }
            }
        ]
     }

2. Create a separate cluster for provisioning other roles. Specify the external openstack ip in the json file to point to the external Openstack

# Container cluster json

    {
        "cluster": [
            {
                "id": "<ID>",
                "parameters": {
                     "provision": {
                        "containers": {
                            "inventory": {
                                "[all:vars]": {
                                    "keystone_config": {
                                        "ip": "<Keystone Ip>",
                                        "admin_password": "contrail123",
                                        "admin_tenant": "admin"
                                    },
                                    "global_config": {
                                         "external_rabbitmq_servers": ["<Control data ip of Openstack Node>"]
                                    },
                                    "contrail_compute_mode": "bare_metal"
                                }
                            }
                        },
                        "openstack": {
                            "external_openstack_ip": "Control data ip of Openstack Node"
                        }
                    }
                }
            }
        ]
    }

3. Provision the contrail-networking docker container with the usual command

**`server-manager provision --cluster_id <config-cluster> <contrail_networking_docker_image>`**