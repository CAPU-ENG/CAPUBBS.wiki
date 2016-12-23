Some cloud service ISP demand a record of the website, which makes me not happy.
So we decide to move to other paradise.

Unfortunately dozens of bugs make me screwed.

IMPORTANT: these configurations works well on Ubuntu Xenial; other distributions may differ.

# Downgrade PHP
As [Hu noticed](https://github.com/CAPU-ENG/CAPUBBS/issues/39), `mysql_connect` has been removed so downgrade of PHP is required.
```
sudo apt install mysql-server apache2 apache2-utils phpmyadmin
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php5.6 php-gettext php-xdebug libapache2-mod-php5.6
sudo apt install php5.6-curl php5.6-xml php5.6-gd php5.6-mbstring php5.6-mysql php5.6-fpm
sudo a2dismod php7.0
sudo a2enmod php5.6
sudo a2enmod sudo a2enmod proxy_fcgi setenvif
sudo a2enconf php5.6-fpm
sudo service apache2 restart
sudo update-alternatives --set php /usr/bin/php5.6
sudo service php5.6-fpm restart
```
`curl`, `xml`, `gd`, `mbstring` and `mysql` are all modules needed.

Anyway, since PHP7.0 and PHP5.6 have no conflicts, I prefer having all of them installed.

# Config database
The only thing we do for MySql is to sync data.
```
mysql -uroot -p < foo.sql
```
Maybe we need to add some users and permission as well.

MySql in Xenial use strict SQL mode as default.
Thanks to [QwertyJack](https://github.com/QwertyJack), such restrictions can not limit us
(see also [#153](https://github.com/QwertyJack/CAPUBBS/commit/54ac0ba65abaa25d3e7906e76758c71d368ea4ce) 
and [#154](https://github.com/QwertyJack/CAPUBBS/commit/1528f8a4c01d217db38b51461c308f89cbe05036).
However, strict SQL is highly recommended for further coding.

# Virtual host minimal conf
Once we put the source file into a directory which Apache can access directly, such as `/var/www`, no special permission is needed.
```
<VirtualHost *:80>
  DocumentRoot /var/www/CAPUBBS
  ServerName <FQDN>
  ServerAlias <foo> <bar>
</VirtualHost>
```
On current server it seems like
```
...
  ServerName cyp.chexie.net
  ServerAlias chexie.net www.chexie.net
...
```
The reason we use FQDN is for convenience consideration.
Meanwhile, `chexie.net` is the canonical name(or CNMAE) of `cyp.chexie.net` and the same with `www.chexie.net`.
Next time when migration we only need to update the CNAME record instead of update all relevant records. 

We can also customize where to store logs.
```
...  
  ErrorLog logs/chexie.net-error_log
  CustomLog logs/chexie.net-access_log common
...
```

For better performance, limiting download speed is an good idea.

See also the [example](https://github.com/CAPU-ENG/CAPU-SA/blob/master/vhost.conf.example).

# Enable Perl cgi
Make sure add this line in the vhost conf file:
```
  ScriptAlias /cgi-bin/ /var/www/CAPUBBS/cgi-bin/
```

See also ["Config-cgi-bin"](https://github.com/QwertyJack/CAPUBBS/wiki/Config-cgi-bin).


# HTTPS
Since HTTPS becomes popular, we try [letsencrypt](https://certbot.eff.org/#ubuntuxenial-apache).
we need to install it first.
```
sudo apt install letsencrypt python-letsencrypt-apache
```
It has a TUI when executing
```
sudo letsencypt --apache
```
Redirecting all traffic to https is highly recommended.

IMPORTANT: the certificate varies when IP changes.
