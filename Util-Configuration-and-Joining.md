# Configuration for Util:

When booting up the util machine for the first time, we need to create a new local user and configure the IP address to ensure internet access. 

Util is running RockyOS, so all configurations will be done using Linux commands. 

We first have to create a local user on the machine. We did this by following the commands listed below: 

* `sudo useradd -m chauncey`

* `sudo passwd chauncey`

* `sudo usermod -aG wheel chauncey` - What this command does is add our newly created user as an admin on the machine. 

After all those commands are complete, we need to configure the IP address of the util machine. To configure IP on the util box, navigate to `/etc/netplan/` to edit the netplan configuration. Our configuration for util is as follows. 






