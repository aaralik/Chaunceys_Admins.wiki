# Introduction

Hello, this is our documentation for our SYS-265 Final Project. 

Our team is going to build a medium-sized enterprise from scratch for a client. We will also demonstrate our integration efforts to a client manager as part of user acceptance testing in a series of milestones.  


This project was worked on by Jayden Falcone, Elijah Gronlund, and Nilufer Gungor. 

***

# Final Project VMs

| VM Name | IP Assignments | Quick Description |
| --- | --- | --- |
| [fw01](https://github.com/aaralik/Chaunceys_Admins/wiki/fw01‐joyce-configuration) | WAN 10.0.17.200 / LAN 172.16.1.2 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [docker](url) | 172.16.1.5 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [dc1](https://github.com/aaralik/Chaunceys_Admins/wiki/DC1-&-DC2) | 172.16.1.12 |
| [dc2](https://github.com/aaralik/Chaunceys_Admins/wiki/DC1-&-DC2) | 172.16.1.13 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [dfs1](url) | N/A |
| [dfs2](url) | N/A | 
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [dhcp1](https://github.com/aaralik/Chaunceys_Admins/wiki/dhcp01-&-dhcp02-Configuration) | 172.16.1.10 |
| [dhcp2](https://github.com/aaralik/Chaunceys_Admins/wiki/dhcp01-&-dhcp02-Configuration) | 172.16.1.11 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [util](url) | 172.16.1.15 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [mgmt1](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt01&mgmt02_configs) | 172.16.1.14 | 
| [mgmt2](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt01&mgmt02_configs) | 172.16.1.16 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [w1](https://github.com/aaralik/Chaunceys_Admins/wiki/wks01&wks02_configuration) | DHCP (172.16.1.[100-150] / Static 172.16.1.101 |
| [w2](https://github.com/aaralik/Chaunceys_Admins/wiki/wks01&wks02_configuration) | DHCP (172.16.1.[100-150] / Static 172.16.1.102 |

***

# RVTM Board

| Task | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2 and still manage AD and log in via W1 + W2 + MGMT1. | [Test1](https://drive.google.com/file/d/1RCRqWW5vE3Wu7kYMJW_v8XE2VGlrzmMz/view?usp=sharing)
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or DHCP2, and run ipconfig /release and /renew from W1. | 
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to help meet other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook. | 
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 5 | MGMT1, DC1, DC2, DFS1, DFS2, and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain, and at least one of your Linux systems as well. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 6 | Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 7 | Install Docker and a wiki/application of your choice on Docker. (NOT WORDPRESS!) | 
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 11 | Use Ansible to install an apt-package. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 12 | Use Ansible to install a yum package. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 14 | Use Ansible to add a new Windows domain user. |
