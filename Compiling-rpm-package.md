# Example package syslog-ng
Install requirements
```
yum install rpm-build yum-utils
```
Get source package
```
cd /usr/local/src/
yumdownloader --source syslog-ng
```
Get build dependencies
```
yum-builddep syslog-ng
```
Change some settings
```
cd ~/rpmbuild
vi SPECS/syslog-ng.spec
```
```Bash
#Release: 3%{?dist}
Release: 3%{?dist}+openssl1
```
```Bash
BuildRequires: openssl-devel
```
```Bash
%configure \
 
    --prefix=/ \
    --libdir=/%{_lib} \
    --includedir=%{_includedir} \
    --sysconfdir=%{_sysconfdir}/%{name} \
    --localstatedir=%{_sharedstatedir}/%{name} \
    --datadir=%{_datadir}/%{name} \
    --with-module-dir=/%{_lib}/%{name} \
    --enable-ipv6 \
    --enable-tcp-wrapper \
    --enable-pcre \
    --enable-spoof-source \
    --enable-sql \
    --enable-ssl \
    --enable-shared \
    --disable-static \
    --enable-dynamic-linking
```
Install openssl-devel package
```
yum install openssl-devel
```
Create rpm package
```
rpmbuild -bb SPECS/syslog-ng.spec
```