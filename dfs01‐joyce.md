# dfs01 🌹  

A distributed file system (DFS) is a file system that spans across multiple file servers or multiple locations

## Network Adapters

* LAN

***

## IP Address

* LAN: 172.16.1.103
* Default Gateway: 172.16.1.2

First, configure the IP address of the dfs01, which can be seen in the screenshots below:

<img width="780" height="122" alt="image" src="https://github.com/user-attachments/assets/0f38881b-5263-409e-860b-488a3cf6daf4" />

## Hostname & Domain Joining

Next, we want to change the hostname, which can also be seen in the screenshot below:

<img width="847" height="233" alt="image" src="https://github.com/user-attachments/assets/c2d0dbaa-47ad-4aaa-bc0e-caf3f27ea07d" />

## Preparation for Ansible

To prepare dfs01 for Ansible, we had to allow SSH on this device. We ran the following commands in PowerShell for it to take place:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```