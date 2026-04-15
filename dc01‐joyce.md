# dc01 ☀️ 

This will be the documentation for one of our Domain Controllers used in our final project. The setup for the other domain controller machine (dc02-joyce) will be almost identical, and we will point out any differences as they come up. We were tasked with creating redundant Active Directory Domain Services and Domain Name System between the two machines, so that if one is offline or fails, the other can seamlessly take over. 

***

## Network Adapters
* LAN

***
## IP Addresses

* LAN: 172.16.1.12
* Default Gateway: 172.16.1.2

First, configure the IP address of the DC, which can be seen in the screenshots below: 

**DC01:**

<img width="1120" height="210" alt="image" src="https://github.com/user-attachments/assets/345a3e06-1f96-41b8-8316-7b24ae739371" />

***

## Milestone01~~

## Hostname & Domain Joining

Next, we want to change the hostname, which can also be seen in the screenshot below:

<img width="492" height="71" alt="image" src="https://github.com/user-attachments/assets/2aa04c88-365d-432f-9252-b35565424fa8" />

***

## Install AD DS 

Now, we are going to start installing our Active Directory Services on DC01 using the commands in the screenshots below: 

<img width="1486" height="298" alt="image" src="https://github.com/user-attachments/assets/f8844d0d-3f54-4649-a693-ab8b7ad33189" />

<img width="1854" height="486" alt="image" src="https://github.com/user-attachments/assets/5d57c9b0-6aff-4c9e-90d4-597eeda4c479" />

---

## Installing SSH
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd
Set-Service -Name sshd -StartupType Automatic

Get-Service sshd
```

<img width="915" height="387" alt="image" src="https://github.com/user-attachments/assets/57020fc1-2f2e-4d42-ad72-e295c906b7fe" />

## Milestone02~~

To prepare mgmt01 for Ansible, we had to allow SSH on this device. We ran the following commands in PowerShell for it to take place:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```