# mgmt02 🖥️ 

This documentation will focus entirely on setting up the tools we will use on mgmt01, such as Ansible.

***

## Network Adapters:

* LAN

***
## IP Address:

* LAN IP: 172.16.1.151

* Default Gateway: 172.16.1.2

Locate to the /etc/netplan directory and add the following configurations:

<img width="406" height="361" alt="image" src="https://github.com/user-attachments/assets/45ea2d11-364e-4926-a487-0aa51a4d70b8" />

Don't forget to `sudo netplan apply` and now when you type `ip a` you should be all set!

<img width="1092" height="286" alt="image" src="https://github.com/user-attachments/assets/17c398dd-92be-4ae3-93f5-51185b5e6875" />

***

## Milestone01~~

## Account Creation

`passwd`

`sudo adduser chauncey` (will be asked for a password setup)

`sudo usermod -aG sudo chauncey`

`sudo hostnamectl set-hostname mgmt02-joyce`

`exit` (you can see if the changes applied!)

We have to update the hostname in the hosts file:

`cd /etc/`

`sudo vi hosts`

`i`

You will need to replace the `127.0.1.1 ubuntu` with `127.0.1.1 mgmt02-joyce`:

<img width="644" height="205" alt="image" src="https://github.com/user-attachments/assets/18bba78a-06da-447c-a366-f145eda9d4df" />

***

## Domain Joining mgmt02:

Installing the following to domain join mgmt02:

```
sudo apt-get update
sudo realm discover chauncey.local
```
<img width="1381" height="37" alt="image" src="https://github.com/user-attachments/assets/caee2213-9b81-4768-89ce-5544c4ad23fe" />

```
sudo realm join chauncey.local
realm list
```
Now mgmt02 is domain joined and here is what it looks like:

<img width="442" height="360" alt="image" src="https://github.com/user-attachments/assets/eb828726-9fef-4554-b924-43cdff2977b0" />

***

## Milestone02~~

## Ansible on mgmt02-joyce

We used the following commands to download Ansible on mgmt02:

```
sudo apt install ansible sshpass python3-paramiko
mkdir -p ansible/roles
```

Navigate to ``sudo vi /etc/ssh/sshd_config`` to disable remote root SSH and apply this change:

<img width="262" height="74" alt="image" src="https://github.com/user-attachments/assets/a4df8eb0-d6af-4883-9170-2c6d810888b2" />

```
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
sudo apt-get update
```

## Adding a deployer account

We used the following commands below to create a deployer account for Ansible:

```
sudo useradd -m deployer (the -m is important for the deployer account to have a home directory)
sudo passwd deployer
sudo usermod -aG sudo deployer
cd /etc/sudoers.d
sudo nano sys265
```

Inside the sys265 file here is the information you can find:

<img width="611" height="122" alt="image" src="https://github.com/user-attachments/assets/56639bc4-aa85-43ed-8ee8-3a06c51e3684" />

***

## Creating an RSA Keypair

`ssh-keygen -t rsa -C "sys265"`

Now that our key is made we can now copy it to each of our computers that are going to be using ansible

`ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname`

---

## Ansible inventory.txt

This is the syntax of the inventory.txt file. 

<img width="545" height="650" alt="image" src="https://github.com/user-attachments/assets/6fd8fc4f-8e9e-4500-b355-5dba59633814" />

***

## Ansible pings

This will ping all Linux Boxes `ansible linux -i inventory.txt -m ping`

<img width="827" height="643" alt="image" src="https://github.com/user-attachments/assets/b1808da6-aca8-4d8a-9deb-e09d6f7d9665" />

This will ping all Windows Boxes `ansbible windows -i inventory.txt -m win_ping -u deployer@chauncey.local --ask-pass`

<img width="1281" height="490" alt="image" src="https://github.com/user-attachments/assets/c132bc48-b1a6-4f8d-b11b-6570d9652aca" />

***

## Ansible Playbook

<img width="588" height="387" alt="{D3CBD078-2605-4510-BBFF-485210587951}" src="https://github.com/user-attachments/assets/0d7e58ba-d64b-451e-894b-3df3908aceaa" />

This is the syntax for our playbook which is held in moonbuggy.yml

To run this playbook we can use the command `ansible-playbook -i inventory.txt moonbuggy.yml -k -K`

**Through this [link](https://github.com/aaralik/Chaunceys_Admins/wiki/util‐joyce#moonbuggy), you can see moonbuggy actively running on the util box.**

---

## Milestone03~~

## Ansible APT Package Install

Using the [cowsay.yml](https://github.com/aaralik/Chaunceys_Admins/blob/main/cowsay.yml) file we were able to get Ansible to install an APT package. Here is what our cowsay.yml file looks like

<img width="415" height="281" alt="image" src="https://github.com/user-attachments/assets/a2a7f962-6765-489d-9828-c46376572f71" />

Here is our Ansible running on mgmt02:

<img width="796" height="226" alt="image" src="https://github.com/user-attachments/assets/acf2df28-3bd9-4cbe-a94b-30b8cee15fff" />

And you can view the cowsay apt package working on util from this [link](https://github.com/aaralik/Chaunceys_Admins/wiki/util%E2%80%90joyce#cowsay)

***

## Ansible SNAP package install 

None of our machines are rocky! So we in fact cannot install a YUM package Instead we have to install a package via SNAP.

- [thebeaver.yml](https://github.com/aaralik/Chaunceys_Admins/blob/main/ansible/thebeaver.yml)

That is the playbook simply run it as you would any other and you will have successfully installed a SNAP package onto Util 

<img width="982" height="449" alt="image" src="https://github.com/user-attachments/assets/01483027-445f-4b31-bd3d-122decb06949" />

Here is the `tree` command working on [util-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/util%E2%80%90joyce#ansible-snap-package)

***

## Ansible Local Linux & Windows Domain User

This is a rather simple playbook it creates a local Linux user on util-joyce and creates a domain user on dc01 and dc02s active directory.

- [adminassemble.yml](https://github.com/aaralik/Chaunceys_Admins/blob/main/ansible/thebeaver.yml)

After that is run you will be able to find a local Linux user on util and a domain user on dc01 AD

<img width="1210" height="201" alt="image" src="https://github.com/user-attachments/assets/1a1f3310-b3ff-42de-ab8a-d46d7a468d84" />

<img width="415" height="435" alt="image" src="https://github.com/user-attachments/assets/64e8f14b-b0d3-4a5b-bd1e-d9542b6313fb" />

And here is our current inventory file that we have for ansible on mgmt02:

[inventory.yml](https://github.com/aaralik/Chaunceys_Admins/blob/main/ansible/inventory.txt)