# Host
Host is any device that send or receive traffic
Like Computer, Smartphone, or anything that can send or receive traffice over a network.
There are 2 kinds of Roles:
- Client - initiate a request for something to the server.
- Server - receive request from client and serve anything that client request for.

Server is just a computer that have software that response to request.

# IP Address
Like your house address but this thing comes out as something like 192.168.1.1.
Each block (called Octet) of ip address comes from binary 8 bits (in total of 32 bits). So it may goes like this
00000000.00000000.00000000.00000000. Therefore each block of ip address has a range of 0-255.

When client initiate a request to server, it has a packet of data send to the server.
In each packet will have destination IP address and Source IP address.
Destination IP address is obviously for the packet to know where its destination is.

Source IP address is for when server send back its response too they will who to send back.

# Network
Network is when multiple hosts connect to each other. And there maybe network inside network which is call subnetwork or subnets.
For example: School have multiple faculties. School has network and also each faculty has it own network too.
So network in each faculty is a subnet of School network.


# Repeater
Sending data through network is decay over distance. Let's say there are two hosts that want to communicate between each other.
But these two hosts are very far from each other and render them unable to communicate because the data has been decayed before receiver obtain
the data.

Repeater will solve this problem by placing it between these two hosts so the data can be regenerated and send it to receiver successfully.

# Hub
Help scaling network easier. Let's say you want to connect 5 hosts together, you need to have (5*4)/2 = 10 links in order to connect these 5 hosts.
what if you want to connect to more hosts? More links.

Hub will solve this problem by letting each hosts in your network connect to the hub instead.


# Bridge
This device place inside a network between two groups of host. It like a barrier between these two groups. So if Host A in first group tries to communicate with Host B in the same group, hosts in another group will not know the data communicate in the first group. But if Host A want to communicate with Host C in second group, bridge will let the data from Host A to pass through and go to second group. But all the hosts in the second group will receive the data that Host A send.

# Switch
It is a device for communication within network. Let's say Host A want to communicate with Host B. If you use hub instead of switch, data that transfer between Host A and B will send to another Host in the same network as Host A and B. 

Switch aware that each host has what port. So when Host A transfer data to Host B, Switch will pass the data through the port that belong to Host B.

# Router
Device for communication between network. Let's say that you have two networks and Host A from first network want to communicate to Host B in second network. Router will just route Host A data packet to the second network (let's say that second network use Router too) then Router in the second network will route Host A data packet to Host B. 
Router store Routes, which is the network that attached to the router, in the Routing table.
Default Gateway is an ip address of the router that the host in each network see. Default Gateway for Host A and Host B will not be the same. Additionally, both networks may be attached to the same router and render router to pass the data packet from source network port to target network port. 
# Quick Notes:
Host: device that send or receive in network traffic. Client initiate the communication, server answers it.
IP: Address of host. Comprise of 32 bits divide into 4 blocks(octet). Each block has 8 bits.
Network: a logical grouping of hosts that need similar connectivity.
Repeater : repeat data (prevent data decay)
Hub : help network scaling but broadcast the data to everyone (except sender) in the network
Bridge : Has two ports to divide group of host in the same network into two. Prevent internal data from one group to broadcast to another group. But still broadcast the sending data to all the host in the target group (except sender).
Switch : For communication within networks. It knows which host belong to which port. Switch = hub + bridge.
Router : For communication between networks. Has an IP in each network it connects to. Stores Routes (networks attached to it) in a Routing Table. Its IP in a network is that network's Default Gateway.
Router is also a traffic control point that have security and filter too.
