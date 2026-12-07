# Linux Commands: Users and Permissions

This file covers commands that involve users and permissions in Linux, and their documentation in what I learnt.  
Check [See README](/linux/commands/README.md) for the other files on Linux commands.

## `su`
(switch user) switches you to the root account, useful if you do not have sudo privileges 

`su username` switches you to a certain user - needed for admin access on non admin account
`su -` opens an interactive root login shell by logging into root - there is no root login by default
`exit` returns you to your original account  

## `sudo`
(superuser do) executes a command with root privileges without switching accounts  
only admins can use sudo

`sudo -u username command` executes a command as another user
`sudo -i` opens an interactive root login shell by logging into root via sudo rather than the root login - safe and most usable method 

## privelege checks
`whoami` returns user
`groups` see what users have priveleges including sudo
