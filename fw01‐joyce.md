# fw01 🛡️ 

This will be the configuration set up that the Chauncey's Admins are running for our final project in SYS-265, This page will document all current configurations that we have in place and active.

## Network Adapters:

* WAN
* LAN

First check to ensure your network adapter is on both the WAN and LAN for your group and class section. 

<img width="755" height="326" alt="image" src="https://github.com/user-attachments/assets/8fb0c055-81ec-4c4a-882d-49245f68efc4" />

Also make sure that your firewall is turned on, for this project we have a lot of control over our hardware and environment: 

<img width="535" height="588" alt="image" src="https://github.com/user-attachments/assets/f387fe77-4b8b-40a5-bd2f-cab98e1bbb6a" />

---
## IP Addresses:

- WAN IP: 10.0.17.200
- LAN IP: 172.16.1.2
---

## Firewall interfaces/adapter 

Fist thing to do when we boot into the firewall is to configure out WAN and LAN adapters so traffic can be directed to the correct location, make sure not to set up VLANS  
- em0: WAN 
- em1: LAN

Next we have to do is configure the IP addresses, both are on a /24 subnet. Do not configure IPv6 or DHCP on WAN or LAN

- Upstream WAN gateway: 10.0.17.2
- WAN: 10.0.17.200
- LAN: 172.16.1.2

---
### pfSense 

Now we can access pfsense at https://172.16.1.2 from one of our workstations! Since we have access to pfSense we can then configure our firewall pfSense admin account:

- Hostname: fw01-joyce
- Domain: chauncey.local
- Primary DNS server 8.8.8.8
- Secondary DNS server 1.1.1.1
- Leave override DNS box checked 
- Uncheck Block RFC1918 Private Networks as shown below:
- <img width="909" height="101" alt="image" src="https://github.com/user-attachments/assets/070609b4-625b-4a40-9bc7-283ef8f268ef" />
- LAN IP Address = 172.16.1.2 | Subnet Mask = 24
