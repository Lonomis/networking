# Everything hosts do to speak on the Internet

Let's say we have Host A --> Router --> Host B.
ARP cache in Host A is empty.
And application, presentation, and session layer are application layer. (as mentioned in lesson 2b that these 3 are vague for application layer nowadays)

1. There is a data that Host A wants to send to Host B in an Application layer.
2. Level 4 Transport Layer will pick a random port to use as a source port. As for target port and protocol, it should be known from the Application layer. Then attach source and destination port + protocol to the data as a header and called it a segment. Pass the segment to Level 3 Network Layer.
3. Level 3 Network Layer then put the Host A's IP address as source IP Address and Host B's IP address got from the Application Layer as destination IP address as a header to the segment to form a packet. Then pass packet to Level 2 Data Link Layer.
4. Level 2 Data Link Layer then tries to put the Host A's MAC address as Source MAC and Next Hop's MAC address as Destination MAC as a header to the packet to form a frame. Then pass frame to Level 1 Physical Layer. However, who is the next hop? host A will first check the target IP address with its own address and subnet mask to determine if the IP address is a foreign IP address or not. If it is in the same subnet, then it is in the same network so it will resolve like in lesson 3a. Else it will decide that the next hop is a Router instead. Then it will use router IP address (from default gateway) to find router MAC address by sending ARP request with question on who has the MAC address of <router IP address> with IP + MAC address of the requestor attached. Then router will respond with its own MAC address to Host A (and Host A will store the IP --> MAC address pair in its own ARP cache to reuse it later).
5. Level 1 Physical Layer then convert frame to bits and send it through its medium (Cable, Wifi, Coaxial, etc.) to the next hop.
6. Router got the bits and convert it to frame to send to Router Level 2 Data Link Layer.
7. L2 of Router will discard the L2 header of the frame and pass it to Level 3 Network Layer.
8. L3 of Router will check that this is not its IP address as the packet's target address is not the same as Router IP address. The router's main job is to look up the destination IP in its routing table, picks the longest prefix (or the default route), and gets the next hop and exit interface. The longest prefix means the most exact match possible. Let's say you have 3 routes as below:
    - 0.0.0.0/0: the default route. 0 bits to match so any IP will match this route hence a default route
    - 10.1.0.0/16: 16 bits to match so IP with [10.1].3.1 will match.
    - 10.1.1.0/24: 24 bits to match so IP with [10.1.1].3 will match.
If the target IP address is 10.1.1.99, it will pick the longest prefix which is 24 bits. Then it pass back to L2 of Router.
9. (Not mentioned in the video but I guess) Like Host A at L2, It will check its ARP cache. If found any MAC in the cache it will use that MAC to send to another Hop. Else it will send ARP request to Host B network to get MAC address of Host B IP address. Then Host B respond with its MAC to Router. Then Router store the IP --> MAC pair in its ARP cache and attach its own MAC address as source MAC and Host B MAC address as target MAC to the packet to form a frame. Then pass the frame to L1 of Router. (The source MAC is the router's MAC and destination MAC is the host B's MAC)
10. L1 of Router then convert frame to bits and send it to Host B.
11. After Host B got bits from Router in L1 layer, it will then pass to each layer sequentially.
    - L2 discard the L2 header and pass the packet to L3
    - L3 discard the L3 header and pass the segment to L4
    - L4 discard the L4 header and pass the data to L5 and so on to L7

# ip neigh and arp -a

Both of these commands show the ARP cache.
- ip neigh (on linux): got <ip address> dev eth0 lladdr <MAC address> STALE
- arp -a (on Windows): got interface for <Windows ip address> and interface for <Linux ip address>
    Each interface has columns of Internet Address, Physical Address, and Type.

STALE means it is not used for a while. Need to check again before use.

# Why both IP and MAC is needed?

As communication between hosts may happen with many router in between or none. To send the data from host A to host B, IP is needed for identifying who is the real target of the data that host A wants to send to. While MAC is for identifying the next hop that the data need to go to.
So the IPs stay the same the whole way, and the MACs are rewritten with each hop along the way.
