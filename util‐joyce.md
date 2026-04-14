# Configuration for Util:

When booting up the util machine for the first time, we need to create a new local user and configure the IP address to ensure internet access. 

Util is running RockyOS, so all configurations will be done using Linux commands. 

We first have to create a local user on the machine. We did this by following the commands listed below: 

* `sudo useradd -m chauncey`

* `sudo passwd chauncey`

* `sudo usermod -aG wheel chauncey` - What this command does is add our newly created user as an admin on the machine. 

After all those commands are complete, we need to configure the IP address of the util machine. To configure IP on the util box, navigate to `/etc/netplan/` and edit the netplan configuration file, `50-cloud-init.yaml`. Our configuration for util is as follows. 

<img width="650" height="258" alt="image" src="https://github.com/user-attachments/assets/39620e61-8b38-48ad-8243-ba35d0c99608" />

With our IP configured, we have now completed our full base setup for the util machine. 

***

# Domain Joining

Next, we need to join our util machine to our domain (chauncey.local). To do this, we want to install realmd, which will be used to perform the domain joining of util. 

I started by running the command seen below to install the tools needed to join util to the chauncey.local domain. 

<img width="1724" height="30" alt="image" src="https://github.com/user-attachments/assets/da2a5de8-a347-47ee-8871-24e177e52753" />

Following that, we should now be able to locate chauncey.local and join our util machine to our domain, as seen in the screenshot below. 

<img width="798" height="798" alt="image" src="https://github.com/user-attachments/assets/f1da5f80-9969-4d96-89eb-9d50d5ba6126" />

Now we should have completely configured the util with the base configurations and joined the machine to our Active Directory domain. 

***

# SSH

We also had to enable ssh on our local domain machines, and below you can see the commands required to enable ssh on our util machine:

`systemctl enable ssh`

`systemctl start ssh`

<img width="1362" height="784" alt="image" src="https://github.com/user-attachments/assets/e9849ade-6929-4127-85b3-2644664617be" />

In the screenshot above, you can see the command to check the status of the ssh service.

***
