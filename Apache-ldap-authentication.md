Enable apache ldap module:
```
a2enmod authnz_ldap
```
Example configuration with microsoft active directory backend:
```Apache
<Directory "/var/www/secure">
 
  # Active directory user used for BIND operations
  AuthLDAPBindDN "cn=myldapuser,ou=Security Users,dc=foo,dc=local"
 
  # Password for active directory user used for BIND operations
  AuthLDAPBindPassword "myldappass"
 
  # LDAP search string, "sAMAccountName" is the windows logon name
  AuthLDAPURL "ldap://dc.foo.local/ou=Managment,ou=Bar,dc=foo,dc=local?sAMAccountName"
 
  # Set basic HTTP authentication
  AuthType Basic
 
  # Name for basic HTTP authentication
  AuthName "Login"
 
  # Set ldap methode for authentication
  AuthBasicProvider ldap
 
  # Group that is allowed to get access
  Require ldap-group CN=Managment,OU=Bar,DC=foo,DC=local
 
</Directory>
```
Restart apache daemon
```
systemctl restart apache2
```