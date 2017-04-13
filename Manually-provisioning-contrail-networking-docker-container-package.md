The following are the steps to manually provision the contrail networking docker container package

1. Install the docker-engine package. You can follow the steps given in the following page.
   https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository

2. Get the controller, analytics and analyticsdb container packages by untarring the contrail-networking-
   docker_4.0.0.0-3056.tgz
   contrail-controller-u14.04-4.0.0.0-3056.tar.gz 
   contrail-analytics-u14.04-4.0.0.0-3056.tar.gz 
   contrail-analyticsdb-u14.04-4.0.0.0-3056.tar.gz

3. Now docker load the images using the following command
    
     docker load -i /root/contrail-controller-u14.04-4.0.0.0-3056.tar.gz
     docker load -i /root/contrail-analytics-u14.04-4.0.0.0-3056.tar.gz 
     docker load -i /root/contrail-analyticsdb-u14.04-4.0.0.0-3056.tar.gz  
