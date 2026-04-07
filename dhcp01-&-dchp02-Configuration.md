## dhcp01

---

- First thing we need to do on this Ubuntu Server is to add a new local admin


```
sudo adduser chauncey-loc
sudo usermod -aG adm chauncey-loc
sudo usermod -aG sudo chauncey-loc

```
- Once we have added out adm user we can now create the network configs via modifying/creating a installer-config.yaml

`sudo vi 00-installer-config.yaml`
<img width="684" height="384" alt="image" src="https://github.com/user-attachments/assets/d0fb9344-b65b-4220-b574-2e5bcac42a5c" />

- To make sure there are no issues with Syntax run `sudo netplan apply`

Now we are able to go and change our hostname `sudo vi /etc/hostname`
- <img width="539" height="64" alt="image" src="https://github.com/user-attachments/assets/1e242bbd-3777-444d-b88f-bdeea1694443" />

- We also have to modify `sudo vi /etc/cloud/cloud.cfg` so that our hostname is preserved.
<img width="755" height="52" alt="image" src="https://github.com/user-attachments/assets/4b916aac-2b60-4b87-8c53-95a4adfbc15a" />



