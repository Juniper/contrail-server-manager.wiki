    {
    "cluster" : [
        {
            "id": "single-node",
            "parameters" : {
                "provision": {
                    "openstack":{
                        "openstack_manage_amqp": true
                    },
                    "kolla_globals": {
                        "horizon_port": 8898,
                        "enable_haproxy": "no",
                        "kolla_base_distro": "ubuntu",
                        "openstack_release": "4.0.0",
                        "network_interface": "eth1"
                    }
                }
            }
        }
    ],
    "server": [
        {
            "cluster_id": "single-node",
            "domain": "sm-domain.com",
            "id": "server-manager-lite",
            "parameters" : {
                "partition": "/dev/vda"
            },
            "network" : {
                "interfaces": [
                    {
                        "name": "eth1",
                        "dhcp": false,
                        "mac_address": "52:54:00:00:01:11",
                        "ip_address": "192.168.1.11/24",
                        "default_gateway": "192.168.121.1"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "roles": [
                     "contrail-controller",
                     "contrail-analytics",
                     "contrail-analyticsdb",
                     "openstack",
                     "contrail-compute" ]
        }
    ],
    "image": [
        {
            "category": "package",
            "id": "ga_35",
            "path": "/sm-shared-folder/bin/contrail-cloud-docker_4.0.2.0-35-ocata_xenial.tgz",
            "type": "contrail-ubuntu-package",
            "version": "ga_35"
        }
    ]
    }