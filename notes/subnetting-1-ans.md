# Exercise A. Binary

1. Write 75 in binary.

|   128 |   64  |   32  |   16  |   8   |   4   |   2   |   1   |
|-------|-------|-------|-------|-------|-------|-------|-------|
|   0   |   1   |   0   |   0   |   1   |   0   |   1   |   1   |

The answer is 01001011.

2. Write 200 in binary.


|   128 |   64  |   32  |   16  |   8   |   4   |   2   |   1   |
|-------|-------|-------|-------|-------|-------|-------|-------|
|   1   |   1   |   0   |   0   |   1   |   0   |   0   |   0   |

The answer is 11001000.

3. What number is *00010110*?


|   128 |   64  |   32  |   16  |   8   |   4   |   2   |   1   |
|-------|-------|-------|-------|-------|-------|-------|-------|
|   0   |   0   |   0   |   1   |   0   |   1   |   1   |   0   |

The answer is 16 + 4 + 2 = 22.


4. What number is *11110000*?


|   128 |   64  |   32  |   16  |   8   |   4   |   2   |   1   |
|-------|-------|-------|-------|-------|-------|-------|-------|
|   1   |   1   |   1   |   1   |   0   |   0   |   0   |   0   |

The answer is 128 + 64 + 32 + 16 = 240.


# Exercise B. Masks

5. Write /25 and /27 as dotted masks.

/25 --> 255.255.255.128 (From 256 - ( 2 ^ ( 32 - 25 ) ) = 256 - 128 = 128 )
/27 --> 255.255.255.224 (From 256 - ( 2 ^ ( 32 - 27 ) ) = 256 - 32  = 224 )

6. What is 255.255.240.0 in slash form?

Last block is .0 then the maximum is /24.
for the second block from the right is .240 then it come from 256 - 240 = 16 = 2 ^ 4. Then it should be /(24 - 4) = /20

The answer is /20


7. Can 255.255.250.0 be a mask? Write 250 in binary, then say why or why note.

As IPv4 address has two parts: the first part is the network and the second part is the host.
Example: /24 means first 24 bits are 1 and the rest 8 bits are 0 like below.
The cut is at the third block.

11111111.11111111.11111111.00000000

As for 255.255.250.0 the bits will be

11111111.11111111.11111010.00000000

We are unable to cut and divide the network and the host.
As 11111010 has 0 in between of 1 and mask's 1s cannot have any gaps.
Therefore, 255.255.250.0 cannot be a mask.


# Exercise C. Networks

For each one, write the network address, broadcast, first and last usable host, and number of usable hosts.

8. 10.0.5.77/24
    - Network Address: 10.0.5.0
    - Broadcast IP: 10.0.5.255
    - First Host IP (first usable host): 10.0.5.1
    - Last Host IP (last usable host): 10.0.5.254
    - Number of usable hosts: ( 2 ^ 8 ) - 2 = 256 - 2 = 254

9. 172.16.8.130/26
    - Network Address: 172.16.8.128
    - Broadcast IP: 172.16.8.191
    - First Host IP (first usable host): 172.16.8.129
    - Last Host IP (last usable host): 172.16.8.190
    - Number of usable hosts: ( 2 ^ 6 ) - 2 = 64 - 2 = 62

10. 172.16.8.200/26
    - Network Address: 172.16.8.192
    - Broadcast IP: 172.16.8.255
    - First Host IP (first usable host): 172.16.8.193
    - Last Host IP (last usable host): 172.16.8.254
    - Number of usable hosts: ( 2 ^ 6 ) - 2 = 64 - 2 = 62

11. Can you give a PC the address 10.20.30.63/26 ? Why or why not?

As 10.20.30.63/26 will have below details:
- Network Address: 10.20.30.0
- Broadcast IP: 10.20.30.63
- First Host IP (first usable host): 10.20.30.1
- Last Host IP (last usable host): 10.20.30.62
- Number of usable hosts: ( 2 ^ 6 ) - 2 = 64 - 2 = 62

Therefore, IP address 10.20.30.63 cannot be assigned to any host as it is a Broadcast IP for the subnet.


# Exercise D. Same network or gateway?

A PC has the address 172.16.8.60/26. It wants to ping 172.16.8.70.

12. Does the frame go straight to 172.16.8.70, or to the gateway? Whose MAC does the PC ask for with ARP?

It goes to the gateway first as 172.16.8.60 (with CIDR /26) and 172.16.8.70 is on different subnet.
So the frame will go to the gateway. ARP request will ask for gateway MAC first (Assume that the PC does not have gateway MAC in its ARP table).


13. Both PCs change to /24. What is the answer now?

It goes straight to 172.16.8.70 as 172.16.8.60 (with CIDR /24) and 172.16.8.70 is on the same subnet.
So the frame will go straight to the 172.16.8.70 and ARP request will ask for 172.16.8.70's MAC (Assume that the PC does not have 172.16.8.70's MAC in its ARP table).

# Exercise E. Stretch: your /20

20 = 8 + 8 + 4, so the cut falls inside the third octet. The method is the same, but you work on the third octet, and the whole fourth octet is host bits.

14. Find the network and broadcast addresses of 172.20.40.9/20.

40  = 0010 | 1000  
Network = 0010 | 0000  = 32 --> 172.20.32.0
Broadcast = 0010 | 1111 = 47 --> 172.20.47.255
Usable = ( 16 * 256 ) - 2 = 4094  

15. Is 172.20.47.200 in that network? Is 172.20.48.1?

172.20.47.200 is in the same network with 172.20.40.9/20.
172.20.48.1 is not in the same network with 172.20.40.9/20.



16. Run *ip a* in Ubuntu and find your eth0 address with its slash number. Work out your own network and broadcast addresses by hand. Then check the broadcast against *brd* in the same line, and the network against *ip route*.

I got 10.1.1.3/20 for address with its slash number.

1 = 0000 | 0001
Network = 0000 | 0000 = 0 --> 10.1.0.0
Broadcast = 0000 | 1111 = 15 --> 10.1.15.255

As for *brd* I got 10.1.15.255.
As for network in *ip route* is 10.1.0.0.
