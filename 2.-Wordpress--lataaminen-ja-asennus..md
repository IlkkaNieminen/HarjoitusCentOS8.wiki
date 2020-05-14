#### Siirry hakemistoon...

`cd /var/www`

#### Lataa ja asenna Wordpress.

`sudo wget https://wordpress.org/latest.tar.gz`

`sudo tar xvzf latest.tar.gz`

`sudo rm -v latest.tar.gz`

#### Wordpress käyttäjät Apacheen.

`sudo chown -Rf apache:apache ./wordpress/`

`sudo chmod -Rf 775 ./wordpress/`

`sudo semanage fcontext -a -t httpd_sys_rw_content_t \
"/var/www/wordpress(/.*)?`

`sudo restorecon -Rv /var/www/wordpress`

#### wordpress.conf-tiedoston luonti VI-editorilla.

`sudo vi /etc/httpd/conf.d/wordpress.conf`

Lisää tämä editorilla:

`<VirtualHost *:80>
ServerAdmin root@localhost
DocumentRoot /var/www/wordpress
<Directory "/var/www/wordpress">
Options Indexes FollowSymLinks
AllowOverride all
Require all granted
</Directory>
ErrorLog /var/log/httpd/wordpress_error.log
CustomLog /var/log/httpd/wordpress_access.log common
</VirtualHost>`

Poitu VI-editorista ja tallenna painamalla "Esc" ja antamalla komento `:wq!`

#### Uudelleenkäynnistä Apache ja varmista toiminto.

`sudo systemctl restart httpd`

`sudo systemctl status httpd
`
