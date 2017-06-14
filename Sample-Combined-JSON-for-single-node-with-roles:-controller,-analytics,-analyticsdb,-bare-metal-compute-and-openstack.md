The sample combined JSON to be used for provisioning Contrail Cluster using SM Lite by single JSON file is placed below 

# Combined JSON



    {
         "cluster": [
            {
                "id": "cluster1",
                "parameters": {
                    "provision": {
                        "contrail_4": {
                        },
                        "contrail": {
                        },
                        "openstack": {
                            "openstack_manage_amqp": true
                        }
                    }
                }
            }
        ],
        "server": [
            {
                "cluster_id": "cluster1",
                "domain": "sm-domain.com",
                "id": "<Hostname of the server>",
                "ipmi_address": "10.84.6.62",
                "ipmi_username": "ADMIN",
                "ipmi_password": "ADMIN",
                "network": {
                    "interfaces": [
                        {
                            "default_gateway": "10.84.51.254",
                            "ip_address": "10.84.51.12/24",
                            "mac_address": "00:25:90:a9:1b:6c",
                            "name": "p4p1"
                        }
                    ],
                    "management_interface": "p4p1",
                    "provisioning": "kickstart"
                },
                "password": "c0ntrail123",
                "roles": [
                    "openstack", "contrail-controller", "contrail-analytics", "contrail-analyticsdb", "contrail-
    compute"
                ],
                "parameters": {
                }
            }
        ],
        "image": [
            {
                "category": "package",
                "id": "<ID>",
                "path": "< Path to contrail-cloud-docker tgz>",
                "type": "contrail-ubuntu-package",
                "version": "mainline"
            }
        ]
    }