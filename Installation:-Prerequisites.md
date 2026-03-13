Before we get started, make sure that you are using a file system that supports ACLs. If you are doing a fresh install of a modern distro, it should not be a problem. Filesystems like `xfs` and `zfs` always use ACLs. Older filesystems like `ext4` use ACLs unless you explicitly disable them. However, if you are using more obscure FS, make sure ACLs are in place (ReCodEx will work without ACLs, but all recodex-core CLI commands would have to be executed under `apache`/web-server user). Furthermore, the *isolate* sandbox (required by backend workers) could use disk quotas.

After minimal installation of your system, do the following:
* Disable SELinux (it is possible to run ReCodEx with SELinux, but it is not tested, and you would have to set up the policies yourself)
* Enable EPEL and Power Tools/CRB repos
* Apache 2.4 (httpd service), configure it, install SSL certificates, and open the firewall for HTTPS
* MariaDB (10.3 or newer); it is also recommended to secure the DB properly (set root password, etc.) 
* PHP 8.3 (PHP 8.4 is not supported yet)
* Node.js 22.x or 24.x

Enabling EPEL and CRB repos:
```
# dnf install epel-release
# dnf config-manager --set-enabled crb
```

Install Apache and SSL. We use certbot and Let's Encrypt for SSL certificates, but you can use any other method to get the certificates: 
```
# dnf install httpd mod_ssl certbot python3-certbot-apache
```

Open `/etc/httpd/conf.d/<your-domain-name>.conf` file (use your domain name or other name for the config file like `default`) in your favorite editor and copy inside the following:
```
<VirtualHost *:80>
    ServerName <your-domain-name>
    ServerAlias <your-domain-name>
    DocumentRoot /var/www/html

    <Directory /var/www/html/>
        Options -Indexes +FollowSymLinks
        AllowOverride All
    </Directory>

    ErrorLog /var/log/httpd/<your-domain-name>.log
    CustomLog /var/log/httpd/<your-domain-name>-access.log combined
</VirtualHost>
```

Restart the server to apply the changes:
```
systemctl restart httpd
systemctl status httpd
```

And open firewall for HTTP(s) traffic:
```
# firewall-cmd --permanent --add-service=http
# firewall-cmd --permanent --add-service=https
# firewall-cmd --reload
```

Finally, use certbot to get the SSL certificates for your domain:
```
# certbot --apache
```
The certbot will manage your certificates automatically (request new ones and deploy them when needed). Also, it created a new config file in `/etc/httpd/conf.d` (something like your previous config file with `-le-ssl.conf` suffix). This file you will need to edit later to configure the web-app and core modules properly.


Installing and configuring MariaDB:
```
# dnf install mariadb-server
# systemctl enable --now mariadb
# mysql_secure_installation
```

Create the database and user for ReCodEx. Run
```
# mysql -uroot -p
```
And then execute these SQLs on the terminal:
```sql
CREATE DATABASE `recodex`;
CREATE USER 'recodex'@'localhost' IDENTIFIED BY 'someSecretPasswordYouNeedToSetYourself';
GRANT ALL PRIVILEGES ON `recodex`.* TO 'recodex'@'localhost';
```
Remember the database password for configuration later.


Configuring the PHP repository:
```
# dnf install dnf-utils http://rpms.remirepo.net/enterprise/remi-release-10.rpm
# dnf module enable php:remi-8.3
```
You can pre-install PHP (`dnf install php`), but if you are installing the core module from rpm package, it will pull the required PHP version as a dependency.

Installing Node.js:
```
# dnf -y install curl
# curl -sL https://rpm.nodesource.com/setup_24.x | bash -
# dnf -y install nodejs
```

You may check the right version is installed by typing `node -v`, which should report the version of Node.js (starting with 24).

Finally, for installing modules from rpm packages, you need to add the ReCodEx repository to your system:
```
# dnf copr enable semai/ReCodEx
```

---

- Back to main [[Installation]] page
- Next: [[Installing main modules|Installation: Main modules]]