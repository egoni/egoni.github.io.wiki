```powershell
w32tm.exe /config /manualpeerlist:"0.nl.pool.ntp.org 1.nl.pool.ntp.org 2.nl.pool.ntp.org 3.nl.pool.ntp.org" /syncfromflags:manual /reliable:YES /update
net stop w32time
net start w32time
```