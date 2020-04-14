```
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
```
```
vi /etc/fstab
```
```
/swapfile swap swap defaults 0 0
```