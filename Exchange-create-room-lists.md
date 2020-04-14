Create room list:
```powershell
New-DistributionGroup -Name "Meetingrooms 1st floor" –PrimarySmtpAddress "meetingrooms1stflooer@foo.com" –RoomList
```
Add meeting rooms to room list:
```powershell
Add-DistributionGroupMember –Identity "Meetingrooms 1st floor" –Member "Meetingroom 1"
Add-DistributionGroupMember –Identity "Meetingrooms 1st floor" –Member "Meetingroom 2"
```
