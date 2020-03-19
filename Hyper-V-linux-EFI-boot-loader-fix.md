## CentOS
```
cd /boot/efi/EFI
cp -r centos/* BOOT/
```
## Debian
```
grub-install --target=x86_64-efi --efi-directory=/boot/efi --no-nvram --removable
```
