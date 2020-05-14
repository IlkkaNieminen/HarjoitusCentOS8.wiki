### DNF-päivitys.
`sudo dnf makecache`

### Apache-, PHP- ja MariaDB-asennus.
`sudo dnf install mariadb mariadb-server httpd \`

httpd-tools, php, php-cli, php-json, php-gd, php-mbstring, php-pdo, php-xm \

`php-mysqlnd php-pecl-zip wget`

#### Käynnistä Apache...

`sudo systemctl start httpd`

#### ...ja varmista sen käynnistyminen.

`sudo systemctl status httpd`

#### Lisää Apache httpd-palvelu.

`sudo systemctl enable httpd`

#### MariaDB käynnistys ja varmistus.

`sudo systemctl start mariadb`

`sudo systemctl status mariadb`

#### MariaDB-palvelun lisääminen järjestelmään.

`sudo systemctl enable mariadb`





