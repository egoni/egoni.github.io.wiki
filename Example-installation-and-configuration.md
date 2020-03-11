Install apache daemon
```
apt-get install apache2 libapache2-mod-php
```
Deactivate modules that are not required
```
a2dismod -f autoindex
```
Activate modules that are required for this configuration
```
a2enmod headers include
```
Create custom default configuration
```
vi /etc/apache2/conf-available/99-myconfig.conf
```
```Apache
# Default access control
<Directory />
        Options None
        AllowOverride None
        Require all denied
        <LimitExcept GET POST HEAD>
                Require all denied
        </LimitExcept>
</Directory>
<Directory /var/www>
        Options None
        AllowOverride None
        Require all denied
        <LimitExcept GET POST HEAD>
                Require all denied
        </LimitExcept>
</Directory>
 
# Access control for server-status
<IfModule mod_status.c>
        <Location /server-status>
                Require ip 127.0.0.1
        </Location>
</IfModule>
 
# Access control for server-info
<IfModule mod_info.c>
        <Location /server-info>
                Require ip 127.0.0.1
        </Location>
</IfModule>
 
# Access control for icons directory
<Directory /usr/share/apache2/icons>
        Require all denied
</Directory>
 
# Set ServerTokens to full for modsecurity2
ServerTokens Full
 
# Disable ServerSignature
ServerSignature Off
 
# Disable trace methode
TraceEnable Off
 
# Customizable error responses pages
<IfModule mod_negotiation.c>
        <IfModule mod_include.c>
                <IfModule mod_alias.c>
 
                        Alias /error/ "/var/www/error/"
 
                        <Directory "/var/www/error">
                                Options IncludesNoExec
                                AddOutputFilter Includes html
                                AddHandler type-map var
                                Require all granted
                                LanguagePriority en cs de es fr it nl sv pt-br ro
                                ForceLanguagePriority Prefer Fallback
                        </Directory>
 
                        ErrorDocument 400 /error/HTTP_BAD_REQUEST.html.var
                        ErrorDocument 401 /error/HTTP_UNAUTHORIZED.html.var
                        ErrorDocument 403 /error/HTTP_FORBIDDEN.html.var
                        ErrorDocument 404 /error/HTTP_NOT_FOUND.html.var
                        ErrorDocument 405 /error/HTTP_METHOD_NOT_ALLOWED.html.var
                        ErrorDocument 408 /error/HTTP_REQUEST_TIME_OUT.html.var
                        ErrorDocument 410 /error/HTTP_GONE.html.var
                        ErrorDocument 411 /error/HTTP_LENGTH_REQUIRED.html.var
                        ErrorDocument 412 /error/HTTP_PRECONDITION_FAILED.html.var
                        ErrorDocument 413 /error/HTTP_REQUEST_ENTITY_TOO_LARGE.html.var
                        ErrorDocument 414 /error/HTTP_REQUEST_URI_TOO_LARGE.html.var
                        ErrorDocument 415 /error/HTTP_UNSUPPORTED_MEDIA_TYPE.html.var
                        ErrorDocument 500 /error/HTTP_INTERNAL_SERVER_ERROR.html.var
                        ErrorDocument 501 /error/HTTP_NOT_IMPLEMENTED.html.var
                        ErrorDocument 502 /error/HTTP_BAD_GATEWAY.html.var
                        ErrorDocument 503 /error/HTTP_SERVICE_UNAVAILABLE.html.var
                        ErrorDocument 506 /error/HTTP_VARIANT_ALSO_VARIES.html.var
 
                </IfModule>
        </IfModule>
</IfModule>
 
# Error and access log configuration
ErrorLog "|/usr/bin/logger -t httpd -p local1.error"
CustomLog "|/usr/bin/logger -t httpd -p local0.info" combined
 
# Set secure, http only and samesite flag for all cookies
<IfModule mod_headers.c>
        Header edit Set-Cookie ^(.*)$ $1;HttpOnly;SameSite=Strict;Secure
</IfModule>
 
# OCSP stapling cache
<IfModule mod_ssl.c>
        SSLStaplingCache shmcb:/var/run/apache2/ssl_stapling_cache(128000)
</IfModule>
```
Activate configuration
```
a2enconf myconfig
```
Install apache security2 module
```
apt-get install libapache2-mod-security2 modsecurity-crs
```
Remove server banner
```
vi /etc/modsecurity/modsecurity.conf
```
```Apache
SecServerSignature " "
```
Disable configurations that are not required
```
a2disconf other-vhosts-access-log security charset localized-error-pages serve-cgi-bin
```
