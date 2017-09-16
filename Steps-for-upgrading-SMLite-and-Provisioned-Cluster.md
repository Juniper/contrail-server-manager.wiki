1. Install new server-manager-installer

`dpkg -i contrail-server-manager-installer_4.0.1.0-59~newton_all.deb`

2. Goto Installer Directory

`cd /opt/contrail/contrail_server_manager`

3. Install SMlite with following options

`./setup.sh --all --smlite --no-external-repos --hostip=<MGMT-IP-OF-Server-Manager>`

4. Create image.json using following format.

     
    {
    "image": [
        {
            "category": "package",
            "id": "image_contrail_cloud_package_4_0_1_0_59_newton_xenial",
            "parameters": {
                "contrail-container-package": true
            },
            "path": "/root/contrail-cloud-docker_4.0.1.0-59-newton_xenial.tgz",
            "type": "contrail-ubuntu-package",
            "version": "4.0.1.0-59-newton_xenial"
        }
        ]
    }

5. Use following command to add new cloud image to SM database:

`server-manager add image -f image.json`