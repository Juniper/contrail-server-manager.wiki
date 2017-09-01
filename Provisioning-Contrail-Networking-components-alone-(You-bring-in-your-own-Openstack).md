This document talks about provisioning just the Contrail Networking docker container components and the customers are expected to bring in their own Openstack solution. We will cover both HA and non-HA provisioning of these networking components)

# 1. Non-HA (all in one node using smlite)

1. Provision the networking components using the following command from the ServeManager node

**`/opt/contrail/contrail-server-manager/provision_container.sh -j <combined.json>`**

# combined.json  

```
   {
  "cluster" : [
        {
            "id": "demo-cluster",
            "parameters" : {
                "domain": "englab.juniper.net",
                "provision": {
                    "openstack":{
                        "external_openstack_ip": "10.102.93.95",
                        "keystone": {
                             "ip": "10.102.93.95",
                             "admin_user": "admin",
                             "admin_password": "<password>"
                         }
                    }
                }
            }
        }
    ],
    "server": [
            {
                "id": "<id>",
                "mac_address": "52:54:00:87:f0:02",
                "ip_address": "10.102.93.80",
                "network" : {
                      "interfaces": [
                        {
                            "ip_address": "10.102.93.80/24",
                            "mac_address": "52:54:00:87:f0:02",
                            "default_gateway": "10.102.93.1",
                            "name": "eth0"
                        }
                    ],
                    "management_interface": "eth0",
                    "provisioning": "kickstart"
                },
                "roles" : ["contrail-analytics", "contrail-analyticsdb", "contrail-controller"],
                "cluster_id": "demo-cluster",
                "subnet_mask": "255.255.255.0",
                "password": "<password>",
                "domain": "englab.juniper.net"
             }
    ],
    "image": [
        {
            "id": "<ID>",
            "category": "package",
            "type": "contrail-ubuntu-package",
            "version": "<version string>",
            "path": "< Path to contrail-networking-docker tgz>",
            "parameters": {
                "openstack_sku": "mitaka"
            }
        }
    ]
}
```
# 2. Non-HA (ServerManager in a separate node and networking components in a different node node)

a. Add the cluster using the command
  **`server-manager add cluster -f <path_to_cluster_json_file>`**
# cluster.json
```
    
    "cluster" : [
        {
            "id": "<id>",
            "parameters" : {
                "domain": "englab.juniper.net",
                "provision": {
                    "openstack":{
                        "external_openstack_ip": "10.102.93.95",
                        "keystone": {
                             "ip": "10.102.93.95",
                             "admin_user": "admin",
                             "admin_password": "<password>"
                         }
                    }
                }
            }
        }
    ]
}
```
b. Add the severs using the command
**`server-manager add server -f <path_to_serer_json_file>`**
# server.json
```
{
"server": [
            {
                "id": "<id>",
                "mac_address": "52:54:00:87:f0:02",
                "ip_address": "10.102.93.80",
                "network" : {
                      "interfaces": [
                        {
                            "ip_address": "10.102.93.80/24",
                            "mac_address": "52:54:00:87:f0:02",
                            "default_gateway": "10.102.93.1",
                            "name": "eth0"
                        }
                    ],
                    "management_interface": "eth0",
                    "provisioning": "kickstart"
                },
                "roles" : ["contrail-analytics", "contrail-analyticsdb", "contrail-controller"],
                "cluster_id": "demo-cluster",
                "subnet_mask": "255.255.255.0",
                "password": "<password",
                "domain": "englab.juniper.net"
             }
]
}
```
c. Add the networking docker image using the following command
**`server-manager add image -f <path_to_image_json_file>`**
# image.json
```
{
    "image": [
        {
            "id": "<ID",
            "category": "package",
            "type": "contrail-ubuntu-package",
            "version": "contrail-networking-docker-4-0-0-14",
            "path": "<path_to_networking_docker_tgz_file>",
            "parameters": {
                "openstack_sku": "mitaka"
            }
        }
    ]
}
```
d. Provision the image using the command
**`server-manager provision --cluster_id <cluster_id> <image_id_to_be_provisioned>`**