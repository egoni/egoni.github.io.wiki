```shell
vi /etc/postfix/main.cf
```
```ini
header_checks = regexp:/etc/postfix/regexp/header_checks 
```
```shell
vi /etc/postfix/regexp/header_checks
```
```regex
/^Received:.*\[127\.0\.0\.1]/ IGNORE 
/^Received:.*\[IPv6\:\:\:1]/ IGNORE 
/^Received: from localhost*/ IGNORE
```
```
systemctl reload postfix
```