# docker01-joyce 🐋 

Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure.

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
sudo useradd -m deployer (run with -m so that the deployer account can have a home directory.)
sudo passwd deployer
sudo usermod -aG sudo deployer
cd /etc/sudoers.d
sudo nano sys265
```

Inside the sys265 file here is the information you can find:

<img width="514" height="61" alt="image" src="https://github.com/user-attachments/assets/e3aea58f-3919-4fe8-ab35-b20177530e90" />

## Installing Docker

Here are the commands we used to install docker:

```
sudo apt update

sudo apt install ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \

"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \

$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \ 

sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

apt-cache policy docker-ce

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl status docker (it should be running 🏃)

docker run hello-world (this is to double check that your installation is working correctly and that you can access and download images from Docker Hub)
```

We will begin the docker-compose installation:

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version (this should show you a version if everything went accordingly!)

docker run --rm archlinux:latest /bin/echo "HELLO"

docker images (to check and see if the command we just ran worked)

sudo ufw enable (enabling firewall)
```

## Running the docker compose file

First of all we created the the compose.yaml file as shown below:

<img width="681" height="289" alt="image" src="https://github.com/user-attachments/assets/b591c526-e253-4eb8-a3cf-c5086efdb84f" />

Following this, we ran `docker compose up -d` and `docker compose ps`

Then, we navigated to one of our Windows machines and can see that our gitea is running !!

<img width="1424" height="730" alt="image" src="https://github.com/user-attachments/assets/8236884a-42bf-40f5-af42-811b5a596321" />