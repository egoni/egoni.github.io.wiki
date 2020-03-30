FIlesize > 100MB
```
find /var -type f -size +100M -exec ls -lh {} \;
```
File older then 30 days
```
find /var -type f -name '*.zip' -mtime +30 -exec rm {} \;
```