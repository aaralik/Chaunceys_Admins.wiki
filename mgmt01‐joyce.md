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