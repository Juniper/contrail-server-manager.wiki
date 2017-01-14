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