Before we start, make sure you have all prerequisites installed and configured as described in the [[Prerequisites|Installation: Prerequisites]] section.

Although individual components may run on different servers, typical deployments would install main modules on a single server. The installation itself is simple:
```
# dnf install recodex-core recodex-web recodex-broker recodex-monitor
```

## Configure The Installation

In several places, you will need to enter passwords or secret keys. These credentials are used for authentication between the modules, so it is quite important to set them properly. You may use a simple command like this one to generate a random string for such purposes:

```
LC_ALL=C tr -dc 'A-Za-z0-9!#$%&*+,-.:;<=>?@[\]^_`{|}~' < /dev/urandom | head -c 32; echo
```

### Broker module (message passing middleware)

Broker configuration is in `/etc/recodex/broker/config.yml`. The most important thing you need to set up is the communication route to the API (the `notifier` structure). The `address` must point to the API URL (as configured on the HTTP server) with `/v1/broker-reports` suffix (e.g., `https://your.recodex.domain/api/v1/broker-reports`). The `username` and `password` must match credentials in `broker` > `auth` structure in core module configuration (at least the password should be changed from the predefined config value).

By default, the broker listens on all interfaces (represented by `*` in `address` fields) both for clients and for workers. Based on your deployment setup, it might be advisable to restrict the listening for specific addresses, namely for `127.0.0.1` if the core module (`clients` section) or the workers (`workers` section) run on the same machine. If you choose to change the ports, do not forget to change them in the core and workers configurations as well. Similarly, the monitor address and port should match the monitor's location and the port in its configuration (you may keep them on the defaults if the monitor runs on the same machine).

For production setup, the `info` level should be sufficient for `logger` > `level` settings.


### Monitor (provides WebSocket bridge between web-app and broker)

Monitor configuration is in `/etc/recodex/monitor/config.yml`. Make sure the `zeromq_uri` (address and port) matches the configuration of the broker (`monitor` structure).

The `websocket_uri` sets the listening address and port where the web socket server runs. Make sure the web server redirects all WebSocket requests here. For Apache
with proxy module, add the following lines to the site configuration (assuming you did not change the configuration of the monitor): 

```
ProxyPass /ws/ ws://127.0.0.1:4567/
ProxyPass /ws ws://127.0.0.1:4567/
```


### Core (API) module

Before getting started, make sure the core directory is duly configured in your web server, and the server is capable of executing PHP in this directory.

#### File storage

The storages are basically directories managed by the core component. It is divided into two parts -- hash storage that uses hashes as file names for data deduplication and local storage for regular files. Note that both directories **must be created manually** and you need to make them both readable and writeable by `apache` (or `www-data` in the case of Debian-like systems) user and `recodex` user (use fs ACLs). Recommended place to store the data would be under `/var/recodex-filestorage`, where you can put `hash` and `local` subdirectories. The following commands (executed as root) will do just that:

```
# mkdir /var/recodex-filestorage
# mkdir /var/recodex-filestorage/hash
# mkdir /var/recodex-filestorage/local
# chown -R recodex:recodex /var/recodex-filestorage
# setfacl -R -m u:apache:rwx /var/recodex-filestorage
# setfacl -R -d -m u:apache:rwx /var/recodex-filestorage
# setfacl -R -m u:recodex:rwx /var/recodex-filestorage
# setfacl -R -d -m u:recodex:rwx /var/recodex-filestorage
```

To check the permissions, you can use `getfacl /var/recodex-filestorage`, which should return something similar to this:
```
# file: var/recodex-filestorage
# owner: recodex
# group: recodex
user::rwx
user:apache:rwx
user:recodex:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:user:apache:rwx
default:user:recodex:rwx
default:group::r-x
default:mask::rwx
default:other::r-x
```

#### Updating config file

The core module has configuration stored in `/etc/recodex/core-api/config.local.neon`. This is perhaps the most important config, so let us go through it step by step. Furthermore, it is necessary to invoke the `/opt/recodex-core/cleaner` script (as root) after every modification of the config file. The cleaner will purge internal Nette caches with pre-generated PHP files (so they can be regenerated automatically again with the new settings).

Application parameters are under the `parameters` root key, database configuration is under `nettrine.dbal`, and emails are configured in `mail` structure. You may refer to already set `parameters` by using references. E.g., `%webapp.address%` used in a string will actually insert the `webapp` > `address` parameter value (which you need to set up in the first step of the following list).

1. Set URL of web application and the API (`webapp` > `address` and `api` > `address`). The API URL must correspond to the outside address as perceived by clients (i.e., the web application), especially when you use proxies or `mod_rewrite` in your setup. The webapp address is usually `https://<your-domain>/`, and the API address could be `https://<your-domain/api`.

2. Set up `accessManager` that issues security tokens (handle user login). The `issuer` and `audience` should match your web app domain (so `%webapp.address%` is ok here). The `verificationKey` is extremely important; it is a secret string that is used for signing tokens. If the HS256 algorithm is used (the default), the verification key should have at least 32 characters. Btw. If you need to invalidate all ReCodEx security tokens at once, just modify this string (which will effectively sign everybody off, so everyone will need to go through the login process again). Finally, the `tokenCookieName` needs to match `PERSISTENT_TOKENS_KEY_PREFIX` (with additional `_accessToken` suffix).

3. Configure `fileStorage` paths. If you followed the recommendation above, set `root` values of `hash` and `local` config to `/var/recodex-filestorage/hash` and `/var/recodex-filestorage/local` respectively.

4. In the `broker` structure, `auth` must hold credentials that match those previously set in the broker configuration (`notifier` structure), and the `address` must provide a URL with TCP protocol pointing to clients interface of the broker.

5. The `monitor` > `address` must be set to the external address where the monitor is listening for web sockets. If you used proxy pass as suggested in Monitor
configuration, the address should be something like `wss://your.recodex.domain:443/ws`. The 443 port makes sure the initial handshake is done in an HTTPS manner by Apache. 

6. Let workers access the API to exchange files. The `workerFiles` section needs to be enabled, and you need to set the secret `auth` credentials, which you copy to the worker configurations later (when we get to setting up workers).

7. Set up generated URLs in notification `emails`. The `footerUrl` should be the base URL of the web application. The `from` parameter configures the `From:` field set in all notification mails. The `defaultAdminTo` should be a string or an array of strings with email addresses where the error notifications will be sent. Error emails may contain sensitive information, so it is highly recommended to send them to actual administrators of ReCodEx only. On the other hand, it is a good idea to have more than one administrator to reduce the chance of overlooking these failures.

8. Set your SMTP configuration in the `mail` structure (at the top-level outside the `parameters`). SMTP is necessary so the API can send notification emails. You may temporarily use ReCodEx without emails (setting parameter `emails` > `debugMode` to `true`), but emails are required for key features like resetting forgotten passwords.

9. Although this is the last step, it is perhaps the most important one. Fill in your database credentials of the `recodex` user (which you were supposed to create at the very beginning) into `nettrine.dbal` configuration (at the top-level outside the `parameters`). The `dbname` and `user` should be set to `recodex` (if you followed the prerequisite steps exactly), the `host` should be `localhost` (unless you use MariaDB on a different host), and the `password` should match your secret DB password for the `recodex` user.

#### Perform database initialization/migration

Finally, you need to set up a database. Switch to `/opt/recodex-core` directory (that is **important**) and execute
```
# ./cleaner
# su -s /bin/bash -c './bin/console migrations:migrate' recodex
```

You may see warnings that some migrations did not execute any SQL statements, which is all right since there is no data in the DB yet. However, the whole migration process must not end with an error. 

**Important note:** the migration command (as you see it above) should also be executed after every `recodex-core` package upgrade!


### Web application frontend

Web application has configuration in `/etc/recodex/web-app/env.json`. The most important thing to configure is `API_BASE`, the external URL of the API (as configured in Apache and in the previous step). Also, the `PERSISTENT_TOKENS_KEY_PREFIX` might be important, if you are running multiple installations of ReCodEx on single domain (this prefix is used for local storage and cookies, so the data of different instances are prefixed with different keys).

If you want to enable public registration to ReCodEx (use with caution), set `ALLOW_NORMAL_REGISTRATION` to true and do not forget to enable this feature in the API (`localRegistration` > `enabled`).

The web application runs locally on a Node.js server. The port is also configured in `env.json`. If you use Apache as your HTTP frontend, you may need to set up a proxy for your web application: 

```
ProxyPass / http://127.0.0.1:8080/
ProxyPassReverse / http://127.0.0.1:8080/
```


## Starting the services

After the installation, the following systemd services are now available:
* `recodex-web`
* `recodex-core`
* `recodex-broker`
* `recodex-monitor`

All these services should not be running right after installation, but you can enable and start them using the `systemctl` command:
```
systemctl start <service-name>
systemctl enable <service-name>
systemctl status <service-name>
```
The last command should show the status of the service once you have started it.
