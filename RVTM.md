# Requirements Verification Traceability Matrix (RVTM) Board

| Task | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2 and still manage AD and log in via W1 + W2 + MGMT1. | [1.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-11)<br>[1.1 Video](https://drive.google.com/file/d/1kOTZ7KxshGGz3DLKmuJUQzygItuQCpjS/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or DHCP2, and run ipconfig /release and /renew from W1. | [2.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-21)<br>[2.1 Video](https://drive.google.com/file/d/1VyX85z5s_15vueABvs8D3_Z0PharqmHu/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [3.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-31)<br>[3.1 Video](https://drive.google.com/file/d/1uae6-eCId57itoDGJaFGblukdL0hf3Us/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to help meet other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook. | [4.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-41)<br>[4.1 Video](https://drive.google.com/file/d/1l6cCw9FqoRBVEKD5MYj6qPkX4PsC3XD8/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 5 | MGMT1, DC1, DC2, DFS1, DFS2, and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain, and at least one of your Linux systems as well. | [5.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-51)<br>[5.1 Video](https://drive.google.com/file/d/1YGdMaycQ7NdQS99ZOyt1iSCxO6BKrnwt/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 6 | Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [6.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-61)<br>[6.1 Video](https://drive.google.com/file/d/1nusruuf15hfXyTgxFinmt5DJMXy0oEwj/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 7 | Install Docker and a wiki/application of your choice on Docker. (NOT WORDPRESS!) | [7.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-71)<br>[7.1 Video](https://drive.google.com/file/d/1tPX4j5dtW7-dVYuOdRVa07bH25z6jJAF/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [8.1 Test WIP](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-81)<br>[8.1 Video](https://drive.google.com/file/d/1OKG45qnQ-wEV_rdqwIO5gzPnwUTUMFdC/view?usp=sharing)<br>[8.2 Video](https://drive.google.com/file/d/1BG9YjHp8OJIIkCuBu556AhDUNdSohQzR/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [9.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-91)<br>[9.1 Video](https://drive.google.com/file/d/1n77LArg6vP99xdu9z8kXryfw3x3W5Dzx/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [10.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-101)<br>[10.1 Video](https://drive.google.com/file/d/1AQ9YYKaBhtRc9TL4g5ygbPNch-jcnySg/view?usp=sharing)<br>[10.2 Video](https://drive.google.com/file/d/1s96k7t7QLk7NT5bzvUSrK0oT8i6wvXB5/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 11 | Use Ansible to install an apt-package. |[11.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-111)<br>[11.1 Video](https://drive.google.com/file/d/1D0SjxSmc1mx2rgm_yV7ebSFqdi1Ff20c/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 12 | Use Ansible to install a yum package. |[12.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-121)<br>[12.1 Video](https://drive.google.com/file/d/1mt5cUcUqB436jMgohRgJNyFEs2jAMt1M/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. |[13.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-131)<br>[13.1 Video](https://drive.google.com/file/d/16lh9N69awrLZfTmcJqUogAMiLJwGwfKx/view?usp=sharing) |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 14 | Use Ansible to add a new Windows domain user. |[14.1 Test](https://github.com/aaralik/Chaunceys_Admins/wiki/requirements#test-141)<br>[14.1 Video](https://drive.google.com/file/d/16lh9N69awrLZfTmcJqUogAMiLJwGwfKx/view?usp=sharing) |