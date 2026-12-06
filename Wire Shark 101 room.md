
A tool used for creating and capturing PCAPS(network packet capture files)
![](Images/Pasted%20image%2020261205221435.png)You can select a variety of capture filters by clicking on the green ribbon in the search bar and choosing manage capture filters
![](Images/Pasted%20image%2020261205221454.png)After selecting any filter you need you can start a capture by pressing right click and selecting the begin capture button
![](Images/Pasted%20image%2020261205221517.png)eth0: is our wired network adapter
any: captures from all interfaces at once however you may loose out on some level 2 details
Loopback: traffic machine sends to itself useful for capturing local services talking to each other
bluetooth-monitor: captures traffic going through blue tooth adapter
nflog: captures packets that linux firewall has been told to log as netfilter log group
nfqueue: captures packets that firewall has queued up for userspace inspection
dbus-system: capture D-Bus messages, which is how Linux programs and system services talk to each other

difference between Loopback and dbus is that Loopbus is for programs talking to each other using network protocols and dbus is for inter process communication

ciscodump: remote capture for a cisco router
dpauxmon: Monitors the DisplayPort monitor AUX channel
randpkt: random packet generation for testing wireshark
sdjournal: exports system logs into wireshark
sshdig: remote capture of system logs over SSH
sshdump: remote packet capture from another machine over SSH
udpdump: listens for packets sent to a UDP port
wififdump: remote wifi capture over ssh

You can end analysis by pressing red square on the left corner and afterwards to open a packet capture go to file and then open which PCAP you want to analyze
![](Images/Pasted%20image%2020261205221535.png)Methods to get the right traffic into wireshark

Network taps: You can do this by either using hardware such as a vampire tap to intercept the traffic as it comes or a inline network trap such as a throwing star LAN trap which will replicate packets as they pass the trap

CAM tables: Switch's look up table that records which device is reachable through which physical port

Mac Floods: A red-team technique where the attacker sends a huge number of frames with fake source MACs to fill the switch’s CAM table. Real entries age out and can’t be re-learned because the table is full. When a device then sends a frame to a destination the switch has no entry for, the switch floods the frame out of every port (dropping it would break the network). The attacker’s port receives a copy and can sniff it with Wireshark

ARP: Address resolution protocol is how a device finds the mac address for a given IP address

ARP poisoning: Since there is no authentication the attacker can send a forged ARP reply claiming a certain IP is at their MAC address after which they can route traffic meant for that IP address to themselves while also continuing to forward to the actual IP address and therefore functioning as  a mitm attack

You can apply display filters in two ways through the analyze tab and through the filter bar at the top of the packet capture
![](Images/Pasted%20image%2020261205221556.png)wireshark also makes use of basic boolean operators

Filtering using IP address:
ip.addr == Ip add

Filtering using IP source and destination:
ip.src == SRC ip and ip.dst == Dst ip

Filtering using protocol or port : 
tcp.port eq port  or protocol name

You can double click on a packet to open its OSI details where each packet has 5 to 7 layers based on the OSI model

Packet Dissection:
You can double click on a packet to open its details. Packets contain 5 to 7 layers based of the OSI model.
Since we using synthetic packets  using rndpkt  we only have a  legacy FDDI link-layer header and raw random bytes

ARP codes use one of two messages to identify packets :  Request and Reply
To enable resolution of physical addresses in wire shark we need to enable a setting by View > Name Resolution > and enabling Resolve Physical Addresses

Next we will do a few simple ctfs in an attack box provided by Try Hack Me:
We  will be doing task 7 pcap:
![](Images/Pasted%20image%2020261205221718.png)
In this machine we were tasked with with finding opcodes and source MAC Addresses which we did by double on the packets and then tapping the Address Resolution Protocol slider and then we had filters to find IP addresses which certain MAC addresses resolve to as well which ones have the return OP code.

In the MAC address the first three bits are the Organizational unique identifier which wireshark translates into the manafacturers name and the last 3 are The device-specific identifier assigned by the manufacturer to that individual network card

ICMP or internet control message protocol is used to control various nodes on a network and is used with utilities  like ping and traceroute.

ICMP request:
![](Images/Pasted%20image%2020261205221742.png)
A packet whose type equals 8 means that it is a request type packet or it is 0 then it is a reply packet. If these codes seem altered or incorrect than that is an indicator of suspicious activity. The other two important details are timestamp which tells us when the specific ping was sent and data which will usually be a random string.

ICMP reply:
![](Pasted%20image%2020261205221806.png)
Now that we under how ICMP works we will conduct a few CTFS in TryHackMe regarding hands on practical analysis of such packets:
![](Pasted%20image%2020261205221853.png)
We will be conducting task8:
![](Images/Pasted%20image%2020261205221908.png)
The first task was to determine the packet type for packet 4 and we did this by clicking on packet 4 and then clicking on the Internet Control Message protocol button.
The second task was to determine the type for packet 8 which will be done in a similar manner
The third task was to determine the timestamp of packet 13 which we can also get by clicking the Internet Control Message protocol button
The fourth task was to grab the data string from packet 18 which was possible by clicking the ICMP button than hovering over data and copying as Hex stream

TCP or transmission Control Protocol handles the delivery of packets including the sequencing and errors

We can tell that a port is closed due to the RST ACK packet in red:
![](Images/Pasted%20image%2020261205222329.png)Wire shark color codes packets in order of danger level
It is difficult to carry out analysis due to the sheer number of packets sent over TPC so we use tools like RSA NetWitness and NetworkMiner to filter out and further analyze captures
When establishing a connection TCP handshake occurs which involves a a series of packets: syn, synack, ack
Typically when a handshake is out of order or it includes other packets such as a RST packet this means that something is going wrong
Here are the packet details for a SYN packet:
![](Images/Pasted%20image%2020261205222804.png)Acknowledgement is not sent in the TCP SYN packet because the client is not acknowledging any data from the server. Its typically set 0 in the initial SYN packet
Within Wireshark, we can also see the original sequence number by navigating to edit > preferences > protocols > TCP > relative sequence numbers (uncheck boxes)
![](Images/Pasted%20image%2020261205223002.png)![](Images/Pasted%20image%2020261205223240.png)DNS or domain name system is a protocol used to resolve names with IP address. If either the Query-Response,DNS-servers ONLY or UDP is out of place than the should be considered suspicious.

Lets take this query as an example:
![](Pasted%20image%2020261205223824.png)The first bit of information we can look at is where a query is originating from in this case it is UDP 51677 port. We can also look at what kind of information it is querying for

DNS response packet:
![](Images/Pasted%20image%2020261205224152.png)Here we see a response packet which includes an answer which can be used to verify the query

Now that we have gone over these basics we will be doing task10.pcap
![](Images/Pasted%20image%2020261205224956.png)For the first two tasks we are required to find out what is being queried in packet 1 and 26 respectively which can easily be done by clicking on the packet and then expanding the domain name system query. The third task requires us to determine the transaction id of packet 26 which will be a bit above the domain name query button

HTTP or Hyper Text Transfer Protocol is a commonly used port for the world wide web and HTTPS is its encrypted counter part.HTTP is used to send GET and POST requests to a web server in order to receive things like webpages. Knowing how to analyze HTTP can be helpful to quickly spot things like SQLi, Web Shells, and other web-related attack vectors.

The protocol is straight to the point and does not include anything like handshakes or pre requisites for communication:
![](Images/Pasted%20image%2020261205225453.png)The P3P policy or Platform for privacy preference is a deprecated W3C standard from the early 2000s that lets websites declare their privacy practices in a machine readable format so that browsers could automatically decide whether to accept or block the cookies.
Above is a sample HTTP packet and by looking at it we can easily gather information since the dev stream is not encrypted like the HTTPS counter part.Some of the important information we can gather from the packet is the Request URI, File Data, Server.

We can use some of Wireshark's built-in features to help digest all of the data in a http packet and organize it for further future analysis. We can begin by looking at a very useful feature in Wireshark to organize the protocols present in a capture the Protocol Hierarchy. Navigate to Statistics > Protocol Hierarchy.
![](Images/Pasted%20image%2020261205230114.png)
This can help us identify discrepancies in packet captures

The next feature we will look at is the Export HTTP object. This will help us organize all requested URLS in the capture and is useful in picking up discrepancies. To use Export HTTP Object navigate to file > Export Objects > HTTP.

The last feature we will be looking over is End points which allows the user to organize all end points and IPS found in a single capture. Can also be used to find where a discrepancy is originating from. To use the Endpoints feature navigate to Statistics > Endpoints.:
![](Images/Pasted%20image%2020261205230722.png)

Now that we have gone over the basics lets proceed to the task11.pcap file:
![](Pasted%20image%2020261205231041.png)The firs task is finding out what percentage of the packets fall under DNS which can easily be done by clicking statistics and then protocol hierarchy. The second was to find a specific end point ending in .237 which can easily be done by opening statistics and then going to end points. The third is to find the user agent of packet four which can be easily found by clicking on packet 4 and then expanding Hyper Text Transfer Protocol. The fourth task was to find the full request URL of packet 38 which we found by clicking on the packet expanding scrolling down and then copying the request URL.
Next we need to find the domain name requested in packet 38 which again can be done by expanding http scrolling down and finding request in frame below which was request URL
and the next task required the same sport but the full request url this time

HTTPS traffic overview:
1/ Client and server agree on a protocol version
2/ Client and server select a cryptographic algorithm
3/The client and server can authenticate each other however this step is optional
4/Creates a secure tunnel with a public key

Below is a client hello packet showing the SSLV2,record layer,hand shake type and ssl version:
![](Images/Pasted%20image%2020261206103612.png)
SSLV2 record layer is the framing header used in secure socket layer version 2.0 to wrap, measure and transmit handshake messages and encrypted application data over TCP.

Below is the server hello packet which includes session details and SSL certificate information:
![](Images/Pasted%20image%2020261206104001.png)Below is the client key exchange packet which will determine the public key used in encrypted communication:
![](Images/Pasted%20image%2020261206104050.png)In the next packet the server will agree on the public key and create a secure tunnel in which all communication will be encrypted based on the agreement above:
![](Images/Pasted%20image%2020261206104223.png)Now that communication is encrypted you will need a secret key to decrypt the communication between the two hosts:
In order to practice and get hands on with HTTPS packets we will analyze the snakeoil2_070531 PCAP and decryption key which will be in the task 12 zip file:
![](Images/Pasted%20image%2020261206105017.png)
To load a PCAP into wireshark chose file then use open
We can use RSA keys in wireshark to view the data as unencrypted. In order to load the RSA key we need to go to EDIT then preferences then protocols then TLS then RSA keys:
![](Images/Pasted%20image%2020261206105547.png)Now unencrypted:
![](Images/Pasted%20image%2020261206105708.png)The remaining tasks required no new skills and were similar to the previous ones we have done such as retrieving the full request URL or user agent of certain packets.

Zerologon PCAP Overview:
![](Images/Pasted%20image%2020261206110354.png)
First we see some normal traffic from OpenVPN,ARP,etc but then we also see unknown protocols such as DCERPC and EPM. We can see that 192.168.100.128 which we can do by going to statistics and then going to IPV4 so we assume that they are the attacker.
Wek know that the exploit uses multiple RPC connections, and DCERPC requests to change the machine account password, which could be verified with the PCAP.
![](Images/Pasted%20image%2020261206111125.png)
The reason we can see RPC,EPM and other protocols is because Wireshark's protocol column always displays the highest level headers it decoded inside a packet even when lower level packet matches the filter
Lower level headers are the protocol wrappers sitting below the application payload in a packet
wrappers are used so each layer can do its job without needing to understand the data in the layer  above or below it.
Looking further at the PCAP we can see SMB2/3 traffic and DRSUAPI traffic, again with prior knowledge of the attack we know that it uses secretsdump to dump hashes. Secretsdump abuses SMB2/3 and DRSUAPI to do this so we can assume that this traffic is secretsdump.
