Install dependencies: [https://go.microsoft.com/fwlink/p/?LinkId=286152](https://go.microsoft.com/fwlink/p/?LinkId=286152)
Run powershell as administrator and install the `MSOnline` module:
```PowerShell
Install-Module MSOnline
```
Login and connect:
```PowerShell
$UserCredential = Get-Credential
Connect-MsolService -Credential $UserCredential
```