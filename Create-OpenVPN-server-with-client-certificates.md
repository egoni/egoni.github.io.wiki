Installation:
```
apt install -y openvpn easy-rsa
mkdir /etc/openvpn/ccd
```
Create CA:
```
cd /etc/openvpn
make-cadir easy-rsa/
cd easy-rsa/
. ./vars
./clean-all
ln -s openssl-1.0.0.cnf openssl.cnf
```
Create CA and server certificate:
```
./build-ca
./build-key-server servername
./build-dh
```
Create client certificate:
```
./build-key clientname
```
Configuration:
```
vi /etc/openvpn/server.conf
```
```
port 1194
proto udp
dev tun
 
ca      /etc/openvpn/easy-rsa/keys/ca.crt
cert    /etc/openvpn/easy-rsa/keys/server.crt
key     /etc/openvpn/easy-rsa/keys/server.key
dh      /etc/openvpn/easy-rsa/keys/dh2048.pem
 
server 10.9.8.0 255.255.255.0
ifconfig-pool-persist ipp.txt
 
keepalive 10 120
 
comp-lzo
persist-key
persist-tun
 
client-config-dir /etc/openvpn/ccd
 
verb 3
client-to-client
```
Start OpenVPN with _server_ configuration:
```
systemctl start openvpn@server
systemctl enable openvpn@server
```
Add ufw rule:
```
ufw allow 1194/udp comment "OpenVPN"
```
To create additional client certificates:
```
cd /etc/openvpn/easy-rsa/
. ./vars
./build-key clientname2
```
## Routing
To enable routing for clients add these to the server configuration:
```
route 10.9.8.0 255.255.255.0
push "redirect-gateway def1"
push "dhcp-option DNS 8.8.8.8"
```
Enable ip forwarding:
```
vi /etc/sysctl.d/99-sysctl.conf
```
```
# Uncomment the next line to enable packet forwarding for IPv4
net.ipv4.ip_forward=1
```
```
sysctl -p
```
Enable FORWARDING in the ufw configuration:
```
vi /etc/default/ufw
```
```
# Set the default forward policy to ACCEPT, DROP or REJECT.  Please note that
# if you change this you will most likely want to adjust your rules
#DEFAULT_FORWARD_POLICY="DROP"
DEFAULT_FORWARD_POLICY="ACCEPT"
```
Add custom iptables rules on top of the _before.rules_ file:
```
vi /etc/ufw/before.rules
```
```
#
# rules.before
#
# Rules that should be run before the ufw command line added rules. Custom
# rules should be added to one of these chains:
#   ufw-before-input
#   ufw-before-output
#   ufw-before-forward
#

# START OpenVPN
*nat
:PREROUTING ACCEPT [0:0]
-A POSTROUTING -o eth0 -s 10.9.8.0/24 -j MASQUERADE
COMMIT
# END OpenVPN
```
Reload ufw rules:
```
ufw disable
ufw enable
```
