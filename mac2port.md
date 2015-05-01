# mac2port
Quick Python script that finds the ports a MAC address lives on from Cisco IOS switches.

This script requires <a href='https://github.com/paramiko/paramiko'>paramiko.</a>

The parameters for the script are your username and password for the devices, the IP(s) or the domain name(s) of the device(s), and the MAC address (in Cisco-style format) you want to find the port of.

Example usage:
```
mac2port.py username password ip/domain,ip/domain 0000.0000.0000
```
Example output:
```
./mac2port.py user password 10.1.1.2,10.1.1.3 0000.1234.5678

show mac add add 0000.1234.5678
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
Test-3560-24PS#

0000.1234.5678 not on this switch: 10.1.1.2

show mac add add 0000.1234.5678
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
Test-3560-24PS#

0000.1234.5678 not on this switch: 10.1.1.3
```