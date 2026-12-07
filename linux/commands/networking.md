# Linux Commands: Networking

This file covers commands that involve networking in Linux, and their documentation in what I learnt.

## General syntax tools:
`&&` the second command only runs if the first succeeds: e.g. `sudo apt update && sudo apt upgrade`

## `ip addr`
this displays information about your computer network interfaces and their `ip add`resses.  
`lo`	Loopback interface (your machine communicating with itself)  
`enp0s3`	Ethernet network interface  
`wlp2s0`	Wireless network interface  
`inet`	IPv4 address 
`inet6`	IPv6 address  
`UP`	Interface is administratively enabled  

clarification: not all network interfaces have a physical NIC (network interface card) behind them. For example, lo is entirely virtual - its a software only
network that just lets a computer send network traffic to itself

VirtualBox uses its own NAT system (like the router uses to translate private IP requests to the WAN that is the world wide web) by assigning a VM IP address
who's traffic is translated so it can use the host's network connection


## `apt`
APT (Advanced Package Tool) is Ubuntu's package management system, it works by scanning licensed APT repositories that let you install a package.  
`apt update` refreshes APT's local package information  
`apt upgrade` installs available updates for installed packages  
`apt install` installs a package
`apt remove` uninstalls a package
`apt search` searches available packages by name or description when you give a keyword  
`apt show` shows package information for that package  

