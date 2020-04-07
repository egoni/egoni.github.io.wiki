```apache
# Set secure, http only and samesite flag for all cookies
<IfModule mod_headers.c>
        Header edit Set-Cookie ^(.*)$ $1;HttpOnly;SameSite=Strict;Secure
</IfModule>
```