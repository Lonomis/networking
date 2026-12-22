# Everything switches do

Switch main goal is to move data within networks and it is a Layer 2 device.
It use and maintain MAC Address Table which contain mapping between switch port and MAC address of the host that connected to that port.

Switch will only focus on L2 header and treat other layer header as a data.

Example:

|   Switch Port |     MAC Address   |
|---------------|-------------------|
|       1       | 2a:2a:2a:2a:2a:2a |
|       2       | 3b:3b:3b:3b:3b:3b |
|      ...      |       ...         |

There are three actions that switch will do
1. Learn -  Switch will store port and Host MAC address pair to MAC Address Table with this action. When host send the data to or through switch,
            it will triggered this action. Only Switch port and MAC Address pair from source will be stored to the MAC Address Table.
2. Flood -  When Host try to communicate to other host through the switch, sending Host will send a unicast frame containing SRC MAC Address (Sending Host) and DST MAC Address (Host that sending host want to send the data to or Target Host).
            If switch cannot find the DST MAC Address in the unicast frame in the MAC Address Table, it will send this unicast frame to every host that connected to it (except the sending host).
            If the unintended host got the frame, it will discard as the frame is not meant for them. On other hand, intended host will send the reply back to the sending host by forming another unicast frame with its MAC Address as SRC MAC Address and the SRC MAC Address from the received frame as DST MAC Address.
3. Forward  -   This action will forward frame to known switch port in the MAC Address Table. 
            -   If switch can find the switch port from MAC Address Table, then it will forward that frame to the found port.
            -   So if both sending and replying host has its switch port and MAC Address pair mapped in the MAC Address Table, Flood will not occur.

Above process would be the same if the target host is a router connected to the internet.

Host can also send data to the Switch, if switch has IP address configured.

Unicast Frame - the frame that contain source MAC Address with sending host's MAC Address as SRC MAC and target host's MAC address as DST MAC.

Boardcast Frame - the frame that contain sending host's MAC Address as SRC MAC and ff:ff:ff:ff:ff:ff (which means sending to every host except sender) as DST MAC. Switch will always flood for this type of frame.

Flooding vs broadcast 
    - Flood is a switch action to send the frame to all the connected host (except the sender) as it does not yet known which switch port connected to TGT MAC Address. Once switch know which switch port mapped with the TGT MAC Address, it will not flood anymore.
    - Broadcast is always send the data to all the connected host as the TGT MAC is ff:ff:ff:ff:ff:ff. ARP request always do the broadcast to find the IP <--> MAC pair.

VLAN - Divide Switch into multiple switch (on the same device). Each divided switch will have its own MAC Address Table.

Multiple Switches - Switch can connect to another Switch (Connect to switch port form each other). And 1 Switch Port can be mapped to multiple host (As that port has been connected with another Switch that connected to several hosts).


# Exercise

Let's draw the assumption as below.

|   Host    |   IP Address  |   MAC Address     | Switch Port |
|-----------|---------------|-------------------|-------------|
|     A     | 10.1.1.1      | 1a:1a:1a:1a:1a:1a |       1     |
|     B     | 10.1.1.2      | 2b:2b:2b:2b:2b:2b |       2     |
|     C     | 10.1.1.3      | 3c:3c:3c:3c:3c:3c |       3     |

MAC Address Table on the switch is empty.
ARP cache on every host is empty.

|  frame                                    |   SRC MAC Address     |   DST MAC Address     |   In port   |  Out port |  MAC Address Table      |
|-------------------------------------------|-----------------------|-----------------------|-------------|-----------|-------------------------|
| A's ARP request ( Host C will see this )  |   1a:1a:1a:1a:1a:1a   |   ff:ff:ff:ff:ff:ff   |     1       |     2,3   |  port 1 = A             | 
| B's ARP reply                             |   2b:2b:2b:2b:2b:2b   |   1a:1a:1a:1a:1a:1a   |     2       |      1    |  port 1 = A, port 2 = B |
| A's ping request                          |   1a:1a:1a:1a:1a:1a   |   2b:2b:2b:2b:2b:2b   |     1       |      2    |  port 1 = A, port 2 = B |
| B's ping reply                            |   2b:2b:2b:2b:2b:2b   |   1a:1a:1a:1a:1a:1a   |     2       |      1    |  port 1 = A, port 2 = B |


