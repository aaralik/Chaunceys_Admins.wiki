# dc02 🌑 

This will be the documentation for one of our Domain Controllers used in our final project. The setup for the other domain controller machine (dc01-joyce) will be almost identical, and we will point out any differences as they come up. We were tasked with creating redundant Active Directory Domain Services and Domain Name System between the two machines, so that if one is offline or fails, the other can seamlessly take over.

## Network Adapters
* LAN

***

## IP Address

* LAN: 172.16.1.13
* Default Gateway: 172.16.12

First, configure the IP address of the DC, which can be seen in the screenshots below:
<img width="724" height="139" alt="image" src="https://github.com/user-attachments/assets/554f71f8-d081-4566-b1ae-dfc208c6e874" />

For DC02, make sure to set the DNS server to DC01's IP address (172.16.1.12) so we can join it to the domain. Without this, you will not be able to join DC02 to the domain.

## Hostname & Domain Joining

Next, we want to change the hostname, which can also be seen in the screenshot below:

<img width="1062" height="174" alt="image" src="https://github.com/user-attachments/assets/1ba308d5-0d7f-4d60-9d8a-c30b4ca491e9" />

## Install AD DS

Now, we are going to start installing our Active Directory Services on DC02 using the commands in the screenshot below:

<img width="1486" height="298" alt="image" src="https://github.com/user-attachments/assets/577b5759-7663-4669-ac16-b869ea3db9ae" />

## Milestone02~~

To prepare mgmt01 for Ansible, we had to allow SSH on this device. We ran the following commands in PowerShell for it to take place:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```