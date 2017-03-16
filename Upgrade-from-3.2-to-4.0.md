The following procedure lists the steps for upgrading contrail cloud running 3.2 code to 4.0. The services and roles referred in this document may be running in separate nodes. User is expected to execute commands in nodes running the respective roles/services.

1. Stop the following services: supervisor-analytics, supervisor-support-service, supervisor-database, contrail-database, supervisor-webui, supervisor-config, supervisor-control, haproxy, redis-server, memcached, neutron-server,  zookeeper. e.g
         `service supervisor-analytics stop`
2. kill epmd process
3. Verify none of the services above are running
4. Prepare cluster.json and server.json as required for 4.0 SM provisioning and provision the cluster
5. On 3.2 config node edit cassandra config file (/etc/cassandra/cassandra.yaml), change listen port from 9160 to 29160 and start the service
         `rpc_port: 29160`
6. Connect to controller container, edit /usr/lib/python2.7/dist-packages/contrail_issu/issu_contrail_config.py, update cassandra server list like below. old_cassandra_address_list is 3.2 server cassandra ip/port.
        `'old_cassandra_address_list': '192.168.100.102:29160',
        'new_cassandra_address_list': '10.84.5.236:9161’,`
7. run cassandra sync between old and new config node, by excuting following command
        `contrail-issu-pre-sync`
8. shutdown the cassandra service in 3.2 controller
9. The guest VMs will be in SHUTOFF state, start the guest vm instances using command below:
        `nova start <instance_name>`


