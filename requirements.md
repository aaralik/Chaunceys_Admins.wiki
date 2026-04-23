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

## Test 11.1

**Task:** Use Ansible to install an apt-package.

**Steps**

First, we created a yaml file link [here](https://github.com/aaralik/Chaunceys_Admins/blob/main/cowsay.yml) and ran that on mgmt02 through Ansible:

<img width="760" height="252" alt="image" src="https://github.com/user-attachments/assets/c02e7ddb-4d2f-4c85-8fc6-4d1c2130cb20" />

Following this, we saw it in action in util-joyce:

<img width="327" height="146" alt="image" src="https://github.com/user-attachments/assets/385b0e73-e56c-4f8b-b632-c6f3a1b2f2b2" />

So the apt package was a success!!

***
