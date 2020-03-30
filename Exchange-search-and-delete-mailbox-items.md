The `Search-Mailbox` command needs `Mailbox Import Export` permissions
Example search for meetings with title "_Service Meeting_" and from sender "_ceo@fee.com_"
```powershell
Search-Mailbox –identity worker@foo.com –SearchQuery {Kind:"Meetings" AND Subject:"Service Meeting" AND From:"ceo@foo.com"} –EstimateResultOnly
```
Example delete meetings with title "_Service Meeting_" and from sender "_ceo@fee.com_"
```powershell
Search-Mailbox –identity worker@foo.com –SearchQuery {Kind:"Meetings" AND Subject:"Service Meeting" AND From:"ceo@foo.com"} –DeleteContent
```