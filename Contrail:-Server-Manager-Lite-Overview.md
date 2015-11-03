## Server Manager Lite Overview
Server Manager Lite is a new interface to Server Manager. Except for reimage, rest of the functionality is the same as Server Manager.  

SM-lite is developed with the intent of replacing fab provisioning.
SM-lite use cases are -
* Faster deployment of contrail provisioning for POC
* CI Sanity using SM provisioning
* Contrail package daily build sanity
* Developers to do faster implementation of contrail provisioning in local environment

User can choose any server/node to install SM Lite. There are multiple options to run SM Lite as given below.
User might have - 
* a single node (or VM) to provision contrail, then user installs the SM Lite on the same node and perform contrail provisioning.
* a seperate node (or VM) to install SM Lite, and provision contrail with the rest of nodes.
* choose a node (or VM) which might have contrail roles to install SM Lite (typically config node)

## SM installer
Use regular contrail-server-manager-installer debian package. 
Example package is contrail-server-manager-installer_2.22~juno_all.deb

**`dpkg –i _<contrail-server-manager-installer_2.22~juno_all.deb>_`**

### SM-Lite install/provision
Help:
`/opt/contrail/contrail_server_manager/provision.sh -h`
        `-h --help`
        `-c|--contrail-package <pkg>`
        `-t|--testbed <testbed.py>`
        `-cid|--cluster-id <cluster-id>`
        `-ni|--no-install-sm-lite`

_-ni option is used in case of reprovision of existing cluster, or create a new cluser, or upgrade an existing cluster with different version._

**/opt/contrail/contrail_server_manager/provision.sh  -t _<testbed.py>_ –c _<contrail-install-packages_2.22~juno_all.deb>_ –cid _<mycluster>_**

provision.sh tool tasks are -
1. Install sm-lite (includes sm client, sm webui, sm monitoring/inventory)
2. Prepare testbed.py specified cluster for contrail provision
3. Convert testbed.py details into server manager objects
4. Issue contrail provision using server-manager client cli

## Server Manager client
Server Manager client includes an additional wrapper tool to privision via testbed.py.

`/opt/contrail/server_manager/client/provision.sh -h`
        `-h --help`
        `-c|--contrail-package <pkg>`
        `-t|--testbed <testbed.py>`
        `-cid|--cluster-id <cluster-id>`

Server Manager client also supports in .tgz, where user untar the client utility and use provision.sh tool to provision testbed.py specified cluster.