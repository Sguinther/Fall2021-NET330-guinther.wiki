LAB SETUP

Config server
- ip address = 10.5.100.x

Assign vlan 1 ip address of 10.5.100.1
- enable
- interface vlan 1
- ip address 10.5.100.1 255.255.255.0

Ensure FastEthernet0/3 is access port and on vlan 1

viola, it workin!