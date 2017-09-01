This document talks about provisioning just the Contrail Networking docker container components and the customers are expected to bring in their own Openstack solution. We will cover both HA and non-HA provisioning of these networking components)

# Non-HA all in one one using smlite

1. Provision the networking components using the following command

 **`/opt/contrail/contrail-server-manager/provision_container.sh -j <combined.json>`**