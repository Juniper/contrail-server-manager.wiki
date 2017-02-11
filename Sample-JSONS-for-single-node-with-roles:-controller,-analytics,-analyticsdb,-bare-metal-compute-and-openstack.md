The following JSON definitions are tested on a private build based off

# Contrail (Container) Cluster JSON

    {
        "cluster": [
            {
                "id": "single_node",
                "parameters": {
                    "provision": {
                        "openstack_manage_amqp": true,
                        "openstack" : {
                            "keystone": {
                                "admin_token": "c0ntrail123",
                                "admin_password": "c0ntrail123"
                            }
                        },
                        "containers": {
                            "inventory": {
                                "[contrail-controllers]": [
                                    "6.1.1.14"
                                ],
                                "[contrail-analytics]": [
                                    "6.1.1.14"
                                ],
                                "[contrail-analyticsdb]": [
                                    "6.1.1.14"
                                ],
                                "[contrail-compute]": [
                                    "6.1.1.14 vrouter_physical_interface=eth1"
                                ],
                                "[all:children]": [
                                    "contrail-controllers",
                                    "contrail-analytics",
                                    "contrail-analyticsdb",
                                    "contrail-compute"
                                ],
                                "[all:vars]": {
                                    "docker_registry": "6.1.1.203:5100",
                                    "ansible_ssh_private_key_file": "~/.ssh/id_rsa",
                                    "contrail_compute_mode": "bare_metal",
                                    "keystone_config": {
                                        "ip": "6.1.1.14",
                                        "admin_password": "c0ntrail123"
                                    },
                                    "global_config": {
                                        "external_rabbitmq_servers": "['6.1.1.14']"
                                    }
                                }
                            }
                        },
                        "contrail": {
                            "kernel_upgrade": false,
                            "database": {
                                "minimum_diskGB": 32
                            }
                        }
                    },
                    "storage_fsid": "a2856086-f806-4224-bf88-b275f54dfda6",
                    "storage_virsh_uuid": "a4980e44-478c-40dd-b9e2-de38763db533",
                    "uuid": "f7b4c7b2-0a7a-4358-9771-989999b2461e"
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
                "path": {Path to Ubuntu 14.04 iso},
                "type": "ubuntu",
                "version": "14.04.04"
            }
        ]
    }

# Contrail Debian Image JSON

    {
        "image": [
            {
                "category": "package",
                "id": {Image Name},
                "path": {Path to contrail-install-packages Debian file},
                "type": "contrail-ubuntu-package",
                "version": {version}
            }
        ]
    }

# Contrail Container Image JSON

    {
        "image": [
            {
                "category": "container",
                "id": {Container Image ID},
                "path": "",
                "type": "contrail-container-ubuntu",
                "version": "mainline",
                "parameters": {
                   "containers": [
                       {
                           "role": "contrail-controller",
                           "container_path": {Path to contrail-controller tar.gz}
                       },
                       {
                           "role": "contrail-agent",
                           "container_path": {Path to contrail-agent tar.gz}
                       },
                       {
                           "role": "contrail-lb",
                           "container_path": {Path to contrail-lb tar.gz}
                       },
                       {
                           "role": "contrail-analytics",
                           "container_path": {Path to contrail-analytics tar.gz}
                       },
                       {
                           "role": "contrail-analyticsdb",
                           "container_path": {Path to contrail-analyticsdb tar.gz}
                       }
                   ]
                }
            }
        ]
    }

# Server JSON

    {
        "server": [
            {
                "cluster_id": "single_node",
                "password": "c0ntrail123",
                "domain": "demo.juniper.net",
                "id": "ram-n014",
                "contrail": {
                    "control_data_interface": "eth1"
                },
                "network": {
                    "interfaces": [
                        {
                            "ip_address": "6.1.1.14/24",
                            "default_gateway": "192.168.122.1",
                            "mac_address": "52:54:de:ad:aa:a4",
                            "name": "eth0"
                        },
                        {
                            "mac_address": "52:54:de:ad:aa:b4",
                            "name": "eth1",
                            "ip_address": "192.168.122.251/24",
                            "default_gateway": "192.168.122.1"
                        }
                    ],
                    "management_interface": "eth0",
                    "provisioning": "kickstart"
                },
                "roles": [
                    "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-compute", "openstack"
                ],
                "parameters": {
                    "partition": "/dev/vda",
                    "provision": {
                        "containers": {
                        }
                    }
                }
            }
        ]
    }