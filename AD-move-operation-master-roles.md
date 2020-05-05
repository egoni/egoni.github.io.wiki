# Requirements
* Domain member
* AD DC, DNS und DHCP installed rols 
* Static IP address
# Move all rols
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity <SERVERNAME> -OperationMasterRole SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster
```
_SERVERNAME_ is the directory server that receives the roles.

