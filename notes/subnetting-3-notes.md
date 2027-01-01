# 10 subnetting problems

1. 10.0.7.200/27
    - Network Address: 10.0.7.192
    - Next Network: 10.0.7.224
    - Broadcast IP: 10.0.7.223
    - First usable host: 10.0.7.193
    - Last usable host: 10.0.7.222
    - Subnet: 255.255.255.224
    - No of usable hosts: ( 2 ^ ( 32 - 27 ) - 2 ) = ( 2 ^ 5 ) - 2 = 32 - 2 = 30

2. 192.168.50.99/28
    - Network Address: 192.168.50.96
    - Next Network: 192.168.50.112
    - Broadcast IP: 192.168.50.111
    - First usable host: 192.168.50.97
    - Last usable host: 192.168.50.110
    - Subnet: 255.255.255.240
    - No of usable hosts: ( 2 ^ ( 32 - 28 ) - 2 ) = ( 2 ^ 4 ) - 2 = 16 - 2 = 14

3. 172.16.5.14/30
    - Network Address: 172.16.5.12
    - Next Network: 172.16.5.16
    - Broadcast IP: 172.16.5.15
    - First usable host: 172.16.5.13
    - Last usable host: 172.16.5.14
    - Subnet: 255.255.255.252
    - No of usable hosts: ( 2 ^ ( 32 - 30 ) - 2 ) = ( 2 ^ 2 ) - 2 = 4 - 2 = 2

4. 10.1.77.5/22
    - Network Address: 10.1.76.0
    - Next Network: 10.1.78.0
    - Broadcast IP: 10.1.77.255
    - First usable host: 10.1.76.1
    - Last usable host: 10.1.77.254
    - Subnet: 255.255.252.0
    - No of usable hosts: ( 2 ^ ( 32 - 22 ) - 2 ) = ( 2 ^ 10 ) - 2 = 1024 - 2 = 1022

5. 172.20.130.9/18
    - Network Address: 172.20.128.0
    - Next Network: 172.20.192.0
    - Broadcast IP: 172.20.191.255
    - First usable host: 172.20.128.1
    - Last usable host: 172.20.191.255
    - Subnet: 255.255.192.0
    - No of usable hosts: ( 2 ^ ( 32 - 18 ) - 2 ) = ( 2 ^ 14 ) - 2 = 16384 - 2 = 16382

6. 10.45.3.3/12
    - Network Address: 10.32.0.0
    - Next Network: 10.48.0.0
    - Broadcast IP: 10.47.255.255
    - First usable host: 10.32.0.1
    - Last usable host: 10.47.255.254
    - Subnet: 255.240.0.0
    - No of usable hosts: ( 2 ^ ( 32 - 12 ) - 2 ) = ( 2 ^ 20 ) - 2 = 1048576 - 2 = 1048574

7. You need a network of 50 computers. What's the smaller one that fits, in slash form?
    - /26

8. 192.168.1.94/27 sends to 192.168.1.97. Does it go straight there, or to the gateway? Why?
    - Go to the gateway
    - The reason is 192.168.1.94 and 192.168.1.97 is reside in the different subnet.

9. A PC has 10.0.0.130/25 and its gateway 10.0.0.1. It can't reach the internet. Why?
    - Gateway is in another subnet (10.0.0.0/25), so it cannot send the request to gateway 10.0.0.1.

10. Write 255.255.255.240 in slash form. How many networks of that size fit in a /24?
    - /28
    - 256 / 16 --> 16 networks can fit in a /24.

# Milestone

Split 192.168.1.0/24 into 4 equal subnets. Say which slash they use, and list each one's network, usable range and broadcast.

- use /26
    - Network Address
        - 192.168.1.0
        - 192.168.1.64
        - 192.168.1.128
        - 192.168.1.192
    - Broadcast IP
        - 192.168.1.63
        - 192.168.1.127
        - 192.168.1.191
        - 192.168.1.255
    - Usable range
        - 192.168.1.1   -   192.168.1.62
        - 192.168.1.65  -   192.168.1.126
        - 192.168.1.129 -   192.168.1.190
        - 192.168.1.193 -   192.168.1.254
