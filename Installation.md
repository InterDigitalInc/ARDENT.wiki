- [Installation](#installation)
  * [Compilation Instructions](#compilation-instructions)
- [Configuration](#configuration)
  * [Systemd Unit](#systemd-unit)
  * [Import Database Schema](#import-database-schema)
- [Execution](#execution)
- [Execution in LXD Container](#execution-in-lxd-container)

# Installation

## Compilation Instructions

Following steps include cloning ARDENT application code and then compiling it.

1. Clone ARDENT repository using following command.

```bash
~$ git clone https://kopsvas19p.interdigital.com/robitzsx/ardent /usr/local/src/ardent
```

2. Move to ardent command folder (`ardent/cmd/ardent`) and build the code.

```bash
/usr/local/src/ardent/cmd/ardent/$ go build
```

Note, no manual installation is required for these GO packages. As a part of compilation process, these packages will be downloaded by GO itself. Versions mentioned against these packages are the latest release versions at this moment. To ensure that the packages from these specific versions are used during compilation, GO's Modules (dependency management feature of GO) are being used.

* gorilla/mux: v1.7.2

  gorilla/mux package implements a request router and dispatcher for matching incoming requests to their respective handler.

* go-sql-driver/mysql: v1.4.1

  mysql package provides a MySQL driver for Go's database/sql package.

* go-yaml: v2.2.2

  yaml package enables Go programs to comfortably encode and decode YAML values.

* sirupsen/logrus: v1.4.2

  Logrus is a structured logger for Go (golang), completely API compatible with the standard library logger.

Once build is successful, "ardent" binary will be placed in the current directory. When compiling code for the first time on build machine, all the required GO dependencies will be downloaded and it may take some time. Subsequent compilations will be relatively fast.

# Configuration

## Systemd Unit

In order to run ARDENT as a systemd unit create an `ardent.service` file in `/lib/systemd/system` and let ARDENT start after the networking target has been reached:

```systemd
[Unit]
Description=ARDENT
After=mysql.service

[Service]
WorkingDirectory=/usr/local/src/ardent/cmd/ardent/
ExecStart=/usr/local/src/ardent/cmd/ardent/ardent -mysqlusr=root -mysqlpwd=ide15 -loglevel=DEBUG -dbname=<DB_NAME> -restip=<ARDENT_IP> -restport=8080 -mysqlserverip=<MYSQL_IP>

[Install]
WantedBy=network.target
```

where
- `<DB_NAME>` is the name of database created for ARDENT
- `<ARDENT_IP>` is the IP address of where ARDENT is running. In an LXC-based set-up this is the IP address of the ARDENT container
- `<MYSQL_IP>` is the IP address of where the MySQL server is running. In an LXC-based set-up this is the IP address of the host where the LXC containers are running. 

Now enable the unit to make it start at boot:

```bash
~$ systemctl enable ardent.service
```

## Import Database Schema

The git repository provides the MySQL schema for the ARDENT. To import the schema run:

```
~/ardent$ mysql -u root -p ardent < util/mysql-schema.sql
```

**Note**: The schema is written for a database called `ardent`. If the database name is different copy the schema to a new file and change the database name before importing it:

```bash
cp util/mysql-schema.sql /tmp/mysql-schema.sql
sed -i "s/ardent/<DB_NAME>/g" /tmp/mysql-schema.sql
```

where `<DB_NAME>` is the name of the database you have created.

# Execution

ARDENT application can be executed as follows:

```
./ardent -mysqlusr=<mysql-user> -mysqlpwd=<mysql-password> -mysqlserverip=<mysql-server-ip> -dbname=<database-name>
```

Where "mysqlusr", "mysqlpwd", "mysqlserverip" and "dbname" are mandatory flags. Apart from these flags, user can also provide optional flags like "restip", "restport" and "loglevel". 

For more details, use ardent help.

```
./ardent --help
```

# Execution in LXD Container

To execute ARDENT in a container, following should be there in the container:

1. ARDENT binary
2. "heat" directory
3. Infra descriptor definitions file (infra-descriptor-definitions.yml)

Also, OpenStack CLI should be installed on it using following commands:

```
~$ apt install python-dev python-pip
~$ pip install python-openstackclient
~$ pip install python-heatclient
``` 

Command to execute ARDENT in a container:

```
./ardent -mysqlusr=<mysql-user> -mysqlpwd=<mysql-password> -mysqlserverip=<mysql-server-ip> -dbname=<database-name> -restip=<listening-ip> -restport=<listening-port> -heatdir=<path to heat dir> -descdefinition=<path to infra descriptor definition file>
```
Where "restip" and "restport" are listening IP address and port for ARDENT, "heatdir" is path to heat directory and "descdefinition" is path to infra descriptor definitions file (infra-descriptor-definitions.yml).
