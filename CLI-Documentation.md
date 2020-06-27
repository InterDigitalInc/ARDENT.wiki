- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)

# Installation

To install the ARDENT CLI invoke `install.sh` inside `ardent/cli`:

```
root@ardent:~/ardent/cli# ./install.sh
Creating /usr/local/src/ardent
Copying files
'ardent.sh' -> '/usr/local/src/ardent/ardent.sh'
'a-h.sh' -> '/usr/local/src/ardent/a-h.sh'
'a-ip.sh' -> '/usr/local/src/ardent/a-ip.sh'
'ardent.sh' -> '/usr/local/src/ardent/ardent.sh'
'a-sc.sh' -> '/usr/local/src/ardent/a-sc.sh'
'a-s.sh' -> '/usr/local/src/ardent/a-s.sh'
'install.sh' -> '/usr/local/src/ardent/install.sh'
./install.sh done
```

# Configuration

The CLI requires the three environment variables
- `ARDENT`: The IP address of the ARDENT service
- `ARDENT_PORT`: The port on which the ARDENT service is listening
- `ARDENT_STACK_NAME`: The stack name for deploying the OpenStack stack

An rc template is located in `ardent/cli/ardentrc.template`. Copy it to your home directory, adjust to your needs and source it before using the CLI:

```
cp ~/ardent/cli/ardentrc.template ~/ardentrc
source ~/ardentrc
```

# Usage

```
ardent descr add <DESCRIPTOR>
ardent descr udpate <DESCRIPTOR>
ardent descr delete
ardent rc admin add <RUNCOM>
ardent rc admin delete
ardent rc tenant add <RUNCOM>
ardent rc tenant delete
ardent hot generate
ardent hot show
ardent hot delete
ardent stack create [--wait]
ardent stack delete [--wait]
ardent stack status
ardent check run [--wait]
ardent check status
ardent check result
```