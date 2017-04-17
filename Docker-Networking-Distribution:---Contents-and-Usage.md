### Table of Contents  

1. [Contrail Networking](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution:---Contents-and-Usage#contrail-networking)  
2. [Contrail Components](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#contrail-components)
3. [Distribution](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#distribution)
4. [Contents](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#contents)
5. [Contents Explained](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#contents-explained)
6. [Setup Environment](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#setup-environment)  
    6.1 > [Docker Containers](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#docker-containers)  
    6.2 > [Package Repo](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#package-repo)  
    6.3 > [Contrail Tools](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#contrail-tools)    


# Contrail Networking  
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
Docker Containers, Packages and tools required to provision the Contrail Networking solution is provided as a compressed tarfile named  
```
contrail-networking-docker_<release-version>.tgz 
where   
    "release" specifies the Contrail Release and   
    "version" specifies the Build-ID.
eg: contrail-networking-docker_4.0.0.0-1234.tgz

```

## Contents

contrail-networking-docker_\<release-version\>.tgz inturn contains below listed tarfiles which contains the actual packages and scripts.

##### Ubuntu Platform
1. contrail-docker-images_\<release-version\>.tgz
2. contrail-vrouter-packages_\<release-version\>.tgz
3. contrail-neutron-plugin-packages_\<release-version\>.tgz
4. contrail-networking-tools_\<release-version\>.tgz
5. contrail-networking-thirdparty_\<release-version\>.tgz
6. contrail-networking-dependents_\<release-version\>.tgz
7. contrail-openstack-networking-extras_\<release-version\>.tgz

##### Redhat Platform
1. contrail-docker-images_\<release-version\>.tgz
2. contrail-vrouter-packages_\<release-version\>.tgz
3. contrail-neutron-plugin-packages_\<release-version\>.tgz
4. contrail-networking-tools_\<release-version\>.tgz
5. contrail-networking-thirdparty_\<release-version\>.tgz
6. contrail-openstack-networking-extras_\<release-version\>.tgz

Note: For Redhat platform, contrail-networking-dependents is not packaged as the upstream Redhat packages are distributed through Redhat Portal subscription.

## Contents Explained
#### contrail-docker-images_\<release-version\>.tgz
Contains Docker containers for each Contrail Component. These Docker containers are preinstalled with required Contrail packages.  

#### contrail-vrouter-packages_\<release-version\>.tgz
Contains Contrail packages (deb/rpm) required for installing `Contrail vRouter`.  

#### contrail-neutron-plugin-packages_\<release-version\>.tgz
Contains Contrail packages (deb/rpm) required for installing `Contrail Neutron plugin` in an existing neutron server  

#### contrail-networking-tools_\<release-version\>.tgz  
Contains Ansible scripts and other tools required for provisioning Contrail Components   

#### contrail-networking-thirdparty_\<release-version\>.tgz
Contains Contrail built third party packages which are usually not available in the Upstream deb/rpm repos. These includes Contrail patched upstream packages as well. 

#### contrail-networking-dependents_\<release-version\>.tgz  
Contains deb/rpm upstream packages required to satisfy package decencies of Contrail packages its dependent packages.  

#### contrail-openstack-networking-extras_\<release-version\>.tgz  
Contains deb/rpm from Openstack packages which are required for Contrail installation. 
Note:  
In a typical Networking Only solution these packages are provided by Customer and hence its optional.
Packages provided in this tarfile could be used as a reference.

## Setup Environment
This section explains about the necessary environment required for provisioning Contrail components.  
#### Docker Containers  

Contrail Controller, Contrail Analytics, Contrail AnalyticsDB are provided as Docker containers images. These Docker Containers images are preinstalled with necessary deb/rpm packages and can be started using docker commands. 
Copy below tarfile to the target node and provision as explained in the [Provisioning Section](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage/_edit#provisioning)  
```
contrail-docker-images_<release-version>.tgz
```

#### Package Repo    
Since Contrail Networking assumes using Customer provided Orchestrator, Contrail vRouter has to be installed on the pre provisioned `Compute Node` node where nova-compute runs while Contrail Neutron Plugin gets installed in the `Controller Node` where Neutron server runs.  

To Install these two components (`Contrail vRouter`, `Contrail Neutron Plugin`), A package repo needs to be setup with below given list of tarfiles. This package repo can be placed in one of the lab server and the target nodes can have the reference to this repo so the packages can be automatically downloaded during installation.

```
Ubuntu:
contrail-vrouter-packages_<release-version>.tgz
contrail-neutron-plugin-packages_<release-version>.tgz
contrail-networking-thirdparty_<release-version>.tgz
contrail-networking-dependents_<release-version>.tgz
```

```
Redhat:
contrail-vrouter-packages_<release-version>.tgz
contrail-neutron-plugin-packages_<release-version>.tgz
contrail-networking-thirdparty_<release-version>.tgz

Note:  
contrail-networking-dependents_<release-version>.tgz is not distributed by Contrail.  
User have to register each target nodes to Redhat Portal subscription and enable below listed Redhat Repos.
* rhel-7-server-rpms
* rhel-7-server-extras-rpms
* rhel-7-server-openstack-<rhosp-release-version>-rpms
```
where `rhosp-release-version` specifies the Redhat Openstack Platform Version.  
For instance, Repo name for RHOSP10 is `rhel-7-server-openstack-10-rpms`  
Also refer to [Subscribe a system to the Redhat Customer Portal](https://access.redhat.com/solutions/253273) for further help on registering target nodes with Redhat subscription.  
  
###### Repo Creation
Untar all four tarfiles as shown in [Package Repo](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution%3A---Contents-and-Usage#package-repo) into a directory say /root/contrail-install-repo/\<release-version\>/

###### Debian Packages  
Using tools like [reprepro](http://manpages.ubuntu.com/manpages/trusty/man1/reprepro.1.html) create the directory /root/contrail-install-repo/\<release-version\> as a debian repo.

```
Example:
cd /root/contrail-install-repo && reprepro includedeb contrail /root/contrail-install-repo/<release-version>/*.deb 
```

###### RPM Packages  
Using tools like [createrepo](http://yum.baseurl.org/wiki/RepoCreate) tool, covert the directory /root/contrail-install-repo/\<release-version\> as an yum repo
```
createrepo /root/contrail-install-repo/<release-version>
``` 

Note:
Above repos needs to be hosted in an `HTTP Server` so that the target nodes can access them  
Refer to [Setup Http Server using nginx](https://wiki.archlinux.org/index.php/nginx) to setup an `HTTP Server`.
Python provides a simple/quick means to create an `HTTP Server` which can be used if a few target nodes are involved
```
cd /root/contrail-install-repo/ && python -m SimpleHTTPServer 8090 &
```

##### Repo Configuration at the Target Nodes
Repos Created during [Repo Creation](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution:---Contents-and-Usage#repo-creation) needs to be configured in Target nodes.

###### Debian Repo Configuration 
Create a repo file under `/etc/apt/sources.list.d/contrail.list` with repo config as shown below and   
run `apt-get update`  

```
deb [arch=amd64] <Your Repo Server/<path> <repo-name> <component-name>
```

If you followed creation as specified in [Repo Creation](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution:---Contents-and-Usage#repo-creation) using `reprepro` tool then, your repo config would look like
```
deb [arch=amd64] <Your Repo Server>/<release-version> contrail main
```

After adding repo config, execute below command so apt will resync packages indexes from sources.  
```
apt-get update
```

###### Debian Repo Pinning
To ensure packages provided by Contrail to get highest preference, add repo pinning as shown below  
```
cat /etc/apt/preferences.d/contrail_repo_preferences
Package: *
Pin: release n=contrail
Pin-Priority: 999

Package: *
Pin: release o=Debian
Pin-Priority: -10
```  

where
`contrail` specifies the repo name used during creating the repo


After adding repo pinning, execute below command so apt will resync packages indexes from sources.  
```
apt-get update
```


##### RPM
Create a repo file say `/etc/yum.repos.d/contrail.repo` in each target nodes with below contents

```  
[contrail_install_repo]
name=contrail_install_repo
baseurl=http://<your-repo-server-address>/<release-version>
enabled=1
priority=1
gpgcheck=0

where http://<your-repo-server-address>/<release-version> is just an example and it depends on how the yum repo was setup. 
Also priority=1 is to ensure Contrail provided packages are given highest preference.

```  

After creating the repo file, execute below command so yum will resync its package indexes  
```
yum clean all && yum clean expire-cache
```

Install `yum-plugin-priorities` package so `priority=1` specified in the repo config is effective.
```
yum install -y yum-plugin-priorities
``` 
  
Execute below command to let yum to resync its package indexes once again.
```
yum clean all && yum clean expire-cache
```

#### Contrail Tools  
**To Be Updated**

## Provisioning  
Once the package repo is created properly apt/yum should be able to download the contrail packages and its dependencies automatically during installation.   
Please follow below documentation to install and provision each Contrail components  

[Provision Contrail Components Manually](https://github.com/Juniper/contrail-server-manager/wiki/Manually-provisioning-contrail-networking-docker-container-package)