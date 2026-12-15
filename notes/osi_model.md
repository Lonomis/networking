OSI Model

Purpose of networking is to allow two hosts to share data with one another
There are rules for networking to share data to each other.
These rules are OSI Model, which divided into 7 layers.

1. Physical
2. Data Link
3. Network
4. Transport
5. Session
6. Presentation
7. Application


# 1. Physical
The goal for this layer is to transporting bits from one host to another host.
Cable, Coaxial, Fiber, or any wire that connect host to one another.
Wifi is also in the physical layer.
Repeater which help extended the range of bit transportation is also on this layer.
Including the Hub that help host communicate to other host in the same network.


# 2. Data Link
The goal for this layer is hop to hop.
When one host tries to send data to another host, it often have some devices in between and these device are the hop (including sending and receiving host too). So let's say a host want to send data to the target host with two router in between. Then it means there are 3 hops:
- Sending host to 1st router
- 1st router to 2nd router
- 2nd router to Receiving host

NIC, WIFI NIC, Switch are kinds of device in the Data Link layer.
Smartphone contains Wifi NIC Card in it and that it let the SmartPhone access to Wifi network. 
This layer uses MAC address as its address scheme.
MAC Address is a 48 bits, represented as 12 hex digits.
94-67-0C-3B-98-EE / 94:67:0C:3B:98:EE / 9467.0C3B.98EE <-- All of these are MAC Address.
The one that separate by - is Windows format.
The one that separate by : is Linux format.
The one that separate by . is Cisco format.


# 3. Network
The goal for this layer is end to end.
Hosts, Router are in Network Layer.
This layer uses IP address as its address scheme.
IP Address is a 32 bits, divided in 4 blocks of 8 bits.
192.168.1.1 is an example of IP address of IPv4


# 4. Transport
The goal for this layer is service to service.
As hosts receives multiple source of data at a time.
Let's say you use chat program while playing an online game.
Both of these service send the data to your machine at the same time, so how can they know which data belong to which service.
This where this layer comes into play. It separate the data with port and protocol.
There are two famous protocol TCP and UDP. TCP is a reliable protocol where UDP is good at being efficient.

# 5. Session, 6. Presentation, and 7. Application
As these 3 layers became vague in a modern networking, so the videos combines these layers into one layer called Application.
This layer is the layer that create the data that you want to send to another host.


# How data flow [Client --> Server]

1. At first the client create a data(request) in the Application layer and send to below layer which is Transport layer.
2. Transport layer then encapsulate source port(pick randomly), target port and protocol as a header to the data from Application layer. We called it a segment. Then send it to the next layer.
3. Network layer then encapsulate source and destination IP address as a header to the segment, which we called it packet.
4. After Data Link layer got packet from Network layer, it then encapsulate host's MAC Address and next hop's MAC Address to the packet. And we call this a frame.
5. Physical Link layer convert frame to bits and send it through its means (Cable, Wifi, Fiber, etc...).
6. If there is any hop in between it will just decapsulate the Data Link Layer and encapsulate new current host's MAC address as a new Source and next hop's mac address as new Destination MAC Address to the packet and form a new frame the send it the Physical Link layer. *The source IP address and destination IP address stay the same as this step only decapsulate the Data Link layer not the Network layer*
7. Repeat step 6. until it arrive at the target IP Address (Network layer). Then it will decapsulate Network layer. Transport layer then send the data through destination port and protocol to the application layer.


# Notes
The OSI model is just a concept on how data flow through the internet. So it may have some exception as the technology advances.

