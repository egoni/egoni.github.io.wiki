```
ufw default deny incoming
ufw default allow outgoing
```
```
ufw allow 32869/tcp
```
```
ufw allow proto tcp from 140.82.32.235/32 to any port 32868
```
```
ufw enable
```
```
ufw status verbose
```
```
ufw status numbered
```
```
ufw delete 3
```