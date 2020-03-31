Export private key
```shell
openssl pkcs12 -in yourP12File.p12 -passin pass:P12PASSWORD -nocerts -nodes -out PrivateKey.pem
```
Export public key
```shell
openssl pkcs12 -in yourP12File.p12 -passin pass:P12PASSWORD -out Cert.pem
```
Export public and private key
```shell
openssl pkcs12 -in yourP12File.p12 -passin pass:P12PASSWORD -nodes -out CertAndPrivatKey.pem
```