# mgmt01

For the hardware settings of wks01, you need to change the network adapter to LAN.

Following this, I renamed my by PC name by going to this following location "File Explorer > This PC > Properties > Rename this PC > wks01-yourname"

Moving on, I made a new admin account by navigating to "lusrmgr.msc" and then following this go to Users and right click to make a New User and then add a user name of "first.last-loc". Make sure to set a password and choose "Password Never Expires". After that, go to "Groups" and add the "first.last-loc" user into the Administrator's group.

Furthermore, since we are using a Windows OS version 11, I navigated to "View Network Connections > Ethernet > Properties > IPv4 Properties. The following configuration was set:

<img width="444" height="499" alt="image" src="https://github.com/user-attachments/assets/3a5306af-0499-4b3a-9b33-6d6783057e5e" />

After that restart is needed for these changes to apply.

# mgmt02

Network Adapter: LAN

`sudo adduser chauncey` (adding a user) (will be asked for a password setup)

`sudo usermod -aG sudo chauncey` (sudo user)

`sudo hostnamectl set-hostname mgmt02-joyce`

`exit` (you can see if the changes applied!)

We have to update the hostname in the hosts file:

`cd /etc/`

`sudo vi hosts`

`i`

You will need to replace the 127.0.1.1 ubuntu with 127.0.1.1 mgmt02-joyce.


***

We need to configure the netplan so we will be locating ourselves to the /etc/netplan/ directory. Add the following configurations to the 50-cloud-init.yaml file:

<img width="337" height="257" alt="image" src="https://github.com/user-attachments/assets/3933a310-050f-4f6a-b6aa-dd178f40df1e" />

`sudo netplan apply`

***

Next, we need to continue the [setup](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt1-&-mgmt2-Tools-Set-up) from the server manager on mgmt01. 