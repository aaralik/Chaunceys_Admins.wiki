# Introduction

Hello, this is our documentation for our SYS-265 Final Project. 

Our team is going to build a medium-sized enterprise from scratch for a client. We will also demonstrate our integration efforts to a client manager as part of user acceptance testing in a series of milestones.  


This project was worked on by Jayden Falcone, Elijah Gronlund, and Nilufer Gungor. 

***

# Final Project VMs

| VM Name | IP Assignments | Quick Description |
| --- | --- | --- |
| [fw01](url) | WAN 10.0.17.200 / LAN 172.16.1.2 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [docker](url) | 172.16.1.5 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [dc1](url) | 172.16.1.12 |
| [dc2](url) | 172.16.1.13 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [dfs1](url) | N/A |
| [dfs2](url) | N/A | 
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [dhcp1](url) | 172.16.1.10 |
| [dhcp2](url) | 172.16.1.11 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [util](url) | 172.16.1.15 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [mgmt1](url) | 172.16.1.14 | 
| [mgmt2](url) | 172.16.1.16 |
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| [w1](url) | DHCP (172.16.1.[100-150] |
| [w2](url) | DHCP (172.16.1.[100-150] |

***

# RVTM Board

| Task | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2 and still manage AD and log in via W1 + W2 + MGMT1. | [Test1](url)
||🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫 🦫
| 