Before we start, make sure you have all prerequisites installed and configured as described in the [[Prerequisites|Installation: Prerequisites]] section.

Although individual components may run on different servers, typical deployments would install main modules on a single server. The installation itself is simple:
```
# dnf install recodex-core recodex-web recodex-broker recodex-monitor
```

## Configuration

## Starting the services

After the installation, the following systemd services are now available:
* `recodex-web`
* `recodex-core`
* `recodex-broker`
* `recodex-monitor`

All these services should not be running right after installation, but you can enable and start them using `systemctl` command:
```
systemctl start <service-name>
systemctl enable <service-name>
systemctl status <service-name>
```
The last command should show status of the service once you have started it.


## Configure The Installation

### Core (API)

Before getting started, make sure the core directory is duly configured in your web server and the server is capable of executing PHP in this directory.
