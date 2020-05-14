# PhpMyAdmin-asennus

`wget https://files.phpmyadmin.net/phpMyAdmin/4.9.2/phpMyAdmin-4.9.2-all-languages.zip
`

`unzip phpMyAdmin-4.9.2-all-languages.zip`

`mv phpMyAdmin-4.9.2-all-languages /usr/share/phpmyadmin`

`cd /usr/share/phpmyadmin`   `mv config.sample.inc.php config.inc.php`

Siirry Nano-editoriin:

`nano config.inc.php`

#### Muuta rivi:

`$cfg['blowfish_secret'] = 'Q2werty';`

Tallenna ja poistu:

`mysql < /usr/share/phpmyadmin/sql/create_tables.sql -u root -p`

``` 
mkdir /usr/share/phpmyadmin/tmp
chown -R apache:apache /usr/share/phpmyadmin
chmod 777 /usr/share/phpmyadmin/tmp
```

## Apache konfigurointi PhpAdminia varten.

`nano /etc/httpd/conf.d/phpmyadmin.conf` 

### Lisää seuraavat rivit:

``` 
Alias /phpmyadmin /usr/share/phpmyadmin

<Directory /usr/share/phpmyadmin/>
   AddDefaultCharset UTF-8

   <IfModule mod_authz_core.c>
     # Apache 2.4
     <RequireAny> 
      Require all granted
     </RequireAny>
   </IfModule>
   <IfModule !mod_authz_core.c>
     # Apache 2.2
     Order Deny,Allow
     Deny from All
     Allow from 127.0.0.1
     Allow from ::1
   </IfModule>
</Directory>

<Directory /usr/share/phpmyadmin/setup/>
   <IfModule mod_authz_core.c>
     # Apache 2.4
     <RequireAny>
       Require all granted
     </RequireAny>
   </IfModule>
   <IfModule !mod_authz_core.c>
     # Apache 2.2
     Order Deny,Allow
     Deny from All
     Allow from 127.0.0.1
     Allow from ::1
   </IfModule>
</Directory>
```

Tallenna ja poistu.

### 

### Konfiguroi SELinux ja palomuuri.

`dnf install policycoreutils-python-utils`

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/phpmyadmin/'
 semanage fcontext -a -t httpd_sys_rw_content_t "/usr/share/phpmyadmin/tmp(/.*)?"`

`restorecon -Rv '/usr/share/phpmyadmin/'`

`firewall-cmd --permanent --add-service=http
 firewall-cmd --reload`

## Mene selaimella osoitteeseen:

`http://192.168.196.134/phpmyadmin`

Kirjautuminen:

``` 
Username: root
Password: Q2werty
``` 






