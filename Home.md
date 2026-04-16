# CHAUNCEY'S ADMINS 🪵🦫  

## Introduction
Welcome to Chauncey's Admins home page for our System Administration and Network Services (SYS-265) final project. This page will serve as a Table of Contents to make it easier to navigate our project! This project was worked on by Jayden Falcone, Elijah Gronlund, and Nilufer Gungor.

## Project Overview

The goal of this project is to build a medium-sized enterprise from scratch for a client over a period of some weeks. Our team will demonstrate our integration efforts to a client manager as part of user acceptance testing in a series of milestones.

## 🦫 🦫 🦫 🦫🦫 🦫  Final Project VMs 🦫 🦫 🦫 🦫 🦫 🦫 

|Name   |IP Address   |Description   |
|---|---|---|
|[fw01-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/fw01%E2%80%90joyce)   |WAN: 10.0.17.200 &  LAN: 172.16.1.2 |pFsense Firewall   |
|[mgmt01-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt01%E2%80%90joyce)   |LAN: 172.16.1.14   |Windows Server Management GUI   |
|[mgmt02-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/mgmt02%E2%80%90joyce)   |LAN: 172.16.1.151   |Ubuntu Administrative tools, Ansible Controller   |
|[dc01-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/dc01%E2%80%90joyce)   |LAN: 172.16.1.13   |Primary Active Directory Domain Services   |
|[dc02-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/dc02%E2%80%90joyce)   |LAN: 172.16.1.14   |Redundant Active Directory Domain Services   |
|[wks01-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/wks01%E2%80%90joyce)   |LAN: 172.16.1.100   |Windows Workstation   |
|[wks02-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/wks02%E2%80%90joyce)  |LAN: 172.16.1.101   |Windows Workstation   |
|[dhcp01-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/dhcp01%E2%80%90joyce)   |LAN: 172.16.1.10   |Primary DHCP Role   |
|[dhcp02-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/dhcp02%E2%80%90joyce)   |LAN: 172.16.1.11   |Redundant DHCP Role   |
|[util-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/util%E2%80%90joyce)   |LAN: 172.16.1.15   |Receives applications   |
|[docker01-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/docker01%E2%80%90joyce)   |LAN: 172.16.1.5   |Containerized Applications and Services, Blog Website Server   |
|[dfs01-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/dfs01%E2%80%90joyce)   |LAN: 172.16.1.103   |Primary File and Storage Services   |
|[dfs02-joyce](https://github.com/aaralik/Chaunceys_Admins/wiki/dfs02%E2%80%90joyce)   |LAN: 172.16.1.104   |Secondary File and Storage Services   |

## 🪵🪵🪵🪵🪵🪵Table of Contents 🪵🪵🪵🪵🪵🪵


### [RVTM](https://github.com/aaralik/Chaunceys_Admins/wiki/RVTM)

* This RVTM Board shows our project requirements and their corresponding verification tests.

***

### [Milestone01](https://github.com/aaralik/Chaunceys_Admins/wiki/Milestone01)
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Routing works (systems can talk to one another and route to the internet)
* Domain users are created
* Domain joined wks1, wks2
* Redundant ADDS (this means that either can be down and that domain services are still provided)
* Documentation provided for each machine
* Creating a network diagram with relevant details

### [Milestone02](https://github.com/aaralik/Chaunceys_Admins/wiki/Milestone02)
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Redundant Linux DHCP works
* Ansible Controller and nodes are configured
* Util is domain-joined
* MGMT02 configured 
* Documentation Updated

### [Milestone03](https://github.com/aaralik/Chaunceys_Admins/wiki/Milestone03)

* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones and Boards
* Docker service is deployed
* DFS based profiles
* Ansible Services
* Ansible Users
* Group Policy completed
* Final Documentation Complete