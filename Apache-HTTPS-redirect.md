```apache
<VirtualHost *:80>
 
        ServerAdmin webmaster@localhost
        ServerName localhost
        DocumentRoot /var/www/html
 
        Redirect permanent / https://localhost/
 
</VirtualHost>
```