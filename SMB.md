# SMB Ports

[SMB port reading](https://www.upguard.com/blog/smb-port)

## notes
- SMB (Server Message Block) protocol is a prototcol that is client-server based and used to share access to files, printers, serial ports,and data on a network.
- client-server approach means when the user asks the reserver responds to them with the request.
- users on these servers can open, read, move, create and update files on the remote server.
- apps that run on NetBIOS find and ID eachother by their NetBIOS names over TCP port 139
- SMB 1s issues were that it was a "block-level" system and was only designed for small locla networks.
- versions 2 and 3 support larger versions and are more secure.
- Samba is a linux implementation of the SMB protocols.
- CIFS is an SMB dialect supporting large files and transports over TCP/IP, symbolic links, and hard links.
- NQ a number of portable SMB implementations that can be installed for non widows platforms.
- Netsmb family of in-kerne SMB implemntations for BSD OS's
- Port 139 is used by SMB and communicates over NetBIOS and allows device communication.
- port 445 is used by newer SMBs on top of TCP stacks and allows SMB to communicate with the internet.
- an open port doesn't necessarily mean its dangerous.
- the most dangerous orts are wormable ports. SMB uses some and others are open by default in some systems.
- to keep ports secure be sure to keep your system up to date.
- firewalls and endpoint protection are other ways to secure ports.
- Vpns encrypt network traffic
## video notes
[professormesser video](https://www.professormesser.com/free-a-plus-training/220-1002/microsoft-command-line-tools/)

"help<command>" will give you information on how to run a command youre curious about
"dir" list sfiles and directories
"cd" changes working directory
". ." means the older above the one you are in.
"shutdown /s /t nn" shuts down the computer in 60 seconds
"/r" in place of "/s" restarts the computer instead of shutting it down.
"shutdown /a" aborts a shutdown command.

## Things I want to know more about.
I hav no further questions.