**Requirements**
* Domain member
* AD DC, DNS und DHCP installed rols 
* Static IP address

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity <SERVERNAME> -OperationMasterRole SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster
```
_SERVERNAME_ is the directory server that receives the roles.

