# What is Subnetting
- Taking a network and dividing it into a sub-networks

Let's say you have 10.0.0.x then the subnet for this is 255.255.255.0 or /24.
You can divide these /24 further to /25 or mix and match the dividing like 1 /25 + 2 /27 + 1 /26.



# Seven attributes of Subnetting
- Network ID
- Broadcast IP
- First Host IP
- Last Host IP
- Next Network
- IP Address
- CIDR/Subnet


# # IP Address
Number of IP addresses in Sub-Network 
- A total number of IP addresses in each block of subnetting.
    - /25 --> 2 ^ ( 32 - 25 ) = 2 ^ 7 = 128
    - /26 --> 2 ^ ( 32 - 26 ) = 2 ^ 6 = 64
    - /27 --> 2 ^ ( 32 - 27 ) = 2 ^ 5 = 32


# CIDR/Subnet
Converting between CIDR/Subnet Mask
the /n (like /25, /26, and so on) is the CIDR notations.

Can be convert from and to Subnet Mask
Example: 255.255.255.128, 255.255.255.224, and so on.

This CIDR notation / Subnet mask is used to indicate the size of subnet or number of IP address in the subnet.


# Network ID
Is the First IP address in each Sub-Network
Let's say the network is 10.0.0.x with subnet 255.255.255.0 or CIDR as /24.
The Network ID is 10.0.0.0 as this is the first IP address in the sub-network.
Network ID cannot be assigned to host.
Network ID along with CIDR (or subnet mask) is to identify a block of sub-network. (Network ID alone is not suffice to identify)
Example: 10.0.0.0/24

# Broadcast IP
Is the Last IP address in each Sub-Network
Let's use the same network from above which is 10.0.0.x with subnet 255.255.255.0 or CIDR as /24.
The Broadcast IP is 10.0.0.255 as this is the last IP address in the sub-network.
Broadcast IP cannot be assigned to host.
Broadcast IP is the special IP address that allow user to speak to every host in the subnet that Broadcast IP belong to. 
Example: You can send a data to every host in 10.0.0.0/24 at one time with Broadcast IP 10.0.0.255.

# First Host IP
IP address after the Network ID
Example: If network ID is 10.0.0.0 then the First Host IP is 10.0.0.1

# Last Host IP
IP address before the Broadcast IP
Example: if Broadcast IP is 10.0.0.255 then the Last Host IP is 10.0.0.254

# Next Network
Network ID of the next Sub-Network or IP address after the Broadcast IP
Let's say you have 10.0.0.0/25 then the Broadcast IP is 10.0.0.127 the next Network is 10.0.0.128. 
