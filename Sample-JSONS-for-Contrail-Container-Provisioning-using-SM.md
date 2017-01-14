# Openstack Cluster JSON

    {
        "cluster": [
            {
                "id": "openstack_cluster",
                "parameters": {
                    "provision": {
                        "contrail": {
                            "kernel_upgrade": true,
                            "database": {
                                "minimum_diskGB": 32
                            },
                            "config" : {
                                "manage_neutron" : false,
                                "config_ip_list" : [List of Controller host IPs]
                            },
                            "collector" : {
                                "collector_ip_list" : [List of Analytics host IPs]
                            }
                        },
                        "openstack": {
                            "keystone": {
                                "admin_token": {enter token value here},
                                "admin_password": {enter password here}
                             }
                        }
                    }
                }
           }
        ]
    }

# Contrail (Container) Cluster JSON

    {
        "cluster": [
            {
                "id": "contrail_cluster",
                "parameters": {
                    "provision": {
                        "containers": {
                            "agent": {
                                "GLOBAL": {
                                    "cloud_orchestrator": "openstack",
                                    "controller_ip" : {Controller Host IP/VIP}
                                },
                                "KEYSTONE" : {
                                    "ip": {Openstack Host IP/VIP},
                                    "admin_password": {Admin Password from Openstack Cluster}

                                },
                                "DEFAULT" : {
                                    "log_level" : "SYS_NOTICE"
                                }
                            },
                            "control": {
                                "DEFAULT" : {
                                },
                                "GLOBAL" : {
                                    "cloud_orchestrator": "openstack",
                                    "controller_list": "[List of controller host IPs]",
                                    "controller_ip": {Controller Host IP/VIP},
                                    "analytics_ip" : {Analytics Host IP/VIP}
                                },
                                "KEYSTONE" : {
                                    "ip": {Openstack Host IP/VIP},
                                    "admin_password": {Admin Password from Openstack Cluster}
                                },
                                "CONTROL" : {
                                },
                                "DNS" : {
                                },
                                "CONFIGDB" : {
                                },
                                "API" : {
                                },
                                "SCHEMA" : {
                                },
                                "DISCOVERY": {
                                },
                                "DEVICE_MANAGER": {
                                },
                                "SVC_MONITOR": {
                                }
                            },
                            "analytics": {
                                "DEFAULT" : {
                                },
                                "GLOBAL": {
                                    "cloud_orchestrator": "openstack",
                                    "controller_list":   "[List of controller host IPs]",
                                    "analyticsdb_list" : "[List of analyticsDB host IPs]",
                                    "controller_ip" : {Controller Host IP/VIP}
                                },
                                "KEYSTONE" : {
                                    "ip": {Openstack Host IP/VIP},
                                    "admin_password": {Admin Password from Openstack Cluster}
                                },
                                "ALARM_GEN": {
                                },
                                "ANALYTICS_API": {
                                },
                                "ANALYTICS_COLLECTOR": {
                                },
                                "QUERY_ENGINE": {
                                },
                                "SNMP_COLLECTOR": {
                                },
                                "TOPOLOGY": {
                                }
                            },
                            "analyticsdb": {
                                "DEFAULT": {
                                },
                                "GLOBAL": {
                                    "cloud_orchestrator": "openstack",
                                    "controller_ip": {Controller Host IP/VIP},
                                    "controller_list":   "[List of controller host IPs]",
                                    "analyticsdb_list" : "[List of analyticsDB host IPs]"
                                },
                                "KEYSTONE" : {
                                    "ip": {Openstack Host IP/VIP},
                                    "admin_password": {Admin Password from Openstack Cluster}
                                },
                                "CASSANDRA": {
                                }
                            }
                        },
                        "contrail": {
                            "kernel_upgrade": true,
                            "database": {
                                "minimum_diskGB": 32
                            }
                        },
                        "openstack": {
                            "external_openstack_ip": {Openstack Host IP/VIP}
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

# Contrail Contrainer Image JSON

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
                           "role": "control",
                           "container_path": {Path to contrail-controller tar.gz}
                       },
                       {
                           "role": "agent",
                           "container_path": {Path to contrail-agent tar.gz}
                       },
                       {
                           "role": "lb",
                           "container_path": {Path to contrail-lb tar.gz}
                       },
                       {
                           "role": "analytics",
                           "container_path": {Path to contrail-analytics tar.gz}
                       },
                       {
                           "role": "analyticsdb",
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
                "cluster_id": "contrail_cluster",
                "domain": {Domain},
                "id": {Contrail Server ID},
                "network": {
                    "interfaces": [
                        {
                            "default_gateway": {Default Gateway of Subnet},
                            "ip_address": {IP Address/Mask},
                            "mac_address": {MAC Address},
                            "name": {Interface name}
                        }
                    ],
                    "management_interface": {Interface name},
                    "provisioning": "kickstart"
                },
                "password": {Password},
                "roles": [
                    "control", "analytics", "analyticsdb", "agent"
                ],
                "parameters": {
                    "provision": {
                        "containers": {
                            "lb": {
                                "DEFAULT" : {
                                },
                                "GLOBAL" : {
                                    "controller_list" : "[List of controller host IPs]",
                                    "analytics_list" : "[List of analytics host IPs]"
                                }
                            }
                        }
                    }
                }
            },
            {
                "cluster_id": "openstack_cluster",
                "domain": {Domain},
                "id": {Openstack Server ID},
                "network": {
                    "interfaces": [
                        {
                            "default_gateway": {Default Gateway of Subnet},
                            "ip_address": {IP Address/Mask},
                            "mac_address": {MAC Address},
                            "name": {Interface name}
                        }
                    ],
                    "management_interface": {Interface name},
                    "provisioning": "kickstart"
                },
                "password": {Password},
                "roles": [
                    "openstack"
                ]
            }
        ]
    }