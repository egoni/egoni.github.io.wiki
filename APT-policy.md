Check which package will installed if there are different version in the repository
```
apt-cache policy linux-base
```
> linux-base:
>   Installed: 3.7
>   Candidate: 3.7
>   Version table:
>  *** 3.7 0
>         100 /var/lib/dpkg/status
>  *** 3.5 0
>         100 /var/lib/dpkg/status

Install specific version
```
apt-get install linux-base=3.5
```