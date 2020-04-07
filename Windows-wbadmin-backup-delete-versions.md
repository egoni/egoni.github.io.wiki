Delete backups older then 15 versions:
```powershell
%windir%\System32\wbadmin.exe delete backup -keepversions:15 -quiet
```