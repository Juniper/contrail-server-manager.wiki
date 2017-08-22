Below is a sample cluster json file. 
There is provision for using standard switch or DVS for control_data, interface, mgmt interface. Standard switch config is specified at the server level. 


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

