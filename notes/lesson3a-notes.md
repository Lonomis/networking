## Everything Hosts do to speak on the Internet

# 1. Communicate to another host on the same network

*Any communication between host in the same network whether they hub or switch.*

Assume that host A is trying to send data to host B on the same network.
Both hosts have a NIC and Its MAC Address.
Moreover, each hosts have IP address and subnet mask (Subnet mask identifies the size of the IP network).

Step 1: host A create Data to send.
Step 2: In Layer 3 (Network), host A should know the IP address of host B from various ways like
    - Find it from DNS like www.google.com will be transform to some IP Address
    - Moreover, Host A knows that host B is on the same network using subnet mask.
After knowing which IP address to send to, host A will attach source and destination IP address to the data and pass it to Layer 2.
Step 3: In Layer 2 (Data Link), At first host A will not know host B's MAC address. It will sending ARP request to ask every hosts on the same network what is the MAC address that pair with the target IP Address from Step 2 along with host A's MAC address attached so host B can store host A's MAC address to its ARP cache and then send host B's MAC address back. After this host A can just look up in the cache first without the need to send ARP request anymore.
The ARP request that host A send to ask everyone using the special MAC address ffff.ffff.ffff which will send to every host on the same network.
As the request is for host B, so host B will be the only host who answer the request.
Step 4: After host A got host B's MAC address, it then store host B's MAC address to ARP cache, then attach source MAC address and target MAC address to the data obtain from Step 2. Then pass it to Layer 1 (Physical) to send it to host B.
Step 5: Host B then discard Layer 2 MAC address and Layer 3 IP Address and send it to Transport Layer and Application Layer to process the data.

# 2. OSI table

1. Physical Layer 
    - Jobs: Transferring bits to the destination
    - Protocol: N/A
    - Device: Cable, Wifi, Fiber, Coaxial, Repeater, hub, etc.
2. Data Link Layer
    - Jobs: Hop to Hop
    - Protocol: Ethernet
    - Device: NIC, Switch
3. Network Layer
    - Jobs: End to End
    - Protocol: IP, ICMP
    - Device: Router
4. Transport Layer
    - Jobs: Service to Service
    - Protocol: TCP or UDP
    - Device: N/A
5 - 7. Session Layer, Presentation Layer, Application Layer
    - Jobs : Create / Process data
    - Protocol: (HTTP and FTP for Layer 7)
    - Device: N/A

# 3. MAC address
    - Linux: 11:22:52:77:20:99
    - Windows: 88-23-DD-E2-F9-C5

# 4. Vendor
    - Linux: Microsoft
    - Windows: ASRock
