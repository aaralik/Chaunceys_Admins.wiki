# Intro 

This will be the documentation for both Domain Controllers used in our final project. The setup for both machines will be almost identical, and I will point out any differences as they come up. 

We were tasked with creating redundant Active Directory Domain Services and Domain Name System between the two machines, so that if one is offline or fails, the other can seamlessly take over. 


***

# Configuration 

## IP 

First, configure the IP address of the DC, which can be seen in the screenshots below: 

**DC01:**

<img width="1120" height="210" alt="image" src="https://github.com/user-attachments/assets/345a3e06-1f96-41b8-8316-7b24ae739371" />

**DC02:**

<img width="724" height="139" alt="image" src="https://github.com/user-attachments/assets/463e0122-e2d3-4232-b1a8-fa77347c490e" />

For DC02, make sure to set the DNS server to DC01's IP address so we can join it to the domain. Without this, you will not be able to join DC02 to the domain. 

<img width="1062" height="174" alt="image" src="https://github.com/user-attachments/assets/73c310d3-4964-472c-b50b-0828cd5b941e" />

***

## Hostname

Next, we want to change the hostname, which can also be seen in the screenshots below:

**DC01:**

<img width="1012" height="164" alt="image" src="https://github.com/user-attachments/assets/0c7375e6-d900-414a-8077-cf7fa3e6e8e1" />

**DC02:**

<img width="659" height="94" alt="image" src="https://github.com/user-attachments/assets/525527eb-87b0-4a8d-8540-df614abdde2c" />

***

## Install AD DS 

Now, we are going to start installing our Active Directory Services on DC01 using the commands in the screenshots below: 

<img width="1486" height="298" alt="image" src="https://github.com/user-attachments/assets/f8844d0d-3f54-4649-a693-ab8b7ad33189" />

<img width="1854" height="486" alt="image" src="https://github.com/user-attachments/assets/5d57c9b0-6aff-4c9e-90d4-597eeda4c479" />

On DC02, perform the first command the same, but don't perform the second one. 

### The rest of the Active Directory installation will take place on mgmt01. The documentation for that can be found [here.](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt1-&-mgmt2-Tools-Set-up)
