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