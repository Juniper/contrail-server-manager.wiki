The sample combined json has been placed below

# Combined JSON



    {
         "cluster": [
            {
                "id": "all_in_one_cluster",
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
                "cluster_id": "all_in_one_cluster",
                "domain": "contrail.juniper.net",
                "id": "server12",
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
                "id": "test_docker_cloud_package_4_20",
                "path": "/root/rdravid/contrail-cloud-docker_4.0.0.0-20-mitaka_trusty.tgz",
                "type": "contrail-ubuntu-package",
                "version": "mainline"
            }
        ]
    }