# RVTM Board Tests List

## Test 1.1

**Task:** Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1

**Steps:** 

Log out
* W1
* W2
* MGMT1
* Power off DC1

Log in

* W1
* W2
* MGMT1

And you should still be able to login with a domain account even when one of the DC machines are turned off!


***



## Test 11.1

**Task:** Use Ansible to install an apt-package.

First, we created a yaml file link [here](https://github.com/aaralik/Chaunceys_Admins/blob/main/cowsay.yml) and ran that on mgmt02 through Ansible:

<img width="760" height="252" alt="image" src="https://github.com/user-attachments/assets/c02e7ddb-4d2f-4c85-8fc6-4d1c2130cb20" />

Following this, we saw it in action in util-joyce:

<img width="327" height="146" alt="image" src="https://github.com/user-attachments/assets/385b0e73-e56c-4f8b-b632-c6f3a1b2f2b2" />

So the apt package was a success!!

***
