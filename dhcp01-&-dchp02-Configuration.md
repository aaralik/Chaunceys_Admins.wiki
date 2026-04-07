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

