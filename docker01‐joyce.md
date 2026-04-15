# docker01-joyce 🐋 

This documentation will focus on setting up dynamic host configuration protocol for workstations to have dynamic IP assignments rather than static. There is a similar machine called dhcp02 which works in keeping a redundant dhcp environment.

***

## Network Adapters:

* LAN

***
## IP Address:

* LAN IP: 172.16.1.5

* Default Gateway: 172.16.1.2

Locate to the /etc/netplan directory and add the following configurations:

<img width="494" height="257" alt="image" src="https://github.com/user-attachments/assets/2d836e7e-acb3-4099-a6b4-a124593d32e5" />

Don't forget to `sudo netplan apply` and now when you type `ip a` you should be all set!

<img width="535" height="236" alt="image" src="https://github.com/user-attachments/assets/0bbbd60f-c6c2-4a3f-b0bd-6de6443989cf" />

***

## Account Creation

`passwd`

`sudo adduser chauncey` (will be asked for a password setup)

`sudo usermod -aG sudo chauncey`

`sudo hostnamectl set-hostname docker01-joyce`

`exit` (you can see if the changes applied!)

We have to update the hostname in the hosts file:

`cd /etc/`

`sudo vi hosts`

`i`

You will need to replace the `127.0.1.1 ubuntu` with `127.0.1.1 docker01-joyce`.

## Domain Joining docker01:

Installing the following to domain join docker01:

```
sudo apt-get update
sudo realm discover chauncey.local
sudo apt-get install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli libnss-sss libpam-sss
sudo realm join chauncey.local
realm list
```

Now docker01 is domain joined and here is what it looks like:

<img width="441" height="294" alt="image" src="https://github.com/user-attachments/assets/22b28ef8-84ee-41a9-b48c-a07408df2259" />

## Preparing docker01 for Ansible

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
sudo useradd deployer
sudo passwd deployer
sudo usermod -aG sudo deployer
cd /etc/sudoers.d
sudo nano sys265
```

Inside the sys265 file here is the information you can find:

<img width="514" height="61" alt="image" src="https://github.com/user-attachments/assets/e3aea58f-3919-4fe8-ab35-b20177530e90" />
