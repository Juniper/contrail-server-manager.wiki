    from fabric.api import env

    #Management ip addresses of hosts in the cluster
    host1 = 'root@<Mgmt IP Address>'

    #External routers if any
    #for eg.
    #ext_routers = [('mx1', '10.204.216.253')]
    ext_routers = []

    #Autonomous system number
    router_asn = 64512

    #Host from which the fab commands are triggered to install and provision
    host_build = 'root@<Mgmt IP Address>'

    #Role definition of the hosts.
    env.roledefs = {
        'all': [host1],
        'contrail-controller': [host1],
        'openstack': [host1],
        'contrail-compute': [host1],
        'contrail-analytics': [host1],
        'contrail-analyticsdb': [host1],
        'build': [host_build],
    }

    #Hostnames
    env.hostnames = {
        # for multi node setup, add comma separated values of hostnames (within quotes)
        'all': ['<hostname of node>']
    }

    # Passwords of each host
    # for passwordless login's no need to set env.passwords,
    # instead populate env.key_filename in testbed.py with public key.
    env.passwords = {
        host1: '<Password value>',
        host_build: '<Password value>',
    }
    # The default WebUI password is the same as keystone admin password
    # You can modify it as follows:
    # env.keystone = {
    #     'admin_password': '<Password value>'
    # }

    # SSH Public key file path for passwordless logins
    # if env.passwords is not specified.
    #env.key_filename = '/root/.ssh/id_rsa.pub'

    #For reimage purpose
    env.ostypes = {
        host1:'ubuntu',
    }

    env.kernel_upgrade=False
    env.openstack = {
        'manage_amqp': "true"
    }