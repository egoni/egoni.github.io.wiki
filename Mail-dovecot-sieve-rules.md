# Dovecot sieve rules
```
apt-get install -y dovecot-sieve
```
```
vi /etc/dovecot/conf.d/99-local.conf
```
```ruby
# 90-sieve.conf
plugin {
        sieve = ~/.dovecot.sieve
        sieve_default = /var/lib/dovecot/sieve/default.sieve
        sieve_dir = ~/sieve
        sieve_global_dir = /var/lib/dovecot/sieve/
}
```
```
mkdir /var/lib/dovecot/sieve
```
```
vi /var/lib/dovecot/sieve/default.sieve
```
```ruby
require "fileinto";
if header :contains "X-Spam-Flag" "YES" {
        fileinto "Junk";
}
```
```
sievec /var/lib/dovecot/sieve/default.sieve
```
```
systemctl reload dovecot
```

