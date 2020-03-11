```Apache
# Rewrite
RewriteEngine  on
 
# Rewrite manpower
RewriteRule    ^/overview/?$  /start.php
RewriteRule    ^/overview/(de|fr|en|it)/?$  /start.php?language=$1
```