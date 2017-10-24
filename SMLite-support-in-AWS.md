The following wiki documents the steps required to run and provision Contrail components using SMLite in AWS

 # 1. Create the root user
  AWS by default do not have 'root' user access in their machines.
  We need to create the root user by using the following command
   `sudo passwd root`

# 2. Copy the keys in all the target nodes
  a. Login as root and create the key by issuing the 'ssh_keygen' command.

  b. Copy the content of the 'id_rsa.pub'into the ~/.ssh/authorized_keys file of all the target nodes as well
  as the on the node where SMLite is running

  c. You can also use your own mechanism for creating and copying the keys of the root user into the target systems.

# 3. Add the 'auth' section in the combined.json file
      Add the following section under parameters section in either the cluster or server json file

     `"parameters": {
     `"auth": {
                "ssh_private_key_path": "~/.ssh/id_rsa"
            }
      }`
      
# 4. Provision the Contrail components
   Now provision the Contrail components using the following command

   `/opt/contrail/contrail-server-mananger/provision_container.sh -j <path_to_combined.json_file>`
   