Change timezone for ressource mailbox `Meetingroom 1`
```powershell
Set-MailboxCalendarConfiguration -Identity "Meetingroom 1" -WorkingHoursTimeZone "W. Europe Standard Time"
```
Change permission to `LimitedDetails` for `Default` user on mailbox `Meetingroom 1`
```powershell
Set-MailboxFolderPermission meetingroom1@foo.com:\Calendar -User Default -AccessRights LimitedDetails
```
Allow conflicts on `Meetingroom 1`
```powershell
Set-CalendarProcessing -Identity "Meetingroom 1" -AllowConflicts $true
```
Show body and subject on `Meetingroom 1`
```powershell
Set-CalendarProcessing -Identity "Meetingroom 1" -DeleteComments $false -DeleteSubject $false
```