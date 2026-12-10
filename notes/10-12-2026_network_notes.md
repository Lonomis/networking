# 1 ip a in Ubuntu and ipconfig in PowerShell
100.1.10.3 in Ubuntu and 172.168.1.103 in PowerShell.
Reason for difference is Ubuntu runs on WSL2 and PowerShell runs on Windows, both of these are virtually separate hosts.

default via 100.1.0.1 dev eth0 proto kernel onlink
default gateway in PowerShell is 172.168.1.1

# 2 Ping google.com
TTL=Time to live. I got 105 TTL when pinging google.com in Ubuntu and 106 in PowerShell.
This value tells you that it has <N> hop remaining from google.com until it dies.

Time=Round-Trip time. I got around 33 ms when pinging google.com.
This value tells you the duration between time send packet from host to target host and time receive a reply from target host.
So 33 ms means it takes 33 ms for a packet to reach target host and back to the sending host.

# 3 Command to stop ping after 4th time
ping -c 4 google.com

