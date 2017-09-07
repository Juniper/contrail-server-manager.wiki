Below is image.json file to add contrail package for vcenter-compute mode provisioning:

    {
    "image": [
        {   
            "category": "package",
            "id": "contrail_vc_compute",
            "path": "/root/contrail-cloud-docker_4.0.1.0-39-mitaka_trusty.tgz",
            "type": "contrail-ubuntu-package",
            "version": "4.0.1.0-39"                     
        }
    ]
    }

Below is a sample cluster json file. 
There is provision for using standard switch or DVS for control_data, interface, mgmt interface. Standard switch config is specified at the server level. 
Copy the vmdk ovf from xxxxlocation? to SM, create ovf tar. Update the tar path in server.json for contrail-compute role.

    {
      "cluster": [
        {
            "id": "vcenter_five_node", 
            "parameters": {
                "provision": {
                    "contrail": {
                    },
                    "contrail_4": {
                        "vcenter_servers": [
                            {
                                "server1": {
                                    "datacenters": {
                                        "vc_datacenter1": {
                                            "datacenter_mtu": 1500, 
                                            "dv_switch_control_data": {
                                                "dv_port_group_control_data": {
                                                    "dv_portgroup_name": "", 
                                                    "number_of_ports": "", 
                                                    "uplink": ""
                                                }, 
                                                "dv_switch_name": ""
                                            }, 
                                            "dv_switch_mgmt": {
                                                "dv_port_group_mgmt": {
                                                    "dv_portgroup_name": "", 
                                                    "number_of_ports": "", 
                                                    "uplink": ""
                                                }, 
                                                "dv_switch_name": ""
                                            }, 
                                            "dv_switches": [
                                                {
                                                    "clusternames": [
                                                        "vcenter1"
                                                    ], 
                                                    "dv_port_group": {
                                                        "dv_portgroup_name": "guest_dvs_pg", 
                                                        "number_of_ports": "3"
                                                    }, 
                                                    "dv_switch_name": "guest_vm_dvs", 
                                                    "vcenter_compute": "10.84.5.205"
                                                }
                                            ]
                                        }
                                    }, 
                                    "hostname": "10.84.5.76", 
                                    "password": "Contrail123!", 
                                    "username": "administrator@vsphere.local", 
                                    "validate_certs": false
                                }
                            }
                        ]
                    }, 
                    "openstack": {
                        "openstack_manage_amqp": true, 
                    }
                }
            }
        }
      ]
    }


Below is the sample server json. The contrail-vcenter-plugin and contrail-vcenter-compute are additional roles in the clsuter. The vcenter-plugin runs in container.

    {
    "server": [
        {
            "cluster_id": "vcenter_five_node", 
            "contrail": {}, 
            "domain": "contrail.juniper.net", 
            "gateway": "10.84.5.254", 
            "host_name": "nk-vm1", 
            "id": "nk-vm1", 
            "network": {
                "interfaces": [
                    {
                        "default_gateway": "10.84.5.254", 
                        "ip_address": "10.84.5.202/24", 
                        "mac_address": "52:54:DE:AD:BD:A1", 
                        "name": "eth1"
                    }
                ],
                "management_interface": "eth1"
            }, 
            "password": "c0ntrail123", 
            "roles": [
                "contrail-controller", 
                "contrail-analytics", 
                "contrail-analyticsdb"
            ]
        }, 
        {
            "cluster_id": "vcenter_five_node", 
            "contrail": {}, 
            "domain": "contrail.juniper.net", 
            "host_name": "nk-vm2", 
            "id": "nk-vm2", 
            "network": {
                "interfaces": [
                    {
                        "default_gateway": "10.84.5.254", 
                        "ip_address": "10.84.5.203/24", 
                        "mac_address": "52:54:DE:AD:BD:A2", 
                        "name": "eth1"
                    }
                ],
                "management_interface": "eth1"
            }, 
            "password": "c0ntrail123", 
            "roles": [
                "openstack"
            ]
        }, 
        {
            "cluster_id": "vcenter_five_node", 
            "contrail": {}, 
            "domain": "contrail.juniper.net", 
            "host_name": "nk-vm3", 
            "id": "nk-vm3", 
            "network": {
                "interfaces": [
                    {
                        "default_gateway": "10.84.5.254", 
                        "ip_address": "10.84.5.204/24", 
                        "mac_address": "52:54:DE:AD:BD:A3", 
                        "name": "eth1"
                    }
                ],
                "management_interface": "eth1"
            }, 
            "password": "c0ntrail123", 
            "roles": [
                "contrail-vcenter-plugin"
            ]
        }, 
        {
            "cluster_id": "vcenter_five_node", 
            "contrail": {}, 
            "domain": "contrail.juniper.net", 
            "host_name": "nk-vm4", 
            "id": "nk-vm4", 
            "network": {
                "interfaces": [
                    {
                        "default_gateway": "10.84.5.254", 
                        "ip_address": "10.84.5.205/24", 
                        "mac_address": "52:54:DE:AD:BD:A4", 
                        "name": "eth1"
                    }
                ],
                "management_interface": "eth1"
            }, 
            "password": "c0ntrail123", 
            "roles": [
                "contrail-vcenter-compute"
            ]
        }, 
        {
            "cluster_id": "vcenter_five_node", 
            "contrail": {}, 
            "domain": "contrail.juniper.net", 
            "host_name": "computevm-b7s27", 
            "id": "computevm-b7s27", 
            "network": {
                "interfaces": [
                    {
                        "default_gateway": "10.84.29.254", 
                        "dhcp": true, 
                        "ip_address": "10.84.29.57/24", 
                        "mac_address": "00:50:56:AD:BD:A5", 
                        "name": "eth1"
                    }
                ],
                "management_interface": "eth1"
            }, 
            "parameters": {
                "esxi_parameters": {
                    "cluster": "vcenter1", 
                    "contrail_vm": {
                        "mgmt_pg": "mgmt-pg", 
                        "mode": "vcenter", 
                        "vmdk": "/root/vmdk/vmdk.tar"
                    }, 
                    "datacenter": "vc_datacenter1", 
                    "datastore": "datastore1", 
                    "name": "10.84.29.27", 
                    "password": "c0ntrail123", 
                    "username": "root", 
                    "validate_certs": false, 
                    "vcenter_server": "server1"
                }
            }, 
            "password": "c0ntrail123", 
            "roles": [
                "contrail-compute"
            ]
        }
    ]
    }
