```
openssl genrsa -out cert.key 4096
```
```
chmod 400 cert.key
```
```
openssl req -new -sha256 -key cert.key -out cert.csr
```