- [Prerequisites](#prerequisites)
- [Go](#go)
  * [Installation](#installation)
  * [Set up Go environment](#set-up-go-environment)
  * [Verify Installation](#verify-installation)
  * [For more information, check the following link:](#for-more-information--check-the-following-link-)
- [MySQL](#mysql)
  * [Installation](#installation-1)
  * [Create ARDENT Database](#create-ardent-database)
  * [Configure Database for Remote Access](#configure-database-for-remote-access)
- [OpenStack CLI Client](#openstack-cli-client)
- [Multi-site Deployments](#multi-site-deployments)
  * [Install LXD](#install-lxd)
  * [Create Container for ARDENT](#create-container-for-ardent)
  * [OpenVPN inside Container](#openvpn-inside-the-ardent-container)
  * [Shared Folder](#shared-folder)

# Prerequisites

Following Operating System and GO language versions are being used for this development. Therefore, build machine should be prepared using these versions.

- Operating system: Ubuntu 18.04 64 bit

# Go

## Installation
Following are the steps to install go version go1.12.5 linux/amd64 on Ubuntu 18.04 64 bit machine:

Download the archive go1.12.5.linux-amd64.tar.gz.

```
wget https://dl.google.com/go/go1.12.5.linux-amd64.tar.gz
```

Extract go1.12.5.linux-amd64.tar.gz into /usr/local, creating a Go tree in /usr/local/go.

```
tar -C /usr/local -xzf go1.12.5.linux-amd64.tar.gz
```

## Set up Go environment

Add the following lines to the $HOME/.profile and source $HOME/.profile

```
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```

## Verify Installation

```
go version
```

## For more information, check the following link:

```
https://golang.org/doc/install
```

# MySQL

## Installation

Before executing ARDENT application, it is assumed that MySQL is installed on the machine and ardent database is created. Configure the environment to allow an unmanned installation of MySQL:

```
~$ debconf-set-selections <<< 'mysql-server mysql-server/root_password password ide15'
~$ debconf-set-selections <<< 'mysql-server mysql-server/root_password_again password ide15'
~$ apt-get install mysql-server
```

If you prefer a password different than `ide15` change the value of the two `debconf-set-selections` lines.

## Create ARDENT Database

Next, create the ARDENT database and import the schema:

```
~$ mysqladmin -u root -p create ardent
```

## Configure Database for Remote Access
Assuming the database is called _ardent_:
Change the bind-address to accept any network connection from 127.0.0.1 to 0.0.0.0 as follows
```
sudo <editor> /etc/mysql/mysql.conf.d/mysqld.cnf
...
bind-address		= 0.0.0.0
```
Restart the mysql service, and make sure it comes up ok

```
sudo systemctl restart mysql
sudo systemctl status mysql
```
We need to grant permission to specific remote users to be able to access the database securely. This can be achieved as follows:

```
mysql -u root -p ardent
Enter password:
mysql> GRANT ALL ON <DATABASE>.* TO <USER>@'%' IDENTIFIED BY '<PASSWORD>';
```

where 
- `<DATABASE>` is the name of the database
- `<USER>` is the user name for which the access should be granted (i.e. `root` in this howto)
- `<PASSWORD>` is the password set above when installing mysql-server (i.e. `ide`)

You can log in from a remote location by the following command:

```
mysql -u root -h <database server ip> -p ardent
Enter password:
```

# OpenStack CLI Client

```
~$ apt install python3-dev python3-pip
~$ pip3 install python-openstackclient
~$ pip3 install python-heatclient
```

# Multi-site Deployments

## Install LXD
Install the latest stable version for your the LTS release you are on. With Ubuntu 18.04 LTS this is currently v 3.0.3
```
#!/bin/bash
set -euo pipefail

# variables
TRUST_PASSWD=ide15
BRIDGE_LXD=br-lxd0

apt-get install lxd lxd-client -y
brctl addbr $BRIDGE_LXD
lxd init --auto --network-address=0.0.0.0 --trust-password $TRUST_PASSWD --storage-backend=btrfs
```

## Create Container for ARDENT

To create a base ubuntu 18.04 amd64 image:
```
lxc launch ubuntu:18.04/amd64 <container name>
```
To pull a file from the container, use:
```
lxc file pull <container name>/file/location .
```
To push one, use:
```
lxc file push <local file path> <container name>/file/location
```
To enter the container:
```
lxc exec <container name> -- /bin/bash
```
Inside the container, most of the commands are same as in a standard ubuntu installation, and you can install/update packages, setup ssh...

## OpenVPN Inside the ARDENT Container

First install OpenVPN:

```
~/ardent-container$ apt-get install openvpn
```

Please see [OpenVPN Readme](https://github.com/OpenVPN/openvpn/blob/master/distro/systemd/README.systemd) file for a more in-depth description

Place all .key, .crt and .conf files into `/etc/openvpn/client`. OpenVPN will automatically connect to the VPN server. Just make sure the .conf has absolute or correct relative paths to the .key and .crt files.

To start the vpn connection (assuming we have a client.conf file):

```bash
root@ardent:/etc/openvpn/client# openvpn --config client.conf
```

As we have placed the configuration files in the client directory, we need to edit the 
`/lib/systemd/system/openvpn-client@.service` file to comment out (with a #) or remove the line

```
LimitNProc=10
```

This line limits the openvpn processes to 10, which may cause it to malfunction
For auto-start:

```bash
systemctl enable openvpn-client@$CONFIGNAME
```

`$CONFIGNAME` is the name of the configuration file we are using, in the case above, client(.conf NOT USED)
start the vpn:

```bash
systemctl start openvpn-client@$CONFIGNAME
```

verify that the service has started ok

```bash
systemctl status openvpn-client@$CONFIGNAME
```

you can also try to ping the openstack controller to make sure everything works fine

## Shared Folder

First, create a folder on the host which will serve as the folder to be shared with containers:

```bash
ardent-host~/$ mkdir /media/lxd-shared
```

Next, attached this folder to the container and point to where the files should appear. In that cases here directly within /root:

```bash
ardent-host/$ lxc config device add <CONTAINER_NAME> <FOLDER_DESCRIPTION> disk source=/media/lxd-shared/ path=/root/
```

Note, `<FOLDER_DESCRIPTION>` is an arbitrary string for the config file and does not need to match an of the folder names.