```
diskpart
select disk 0
list partition
select partition 1
active
```
```
Bootrec /fixmbr
Bootrec /fixboot
Bootrec /rebuildBCD
```
UEFI
```
bcdboot C:\windows /s c:
```

