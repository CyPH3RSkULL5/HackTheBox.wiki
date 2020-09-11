Welcome to the HackTheBox wiki!

***

Basic IP Scan
`nmap -v -sV -O ipaddr`

***

`-v` - verbose mode

`-sV` - Probes open ports to determine service/version info

`-O` - Enable OS detection
    `--osscan-limit:[number]` - Limit OS detection to promising targets

***
`nmap -v -sV -O --osscan-limit ipaddr`