Remove computer from domain
```PowerShell
Remove-Computer -UnjoinDomaincredential DOMAIN\Administrator -PassThru -Verbose -Restart
```
Add computer to domain
```PowerShell
Add-Computer -DomainName "DOMAIN" -Restart
```