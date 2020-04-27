First create a new VLAN
* VLAN ID: 50
* Subnet: 192.168.50.0/24
* Interface: eth1.50

Create custom config and save it on the controller _/data/sites/default/gateway.config.json_
```json
{
   "firewall": {
      "modify": {
         "SOURCE_ROUTE": {
            "rule": {
               "10": {
                  "action": "modify",
                  "description": "OpenVPN",
                  "modify": {
                     "table": "5"
                  },
                  "source": {
                     "address": "192.168.50.0/24"
                  }
               }
            }
         }
      },
      "source-validation": "disable"
   },
   "interfaces": {
      "ethernet": {
         "eth1": {
            "vif": {
               "50": {
                  "firewall": {
                     "in": {
                        "modify": "SOURCE_ROUTE",
                        "name": "LAN_IN"
                     }
                  }
               }
            }
         }
      },
      "openvpn": {
         "vtun0": {
            "config-file": "/config/openvpn/client.conf"
         }
      }
   },
   "protocols": {
      "static": {
         "table": {
            "5": {
               "interface-route": {
                  "0.0.0.0/0": {
                     "next-hop-interface": {
                        "vtun0": "''"
                     }
                  }
               }
            }
         }
      }
   },
   "service": {
      "nat": {
         "rule": {
            "5004": {
               "description": "masq to vpn vtun0",
               "destination": {
                  "address": "0.0.0.0/0"
               },
               "outbound-interface": "vtun0",
               "type": "masquerade"
            }
         }
      }
   }
}
```
Save the OpenVPN config file on the USG _/config/openvpn/client.conf_
```ini
client
dev tun
proto tcp

remote X.X.X.X XXX
resolv-retry infinite
nobind
persist-key
persist-tun

cipher AES-256-CBC
ns-cert-type server
comp-lzo
verb 3
route-nopull
<ca>
-----BEGIN CERTIFICATE-----

-----END CERTIFICATE-----
</ca>
<cert>
-----BEGIN CERTIFICATE-----

-----END CERTIFICATE-----
</cert>
<key>
-----BEGIN PRIVATE KEY-----

-----END PRIVATE KEY-----
</key>
```
Force provisioning on the controller for the USG. All devices on the VLAN 50 will routet trought the VPN connection.