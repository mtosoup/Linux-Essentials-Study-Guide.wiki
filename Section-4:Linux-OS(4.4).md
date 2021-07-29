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
* Assign address manually or use Dynamic Host Configuration Protocol(DHCP).
* DHCP uses central server for addresses.
* * Server cap provide other info about network like IP addresses of DNS servers, IP address of default router, or start an OS from the network.
* DHCP is default on a lot of systems.
* **Manually add IP** using **ip addr add**.
* 192.168.0.5 added to interface ens33. Netmask is 255.255.255.0 = /24 in CIDR:
**$ sudo ip addr add 192.168.0.5/255.255.255.0 dev ens33**
* **Verify address** addition with **ip addr show**:
<pre>$ <strong>ip addr show</strong>
1: lo: &lt;LOOPBACK,UP,LOWER_UP&gt; mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
25: ens33: &lt;BROADCAST,MULTICAST,UP,LOWER_UP&gt; mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:0c:29:33:3b:25 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.5/24 192.168.0.255 scope global ens33
       valid_lft forever preferred_lft forever
    inet6 fe80::010c:29ff:fe33:3b25/64 scope link noprefixroute
       valid_lft forever preferred_lft forever</pre>
* Outpout displays lo interface and ens33 interface with address assigned.
* **Verify** device is **reachable with ping** ping.
*  **Sends echo request** to recipient. **Recipient send echo reply** to verify:
<pre>$ <strong>ping -c 3 192.168.0.1</strong>
PING 192.168.0.1 (192.168.0.1) 56(84) bytes of data.
64 bytes from 192.168.0.1: icmp_seq=1 ttl=64 time=2.16 ms
64 bytes from 192.168.0.1: icmp_seq=2 ttl=64 time=1.85 ms
64 bytes from 192.168.0.1: icmp_seq=3 ttl=64 time=3.41 ms

--- 192.168.0.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 5ms
rtt min/avg/max/mdev = 1.849/2.473/3.410/0.674 ms</pre>
* -c 3 parameter tells ping to send 3 echo requests. Ping stop with Ctrl+c.
***
## Ipv4 Routing
* Packet gets from source network to destination network.
* Every device keeps routing table with info:
1.  IP network can be directly reached via device's attachment to link layer networks.
2.  IP networks can be reached via passing packets on to router.
* default route is a router that receives all packets not matching any other route.
* Device searches for target's IP address in routing table.
* Entry matches address=packet sent to link layer network or router in routing table.
* Routers keep routing tables.
* On packet reception routers looks up destination address in own routing table and sends packet to next router.
* Processes repeated until packet arrives at router on destination network.(hop)
* Last router locates target address in routing table and sends packets to target.
* Usually home networks have one router from the Internet Service Provider(ISP).
* Home router forwards packets to ISP's router for further forwarding. Default route 
* ip route show displays current IPv4 routing table:
<pre>$ <strong>ip route show</strong>
127.0.0.0/8 via 127.0.0.1 dev lo0
192.168.0.0/24 dev ens33 scope link</pre>
* Add default route with internal address of router that will be default gateway.
* Router with IP 192.168.0.1 uses command below to set up as default route:
* **$ sudo ip route add default via 192.168.0.1**
* **Verify with ip route show**:
<pre>$ <strong>ip route show</strong>
default via 192.168.0.1 dev ens33
127.0.0.0/8 via 127.0.0.1 dev lo0
192.168.0.0/24 dev ens33 scope link</pre>
***
## Ipv6 Networking
* Has new protocols for automatic network configuration.
* Use 128 bits per addresses giving enough public address for every device connected.
* Reduces need for masquerading.
***
## Ipv6 Address
* Uses 8 groups of 4 hexadecimal digits separated with colon:
* **2001:0db8:0000:abcd:0000:0000:0000:7334**
* Leading zeros from group can be removed when written but each group needs one digit:
* **2001:db8:0:abcd:0:0:0:7334**
* **Multiple groups** of **sequential zeros** replaced with **::** 
* **2001:db8:0:abcd::7334**
* Only used one time with Address.
***
## Ipv6 Prefix
* **First 64 bits** called **routing prefix**.
* Prefix used by routers to decide network of device and path of data to be sent.
* Subnetting takes place within prefix. 
* ISP gives /48 /58 prefixes to customers. Use 16 or 8 bits for internal subnetting.
* **Three major prefix types**:
1. **Global Unique Address**-assigned from blocks reserved for **global addresses**.
2. **Unique Local Address**-**routed internally**. **Address without need for internet**. **First 8 bits fc** or **fd** **followed by 40 randomly generated bits.
3. **Link Local Address**- only on particular link. Starts with **fe80**. Used **internally to request more addresses** using **automatic configuration** and **locate more computers** on network using **Neighbor Discovery protocol**.
***
## Ipv6 Interface Identifier
* Enumerates devices in a network. 
* Interface identifier=last 64 bits of IPv6 address.
* On manual assignment of IPv6, interface identifier set as part of address.
* On automatic assignment, interface identifier is chosen randomly or derived from device's link layer address.
* Makes variation of link layer address show within IPv6 address.
***
## Configuring Ipv6 Address
* Types of automatic configuration:DHCPv6 Stateless Address Autoconfiguration(SLAAC).
* **SLAAC is built into IPv6 standard**.
*** Messages use Neighbor Discovery Protocol** letting devices find each other and request info about a network.
* Info sent by routers and may have Ipv6 prefixes where devices can use by combining them with interface identifier of choice, that's not taken.
* Devices don't give feedback to router about actual addresses they made.
* **DHCPv6 is update for IPv6**.
* Gives more control over info passed to clients, like letting same address be used by same client each time, and sending more options to client than SLAAC.
* Clients need consent of DHCP server to use address in DHCPv6.
* Manually assign IPv6 address to interface: 
* **$ sudo ip addr add 2001:db8:0:abcd:0:0:0:7334/64 dev ens33**
* **Verify assignment with ip addr show**:
<pre>$ <strong>ip addr show</strong>
1: lo: &lt;LOOPBACK,UP,LOWER_UP&gt; mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
25: ens33: &lt;BROADCAST,MULTICAST,UP,LOWER_UP&gt; mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:0c:29:33:3b:25 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.5/24 192.168.0.255 scope global ens33
       valid_lft forever preferred_lft forever
    inet6 fe80::010c:29ff:fe33:3b25/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
    inet6 2001:db8:0:abcd::7334/64 scope global
       valid_lft forever preferred_lft forever</pre>
* Notice link-local address of fe80::010c:29ff:fe33:3b25/64.
* **Confirm reachability of devices with ping**:
<pre>$ <strong>ping 2001:db8:0:abcd::1</strong>
PING 2001:db8:0:abcd::1(2001:db8:0:abcd::1) 56 data bytes
64 bytes from 2001:db8:0:abcd::1: icmp_seq=1 ttl=64 time=0.030 ms
64 bytes from 2001:db8:0:abcd::1: icmp_seq=2 ttl=64 time=0.040 ms
64 bytes from 2001:db8:0:abcd::1: icmp_seq=3 ttl=64 time=0.072 ms

--- 2001:db8:0:abcd::1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 43ms
rtt min/avg/max/mdev = 0.030/0.047/0.072/0.018 ms</pre>
* Verify link-local address again with ping. 
* **The right interface needs to be specified along with address**:
<pre>$ <strong>ping6 -c 1 fe80::010c:29ff:fe33:3b25%ens33</strong>
PING fe80::010c:29ff:fe33:3b25(fe80::010c:29ff:fe33:3b25) 56 data bytes
64 bytes from fe80::010c:29ff:fe33:3b25%ens33: icmp_seq=1 ttl=64 time=0.049 ms

--- fe80::010c:29ff:fe33:3b25 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.049/0.049/0.049/0.000 ms</pre>
***
## DNS
* Distributed phone book for mapping **domain names** like example.com to IP addresses.
* A user enters DNS hostname to navigate to website.
* Web **browser sends DNS name** to **DNS resolver**.
* DNS **resolver finds out address matching domain**.
* Resolver replies with address and browser tries to reach web server at IP address.
* **Resolvers** configured in **/etc/resolv.conf** configuration **file**:
<pre>$ <strong>cat /etc/resolv.conf</strong>
search lpi
nameserver 192.168.0.1</pre>
* Resolver checks /etc/hosts file on name lookup to find address for requested name.
* Returns found address and doesn't contact DNS.
* Lets network administrators give name resolution w/out going through effort of configuring a complete DNS server.
* **Each line has one IP address followed by one or more names**:
<pre>127.0.0.1          localhost.localdomain   localhost
::1                localhost.localdomain   localhost
192.168.0.10       server
2001:db8:0:abcd::f server</pre>
* **Perform lookup in DNS with host command**:
<pre>$ <strong>host learning.lpi.org</strong>
learning.lpi.org has address 208.94.166.198</pre>
* **Obtain more detail info with dig command**:
<pre>$ <strong>dig learning.lpi.org</strong>
; &lt;&lt;&gt;&gt; DiG 9.14.3 &lt;&lt;&gt;&gt; learning.lpi.org
;; global options: +cmd
;; Got answer:
;; -&gt;&gt;HEADER&lt;&lt;- opcode: QUERY, status: NOERROR, id: 21525
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 2ac55879b1adef30a93013705d3306d2128571347df8eadf (bad)
;; QUESTION SECTION:
;learning.lpi.org.		IN	A

;; ANSWER SECTION:
learning.lpi.org.	550	IN	A	208.94.166.198

;; Query time: 3 msec
;; SERVER: 192.168.0.1#53(192.168.0.1)
;; WHEN: Sat Jul 20 14:20:21 EST 2019
;; MSG SIZE  rcvd: 89</pre>
* Above see name of DNS record types(A for IPv4)
***
## Sockets
* Communication endpoint for two programs talking.
* Socket connected over network lets programs run on various devices.
* For example, web browser on user's laptop and web server in company's data center.
* **Three main socket types**:
1. Unix-connects processes on same device
2. UDP(User Datagram Protocol)-connects apps using protocol that's fast not resilient.
3. TCP(Tranmission Control Protocol)-more reliable than UDP, confirm receipt of data.
* Unix sockets only connect apps running on same device.
* TCP/UDP sockets ability to connect over a network.
* **TCP makes sure data arrives in order sent**.
* **UDP packet sent but no guaranteed delivery**. Lacks overhead of TCP.
* UDP good for low latency apps like video games.
* TCP/UDP use ports to address multiple sockets on same IP address.
* Source port normally random, target ports are standard for certain services.
* **HTTP=port 80 HTTPS=port 443 SSH=port 22** 
* ss command lets administrator examine all sockets on Linux computer.
* ss displays all from source address, destination address, and type.
* ss lets users filter to monitor sockets in connection state of their choice.
* ss with set options and filter expression to limit info seen.
* W/out options ss displays all established sockets.
* With -p info on process using each socket is given.
* -s displays summary of sockets.
* -4 and -6 narrow down IP protocol to IPv4 or IPv6.
* -t and -u let administrator select TCP or UDP sockets.
* -l displays only socket listening for new connections.
* **List all TCP sockets currently in use**:
<pre>$ <strong>ss -t</strong>
State       Recv-Q  Send-Q    Local Address:Port      Peer Address:Port
ESTAB       0       0           192.168.0.5:49412      192.168.0.1:https
ESTAB       0       0           192.168.0.5:37616      192.168.0.1:https
ESTAB       0       0           192.168.0.5:40114      192.168.0.1:https
ESTAB       0       0           192.168.0.5:54948      192.168.0.1:imap
...</pre>
***
## Check for Understanding Questions
1. Engineer has to assign two addresses to ens33. One IPv4(192.168.10.10/24) and one IPv6(2001:0:0:abcd:0:8a2e:0370:7334/64). Give commands to accomplish this.
2. Tell if address is private:
* 192.168.10.1-   120.56.78.35-   172.16.57.47-   10.100.49.162-  200.120.42.6-
3. Name entry added to hosts file to assign 192.168.0.15 to example.com.
4. Describe effect of command: sudo ip -6 route add default via 2001:db8:0:abcd::1
***
## Exploring Exercises
1. What DNS record types are used to serve request below:
* Textual data-            Reverse IP address lookup-   
* Domain with no address relying on another domain for this info-
* Mail Server-
2. What does bridging do and how does bridging help?
3. Name option used with ss command to see all established UDP sockets.
4. Name command to display summary of all sockets running on Linux device.
5. Output based on command of question above. How many TCP and UDP sockets active?
<pre>Total: 978 (kernel 0)
TCP:   4 (estab 0, closed 0, orphaned 0, synrecv 0, timewait 0/0), ports 0

Transport Total     IP        IPv6
*	  0         -         -
RAW	  1         0         1
UDP	  7         5         2
TCP	  4         3         1
INET	  12        8         4
FRAG	  0         0         0</pre>
***
## Check for Understanding Answers
1. Engineer has to assign two addresses to ens33. One IPv4(192.168.10.10/24) and one IPv6(2001:0:0:abcd:0:8a2e:0370:7334/64). Give commands to accomplish this.
* sudo ip addr add 192.168.10.10/24 dev ens33
* sudo ip addr add 2001:0:0:abcd:0:8a2e:0370:7334/64 dev ens33
2. Tell if address is private:
* 192.168.10.1-Pri 120.56.78.35-No 172.16.57.47-Pri 10.100.49.162-Pri 200.120.42.6-No
3. Name entry added to hosts file to assign 192.168.0.15 to example.com.
* 192.168.0.15  example.com
4. Describe effect of command: sudo ip -6 route add default via 2001:db8:0:abcd::1
* Adds default route in table that sends all IPv6 traffic to router with internal address of 2001:db8:0:abcd::1.
***
## Exploring Answers
1. What DNS record types are used to serve request below:
* Textual data-TXT            Reverse IP address lookup-PTR   
* Domain with no address relying on another domain for this info-CNAME
* Mail Server-MX
2. What does bridging do and how does bridging help?
* Bridge connect multiple networking interfaces. All interfaces on bridge can communicate. Devices use IP addresses from same subnet. No need for router.
3. Name option used with ss command to see all established UDP sockets.
* -u 
4. Name command to display summary of all sockets running on Linux device.
* ss -s command
5. Output based on command of question above. How many TCP and UDP sockets active?
<pre>Total: 978 (kernel 0)
TCP:   4 (estab 0, closed 0, orphaned 0, synrecv 0, timewait 0/0), ports 0

Transport Total     IP        IPv6
*	  0         -         -
RAW	  1         0         1
UDP	  7         5         2
TCP	  4         3         1
INET	  12        8         4
FRAG	  0         0         0</pre>
* 11 TCP and UDP 