#### MariaDB sisäänkirjautuminen.

`sudo mysql -u root -p` - salasanaa ei ole, paina enter.

#### Wordpress tietokannan luonti.

`CREATE DATABASE wordpress;`

`GRANT ALL ON wordpress.* TO 'wordpress'@'localhost' IDENTIFIED BY 'Q2werty';`

`FLUSH PRIVILEGES;`

`quit`