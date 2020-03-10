# Configure multiple sshd instanaces on debian
Copy default sshd configuration and systemd file:
```
cp /etc/ssh/sshd_config /etc/ssh/sshd-foo_config
cp /etc/systemd/system/sshd.service /etc/systemd/system/sshd-foo.service
```
Edit the sshd configuration file you just copied and change listining port and pid file location:
```
vi /etc/ssh/sshd-foo_config
```
```INI
Port 31861
PidFile /var/run/sshd-foo.pid
```
Edit also the systemd configuration file you just copied and change _Description_, _ExecStart_ and _Alias_:
```
vi /etc/systemd/system/sshd-foo.service
```
```INI
[Unit]
Description=Foo OpenBSD Secure Shell server
After=network.target auditd.service sshd.service
ConditionPathExists=!/etc/ssh/sshd_not_to_be_run
 
[Service]
EnvironmentFile=-/etc/default/ssh
ExecStart=/usr/sbin/sshd -D -f /etc/ssh/sshd-foo_config $SSHD_OPTS
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
Restart=on-failure
 
[Install]
WantedBy=multi-user.target
Alias=ssh-foo.service
```
Run the new ssh instance and enable it if needed:
```
systemctl start sshd-foo.service
systemctl enable sshd-foo.service
```
