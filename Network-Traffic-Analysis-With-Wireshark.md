# Wireshark Net analysis

## OSI model
[OSI Reading](https://docs.google.com/document/d/1PoTyQhlcbSpNrrEYAN-7uY4-WAunREMDTjmcVmYGIGE/edit?usp=sharing)

OSI = Open Systems Interconnection.

Layers of the OSI model
- physical: connects physical devices
- data link: takes care of errors when transferring messages.
- network: send data from one place to another
- transport: make sure the entire message is sent from one place to another, involves network and application layer.
- session: establishes and maintains connections along with securing them.
- presentation: formats data from application layer so it can be transmitted elsewhere
- application: produces data and shows information that it received to the user.

Physical. data link and network are the hardware layers, meaning they deal with the hardware aspects of a network like cables, routers, actual systems, etc.

session, presentation and application are the software layers. they deal with the virtual part, the programs, the code, whatever you can't hold in your hand and can only get to via a computer system or something similar.

## Wireshark 
[Wireshark Reading](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

a Network protocol analyzer, features packet capture, filtering and visualization.

packets are lines of data that list a source and destination for protocols that are executed between applications.

packet capture grabs packets from their flow of traffic in real time
filtering allows you to discard packet data that you don't want to or need to see.
visualization allows you to visualize the network stream in the packet.

## things I want to know more about.
Can packet sniffing be used to set up back doors if you wanted to counter a malicious attack.