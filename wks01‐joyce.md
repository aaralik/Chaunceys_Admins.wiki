# w01 & w02

For the hardware settings of wks01, you need to change the network adapter to LAN.

Following this, I renamed my by PC name by going to this following location "File Explorer > This PC > Properties > Rename this PC > wks01-joyce"

Moving on, I made a new admin account by navigating to "lusrmgr.msc" and then following this go to Users and right click to make a New User and then add a user name of "chauncey-loc". Make sure to set a password and choose "Password Never Expires". After that, go to "Groups" and add the "chauncey-loc" user into the Administrator's group.

Furthermore, since we are using a Windows OS version 11, I navigated to "View Network Connections > Ethernet > Properties > IPv4 Properties. The following configuration was set:

w01:

<img width="315" height="356" alt="image" src="https://github.com/user-attachments/assets/1bfb342a-08c8-4aba-8ff0-b65e567095d3" />

w02:

<img width="441" height="501" alt="image" src="https://github.com/user-attachments/assets/8f50e071-3ab2-4bb7-aa94-29a885b47656" />

After that restart is needed for these changes to apply.

---
As of 4/7/26 w01 & w02 both now get served a dhcp IP address 