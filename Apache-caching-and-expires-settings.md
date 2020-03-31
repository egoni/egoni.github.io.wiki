Notes for client browser caching status codes:

Return Code | Description
------------ | -------------
200 OK | no caching client browser gets file from remote server
304 OK | client browser checks if file on remote server has changed (with ETag methode), if not client browser gets file from the browsers local cache, if not client browser gets file from remote server
200 Cache | client browser gets file from cache

Some example settings:
```Apache
# Cache-Control
<IfModule mod_expires.c>

    # default no caching 
    ExpiresActive On
    ExpiresDefault "access plus 0 seconds"
 
    # images caching 24 hrs
    <FilesMatch "\.(?i:bmp|gif|jpg|jpeg|png|tif|ico)$">
        ExpiresDefault A86400
        Header set Cache-Control "max-age=86400, must-revalidate"
    </FilesMatch>
 
    # javascript/css caching 24 hrs
    <FilesMatch "\.(?i:js|css|less|htc)$">
        ExpiresDefault A86400
        Header set Cache-Control "max-age=86400, must-revalidate"
    </FilesMatch>
 
    # binary files caching 24 hrs
    <FilesMatch "\.(?i:application|exe|deploy|manifest|msi|msu|prq|vsto|dll)$">
        ExpiresDefault A86400
        Header set Cache-Control "max-age=86400, must-revalidate"
    </FilesMatch>
 
    # video files caching 24 hrs
    <FilesMatch "\.(?i:mov|swf)$">
        ExpiresDefault A86400
        Header set Cache-Control "max-age=86400, must-revalidate"
    </FilesMatch>
 
</IfModule>
``` 