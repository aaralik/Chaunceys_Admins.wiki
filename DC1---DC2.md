# Intro 

This will be the documentation for both Domain Controllers used in our final project. The setup for both machines will be almost identical, and I will point out any differences as they come up. 

We were tasked with creating redundant Active Directory Domain Services and Domain Name System between the two machines, so that if one is offline or fails, the other can seamlessly take over. 


***

# Configuration 

First, configure the IP address of the DC, which can be seen in the screenshots below: 

## DC01:
<img width="1120" height="210" alt="image" src="https://github.com/user-attachments/assets/345a3e06-1f96-41b8-8316-7b24ae739371" />

## DC02:
<img width="724" height="139" alt="image" src="https://github.com/user-attachments/assets/463e0122-e2d3-4232-b1a8-fa77347c490e" />

Next, we want to change the hostname, which can also be seen in the screenshots below:

## DC01:
<img width="1012" height="164" alt="image" src="https://github.com/user-attachments/assets/0c7375e6-d900-414a-8077-cf7fa3e6e8e1" />

## DC02:
<img width="659" height="94" alt="image" src="https://github.com/user-attachments/assets/525527eb-87b0-4a8d-8540-df614abdde2c" />


Also, be sure to enable remote management so we can SSH into our DC machines. 
