# Linux Commands: Package Management

This file covers commands that involve Package Management in Linux, and their documentation in what I learnt.  
Check [See README](/linux/commands/README.md) for the other files on Linux commands.

## `apt`
APT (Advanced Package Tool) is Ubuntu's package management system, it works by scanning licensed APT repositories that let you install a package.  
`apt update` refreshes APT's local package information  
`apt upgrade` installs available updates for installed packages  
`apt install` installs a package
`apt remove` uninstalls a package
`apt purge` uninstalls a package and its system configuration
`apt search` searches available packages by name or description when you give a keyword  
`apt show` shows package information for that package  
`extrepo enable software` if extrepo is installed through apt, use enable to configure 3rd party repos with the tool extrepo and add it to the the cache list (package info in apt cache still needs to be updated). However, be careful, because extrepo configures software that may be untrusted

## How to list installed software
`apt list --installed` for APT/DEB - contains many dependencies  
`apt-mark showmanual` lists marked packages as "manual" and shows them (over automatically installed dependencies)

`snap list` for Snap  
`flatpak list` for flatpak

!Note: Synaptic (Package Manager) is a GUI for browsing installed packages and inspecting dependencies and removing software without having to memorise package names. Contains meticulous information about packages and much more reliable than a quick terminal check. 
