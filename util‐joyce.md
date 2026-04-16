# util 🧰 

This documentation will focus on setting up our util machine, which will be used for running applications.

***

## Network Adapters:

* LAN

***
## IP Address:

* LAN IP: 172.16.1.15

* Default Gateway: 172.16.1.2

Locate the /etc/netplan directory and add the following configurations:

<img width="569" height="305" alt="image" src="https://github.com/user-attachments/assets/ffc31c06-29d8-48fb-8b34-f8bb395475d9" />

Don't forget to `sudo netplan apply` and now when you type `ip a` you should be all set!

<img width="656" height="282" alt="image" src="https://github.com/user-attachments/assets/d0cb5e14-2d9b-42f6-8ec0-1a07824454bb" />

***

## Account Creation

`passwd`

`sudo adduser chauncey` (will be asked for a password setup)

`sudo usermod -aG sudo chauncey`

`sudo hostnamectl set-hostname util-joyce`

`exit` (you can see if the changes applied!)

We have to update the hostname in the hosts file:

`cd /etc/`

`sudo vi hosts`

`i`

You will need to replace the `127.0.1.1 ubuntu` with `127.0.1.1 util-joyce`.

## Domain Joining util:

Installing the following on the domain join util:

```
sudo apt-get update
sudo realm discover chauncey.local
sudo apt-get install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli libnss-sss libpam-sss
sudo realm join chauncey.local
realm list
```

<img width="1724" height="30" alt="image" src="https://github.com/user-attachments/assets/14e3982d-8f37-4e68-872c-667bbcefeffb" />

Now util is domain-joined, and here is what it looks like:

<img width="531" height="370" alt="image" src="https://github.com/user-attachments/assets/6565bc83-af92-48be-b6fe-2fead934910c" />

## Preparing util for Ansible

Navigate to ``sudo vi /etc/ssh/sshd_config`` to disable remote root SSH and apply this change:

<img width="262" height="74" alt="image" src="https://github.com/user-attachments/assets/a4df8eb0-d6af-4883-9170-2c6d810888b2" />

```
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh (should be running now!)
sudo apt-get update
```

## Adding a deployer account

We used the following commands to create a deployer account for Ansible.

```
sudo useradd deployer
sudo passwd deployer
sudo usermod -aG sudo deployer
cd /etc/sudoers.d
sudo nano sys265
```

Inside the sys265 file, here is the information you can find:

<img width="601" height="69" alt="image" src="https://github.com/user-attachments/assets/f4e19117-d87b-40fe-a6f2-b52674f311a5" />

***

## Moonbuggy 

In the screenshots below, you can see the Moonbuggy application we installed with [Ansible](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt02‐joyce#ansible-on-mgmt02-joyce) actively running on the util system. 

<img width="2570" height="1570" alt="image" src="https://github.com/user-attachments/assets/4e3e7d24-069f-4e98-b24c-eb71970d6bf0" />

<img width="2564" height="1612" alt="image" src="https://github.com/user-attachments/assets/f97bb1f8-c281-4253-9c47-f97e61b00e90" />

***
