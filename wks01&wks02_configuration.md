# wks01 & wks02

For the hardware settings of wks01, you need to change the network adapter to LAN.

Following this, I renamed my by PC name by going to this following location "File Explorer > This PC > Properties > Rename this PC > wks01-yourname"

Moving on, I made a new admin account by navigating to "lusrmgr.msc" and then following this go to Users and right click to make a New User and then add a user name of "first.last-loc". Make sure to set a password and choose "Password Never Expires". After that, go to "Groups" and add the "first.last-loc" user into the Administrator's group.

Furthermore, since we are using a Windows OS version 11, I navigated to "View Network Connections > Ethernet > Properties > IPv4 Properties. The following configuration was set:

<image goes here>

After that restart is needed for these changes to apply.