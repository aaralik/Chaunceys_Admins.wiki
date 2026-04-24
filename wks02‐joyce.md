# wks02 🌳 

This will be a regular workstation for users for our final project.
***
## Network Adapters

* LAN
***

## IP Address

Since we are using a Windows OS version 11, I navigated to "View Network Connections > Ethernet > Properties > IPv4 Properties. The following configuration was set:

* Before DHCP: 172.16.1.102

* After DHCP: 172.16.1.101

* Default Gateway: 172.16.1.2

## Milestone01~~

## Account Creation

We renamed our PC name by going to this following location "File Explorer > This PC > Properties > Rename this PC > wks02-joyce"

Moving on, we made a new admin account by navigating to "lusrmgr.msc" and then following this go to Users and right click to make a New User and then add a user name of "chauncey". Make sure to set a password and choose "Password Never Expires". After that, go to "Groups" and add the "chauncey" user into the Administrator's group. After that restart is needed for these changes to apply.

## Domain Joining

We then added "chauncey.local" to the domain and created PTR records for it in mgmt01-joyce:

<img width="352" height="430" alt="image" src="https://github.com/user-attachments/assets/92e07910-e391-47ea-8b31-451e60fc81d6" />

***
## Milestone02~~
## DHCP & DYNAMIC IP ADDRESS

For milestone02, we are changing from static to dynamic. For this to work, first the dhcp machines should be configured. After that we will be going to the command line and typing the following:

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

## Milestone03~~

From the command line type `gpupdate /force` and it should show the new corporate wallpaper!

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

Like on [wks01](https://github.com/aaralik/Chaunceys_Admins/wiki/wks01‐joyce#dfs-verification), we are going to perform the following commands:

```
gpupdate /force
gpresult /r /scope:user
```

Check that the H drive is mapped: 

```
Get-PSDrive H
```

Add test files into the drive!

Now we can perform the last part of our verification on [mgmt01](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt01‐joyce#create-dfs-namespace--add-targets). 

<img width="767" height="581" alt="image" src="https://github.com/user-attachments/assets/5d3aeebc-bca7-4f2c-b1c4-91a791810fd7" />
