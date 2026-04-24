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

***

## DFS Profile Redirection - W/ Group Policy

The next task we have to do is create a domain group policy that moves wks01 and wks02 user profiles and home directories to the DFS file share. 

To do this, we want to run the following commands: 

```
New-Item -Path "C:\DFSRoots\Homes" -ItemType Directory -Force
New-Item -Path "C:\DFSRoots\Profiles" -ItemType Directory -Force
 
New-SmbShare -Name "Homes$" -Path "C:\DFS\Homes" -FullAccess "chauncey\Domain Admins" -ChangeAccess "chauncey\Domain Users"
New-SmbShare -Name "Profiles$" -Path "C:\DFS\HomeDirectories" -FullAccess "chauncey\Domain Admins" -ChangeAccess "chauncey\Domain Users"
```

<img width="512" height="268" alt="image" src="https://github.com/user-attachments/assets/38ff8184-8dd2-404e-a67b-12b7586c9d4f" />

<img width="512" height="218" alt="image" src="https://github.com/user-attachments/assets/a0210a00-7924-40ca-b69b-7817aa0c5f95" />

Next, we can set our NTFS permissions on the DFS using the commands seen below:

```
$acl = Get-Acl "C:\DFSRoots\Profiles"
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("chauncey\Domain Users","Modify","ContainerInherit,ObjectInherit","None","Allow")
$acl.SetAccessRule($rule)
Set-Acl "C:\DFSRoots\Profiles" $acl
 
$acl = Get-Acl "C:\DFSRoots\Homes"
$acl.SetAccessRule($rule)
Set-Acl "C:\DFSRoots\Homes" $acl
```
<img width="512" height="81" alt="image" src="https://github.com/user-attachments/assets/70e038dd-45ae-4570-92bd-f210e1bbe2c0" />

The next steps will be performed on the mgmt01 machine, and you can find the documentation [here](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt01‐joyce#create-dfs-namespace--add-targets).

