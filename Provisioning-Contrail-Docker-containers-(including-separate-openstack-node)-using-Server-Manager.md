# Introduction

This documents describes step by step instructions to provision contrail docker containers using server manager. The following steps are covered as part of the end-to-end deployment process. Some of the steps are needed to be done only once, some other steps would need to be repeated for every new provisioning and there are certain manual steps described below, which are primarily to work around issues present, which would be addressed either as part of bug fixes available in later builds or changes to the deployment process itself.

1. Installing Server Manager
2. Creating objects - clusters, servers, images, containers - in server manager database, using SM rest api calls.
3. Preparing target systems for provisioning
4. Provisioning Openstack cluster
5. Provisioning contrail docker containers

# Part 1: Installing Server Manager

Installing contrail server manager can be accomplished using standard SM installation process on a server running Ubuntu distribution of linux. There are couple additional manual steps (steps 2 and 5 below) needed to work around [bug 1656427] (https://bugs.launchpad.net/juniperopenstack/+bug/1656427) with docker port number as described below.

1. First install the Server Manager installer wrapper package which is of the form contrail-server-manager-installer_[version~sku].deb
**`dpkg -i contrail-server-manager-installer_[version~sku].deb`**

2. Now go to the install directory, /opt/contrail/contrail_server_manager, that has been created and modify the install script, setup.sh, to **change the docker port from 5100 to 5000** before initiating install command

3. Install server manager using the following command:
**`cd /opt/contrail/contrail_server_manager/; ./setup.sh --all --hostip=[IP Address of SM]`**
This will install server manager and all its dependent packages including docker-engine and cobbler.

4. After the install completes, modify the dhcp template located at /etc/cobbler/dhcp.template to have the details of the subnet you are trying to reimage/provision including DNS details. Please note: the container hosts are expected to have internet connectivity to launch the containers as of now.

5. In the file /opt/contrail/server_manager/sm-config.ini port 5100 has to be changed to 5000

6. Now you can start server manager process
**`service contrail-server-manager start`**

For further details about installing Server Manager please refer to the Server Manager Install documentation here:
[Server Manager Install] (http://www.juniper.net/techpubs/en_US/contrail3.0/topics/task/installation/install-server-manager-vnc.html#jd0e93)

This will complete the server manager installation and we are ready to start using server-manager commands to proceed with container provisioning.

# Part 2: Creating objects

Once server manager is installed, create objects in SM database using following steps. For example purpose, we will use 2 node target system, where on one node we install openstack components (configured as a separate cluster with openstack role only) and on the other node (configured as container cluster with controller, analytics, analyticsDB, and agent container roles), we install all contrail containers. 

Sample JSONs for all the below objects can be found here: [Sample JSONs](https://github.com/Juniper/contrail-server-manager/wiki/Sample-JSONS-for-Contrail-Container-Provisioning-using-SM)

1. Configure different images needed for reimaging and provisioning purpose as follows:

        i. Add Ubuntu Image from JSON (Used for reimaging).

        **`server-manager add image –f image.json-ubuntu-14.04.04`**

        ii. Add Contrail Debian Image from JSON (Used for provisioning the openstack cluster)

        **`server-manager add image –f contrail_image.json`**

        Change quantum_port to 9696 in init.pp (https://github.com/Juniper/contrail-puppet/blob/master/contrail/environment/modules/contrail/manifests/init.pp#L642) (due to ha proxy not running on the openstack node - This bug has been fixed and merged, but fix is not available in 3027 yet - should be available in next build. Once we have build with fix, this manual step is not needed).

        This should be same version as containers (Used for provisioning the contrail containers cluster)

        iii. Add Contrail Containers from JSON (Used for provisioning the contrail containers cluster)

        **`server-manager add image –f contrail_containers.json`**

        This should be same version as contrail debian package

2. Configure Openstack cluster and server

        **`server-manager add cluster -f openstack_cluster.json`**

        Please note the keystone admin password if generated.

        **`server-manager add server -f openstack_server.json`**

3. Configure container cluster and server

        **`server-manager add cluster -f contrail_cluster.json`**

        Please plugin the previously noted keystone admin password in the indicated locations in the sample contrail_cluster.json.

        **`server-manager add server -f contrail_server.json`**

# Part 3: Preparing target systems for provisioning

This would involve reimaging the target systems (both openstack server and contrail server) with base Ubuntu OS. Please use following steps to accomplish this.

        i. **`server-manager reimage --server_id openstack_server ubuntu_image`**

        ii. **`server-manager reimage --server_id contrail_server ubuntu_image`**

        iii. Manually login to the nodes using SSH if the SSH keys need to be cleared up.

# Part 4: Provisioning Openstack cluster

        Use following command to provision openstack server/cluster.

        i. **`server-manager provision —cluster_id openstack_cluster contrail_image_mainline_3023`**

        ii. After Openstack cluster finishes provision, following steps are needed to workaround [bug 1655789] (https://bugs.launchpad.net/juniperopenstack/+bug/1655789):

        **`openstack-config --set /etc/nova/nova.conf neutron url http://[Openstack IP]:9696`**

        **`service nova-api restart`**

# Part 5: Provisioning contrail docker containers cluster

        Use following command to provision contrail docker containers server/cluster.

        i. **`server-manager provision —cluster_id docker_cluster mainline-3023`**

        ii. After both openstack and contrail docker container clusters are provisioned, the following steps are needed to configure nova-compute, on the agent host.

                **populate sm.list with entries pointing to contrail-install-package repo on SM and do apt-get update, apt-get install  nova-compute contrail-setup**

                **`ln -sf /bin/true /sbin/chkconfig`**

                mkdir -p /etc/contrail

                add the following content to new file /etc/contrail/ctrl-details:

                export SERVICE_TOKEN=[service token from openstack cluster]
                export AUTH_PROTOCOL=http
                export QUANTUM_PROTOCOL=http
                export ADMIN_TOKEN=[keystone admin password from openstack cluster]
                export CONTROLLER=[Openstack IP Address]
                export AMQP_SERVER=[Openstack IP Address]
                export HYPERVISOR=libvirt
                export NOVA_PASSWORD=[keystone admin password from openstack cluster]
                export NEUTRON_PASSWORD=[keystone admin password from openstack cluster]
                export SERVICE_TENANT_NAME=services
                export KEYSTONE_VERSION=v2.0
                export REGION_NAME=[Region name]
                export QUANTUM=[Openstack IP Address]
                export QUANTUM_PORT=9696
                export COMPUTE=[Compute Agent IP Address]
                export SELF_MGMT_IP=[Management IP Address of agent host]
                export CONTROLLER_MGMT=[Openstack IP Address]

                **`source /etc/contrail/ctrl-details`**

                **`execute /opt/contrail/bin/compute-server-setup.sh`**

                **`openstack-config --set /etc/nova/nova.conf neutron project_name services`**

                **`openstack-config --set /etc/nova/nova.conf neutron admin_tenant_name services`**

                **`openstack-config --set /etc/nova/nova.conf oslo_messaging_rabbit rabbit_hosts [Rabbit Host IP]:5672`**

                Note: Rabbit Host is usually the controller container host IP

                **`service nova-compute restart`**

                **Copy /usr/bin/vrouter-port-control from the agent container to the compete host at /usr/bin/**. Because vrouter-port-control is used by python-nova package https://github.com/openstack/nova/blob/master/nova/virt/libvirt/vif.py#L776, however the script is packaged as part of contrail-grouter-agent. Comment out lines 18 and 19, which is unnecessary (import of vnc_api)

                docker cp agent:/usr/bin/vrouter-port-control /usr/bin/vrouter-port-control

                Delete lines 18 and 19 in /usr/bin/vrouter-port-control

                **Add cgroup_device_acl in the /etc/libvirt/qemu.conf** following are the contents:

                cgroup_device_acl = [
                        "/dev/null", "/dev/full", "/dev/zero",
                        "/dev/random", "/dev/urandom",
                        "/dev/ptmx", "/dev/kvm", "/dev/kqemu",
                        "/dev/rtc", "/dev/hpet","/dev/net/tun",
                ]

                **`service libvirt-bin restart`**

Provisioning is now complete. You can confirm this by creating VN and spawning VMs from the openstack node.