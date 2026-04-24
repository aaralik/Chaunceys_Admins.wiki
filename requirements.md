# RVTM Board Tests List

## Test 1.1

**Task:** Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1

**Steps:** 

Log out
* W1
* W2
* MGMT1
* Power off DC1

Log in

* W1
* W2
* MGMT1

And you should still be able to login with a domain account even when one of the DC machines are turned off!

***

## Test 2.1

**Task:** DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or DHCP2, and run ipconfig /release and /renew from W1.

**Steps:** 

DHCP01 & DHCP02:

Run the following commands in order to setup dhcp:
```
sudo apt-get install isc-dhcp-server
sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.og
sudo nano /etc/dhcp/dhcpd.conf
```
Here is the link to our [dhpcd.conf](https://github.com/aaralik/Chaunceys_Admins/blob/main/dhcpd.conf) file.

Following this, do `sudo nano /etc/default/isc-dhcp-server`:

<img width="147" height="47" alt="image" src="https://github.com/user-attachments/assets/2dfe6305-9724-441d-860a-4a4659832181" />

And then:
```
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

For milestone02, we are changing from static to dynamic. Make sure workstation's are set to receive DHCP IP addresses. For this to work, first the dhcp machines should be configured. And then turn off one of the dhcp machines and type the following in the command line:

```
ipconfig /release
ipconfig /renew
```

And you should still be able to have a dhcp IP address even when one of the dhcp machines are turned off!

***

## Test 3.1

**Task:** MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.

**Steps:**

This is the syntax of the inventory.txt file. 

<img width="545" height="650" alt="image" src="https://github.com/user-attachments/assets/6fd8fc4f-8e9e-4500-b355-5dba59633814" />

And then we pinged all of our machines from mgmt02 through Ansible:

This will ping all Linux Boxes `ansible linux -i inventory.txt -m ping`

<img width="827" height="643" alt="image" src="https://github.com/user-attachments/assets/b1808da6-aca8-4d8a-9deb-e09d6f7d9665" />

This will ping all Windows Boxes `ansbible windows -i inventory.txt -m win_ping -u deployer@chauncey.local --ask-pass`

<img width="1281" height="490" alt="image" src="https://github.com/user-attachments/assets/c132bc48-b1a6-4f8d-b11b-6570d9652aca" />


***

## Test 4.1

**Task:** Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to help meet other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook.

**Steps:**

This is the syntax of the inventory.txt file. 

<img width="545" height="650" alt="image" src="https://github.com/user-attachments/assets/6fd8fc4f-8e9e-4500-b355-5dba59633814" />

This is the syntax for our playbook which is held in [moonbuggy.yml](https://github.com/aaralik/Chaunceys_Admins/blob/main/ansible/moonbuggy.yml)

<img width="588" height="387" alt="{D3CBD078-2605-4510-BBFF-485210587951}" src="https://github.com/user-attachments/assets/0d7e58ba-d64b-451e-894b-3df3908aceaa" />

To run this playbook we can use the command `ansible-playbook -i inventory.txt moonbuggy.yml -k -K`

To run the game application, all you will need to type is `moon-buggy`. This is what it looks like when moonbuggy application is in action:

<img width="1243" height="1076" alt="image" src="https://github.com/user-attachments/assets/13ccee95-0b32-474b-b88c-1c635bbf0cd1" />

***

## Test 5.1

**Task:** MGMT1, DC1, DC2, DFS1, DFS2, and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain, and at least one of your Linux systems as well.

**Steps:** 

Windows Systems
* Log on to WKS01, WKS02, MGMT01
  * Control Panel > System and Security > System
  * Find the domain section: "chauncey.local"
* Log on to DC01, DC02, DFS01, DFS02
  * Find the domain section: "chauncey.local"

Linux Systems
* Log on to DOCKER01, DHCP01, DHCP02, UTIL, MGMT02
  * Type `realm list` and it should pop up as "chauncey.local"

***

## Test 6.1

**Task:** Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).

**Steps:** 

Create the linux-admins group in AD as shown below:

<img width="609" height="246" alt="image" src="https://github.com/user-attachments/assets/af19bc51-396b-48b5-8cb9-879bd224a7f3" />

We then made the following changes in util-joyce:

The first thing we want to do on the util machine is navigate to the root user. From here, we want to create the sudoers file linux-admins using the following command:

`sudo visudo -f /etc/sudoers.d/linux-admins`

In the newly created file, enter the following lines:

`"%linux-admins@chauncey.local" ALL=(ALL) ALL %linux-admins ALL=(ALL) ALL`

The reason we make sure to input both of these lines is that one uses a short-name DNS version to resolve the name.

And on util-joyce, you can see that it can gain root access. 

<img width="411" height="145" alt="image" src="https://github.com/user-attachments/assets/d2ddbb39-15c4-4006-b3d0-1f0cd7fa9074" />

***

## Test 7.1

**Task:** Install Docker and a wiki/application of your choice on Docker. (NOT WORDPRESS!)

**Steps:** 

Here are the commands we used to install docker:

```
sudo apt update

sudo apt install ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \

"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \

$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \ 

sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

apt-cache policy docker-ce

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl status docker (it should be running 🏃)

docker run hello-world (this is to double check that your installation is working correctly and that you can access and download images from Docker Hub)
```

We will begin the docker-compose installation:

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version (this should show you a version if everything went accordingly!)

docker run --rm archlinux:latest /bin/echo "HELLO"

docker images (to check and see if the command we just ran worked)

sudo ufw enable (enabling firewall)
```

To run the docker compose file:

First of all we created the the compose.yaml file as shown below:

<img width="681" height="289" alt="image" src="https://github.com/user-attachments/assets/b591c526-e253-4eb8-a3cf-c5086efdb84f" />

Following this, we ran `docker compose up -d` and `docker compose ps`

Then, we navigated to one of our Windows machines and can see that our gitea is running !!

<img width="1424" height="730" alt="image" src="https://github.com/user-attachments/assets/8236884a-42bf-40f5-af42-811b5a596321" />

***

## Test 8.1

**Task:** Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.

**Steps:** 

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

<img width="849" height="557" alt="image" src="https://github.com/user-attachments/assets/900ba237-a544-47f4-946d-84f37dc3c7f6" />

Here is another screenshot of what it should look like:

<img width="860" height="556" alt="image" src="https://github.com/user-attachments/assets/af52d17a-44be-4407-a7ab-51a09cfa5caa" />

***

## Test 9.1

**Task:** Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.

**Steps:** 

First find an image you would like to make your wallpaper then put it into a folder on the network drive.

Make sure that the folder is shared on the network and users can access it.

Right-click the Wallpapers folder → Properties -> Go to Sharing tab -> Click Advanced Sharing -> Check Share this folder -> Click Permissions

Add: Authenticated Users -> Give Read permission -> Click OK → Apply

Once that's done and you know you can access it on WKS01 & WKS02 we can then make a GPO

Open Group Policy Management
Create a new OU called Wallpaper, Then on Active Directory Move WKS01, WKS02 and MGMT01 into the new OU called Wallpaper

Then in GPO right click Wallpaper OU and "Create a GPO in this domain, and Link it here" I named mine The Company's Willis.

After this we have to edit a current GPO to enable loopback

Go to Computer Configuration → Policies → Administrative Templates → System → Group Policy

Then find and set User Group Policy loopback processing mode → Enabled

Mode: Merge

Create a GPO related to Wallpapers:

<img width="872" height="662" alt="image" src="https://github.com/user-attachments/assets/7459a55e-cd98-4771-9143-3f3a1e901a2a" />

Now to set the wallpaper go to User Configuration

User Configuration → Policies → Administrative Templates → Desktop → Desktop

Desktop Wallpaper → Enabled | \\MGMT01-JOYCE\Wallpaper\Chauncey.jpg | Style: Fill

Then to apply it on CMD for each respective workstation gpupdate /force


***

## Test 10.1

**Task:** Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.

**Steps:** 

Creating a DFS namespace & Add targets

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

Creating the the profile path, home directory, and home drive for chauncey-da: 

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

From here on, head to WKS01 and WKS02 to see the H: drive appear in "This PC" section. Create a file and make sure that it appears in both!


***

## Test 11.1

**Task:** Use Ansible to install an apt-package.

**Steps**

First, we created a yaml file link [here](https://github.com/aaralik/Chaunceys_Admins/blob/main/cowsay.yml) and ran that on mgmt02 through Ansible:

<img width="760" height="252" alt="image" src="https://github.com/user-attachments/assets/c02e7ddb-4d2f-4c85-8fc6-4d1c2130cb20" />

Following this, we saw it in action in util-joyce:

<img width="327" height="146" alt="image" src="https://github.com/user-attachments/assets/385b0e73-e56c-4f8b-b632-c6f3a1b2f2b2" />

So the apt package was a success!!

***

## Test 12.1

**Task:** Use Ansible to install a yum package.

**Steps:** 

None of our machines are rocky! So we in fact cannot install a YUM package Instead we have to install a package via SNAP.

[thebeaver.yml](https://github.com/aaralik/Chaunceys_Admins/blob/main/ansible/thebeaver.yml)

That is the playbook simply run it as you would any other and you will have successfully installed a SNAP package onto Util:

<img width="982" height="449" alt="image" src="https://github.com/user-attachments/assets/7b10d8b4-dc6b-4f57-8e53-97b5bbe5712c" />

Here is the tree command in action on the util-joyce machine:

<img width="531" height="196" alt="image" src="https://github.com/user-attachments/assets/caa663b3-1c2e-48a1-a95b-49b0f13be5e2" />


***

## Test 13.1

**Task:** Use Ansible to add a new Linux local user can be an SSH user or one with a password.

**Steps:** 

On mgmt02, run the Ansible playbook that creates the Linux local user.

<img width="1264" height="461" alt="image" src="https://github.com/user-attachments/assets/f1071351-7f8b-4e8e-8859-8777cb8eaba0" />

Here is a link to our [playbook](https://github.com/aaralik/Chaunceys_Admins/blob/main/ansible/adminassemble.yml)

It shall pop up under users:

<img width="1202" height="221" alt="image" src="https://github.com/user-attachments/assets/3560a5e5-6946-493e-8566-42091df4045e" />


***

## Test 14.1

**Task:** Use Ansible to add a new Windows domain user.

**Steps:** 

On mgmt02, run the Ansible playbook that creates the Windows local user.

<img width="1264" height="461" alt="image" src="https://github.com/user-attachments/assets/f1071351-7f8b-4e8e-8859-8777cb8eaba0" />

Here is a link to our [playbook](https://github.com/aaralik/Chaunceys_Admins/blob/main/ansible/adminassemble.yml)

It shall pop up under users:

<img width="521" height="505" alt="image" src="https://github.com/user-attachments/assets/00e883d8-b39e-4c46-978e-b49b12ed7d8f" />

Here is another picture showing this:
<img width="412" height="546" alt="image" src="https://github.com/user-attachments/assets/5e6bb092-8f24-4bf1-90d0-ba9a07d39915" />
