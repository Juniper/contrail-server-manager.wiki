cd /opt/contrail/contrail_server_manager

./setup.sh --all --smlite --no-external-repos --hostip=10.87.141.120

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

server-manager add image -f image.json