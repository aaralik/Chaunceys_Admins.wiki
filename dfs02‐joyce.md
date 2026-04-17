# dfs02 🌷  

A distributed file system (DFS) is a file system that spans across multiple file servers or multiple locations

## Network Adapters

* LAN

***

## IP Address

* LAN: 172.16.1.104
* Default Gateway: 172.16.1.2

First, configure the IP address of the dfs02, which can be seen in the screenshots below:

<img width="770" height="182" alt="image" src="https://github.com/user-attachments/assets/94a6f3f7-92d2-442a-9372-9cfec4fb30d1" />

## Hostname & Domain Joining

Next, we want to change the hostname, which can also be seen in the screenshot below:

<img width="781" height="231" alt="image" src="https://github.com/user-attachments/assets/76bca7d2-1d2a-430e-868d-7e7dc5c6cf7d" />

## Preparation for Ansible

To prepare dfs02 for Ansible, we had to allow SSH on this device. We ran the following commands in PowerShell for it to take place:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```