# Setup
The setup file records environment, installed software, VM configuration and why they have been chosen.

Platform: My Machine
Topic: Setup
Date: 12/7/2026

## Setup as of 12/7/2026

Ubuntu Desktop LTS VM (VirtualBox)
- Wireshark
- Nmap
- Python
- Linux command-line tools

Why VirtualBox?
It is free, works on my experimentation machine because it runs Windows 10 Home and is straightforward to configure over other software such as VMware.

Why Ubuntu Desktop?
Ubuntu Desktop LTS has been used because it is simple, has a graphical desktop, supports Wireshark, Nmap and Python. It should be useful for learning Linux fundamentals without unnecessary programs bloating the system - perfect for a virtual machine where foundational learning is the main objective. Furthermore, it is widely used and documented, making it a likely reliable operating system.  

### Wireshark installation notes
<img width="684" height="513" alt="image" src="https://github.com/user-attachments/assets/234af692-8908-4621-a4c0-819473479bc4" />  

Dumpcap is a smaller helper program that actually captures the packets, rather than simply displaying the packets captured which is what Wireshark is responsible for. By enabling this prompt, non-superusers, i.e. any user that does not have root privileges by default, can use dumpcap as long as it is i the wireshark group, which is useful for experimentation, otherwise one would be constantly tapping into root, which is a dangerous ground as "too much" privilege can pose harm.  

We can restrict capture permissions to trusted accounts, which is safer unless one can constantly tap into root reliably to execute commands (this would only need to be done if the entire ecosystem of users cannot be trusted in a straightforward manner).

