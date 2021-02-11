### Welcome to my HTB: Archetype Writeup

***

To get started download your connection pack and make sure you have all the pre-reqs!

## Step 1: Enumeration

We are going to enumerate the ip address using nmap to see what services we are dealing with.

Start by using the command: `nmap -sC -sV 10.10.10.27`

you should see 4 services being hosted on the ip.

[nmap picture]

We can see that ports 445 and 1433 are open which are associated with file sharing (smb) and a SQL server

## Step 2: Accessing the SMB server

We can use a smb client to connect to the server and see if there are any accessible shares. These are often used to store configuration files with passwords and other nice information.

We will use the following command to get a list of the shares:

`smbclient -N -L \\\\10.10.10.27\\`

We will see a couple shares come up.
[pic]

Lets access the backup by typing: `smbclient -N -L \\\\10.10.10.27\\backups`

A file named prod.dtsConfig is present lets try and access it

to download it use the command: get prod.dtsConfig

within this file we get some nice passwords and a user account in plain text

***

Step 3: Foothold


