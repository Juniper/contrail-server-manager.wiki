# Contrail Networking:  
Contrail Networking solution provides all Contrail components excluding orchestrator related enhancements. Customers can use their preferred Orchestrator like Openstack etc to use with Contrail. 

This document explains about how Contrail distributes its networking-only solution and how to use the same to create necessary environment for provisioning it.

## Contrail Components
Typical Contrail setup involves multiple Contrail services. These services are grouped into roles and are as listed below
* Contrail Controller  
Responsible for the routing control plane, configuration management, and the user interface.
Provide APIs to integrate with an orchestration system or a custom user interface.

* Contrail Analytics  
Analytics nodes collect, store, correlate, and analyze information from network elements, virtual or physical. This information includes statistics, logs, events, and errors

* Contrail AnalyticsDB  
Provides Database services to Analytics

* Contrail vRouter  
Responsible for managing the data plane

* Contrail Neutron Plugin  
Contrail's extension to neutron services

Contrail Controller, Contrail Analytics, Contrail AnalyticsDB are distributed as docker containers while vRouter/Neutron-plugin are distributed as deb/rpm packages to facilitate easy integration with the Customer's existing orchestration setup.
 
## Distribution  
Docker Containers, Packages and tools required to provision a Contrail Networking solution is provided as a compressed tarfile named  
```
contrail-networking-docker_<release-version>.tgz 
where   
    "release" specifies the Contrail Release and   
    "version" specifies the Build-ID.
```

## Contents
contrail-networking-docker_\<release-version\>.tgz inturn contains below listed tarfiles which contains the actual packages and sripts.
1. contrail-docker-images_\<release-version\>.tgz
2. contrail-vrouter-packages_\<release-version\>.tgz
3. contrail-neutron-plugin-packages_\<release-version\>.tgz
4. contrail-networking-tools_\<release-version\>.tgz
5. contrail-networking-thirdparty_\<release-version\>.tgz
6. contrail-networking-dependents_\<release-version\>.tgz
7. contrail-openstack-networking-extras_\<release-version\>.tgz

## Contents Explained
#### contrail-docker-images_\<release-version\>.tgz

#### contrail-vrouter-packages_\<release-version\>.tgz
#### contrail-neutron-plugin-packages_\<release-version\>.tgz
#### contrail-networking-tools_\<release-version\>.tgz
#### contrail-networking-thirdparty_\<release-version\>.tgz
#### contrail-networking-dependents_\<release-version\>.tgz
#### contrail-openstack-networking-extras_\<release-version\>.tgz