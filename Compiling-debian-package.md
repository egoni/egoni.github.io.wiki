# Example compiling rsync package
Install requirements
```
apt-get install build-essential
```
Get source files from rsync package
```
cd /usr/local/src/
apt-get source rsync
```
Install build dependencies for rsync package
```
apt-get build-dep rsync
```
Compile package
```
cd rsync-3.0.9
debian/rules
```
Create deb package
```
debian/rules binary
```
## Change some settings and recompile package
Install devscripts
```
apt-get install devscripts
```
As example change some configure options:
```
vi debian/rules
```
```Bash
       (cd debian/buildtree; ./configure --prefix=/usr --mandir='$${prefix}/share/man' --build=$(DEB_BUILD_GNU_TYPE) --host=$(DEB_HOST_GNU_TYPE) \
         --disable-acl-support \
         --disable-ipv6 \
         --disable-xattr-support)
```
Update changelog file and add a custom packagename (here as example 3.0.9-1ubuntu**1FOO**):
```
dch --local mypackage
```
```Bash
rsync (3.0.9-1ubuntu1CUSTOM1) precise; urgency=low
 
  * local changes disable some features no atr, no xattr, no ipv6
 
 -- root <admin@mydomain.com>  Tue, 10 Jun 2014 20:29:00 +0200
 
rsync (3.0.9-1ubuntu1) precise; urgency=low
 
  * Mark rsync Multi-Arch: foreign.
 
 -- Steve Langasek <steve.langasek@ubuntu.com>  Tue, 08 Nov 2011 10:56:28 -0800
```
Compiling package
```
debian/rules clean && debian/rules
```
Create deb package
```
debian/rules binary
```
