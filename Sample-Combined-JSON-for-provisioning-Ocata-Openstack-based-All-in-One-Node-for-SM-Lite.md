
    {

    "server": [
        {
            "cluster_id": "single_node_kolla",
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
                        "default_gateway": "192.168.121.1"
                    },
                    {
                        "name": "eth2",
                        "mac_address": "52:54:00:00:10:23",
                        "ip_address": "192.168.10.23/24"
                    }
                ],
                "management_interface": "eth1",
                "provisioning": "kickstart"
            },
            "password": "c0ntrail123",
            "ipmi_address": "",
            "roles": [
                     "contrail-controller",
                     "contrail-analytics",
                     "contrail-analyticsdb",
                     "openstack",
                     "contrail-compute" ]
        }
    ],
       "cluster" : [
        {
            "id": "single_node_kolla",
            "parameters" : {
                "domain": "sm-domain.com",
                "subnet_mask": "255.255.255.0",
                "gateway": "192.168.121.1",
                "provision": {
                    "contrail": {
                        "kernel_upgrade": false
                    },
                    "openstack":{
                        "region": "RegionOne",
                        "multi_tenancy": true,
                        "openstack_manage_amqp": true,
                        "enable_ceilometer": false,
                        "keystone" : {
                            "ip": "192.168.1.23",
                            "version": "v2.0",
                            "admin_password": "c0ntrail123",
                            "admin_token": "c0ntrail123",
                            "admin_user": "admin",
                            "admin_tenant": "admin",
                            "auth_protocol": "http",
                            "mysql_service_password": "c0ntrail123",
                            "auth_port": 35357
                        },
                        "neutron": {
                            "shared_secret": "c0ntrail123"
                        },
                        "ha": {
                            "internal_vip": "192.168.1.23",
                            "external_vip": "192.168.1.23"
                        }
                    },
                    "contrail_4": {
                        "global_config": {
                            "external_rabbitmq_servers": "192.168.1.23"
                        },
                        "rabbitmq_config": {
                            "user": "openstack",
                            "password": "c0ntrail123"
                        }
                    },
                    "kolla_globals": {
                        "keystone_admin_url": "{{ admin_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_admin_port }}",
                        "keystone_internal_url": "{{ internal_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_public_port }}",
                        "keystone_public_url": "{{ public_protocol }}://{{ kolla_external_fqdn }}:{{ keystone_public_port }}",
                        "horizon_port": 8898,
                        "kolla_base_distro": "ubuntu",
                        "openstack_release": "4.0.0",
                        "kolla_internal_vip_address": "192.168.1.23",
                        "enable_haproxy": "no",
                        "docker_registry": "192.168.1.23:5100",
                        "enable_nova": "yes",
                        "enable_nova_compute": "no",
                        "network_interface": "eth1",
                        "neutron_external_interface": "eth2",
                        "neutron_plugin_agent": "openvswitch",
                        "enable_neutron_opencontrail": "yes",
                        "metadata_secret": "c0ntrail123",
                        "contrail_api_interface_address": "192.168.1.23"
                    }
                }
            }
        }
    ],
    "image": [
        {
            "category": "package",
            "id": "cb_13",
            "path": "/sm-shared-folder/bin/contrail-cloud-docker_4.0.1.0-13-ocata_xenial.tgz",
            "type": "contrail-ubuntu-package",
            "version": "cb_13"
        }
    ]
    }