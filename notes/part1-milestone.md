# The layers, top to bottom
- Layer 7 Application, Layer 6 Presentation, Layer 5 Session
    - Protocol: HTTP
    - Jobs: Create/Process data
    - Output: Data
- Layer 4 Transport
    - Protocol: TCP
    - Jobs: Service to Service
    - Output: Segment
- Layer 3 Network
    - Protocol: IP
    - Jobs: End to End
    - Output: Packet
- Layer 2 Data Link
    - Protocol: Ethernet
    - Jobs: Hop to Hop
    - Output: Frame
- Layer 1 Physical:
    - Protocol: None
    - Jobs: Transporting Bits
    - Output: Bits

# Network hopping demonstration

Let's say host A want to access https://example.com from your browser.
There are 2 routers between host A and example.com server.

Host A --> Router 1 --> Router 2 --> example.com server

# Host A
- L5 - L7 (Application, Presentation, and Session)
    - This layer will pass its data to L4 and the layer know IP address (from DNS) of https://example.com, port 443 (from https), and HTTP is the protocol.
    - The output of this layer is data.
- L4 (Transport)
    - This layer will randomly pick port as a source port and use port got from application layer as a target port. And attach source and target port to the data as L4 header.
    - The output of this layer is segment.
- L3 (Network)
    - This layer will attach Host A's IP address as source IP address and example.com's IP address as target IP address to the segment as a header.
    - The output of this layer is packet.
- L2 (Data Link)
    - The output of this layer is frame.
    - Host A will determine if it is on the same network or not
        - Using subnet to check with target IP address to see if it is on the same network.
            - If it is on the same network, use that IP address as next hop.
            - Else use default gateway (The router's IP on Host A's network) as next hop.
    - Host A will check its ARP cache for the next hop IP address.
        - If found, attach it a target MAC address 
        - Else, send ARP request to every host in the same network (using MAC address ff-ff-ff-ff-ff-ff) on what is the MAC address of the specified IP address.
            - The target host that has the same IP address as the specified IP address will respond the ARP request with its own MAC address.
            - Then Host A store IP and MAC address pair to its ARP cache so it can reuse it later.
    - This layer will attach Host A's MAC address as source MAC address and next hop's MAC address as target MAC address to the packet as a header.
- L1 (Physical)
    - Convert frame into bits and send it to the next hop.

# Router 1
Source and Target IP address stay the same.
Source and Target MAC address change to the Router 1's MAC as Source and Next Hop's MAC as target MAC.

- L1 (Physical)
    - Convert bits into frame and pass it to Router 1's L2.
- L2 (Data  Link)
    - Discard L2 header from frame and pass it to Router 1's L3.
- L3 (Network)
    - It will see that the target IP address in the packet. And know that it is not yet reach the target.
    - It will check routing table for the next hop IP address. Using the one that matched the longest prefix first to pick the route.
    - It pass back to L2 to send it further (Deducting TTL in the packet by 1)
- L2 (Data Link)
    - Then it will lookup its ARP cache to see if there is any MAC address store for this next hop IP address.
        - If found, attach that MAC address as Next hop's MAC address as target MAC.
        - Else, send ARP request to every host in the same network (using MAC address ff-ff-ff-ff-ff-ff) on what is the MAC address of the specified IP address.
            - The target host that has the same IP address as the specified IP address will respond the ARP request with its own MAC address.
            - Then Router 1 store IP and MAC address pair to its ARP cache so it can reuse it later.
    - It will attach Router 1's MAC address as source MAC and Next hop's MAC address as target to the packet to form a frame and pass it to Router 1's L1.
- L1 (Physical)
    - Convert frame into bits and send it to the next hop.

# Router 2
Source and Target IP address stay the same.
Source and Target MAC address change to the Router 2's MAC as Source and Next Hop's MAC as target MAC.

- L1 (Physical)
    - Convert bits into frame and pass it to Router 2's L2.
- L2 (Data  Link)
    - Discard L2 header from frame and pass it to Router 2's L3.
- L3 (Network)
    - It will see that the target IP address in the packet. And know that it is not yet reach the target.
    - It will check routing table for the next hop IP address. Using the one that matched the longest prefix first to pick the route.
    - It pass back to L2 to send it further (Deducting TTL in the packet by 1)
- L2 (Data Link)
    - It will attach Router 2's MAC address as source MAC and Next hop's MAC address as target to the packet to form a frame and pass it to Router 2's L1.
    - Then it wilul lookup its ARP cache to see if there is any MAC address store for this next hop IP address.
        - If found, attach that MAC address as Next hop's MAC address as target MAC.
        - Else, send ARP request to every host in the same network (using MAC address ff-ff-ff-ff-ff-ff) on what is the MAC address of the specified IP address.
            - The target host that has the same IP address as the specified IP address will respond the ARP request with its own MAC address.
            - Then Router 2 store IP and MAC address pair to its ARP cache so it can reuse it later.
- L1 (Physical)
    - Convert frame into bits and send it to the next hop.

# example.com Server

- L1 (Physical)
    - Convert bits into frame and pass it to server's L2.
- L2 (Data  Link)
    - Discard L2 header from frame and pass it to server's L3.
- L3 (Network)
    - Discard L3 header from packet and pass it to server's L4.
- L4 (Transport)
    - Discard L4 header from segment and pass it to server's L5 - 7 through port specified in the L4 header.
- L5 - L7 (Session, Presentation, and Application)
    - Process the data and create a respond to send back further.
    - In this case is a web page in HTML (with CSS, JavaScript).

Source and Target IP address stay the same.
Source and Target MAC address change to the Router 1's MAC as Source and Next Hop's MAC as target MAC.

| Hop                   | src MAC    | dst MAC   | src IP    | dst IP       |
|-----------------------|------------|-----------|-----------|--------------|
| Host A -> Router 1    | e2f8       | R1-in     | 10.0.0.5  | 203.0.113.7  |    
| Router 1 -> Router 2  | R1-out     | R2-in     | 10.0.0.5  | 203.0.113.7  |
| Router 2 -> server    | R2-out     | s2r2      | 10.0.0.5  | 203.0.113.7  |



# Why does a packet need both an IP and a MAC address?

IP for identifying the target address of the communication.
    - IP will stay the same through journey from source host to target host.
MAC for identifying next hop in the route of the communication.
    - MAC will be changed from hop to hop. Target of the 1st hop will be Source of the 2nd hop (if there is further hop down the route).
