OpenStack and Open Baton with Vagrant
-------------------------------------

To setup a OpenStack environment based on VirtualBox follow the tutorial bellow:

**Pre-Requisites**

Be sure to have Vagrant installed in your system, if using debian-based Linux 
distribution just run 

```bash
apt-get install vagrant
```

**Installing Devstack with Vagrant**

Copy the Vagrant file located at the doc/files folder in this repository. Put it 
in a directory and rename ir to Vagrantfile. Name the directory so it can indicated
that there is the place of the Devstack installation.

After that do: 

```bash
vagrant up
```
Once create to access the Virtual Machine do:

```bash
vagrant ssh
```

Make sure that you have the following lines in your local.conf located in the devstack 
root directory:

```
[[local|localrc]]
ADMIN_PASSWORD=secret
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD

HOST_IP=192.168.0.10
ENABLE_HTTPD_MOD_WSGI_SERVICES=False

enable_service neutron
```

Follow the instructions found in the following link: 
[DevStack - Quick Start](https://docs.openstack.org/developer/devstack/)

After the process finishes try to access the Dashboard throug the 80 port. 
The IP configured in the Vagrant file is 192.168.0.10.

**Installing Open Baton**

Copy the Open Baton Vagrant file located at the doc/files folder in this repository. 
Put it in a directory and rename ir to Vagrantfile. Name the directory so it can 
indicated that there is the place of the Devstack installation.

After that do: 

```bash
vagrant up
```
Once create to access the Virtual Machine do:

```bash
vagrant ssh
```

Follow the instructions found in 
[Install Open Baton on Linux](http://openbaton.github.io/documentation/nfvo-installation-deb/)

>Select MySQL as the database and if you have problems with the password, try to set it.

After ending the process you can access the Dashboard in the Host machine through
htp://127.0.0.1:8080 the port was exposed to the host maachine.

In the *Manage PoPs -> PoP Instances* section click in *Register Vim* and enter the 
following information:

```
PoP         Name: Devstack
URL:        http://192.168.0.10:5000/v2.0
Tenant:     admin
User:       admin
password:   secret
type:       openstack
Key Pair:   openbaton
```
