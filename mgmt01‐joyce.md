# mgmt01 💻 

This documentation will focus entirely on setting up the tools we will use on mgmt01, such as DNS, DHCP, and others. 

***

## Network Adapters:

* LAN

***
## IP Address:

Ethernet > Properties > IPv4 Properties

* LAN IP: 172.16.1.14

* Default Gateway: 172.16.1.2

***

## Milestone01~~

## Account Creation

We renamed our PC name by going to this following location "File Explorer > This PC > Properties > Rename this PC > mgmt01-joyce"

Moving on, we made a new admin account by navigating to "lusrmgr.msc" and then following this go to Users and right click to make a New User and then add a user name of "chauncey". Make sure to set a password and choose "Password Never Expires". After that, go to "Groups" and add the "chauncey" user into the Administrator's group. We made a few more accounts which are chauncey-adm, chauncey-user, chauncey-da etc.

***

## Server Manager Setup

First step is going to be going to the server manager and installing the tools needed. 

Server manager > manage > add roles and features > features (select the same from below)

<img width="657" height="469" alt="Screenshot 2026-03-31 171530" src="https://github.com/user-attachments/assets/05fabfad-e144-471e-a082-79bf09981179" />

***

## Domain Controller

Since we ran commands on both DC machines earlier, we don't have to set up anything on DC01, and only a small portion on DC02 to get our redundant AD. 

From Server Manager, follow the prompts and boxes seen in the screenshot below:

<img width="1526" height="1118" alt="image" src="https://github.com/user-attachments/assets/bce2bd0d-201a-4573-9361-6c0554e9d999" />

In this window above, make sure to supply credentials to operate. 

<img width="1520" height="1120" alt="image" src="https://github.com/user-attachments/assets/1e3ee120-6980-4a9a-9946-25194a2841e5" />

<img width="1520" height="1114" alt="image" src="https://github.com/user-attachments/assets/19ce8120-33c7-4dd2-9a8c-545f10dadaa6" />

The box above shows that we will use DC01 as our replication Domain for the domain controller. 

All other windows are in their default configuration so that we can proceed with the installation. 

<img width="1522" height="1114" alt="image" src="https://github.com/user-attachments/assets/7b30056e-5bb9-44f2-b004-ce6a8ab88c24" />

Once the install finishes, you have now replicated DC01 onto DC02.

***

# DNS

Now, we are going to configure DNS on DC01 so that all of our machines register in our domain with their computer names, not just their IP addresses. This will also make it easier to identify and connect both in-domain and outside-domain users and computers. 

Navigate to the DNS manager on Server Manager: 

<img width="2476" height="742" alt="image" src="https://github.com/user-attachments/assets/f016e0e3-af78-43e0-9d5f-95923cc75a2a" />

Right-click on DC01-JOYCE and navigate to DNS Manager, since DNS services should already be installed. 

<img width="1512" height="1056" alt="image" src="https://github.com/user-attachments/assets/1ec74349-c0a3-43bc-8c09-718ffb227f43" />

From this point, we want to navigate to reverse lookup zones, so we actually add our network as a DNS server. 

Add a reverse lookup zone and complete all basic configuration up to the Network ID page. 

<img width="998" height="790" alt="image" src="https://github.com/user-attachments/assets/784faabb-5080-475b-b683-86b97fb7c68a" />

In the screenshot above, you can see the configuration for our network's reverse lookup zone. 

<img width="1000" height="794" alt="image" src="https://github.com/user-attachments/assets/251dbdac-d0b5-492d-8c0c-85099092940f" />

The final page should look like the image above. 

## Why Wait? 

I waited to install DNS until after we set up our redundant AD between DC01 and DC02 to test its redundancy. In theory, they should be updating consistently to maintain seamless failover. So, everything done on DC01 should automatically update on DC02. It was also a good way to verify if we had set up the redundant AD correctly. We now can see dc01-joyce and dc02-joyce present within the DNS Manager:

<img width="1512" height="1062" alt="image" src="https://github.com/user-attachments/assets/1f1e5a6c-5d02-438a-94c2-b93c54b17e61" />

***

## Domain Joining

Now we can join the remaining computers we set up to the domain. To test that we are properly running our DNS server, we can add mgmt01 to the DNS server. Here we have the following IP configurations:

* Preferred DNS Server: 172.16.1.12

* Alternate DNS Server: 172.16.1.13

<img width="794" height="914" alt="image" src="https://github.com/user-attachments/assets/88fd2f7d-6e28-4f91-a5c2-333efb87171c" />

To join other computers to the domain, make sure those machines are listed in your server's DNS manager. 

<img width="1066" height="422" alt="image" src="https://github.com/user-attachments/assets/f32c159f-8f1a-4e4d-994f-14056ef60aa4" />

Now, you should be able to add our DNS server to the IP configuration of the other computers in the domain. 

<img width="300" height="130" alt="image" src="https://github.com/user-attachments/assets/35998995-c7a6-41cc-a030-9397b603c3aa" />

With that, we have successfully configured our DNS server through mgmt01-joyce!!!

## Milestone02~~

To prepare mgmt01 for Ansible, we had to allow SSH on this device. We ran the following commands in PowerShell for it to take place:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

Now it should appear in Services as "OpenSSH SSH Server":

<img width="465" height="66" alt="image" src="https://github.com/user-attachments/assets/d5ee15a7-6f43-45b1-9dec-7bccbe3693e9" />

Later, when the dhcp01-joyce, dhcp02-joyce, and util-joyce was setup, we added PTR records for them in DNS Manager and a screenshot of this can be found below:

<img width="911" height="347" alt="image" src="https://github.com/user-attachments/assets/413fcad5-48ad-49c6-a963-2458f6cef04c" />

***

## Milestone03~~

## Linux Admins: 

On mgmt01, we want to create a security group called linux-admins. This group should be able to sudo to root on one of your Linux systems. 

To create a security group, navigate to the homepage of your server manager and, under tools, select Active Directory Users and Computers.

<img width="1283" height="764" alt="image" src="https://github.com/user-attachments/assets/1c37f5ca-c080-416c-b2db-034a9e9a146b" />

<img width="756" height="529" alt="image" src="https://github.com/user-attachments/assets/2d62ff52-a249-40d8-9b16-cb4ffddc9184" />

From the page seen above, navigate to the Users directory on the left-hand side, and right-click it to create a new group: 

<img width="758" height="537" alt="image" src="https://github.com/user-attachments/assets/5ae8d5cb-f323-465c-8c9c-79efbacf2e40" />

Input all the information pertaining to the security group you're creating, as the one we created was for linux-admins, as seen in the screenshot below: 

<img width="1283" height="764" alt="image" src="https://github.com/user-attachments/assets/0b49d51f-fbb7-4277-ba7a-878e8919e189" />

Next, we need to add users to our Linux-admins group. The screenshots below show how to add one of our existing admin accounts to the linux-admins group. 

<img width="798" height="910" alt="image" src="https://github.com/user-attachments/assets/031472d0-356c-422c-96a9-a96c55c42129" />

Next, we want to create the Linux admin user for this step. The screenshot below shows the user I created. 

<img width="830" height="1088" alt="image" src="https://github.com/user-attachments/assets/41a0ddd2-58c0-4cc8-95b3-c2a5cec33bf3" />

### We are now officially done with all the steps on the Windows machine. The following configuration will be carried over to the [util](https://github.com/aaralik/Chaunceys_Admins/wiki/util‐joyce#linux-admins) machine. 

---

## Corporate Wallpaper

First find an image you would like to make your wallpaper then put it into a folder on the network drive. 

Make sure that the folder is shared on the network and users can access it.

Right-click the Wallpapers folder → Properties -> Go to Sharing tab -> Click Advanced Sharing -> Check Share this folder -> Click Permissions

Add: `Authenticated Users` -> Give Read permission -> Click OK → Apply

Once that's done and you know you can access it on WKS01 & WKS02 we can then make a GPO

- Open Group Policy Management 

Create a new OU called Wallpaper, Then on Active Directory Move WKS01, WKS02 and MGMT01 into the new OU called Wallpaper 

Then in GPO right click Wallpaper OU and "Create a GPO in this domain, and Link it here" I named mine The Company's Willis.

After this we have to edit a current GPO to enable loopback

Go to Computer Configuration
 → Policies
   → Administrative Templates
     → System
       → Group Policy

Then find and set User Group Policy loopback processing mode → Enabled
- Mode: Merge

<img width="938" height="664" alt="Screenshot 2026-04-22 194636" src="https://github.com/user-attachments/assets/113cd004-5ca9-42d5-9a7b-3edcb01442b0" />


Now to set the wallpaper go to User Configuration 

User Configuration
 → Policies
   → Administrative Templates
     → Desktop
       → Desktop

Desktop Wallpaper → Enabled   |  `\\MGMT01-JOYCE\Wallpaper\Chauncey.jpg`   |  Style: Fill


Then to apply it on CMD for each respective workstation   `gpupdate /force`

***

## Create DFS namespace & Add targets

To continue with our DFS creation, we are going to do the following commands on our mgmt01 machine:

```
New-DfsnRoot -TargetPath "\\dfs01-joyce\Profiles$" -Type DomainV2 -Path "\\chauncey.local\Profiles"
New-DfsnRoot -TargetPath "\\dfs01-joyce\Homes$" -Type DomainV2 -Path "\\chauncey.local\Homes"

New-DfsnRootTarget -Path "\\chauncey.local\Profiles" -TargetPath "\\dfs02-joyce\Profiles$"
New-DfsnRootTarget -Path "\\chauncey.local\Homes" -TargetPath "\\dfs02-joyce\Homes$"
```

You can verify the commands above by running the commands below: 

```
Get-DfsnRootTarget -Path "\\chauncey.local\Profiles"
Get-DfsnRootTarget -Path "\\chauncey.local\Homes"
```

Now we can set-up the actual DFS Replication using the commands below: 

```
New-DfsReplicationGroup -GroupName "ProfilesRG" -DomainName "chauncey.local"
New-DfsReplicatedFolder -GroupName "ProfilesRG" -FolderName "Profiles" -DomainName "chauncey.local"
Add-DfsrMember -GroupName "ProfilesRG" -ComputerName "dfs01-joyce" -DomainName "chauncey.local"
Add-DfsrMember -GroupName "ProfilesRG" -ComputerName "dfs02-joyce" -DomainName "chauncey.local"
Set-DfsrMembership -GroupName "ProfilesRG" -FolderName "Profiles" -ComputerName "dfs01-joyce" -ContentPath "C:\DFSRoots\Profiles" -PrimaryMember $true -DomainName "chauncey.local" -Force
Set-DfsrMembership -GroupName "ProfilesRG" -FolderName "Profiles" -ComputerName "dfs02-joyce" -ContentPath "C:\DFSRoots\Profiles" -PrimaryMember $false -DomainName "chauncey.local" -Force
Add-DfsrConnection -GroupName "ProfilesRG" -SourceComputerName "dfs01-joyce" -DestinationComputerName "dfs02-joyce" -DomainName "chauncey.local"
New-DfsReplicationGroup -GroupName "HomesRG" -DomainName "chauncey.local"
New-DfsReplicatedFolder -GroupName "HomesRG" -FolderName "Homes" -DomainName "chauncey.local"
Add-DfsrMember -GroupName "HomesRG" -ComputerName "dfs01-joyce" -DomainName "chauncey.local"
Add-DfsrMember -GroupName "HomesRG" -ComputerName "dfs02-joyce" -DomainName "chauncey.local"
Set-DfsrMembership -GroupName "HomesRG" -FolderName "Homes" -ComputerName "dfs01-joyce" -ContentPath "C:\DFSRoots\Homes" -PrimaryMember $true -DomainName "chauncey.local" -Force
Set-DfsrMembership -GroupName "HomesRG" -FolderName "Homes" -ComputerName "dfs02-joyce" -ContentPath "C:\DFSRoots\Homes" -PrimaryMember $false -DomainName "chauncey.local" -Force
Add-DfsrConnection -GroupName "HomesRG" -SourceComputerName "dfs01-joyce" -DestinationComputerName "dfs02-joyce" -DomainName "chauncey.local"
```

Now we can create and configure the GPO, which can all be done through powershell using the following commands: 

```
New-GPO -Name "DFS-ProfileRedirection" -Domain "chauncey.local"
New-GPLink -Name "DFS-ProfileRedirection" -Target "OU=The Computers,DC=chauncey,DC=local"

$gpo = "DFS-ProfileRedirection"

Set-GPRegistryValue -Name $gpo `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders" `
  -ValueName "Personal" -Type ExpandString `
  -Value "\\chauncey.local\Homes\%USERNAME%"

Set-GPRegistryValue -Name $gpo `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders" `
  -ValueName "Desktop" -Type ExpandString `
  -Value "\\chauncey.local\Profiles\%USERNAME%\Desktop"
```

We will be creating the users, OU, and the set profile paths:

```
New-ADUser -Name "wks01-user" -SamAccountName "wks01-user" -AccountPassword (ConvertTo-SecureString "Chauncey1!" -AsPlainText -Force) -Enabled $true
New-ADUser -Name "wks02-user" -SamAccountName "wks02-user" -AccountPassword (ConvertTo-SecureString "Chauncey1!" -AsPlainText -Force) -Enabled $true
 
New-ADOrganizationalUnit -Name "Workstation Users" -Path "DC=chauncey,DC=local"
 
Move-ADObject -Identity "CN=wks01-user,CN=Users,DC=chauncey,DC=local" -TargetPath "OU=The Computers,DC=chauncey,DC=local"
Move-ADObject -Identity "CN=wks02-user,CN=Users,DC=chauncey,DC=local" -TargetPath "OU=The Computers,DC=chauncey,DC=local"
 
Get-ADUser -Filter * -SearchBase "OU=The Computers,DC=chauncey,DC=local" | ForEach-Object {
    Set-ADUser $_ `
      -ProfilePath "\\chauncey.local\Profiles\$($_.SamAccountName)" `
      -HomeDirectory "\\chauncey.local\HomeDirectories\$($_.SamAccountName)" `
      -HomeDrive "H:"
}
```

We can also set the profile and home directory paths for users from PowerShell using the commands seen below:

```
Get-ADUser -Filter * -SearchBase "OU=The Computers,DC=chauncey,DC=local" | ForEach-Object {
    Set-ADUser $_ `
      -ProfilePath "\\chauncey.local\Profiles\$($_.SamAccountName)" `
      -HomeDirectory "\\chauncey.local\Homes\$($_.SamAccountName)" `
      -HomeDrive "H:"
}
```

To verify, use the commands below: 

```
Get-ADUser -Filter * -SearchBase "OU=The Computers,DC=chauncey,DC=local" `
  -Properties ProfilePath, HomeDirectory, HomeDrive | `
  Select-Object Name, ProfilePath, HomeDirectory, HomeDrive
```
Creating the the profile path, home directory, and home drive for chauncey-da
```
Set-ADUser chauncey-da `
  -ProfilePath "\\chauncey.local\Profiles\chauncey-da" `
  -HomeDirectory "\\chauncey.local\Homes\chauncey-da" `
  -HomeDrive "H:"

Get-ADUser chauncey-da -Properties ProfilePath,HomeDirectory,HomeDrive
```

The next step of the verification can be found on the documentation pages for [wks01](https://github.com/aaralik/Chaunceys_Admins/wiki/wks01‐joyce#dfs-verification) and [wks02](https://github.com/aaralik/Chaunceys_Admins/wiki/wks02‐joyce#dfs-verification). 

After performing both verifications, we can now perform the final verification step with the following command on mgmt01:

```
Get-ChildItem "\\chauncey.local\Homes\chauncey-user"
```

There should be an "H:" drive visible on both wks01 and wks02 and you should be able to create files in them and have them transfer over to each other!

***

## RDP GPO for wks01 and wks02

On mgmt01, the first thing we must do is install the **Group Policy Management Console**, as it is not installed by default. We did this using PowerShell by entering the following command:

`Add-WindowsFeature GPMC`

We Created a GPO and linked it:

* Server Manager → Tools → Group Policy Management 
  * Forest: chauncey.local → Domains → chauncey.local

<img width="611" height="374" alt="image" src="https://github.com/user-attachments/assets/5c27d873-a3ed-4e5e-9cdf-97bfb7b9cd8c" />

Security Filtering:

Authenticated Users

Delegation (Advanced):

Authenticated Users → Read + Apply Group Policy

***
Computer Configuration
→ Policies
→ Administrative Templates
→ Windows Components
→ Remote Desktop Services
→ Remote Desktop Session Host
→ Connections

Allow users to connect remotely using Remote Desktop Services → Enabled

***

Computer Configuration
→ Policies
→ Administrative Templates
→ Windows Components
→ Remote Desktop Services
→ Remote Desktop Session Host
→ Security

Require use of specific security layer

Enabled
Security Layer: RDP

2. Require user authentication (NLA)

Disabled

***
Setting up Firewall Rules:

Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Windows Defender Firewall with Advanced Security
→ Inbound Rules

Created rule:

Type: Predefined
Selected: Remote Desktop
Allowed connection

Results should look like this:

TCP-In enabled
UDP-In enabled 
Shadow rule enabled 

***

To ensure RDP wasn't blocked, we used the following commands:

```
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0
netsh advfirewall firewall set rule group="Remote Desktop" new enable=yes
Restart-Service TermService -Force
```

You should now be able to RDP into wks02 from wks01 and from wks01 to wks02!!!