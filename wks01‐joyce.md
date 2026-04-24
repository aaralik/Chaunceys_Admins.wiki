# wks01 🌲 

This will be a regular workstation for users for our final project.
***
## Network Adapters

* LAN
***

## IP Address

Since we are using a Windows OS version 11, I navigated to "View Network Connections > Ethernet > Properties > IPv4 Properties. The following configuration was set:

* Before DHCP: 172.16.1.101

* After DHCP: 172.16.1.100

* Default Gateway: 172.16.1.2

## Milestone01~~

## Account Creation

We renamed our PC name by going to this following location "File Explorer > This PC > Properties > Rename this PC > wks01-joyce"

Moving on, we made a new admin account by navigating to "lusrmgr.msc" and then following this go to Users and right click to make a New User and then add a user name of "chauncey". Make sure to set a password and choose "Password Never Expires". After that, go to "Groups" and add the "chauncey" user into the Administrator's group. After that restart is needed for these changes to apply.

## Domain Joining

We then added "chauncey.local" to the domain and created PTR records for it in mgmt01-joyce:

<img width="304" height="370" alt="image" src="https://github.com/user-attachments/assets/60cd59da-c6d8-4b61-b3e1-0f28b56790bc" />

***

## Milestone02~~

## DHCP & DYNAMIC IP ADDRESS

For milestone02, we are changing from static to dynamic. For this to work, first, the DHCP machines should be configured. After that, we will be going to the command line and typing the following:

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

## Milestone03~~

From the command line, type `gpupdate /force` and it should show the new corporate wallpaper!

***

## Time Synchronization

We used the following commands below to make sure wks01 and wks02 are on the same time zone as the other machines:

```
Set-TimeZone -Id "Eastern Standard Time"
w32tm /config /manualpeerlist:172.16.1.12 /syncfromflags:manual /update
w32tm /resync /force
Get-Date
```

***


## DFS Verification

Now we are going to perform the following commands to complete our verification of DFS on wks01: 

```
gpupdate /force
gpresult /r /scope:user
```

Check that the H drive is mapped: 

```
Get-PSDrive H
```

Write a test file:

```
echo "DFS test" > H:\test.txt
```

gpupdate /force — forces an immediate refresh of Group Policy on the workstation, so the H: drive mapping GPO is applied without waiting for the next cycle

gpresult /r /scope:user — shows which GPOs are actually being applied to the logged-in user; you'd look here if the drive isn't mapping to confirm the policy is in scope

Get-PSDrive H — confirms that PowerShell recognizes the H: drive as a mapped drive (root, provider, etc.).

Add test files into the drive!

<img width="767" height="581" alt="image" src="https://github.com/user-attachments/assets/5d3aeebc-bca7-4f2c-b1c4-91a791810fd7" />

Now perform the same thing on [wks02](https://github.com/aaralik/Chaunceys_Admins/wiki/wks02‐joyce#dfs-verification)