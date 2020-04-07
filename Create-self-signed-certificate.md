Private key:
```
openssl genrsa -out myserver-key.pem 4096
```
Signing request:
```
openssl req -new -sha256 -key myserver-key.pem -out myserver.csr
```
Signing:
```
openssl x509 -req -sha256 -days 3650 -in myserver.csr -signkey myserver-key.pem -out myserver-cert.pem
```
Save all keys in one file:
```
cat myserver-key.pem myserver-cert.pem > myserver.pem
```