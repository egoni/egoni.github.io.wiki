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
/^Subject:/ INFO
```
```
systemctl reload postfix
```