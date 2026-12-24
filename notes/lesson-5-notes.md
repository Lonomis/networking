# Everything Routers do

Routing is the process of moving data between networks
The job of router is routing.

Routers have an IP address and a MAC address (like host)
Routers forward packets not destined to themselves

Routers maintain Routing Table as a map of all the Networks it know.

Example of Routing Table
- For <IP> send packet via <Interface Name> interface.

How routing table get populated
    - Directly Connected - Routes for the Networks which are attached.
        - To be attached to the network. You have to plug the network to the router (got MAC address) and configure an IP Address for that network. Then the network 
        - When router receive packets with an unknown Destination IP, packet is dropped.
    - Static Routes - Routes manually provided by an Administrator.
        - Admin can login into the router and add routes manually into the routing table of that router.
    - Dynamic Routes - Routes learned automatically from other Routers.
        - Attached routers will learn routes from each other routing table.
        - There are many protocol for routers to share their routes to each other.






# Notes - Ubuntu
- run *ip route*. For each line, write which addresses it covers, where the packet goes next, and which interface it leaves by.
    - First line
        - default via <default gateway> dev eth0 proto kernel onlink
        - This line address cover the default gateway or the IP address of router.
        - The packet will pass through here from my machine when I try to call anythin in the internet (or other network outside).
        - Packet leaves by interface eth0
    - Second line
        - <Network>/<subnet> dev eth0 proto kernel scope link src <My Linux IP Address>.
        - This line address cover my linux IP address.
        - The packet got created from host or received in this host.
        - Packet leaves by interface eth0

# Notes - PowerShell
- run *route print -4*, which shows only IPv4. Explain the 0.0.0.0 line, the line for your home network and the 127.0.0.0 line. You can skip the rest.
    - 0.0.0.0
        - This means any IP Address (with Netmask of 0.0.0.0) will go through <Default Gateway> with packet from <My IP address>.
    - <My IP address (home network)>
        - This means my home network (with Netmask of 255.255.255.255) will go to itself as Gateway is On-link (which means it is on the same card) with packet from <IP address of itself>.
    - 127.0.0.0
        - This means any IP that has prefix of 127 (like 127.1.1.1 or 127.2.2.2) with Netmask of 255.0.0.0 will go to itself as Gateway is On-link with packet from 127.0.0.1.

# Notes - Compare
- The default gateway is not the same. The reason is router for Ubuntu and Windows is not the same one.

# Exercises

| Destination           |   Matching line in ip route                   |   Next hop IP             |   Whose MAC is in the frame   |
|-----------------------|-----------------------------------------------|---------------------------|-------------------------------|
|   1.1.1.1             |   default via <Ubuntu's gateway IP>           |   <Ubuntu's gateway IP>   |   Router of Ubuntu            |
|   Ubuntu's gateway IP |   <Ubuntu's gateway IP prefix>/20 dev eth0    |   <Ubuntu's gateway IP>   |   Router of Ubuntu            | 
|   Home router's IP    |   default via <Ubuntu's gateway IP>           |   <Ubuntu's gateway IP>   |   Router of Ubuntu            |
