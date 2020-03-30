## CA
Create CA private key
```
openssl genrsa -out root-ca-key.pem 4096
```
Create CA public key
```
openssl req -new -sha256 -x509 -days 3650 -key root-ca-key.pem -out root-ca-cert.pem
```
## Server
Create private key
```
openssl genrsa -out server-key.pem 4096
```
Create signing request
```
openssl req -new -sha256 -key server-key.pem -out server.csr
```
Signing request and create certificate
```
openssl x509 -req -days 3650 -in server.csr -CA root-ca-cert.pem -CAkey root-ca-key.pem -out server-cert.pem
```