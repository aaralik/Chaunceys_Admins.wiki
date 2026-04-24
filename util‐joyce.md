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

## Milestone02~~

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
sudo useradd -m deployer (run with -m so that the deployer account can have a home directory.)
sudo passwd deployer
sudo usermod -aG sudo deployer
cd /etc/sudoers.d
sudo nano sys265
```

Inside the sys265 file, here is the information you can find:

<img width="601" height="69" alt="image" src="https://github.com/user-attachments/assets/f4e19117-d87b-40fe-a6f2-b52674f311a5" />

***

## Moonbuggy 

In the screenshots below, you can see the Moonbuggy application we installed with [Ansible](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt02%E2%80%90joyce#ansible-playbook) actively running on the util system. 

To run the game application, all you will need to type is `moon-buggy`

<img width="1243" height="1076" alt="image" src="https://github.com/user-attachments/assets/b5f6be87-373e-4242-869e-627a89f2f198" />

This is what it looks like when playing the game. You will need to use the spacebar.

<img width="1752" height="794" alt="image" src="https://github.com/user-attachments/assets/8a5ffe08-ec3e-418c-9e60-e1097fca7778" />

Here is our account "joe" on the scoreboard:

<img width="504" height="569" alt="image" src="https://github.com/user-attachments/assets/d1a8966d-ad2b-498e-93c3-23c6d9b8af54" />

***

## Milestone03~~

## Linux Admins

The first thing we want to do on the util machine is navigate to the root user. From here, we want to create the sudoers file ``linux-admins`` using the following command: 

``sudo visudo -f /etc/sudoers.d/linux-admins``

In the newly created file, enter the following lines:

``"%linux-admins@chauncey.local" ALL=(ALL) ALL``
``%linux-admins ALL=(ALL) ALL``

The reason we make sure to input both of these lines is that one uses a short-name DNS version to resolve the name. 

With all of this complete, we can now test our Linux admin account, which can be seen in this [video](https://drive.google.com/file/d/1nusruuf15hfXyTgxFinmt5DJMXy0oEwj/view?usp=sharing)

***

## Cowsay

We were able to get cowsay through an apt package from Ansible on mgmt02. Here is what our cowsay running looks like:

<img width="291" height="135" alt="image" src="https://github.com/user-attachments/assets/41047a8d-b197-4592-ae95-fcdc33c4c696" />

You can view the Ansible APT package installing process from this [link](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt02%E2%80%90joyce#ansible-apt-package-install)

## Ansible Snap Package

Using snap in Ansible, we downloaded the tree package and here it is shown running on util:

<img width="531" height="196" alt="image" src="https://github.com/user-attachments/assets/7797119b-81ba-405b-8347-050beec7dc19" />

You can also view the Ansible SNAP package installing process using this [link](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt02%E2%80%90joyce#ansible-snap-package-install)