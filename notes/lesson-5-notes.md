# Everything Routers do

Routing is the process of moving data between networks
The job of router is routing.

Routers have an IP address and a MAC address (like host)
Routers forward packets not destined to themselves
When router receive packets with an unknown Destination IP, packet is dropped.

Routers maintain Routing Table as a map of all the Networks it know.

Example of Routing Table
- For <IP> send packet via <Interface Name> interface.

How routing table get populated
    - Directly Connected - Routes for the Networks which are attached.
        - To be attached to the network. You have to plug the network to the router (got MAC address) and configure an IP Address for that network. Then the router will know which network connected with which interface.
    - Static Routes - Routes manually provided by an Administrator.
        - Admin can login into the router and add routes manually into the routing table of that router.
    - Dynamic Routes - Routes learned automatically from other Routers.
        - Attached routers will learn routes from each other routing table.
        - There are many protocol for routers to share their routes to each other.






# Notes - Ubuntu
- run *ip route*. For each line, write which addresses it covers, where the packet goes next, and which interface it leaves by.
    - First line
        - default via <default gateway> dev eth0 proto kernel onlink
        - This line covers any destination that is not cover by any other route.
        - The packet will pass through here from my machine when I try to call anythin in the internet (or other network outside).
        - Packet leaves by interface eth0
    - Second line
        - <IP address pattern>/20 dev eth0 proto kernel scope link src <My Linux IP Address>.
        - This line cover any destination that has the pattern of <IP address pattern>/20. Let's say the IP address pattern is 10.1.0.0/20 then any destination that start from 10.1.0.0 to 10.1.15.255 like 10.1.2.2, 10.1.10.2, etc. will go through this route.
        - As there is no via so the packet go straight to the destination.
        - Packet will leave from my linux address.

# Notes - PowerShell
- run *route print -4*, which shows only IPv4. Explain the 0.0.0.0 line, the line for your home network and the 127.0.0.0 line. You can skip the rest.
    - 0.0.0.0
        - This means any IP Address (with Netmask of 0.0.0.0) will go through <Default Gateway> with packet from <My IP address>.
    - <My IP address>
        - This means my ip address (with Netmask of 255.255.255.255) will go to itself as Gateway is On-link (which means it is on the same card) with packet from <My windows IP address>.
    - 127.0.0.0
        - This means any IP that has prefix of 127 (like 127.1.1.1 or 127.2.2.2) with Netmask of 255.0.0.0 will go to itself as Gateway is On-link with packet from 127.0.0.1.
    - <My Home network>
        - This means any IP in my home network (with Netmask of 255.255.255.0) will go to the target destination as Gateway is On-link with packet from <My windows IP address>. 

# Notes - Compare
- The default gateway is not the same. The reason is router for Ubuntu and Windows is not the same one.
    - The default gateway you see in default via on ip route in Ubuntu is an Ubuntu's gateway.
        - Ubuntu's gateway is Windows
    - The default gateway you see in 0.0.0.0 on route print -4 in Gateway Column from command route print -4 is a Windows' gateway.
        - Windows's gateway is my home router

# Exercises

| Destination           |   Matching line in ip route                   |   Next hop IP             |   Whose MAC is in the frame   |
|-----------------------|-----------------------------------------------|---------------------------|-------------------------------|
|   1.1.1.1             |   default via <Ubuntu's gateway IP>           |   <Ubuntu's gateway IP>   |   Router of Ubuntu            |
|   Ubuntu's gateway IP |   <Ubuntu's gateway IP prefix>/20 dev eth0    |   <Ubuntu's gateway IP>   |   Router of Ubuntu            | 
|   Home router's IP    |   default via <Ubuntu's gateway IP>           |   <Ubuntu's gateway IP>   |   Router of Ubuntu            |
