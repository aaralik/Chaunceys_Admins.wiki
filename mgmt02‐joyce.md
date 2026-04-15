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
sudo useradd deployer
sudo passwd deployer
sudo usermod -aG sudo deployer
cd /etc/sudoers.d
sudo nano sys265
```

Inside the sys265 file here is the information you can find:

<img width="611" height="122" alt="image" src="https://github.com/user-attachments/assets/56639bc4-aa85-43ed-8ee8-3a06c51e3684" />

Also make sure that your deployer account has a home directory if not input the following commands

```
sudo mkdir -p /home/deployer
sudo chown -R deployer:deployer /home/deployer
```

## Creating an RSA Keypair

`ssh-keygen -t rsa -C "sys265"`

Now that our key is made we can now copy it to each of out computers that are going to be using ansible

`ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname`

---

## Installing SSH 

On Windows we need to now make sure that SSH is installed and running 

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
```

## Ansible inventory.txt

This is the syntax of the inventory.txt file. 

<img width="545" height="650" alt="image" src="https://github.com/user-attachments/assets/6fd8fc4f-8e9e-4500-b355-5dba59633814" />

## Troubleshooting 

- When we created deployer accounts and added them a home directory manually it was incorrect, and not the proper way to do it. So the correct way to do it is the following 

```
sudo useradd -m deployer 
sudo passwd deployer
sudo usermod -aG sudo deployer
```

This will allow for much more then previously because now you have a home directory.
