Host
Host is any device that send or receive traffic
Like Computer, Smartphone, or anything that can send or receive traffice over a network.
There are 2 kinds of Host:
- Client - initiate a request for something to the server.
- Server - receive request from client and serve anything that client request for.

Server is just a computer that have software that response to request.

IP Address
Like your house address but this thing comes out as something like 192.168.1.1.
Each block of ip address comes from binary 8 bits (in total of 32 bits). So it may goes like this
00000000.00000000.00000000.00000000. Therefore each block of ip address has a range of 0-255.

When client initiate a request to server, it has a packet of data send to the server.
In each packet will have destination IP address and Source IP address.
Destination IP address is obviously for the packet to know where its destination is.

Source IP address is for when server send back its response too they will who to send back.

Network
Network is when multiple hosts connect to each other. And there maybe network inside network which is call subnetwork or subnets.
For example: School have multiple faculties. School has network and also each faculty has it own network too.
So network in each faculty is a subnet of School network.


Repeater
Sending data through network is decay over distance. Let's say there are two hosts that want to communicate between each other.
But these two hosts are very far from each other and render them unable to communicate because the data has been decayed before receiver obtain
the data.

Repeater will solve this problem by placing it between these two hosts so the data can be regenerated and send it to receiver successfully.

Hub
Help scaling network easier. Let's say you want to connect 5 hosts together, you need to have (5*4)/2 = 10 links in order to connect these 10 hosts.
what if you want to connect to more hosts? More links.

Hub will solve this problem by letting each hosts in your network connect to the hub instead.


Bridge
But there is a problem when host try to send data over hub to other host in the network, it will send the data to all other host in the network.
So you may want to divide your network to any portion you need. Let's say you want to divide the network per faculty. One for science faculty and
another for Math faculty. But how will these two faculty communicate to each other.

Here comes the Bridge. This device will bridge those two faculty network without leaking the data internally communicate among host in the faculty and let host from Science faculty to communicate with Math faculty.

Switch
It is a deveice help facilitate communication within network. Let's say Host A want to communicate with Host B. If you dont use switch, data that transfer between Host A and B will send to another Host in the same network as Host A and B. 

Switch aware that each host has what port. So when Host A transfer data to Host B, Switch will pass the data through the port that below to Host B.

Router
Device to help communication between network. Let's say that you have two networks. Router can connect these two networks
