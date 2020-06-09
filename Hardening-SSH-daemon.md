Change default port:
```
Port 31769
```
Deny root login:
```
PermitRootLogin no
```
Deny password logins:
```
PasswordAuthentication no
```
Disable DNS lookups:
```
UseDNS no
```
Allow only secure ciphers, check [bettercrypto.org](https://bettercrypto.org/#_openssh):
```
# Specifies the ciphers allowed for protocol version 2. Multiple
# ciphers must be comma-separated.
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes128-ctr

# Specifies the available MAC (message authentication code) algo-
# rithms.  The MAC algorithm is used in protocol version 2 for data
# integrity protection.  Multiple algorithms must be comma-sepa-
# rated.  The algorithms that contain ``-etm'' calculate the MAC
# after encryption (encrypt-then-mac).
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512,hmac-sha2-256

# Specifies the available KEX (Key Exchange) algorithms.  Multiple
# algorithms must be comma-separated.
KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group-exchange-sha1
```
Disable banner:
```
DebianBanner no
```
Allow only defined users:
```
AllowUsers joe carl
```