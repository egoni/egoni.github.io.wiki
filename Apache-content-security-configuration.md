Example
```Apache
<IfModule mod_headers.c>
	Header always append X-Frame-Options SAMEORIGIN
	Header set Content-Security-Policy: "default-src 'self' 'unsafe-inline' 'unsafe-eval' data: www.google-analytics.com cdnjs.cloudflare.com;"
</IfModule>
```