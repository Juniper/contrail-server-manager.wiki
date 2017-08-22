Below is the image json for vcenter-orchestrator mode provisioning:

    {
    "image": [
        {   
            "category": "package",
            "id": "contrail_vc_orch",
            "path": "/root/contrail-vcenter-docker_4.0.1.0-34_trusty.tgz",
            "type": "contrail-ubuntu-package",
            "parameters": {"openstack_sku": "vcenter"},
            "version": "4.0.1-34"
        }
    ]
    }

Below is the cluster json sample

    {
    "cluster": [
        {
            "id": "cluster-esxi-new", 
            "parameters": {
                "provision": {
                    "contrail": {
                    }, 
                    "contrail_4": {
                        "cloud_orchestrator": "vcenter", 
                        "vcenter_servers": [
                            {
                                "server1": {
                                    "datacenters": {
                                        "kp_datacenter11": {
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
                                                        "kp_cluster11", 
                                                        "kp_cluster12"
                                                    ], 
                                                    "dv_port_group": {
                                                        "dv_portgroup_name": "vm_dvs_pg2", 
                                                        "number_of_ports": "3"
                                                    }, 
                                                    "dv_switch_name": "vm_dvs2", 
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
                    }
                }
            }
        }
    ]
    }