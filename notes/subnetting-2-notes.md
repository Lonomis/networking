# To draw a Cheat-sheet

a. Start with 1, double until you reach 128 (right to left)
b. Subtract top row from 256
c. From /32, list CIDR notation (right to left)


|   Group Size  |   128 |   64  |   32  |   16  |   8   |   4   |   2   |   1   |
|---------------|-------|-------|-------|-------|-------|-------|-------|-------|
|   Subnet      |   128 |   192 |   224 |   240 |   248 |   252 |   254 |   255 |
|   CIDR        |   /25 |   /26 |   /27 |   /28 |   /29 |   /30 |   /31 |   /32 |



# To use a Cheat-sheet

1. Use given CIDR/mask to find column on Cheat Sheet
    a. CIDR/Subnet Mask map to each other
    b. Locate Group size
    c. Start at ".0" in relevant octet
    d. Increase by Group Size until you PASS target IP
2. Number BEFORE target IP is Network ID
3. Number AFTER target IP is the Next Network
4. IP address BEFORE Next Network is Broadcast
5. IP address AFTER Network ID is First Host
6. IP address BEFORE Broadcast IP is Last Host
7. Group Size is total # of IP addresses
  - Don't forget to subtract 2 if needed

Example 10.1.1.55 /28


CIDR/Subnet: 255.255.255.240
  - The Group Size for this is 16 from the Cheat Sheet above then the subnet will be 240 hence the 255.255.255.240

Network ID: 10.1.1.48
Next Network: 10.1.1.64
Broadcast IP: 10.1.1.63
  - Start at .0 then increase it by the group size
    - .0
    - .16
    - .32
    - .48 <-- As .55 is in the range between .48 and .64, Then the network ID will be 10.1.1.48. And Next Network will be 10.1.1.64. Therefore Broadcast IP will be .64 - 1 --> 10.1.1.63
    - .64
    - ...

First Host IP: 10.1.1.49
  - Network ID .48 + 1 --> 10.1.1.49
Last Host IP: 10.1.1.62
  - Broadcast IP .63 - 1 --> 10.1.1.62
Number of IP addreses: 16 - 2 = 14
  - Group Size found in the Cheat Sheet


Example #2  10.1.1.37 /29

CIDR/Subnet: 255.255.255.248
Network ID: 10.1.1.32
Next Network: 10.1.1.40
Broadcast IP: 10.1.1.39
First Host IP: 10.1.1.33
Last Host IP: 10.1.1.38
Number of IP addresses: 8 - 2 = 6


# Task #2

Do 192.168.1.0/24 by hand. /24 isn't in the table, so work out its group size first: what comes before 128 if each step halves? Then write the five answers.

- Cheat sheet for /24 will be as below

    |   Group size  |   256 |
    |---------------|-------|
    |   Mask        |   0   |
    |   CIDR        |   /24 |

So the answer will be as below:

CIDR/Subnet: 255.255.255.0
Network ID: 192.168.1.0
Next Network: 192.168.2.0
Broadcast IP: 192.168.1.255
First Host IP: 192.168.1.1
Last Host IP: 192.168.1.254
Number of IP addresses: 256 - 2 = 254


# SubnettingPractince.com 10 problems

1. For a /26:

What is the block size: 64
How many usable hosts does the subnet have: 62
What is the subnet mask for the last octet: 192
How many subnets of this size are possible in a class C: 4
Write the last netmask octet in binary: 11000000


2. For a /27:

What is the block size: 32
How many usable hosts does the subnet have: 30
What is the subnet mask for the last octet: 224
How many subnets of this size are possible in a class C: 8
Write the last netmask octet in binary: 11100000


3. For a /30:

What is the block size: 4
How many usable hosts does the subnet have: 2
What is the subnet mask for the last octet: 252
How many subnets of this size are possible in a class C: 64
Write the last netmask octet in binary: 11111100


4. What is the most efficient subnet if you need 109 usable hosts on a subnet? Answer in slash notation (e.g. '/22').

Answer: /25 as this has a group size of 128.


5. What is the last valid host on the network that 172.19.125.105/18 is a part of?

Subnet Mask: 255.255.192.0
Network ID: 172.19.64.0
Next Network ID: 172.19.128.0
Broadcast IP: 172.19.127.255
First Host IP: 172.19.64.1
Last Host IP: 172.19.127.254
Number of Usable host: (64 * 256) - 2 = 16382

The answer is 172.19.127.254


6. You have a subnetwork, 192.168.1.0/24. It is divided into subnet A and subnet B. Your boss wants to add a third subnet, C, with 26 hosts. Is this possible? If yes, provide the network address of the new subnet you will be adding (i.e. 192.168.2.14). If it is not possible, type 'no'as your answer.

*from the diagram in the problem*
There are 2 subnets: Subnet A has network address as 192.168.1.0 with mask 255.255.255.128 and Subnet B has network address as 192.168.1.128 with mask 255.255.255.128.

The answer is no
As the 192.168.1.0/24 has been divided into 2 halves (/25 for both subnet), so it is impossible to just add the third subnet into it (except you divide one of the two subnets).


7. What is the maximum number of valid subnets one will have from the network 10.75.237.32 with mask 255.254.0.0. Assume this is a class A address.

The answer is 128 ( 256 / 2 --> 128 )
2 is from the cheat sheet as 254 is equal to 2 in the group size.

8. Enter the smallest summary route which would include all of the given subnets. Please present your answer in slash notation (i.e. 10.1.1.0/8).

*from the diagram in the problem*
There are 4 networks:
- 192.168.171.240/28
- 192.168.172.16/28
- 192.168.172.0/28
- 192.168.172.32/28

The answer is 192.168.170.0/21 <-- I got the answer wrong. The correct answer is 192.168.168.0/21

I got this answer wrong because 192.168.[170].0 is not a valid network address for CIDR /21. The 192.168.168.0 is a valid network address for CIDR /21 as it counts in a block of 8 so 0,8,16,32, ... , 160, 168, 176, ...


9. What is the subnet mask for a /11?

The answer is 255.224.0.0.
/11 is 11111111.11100000.00000000.00000000 which is (2^8) - 1 | (2^8) - (2^5) | 0 | 0 --> 255.224.0.0


10. What is the most efficient subnet if you need 9 usable hosts on a subnet? Answer in slash notation (e.g. '/22').

The answer is /28
As /28 has 16 - 2 = 14 usable hosts.
