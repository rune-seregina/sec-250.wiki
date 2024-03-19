#### In the first packet, what is the source (browser, or web client) IP address? 
145.254.160.237
#### What is the destination (web server) IP address? 
65.208.228.223
#### What is the length? (value in length Column)?
62
#### Can you find the TCP 3-way handshake? What packet numbers does it use? ________________
![image](https://github.com/rune-seregina/sec-250/assets/143445394/ef028213-d8f2-4856-a082-2378b9ecb3d2) <br></br>
packets 1-3
#### What packet does the HTTP protocol show up in? ___________________
![image](https://github.com/rune-seregina/sec-250/assets/143445394/3dba9301-a24b-4a9a-acf3-8d024bd46709) <br></br>
packet 4 <br></br>
_This is the start of the http conversation_ <br></br>
_After that, there is a series of TCP segments containing the web page data_ <br></br>
_Packet 38 is the end of the http conversation (HTTP 200 OK)_ <br></br>
_Packets 40-43 are the TCP FIN sequence to end the connection_ <br></br> 
### What Web Server application is in use here? (Hint: Packet Details) ___________
![image](https://github.com/rune-seregina/sec-250/assets/143445394/3f3a2952-3d50-461b-a3ee-0cfad5cee688) <br></br>
Mozilla Firefox
#### In the first packet, click on the Ethernet II header. What is the source MAC address? __________________
00:00:01:00:00:00
#### What is the destination Mac address? __________________
fe:ff:20:00:01:00
#### What is the length of this header (Side note: Look in the lower Raw Data window ... each pair of hex values in the lower frame is a byte)? ______________________
14 bytes
#### Select the IP header. What is the TTL? __________________
128
#### What is the Total length? __________________
48
#### What is the Protocol field? (just the protocol, not the number) _________________
TCP
#### In the 4th packet (HTTP), click on the TCP header to expand it. What TCP ports were used in this conversation? _________________
Src Port: 3372 <br></br>
Dst Port: 80
#### What is the size of the TCP header? ________________
20 bytes
#### How much data is sent? ________________________
479 bytes
#### Click on the Statistics tab at the top menu, and select Capture File Properties. In the bottom of the window, capture statistics are presented regarding the conversation. Under Capture File Properties, record the following statistics:
#### Average packets per second (pps) _________________
1.4
#### Average packet size (Bytes) _________________
584
#### Start a Wireshark capture, and do normal internet activity for 1-2 minutes. Stop the capture. Under Statistics/Capture File Properties, record the following statistics:
* Packets: 39746
* Time spans: 70.585s
* Average pps: 563.1
* Average packet size: 927B
* Bytes: 26861463
* Average bytes/s: 522 k
* Average bits/s: 4177 k 
#### Under Statistics/Packet Lengths, what are the 2 most common categories? ______________
1280-2559, 40-79
#### Look at Statistics/I-O graph. What is the peak value (see example below)? ____________________
![image](https://github.com/rune-seregina/sec-250/assets/143445394/abe70488-d37e-4a3d-a40b-b1c07ff01720) <br></br>
2778 packets/sec
#### When in the capture did it occur? ____________________
33 seconds
#### How long did it last? ________________________
very short- less than 0.05 of a second
#### Use Wireshark to capture a ping communication between your VM and your host. In Wireshark, create a filter for ICMP & take a Snip.


