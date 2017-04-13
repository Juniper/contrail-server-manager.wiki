The following are the steps to manually provision the contrail networking docker container package

Install the docker-engine package. You can follow the steps given in the following page.

    https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository

Get the controller, analytics and analyticsdb container packages by untarring the contrail-networking-docker_4.0.0.0-3056.tgz

    contrail-controller-u14.04-4.0.0.0-3056.tar.gz 
    contrail-analytics-u14.04-4.0.0.0-3056.tar.gz 
    contrail-analyticsdb-u14.04-4.0.0.0-3056.tar.gz

Now docker load the images using the following command
    
    docker load -i /root/contrail-controller-u14.04-4.0.0.0-3056.tar.gz
    docker load -i /root/contrail-analytics-u14.04-4.0.0.0-3056.tar.gz 
    docker load -i /root/contrail-analyticsdb-u14.04-4.0.0.0-3056.tar.gz  

Create the /etc/contrailctl directory and put create the following files

    /etc/contrailctl/controller.conf
    /etc/contrailctl/analytics.conf
    /etc/contrailctl/analyticsdb.conf

## Controller.conf sample

    [GLOBAL]
    enable_webui_service = True
    analyticsdb_list = ['172.16.70.30']
    config_ip = 172.16.70.30
    external_rabbitmq_servers = ['172.16.70.30']
    cloud_orchestrator = openstack
    compute_list = ['172.16.70.30']
    enable_config_service = True
    config_server_list = ['172.16.70.30']
    enable_control_service = True
    controller_list = ['172.16.70.30']
    analytics_list = ['172.16.70.30']
    analytics_ip = 172.16.70.30
    controller_ip = 172.16.70.30
    [KEYSTONE]
    ip = 172.16.70.30
    admin_password = contrail123

