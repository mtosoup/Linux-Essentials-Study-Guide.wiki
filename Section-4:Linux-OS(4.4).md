# [Computer Network](https://learning.lpi.org/en/learning-materials/010-160/4/4.4/4.4_01/)

## Intro
* Connections between device and peer is a link.
* Links are made through media like copper cables, optical fibers, radio waves/laser.
* Links connect with device interfaces.
* Links create networks.
* Communication beyond link layer can be accomplished with a router.
* Link layer=communication for directly connected devices
* Network layer=routing out of individual networks and unique addressing of devices.
* Application layer=individual programs connected to one another
* Packet switching=data grouped with header containing info on the source and destination of the info.
* Content info is in frame and sent over link to recipient listed in frame's header.
* Allows many devices to share single link and communicate at nearly the same time.
***
## Link Layer
* Packet should take info from source to destination via a **link between devices**.
* **Devices** have to identify themselves which is reason for **link layer address**.
* Media Access Control Addresses(**MAC**) used in ethernet network for identification.
* **MAC has 48 bits** not used for routing packets to other links.
* Packet recipients check if destination address matches own link layer.
* **Address match=packet is processed**. **Address not matching=packet dropped**.
* **Exception** is **broadcast packet**=packet **sent to all** in a **local network**.
* ip link show gives list of network interfaces,link layer addresses, max packet size:
<pre>$ <strong>ip link show</strong>
1: lo: &lt;LOOPBACK,UP,LOWER_UP&gt; mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens33: &lt;BROADCAST,MULTICAST,UP,LOWER_UP&gt; mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:33:3b:25 brd ff:ff:ff:ff:ff:ff</pre>
* Above displays the device has two interfaces, lo and ens33.
* **lo** is **loopback device** with **MAC 00:00:00:00:00:00**.
* **ens33** is **ethernet interface** with **MAC 00:0c:29:33:3b:25.**
***
## IPv4 Networking
* Packets need the capability of roaming between link networks.
* Link layer address of network interface not used outside specific link layer network.
* Global unique addresses required for implementing routing.
* Addressing scheme and concept of routing is implemented by Internet Protocol(IP).
***
## IPv4 Address
* Indicate data packet source and destination.
* Addresses are 32 bits wide with approximately 4,294,967,296 addresses.
* Amount of usable address is way less.
* Addresses show as four digits separated by a dot. Digits range from 0 to 255:
* 192.168..0.1 translates to 11000000.10101000.00000000.00000001
***
## IPv4 Subnet
* **IP address** split into **network and host portions** for **routing**.
* Network portion tells network of device and used to route packets to network.
* Host portion identifies a device on a network and give packet to a certain recipient once it reaches its link layer network.
* Address can be made into subnet and hosts parts.
* subnet mask is splitting point.
* Look at binary representation of IP address: 11000000.10101000.00000000.00000001
* The subnet mask of above ip sets each bit of network portion to 1 and host to 0:
* **11111111.11111111.11111111.00000000** = **255.255.255.0** in **decimal notation**.
* The above network is from 192.168.0.0 to 192.168.0.255. 
* First three numbers set in net mask don't change.
* **Alternative** for **subnet mask** called Classless InterDomain Routing(**CIDR**).
* CIDR shows number of bits set in subnet mask and adds number to IP address.
* CIDR notation 192.168.0.1/24 means 24 of 32 bits set to 1 in subnet mask.
***
## Private IPv4 Address
* Some subnets reserved for private addressing: 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16
* Above subnets can't be routed on public internet.
* Majority of networks use internal addresses for internal communication.
* Majority of internet connections come with one external IPv4 address assignment.
* Routers send **internal addresses to external address **to forward packets to internet is called **Network Address Translation(NAT)**.
* NAT where **internal addresses** to **one external IP **called **masquerading**.
* Lets devices on inside network make new connections with IP address on internet.
***
## Configuring IPv4 Address
* 
***
## Ipv4 Routing
* 
***
## Ipv6 Networking
* 
***
## Ipv6 Address
* 
***
## Ipv6 Prefix
* 
***
## Ipv6 Interface Identifier
* 
***
## Configuring Ipv6 Address
* 
***
## DNS
* 
***
## Sockets
* 
***
## Check for Understanding Questions
1. 
3. 
4. 
5. 
6. 
***
## Exploring Exercises
1. 
2. 
3. 
***