# dhcp01 ✨ 

This documentation will focus on setting up dynamic host configuration protocol for workstations to have dynamic IP assignments rather than static. There is a similar machine called dhcp02 which works in keeping a redundant dhcp environment.

***

## Network Adapters:

* LAN

***
## IP Address:

* LAN IP: 172.16.1.10

* Default Gateway: 172.16.1.2

Locate to the /etc/netplan directory and add the following configurations:

<img width="581" height="325" alt="image" src="https://github.com/user-attachments/assets/351e62d5-f974-4365-bb1b-63e858e1efed" />

Don't forget to `sudo netplan apply` and now when you type `ip a` you should be all set!

<img width="725" height="290" alt="image" src="https://github.com/user-attachments/assets/8a6e113f-b691-40e8-a790-75ebc20c45a2" />

***

## Milestone02~~

## Account Creation

`passwd`

`sudo adduser chauncey-loc` (will be asked for a password setup)

`sudo usermod -aG sudo chauncey-loc`

`sudo hostnamectl set-hostname dhcp01-joyce`

`exit` (you can see if the changes applied!)

We have to update the hostname in the hosts file:

`cd /etc/`

`sudo vi hosts`

`i`

You will need to replace the `127.0.1.1 ubuntu` with `127.0.1.1 dhcp01-joyce`.

## Domain Joining dhcp01:

Installing the following to domain join dhcp01:

```
sudo apt-get update
sudo realm discover chauncey.local
sudo apt-get install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli libnss-sss libpam-sss
sudo realm join chauncey.local
realm list
```

Now dhcp01 is domain joined and here is what it looks like:
<img width="576" height="366" alt="image" src="https://github.com/user-attachments/assets/35a8b888-f47e-4058-af12-c65454b026d1" />

## Setting up DHCP on dhcp01

Run the following commands in order to setup dhcp:

```
sudo apt-get install isc-dhcp-server
sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig
sudo nano /etc/dhcp/dhcpd.conf
```
Here is the link to our dhpcd.conf [file](https://github.com/aaralik/Chaunceys_Admins/blob/main/dhcpd.conf)

Following this, do `sudo nano /etc/default/isc-dhcp-server`:

<img width="147" height="47" alt="image" src="https://github.com/user-attachments/assets/b73bec04-41a8-4712-9371-7bd37870ef55" />

```
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

## Preparing dhcp01 for Ansible

Navigate to ``sudo vi /etc/ssh/sshd_config`` to disable remote root SSH and apply this change:

<img width="262" height="74" alt="image" src="https://github.com/user-attachments/assets/a4df8eb0-d6af-4883-9170-2c6d810888b2" />

```
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl statuts ssh (should be running now!)
sudo apt-get update
```

## Adding a deployer account

We used the following commands below to create a deployer account for Ansible

```
sudo useradd -m deployer (run with -m so that the deployer account can have a home directory.)
sudo passwd deployer
sudo usermod -aG sudo deployer
cd /etc/sudoers.d
sudo nano sys265
```

Inside the sys265 file here is the information you can find:

<img width="660" height="89" alt="image" src="https://github.com/user-attachments/assets/f4837197-1e65-486b-9921-ed57180af41d" />