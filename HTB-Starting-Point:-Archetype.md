### Welcome to my HTB: Archetype Writeup

***

To get started download your connection pack and make sure you have all the pre-reqs!

## Step 1: Enumeration

We are going to enumerate the ip address using nmap to see what services we are dealing with.

Start by using the command: `nmap -sC -sV 10.10.10.27`

you should see 4 services being hosted on the ip.

[nmap picture]

We can see that ports 445 and 1433 are open which are associated with file sharing (smb) and a SQL server

