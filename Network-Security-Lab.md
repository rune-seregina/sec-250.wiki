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
![image](https://github.com/rune-seregina/sec-250/assets/143445394/45eef38c-b445-40ff-bc53-0f03b9301069) <br></br>
Apache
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
![image](https://github.com/rune-seregina/sec-250/assets/143445394/c277852f-6cf3-4333-8444-51dea81dc875)
#### Run nping neighbor_IP to see what normal output looks like. Snip your nping’s normal output of your neighbor’s IP.
![image](https://github.com/rune-seregina/sec-250/assets/143445394/06d77e12-10ba-44f4-9136-440a0c1d40c0)
#### Snip the Wireshark capture filtered to show only ICMP. 
![image](https://github.com/rune-seregina/sec-250/assets/143445394/12a7a56d-0eba-4586-b182-52b4f045d172)
#### Upload a screenshot of the CMD nping window.The attacker’s CMD window should show the ICMP requests, but no replies. Why? ______
![image](https://github.com/rune-seregina/sec-250/assets/143445394/53c73eb0-706f-4c17-81c2-f1da0069bc78) <br></br>
The machine isn't responding to the requests since it isn't the actual IP it is claiming to be. 
#### Maneuver to a set of packets that show both unacknowledged SYNs and SYN/ACKS similar to the image above. Get a screenshot.
![image](https://github.com/rune-seregina/sec-250/assets/143445394/c12473a6-da51-427a-88b9-49fef6c09cca)
#### Snip nmap output on target.
![image](https://github.com/rune-seregina/sec-250/assets/143445394/123a81d5-7aa9-4274-9f4c-d578fba762a2)
### It might be helpful to know you are being scanned or attacked. An attack in this case would be a
more intense number of SYN packets. Can this action be spotted /identified by the target machine as it is happening?
____________________
If you were monitoring your packets, you could see or be alerted when this type of scan is happening by the intense number of SYN packets. 
#### Find the following data from the Wireshark capture. Under Capture File Properties, record the following statistics:
* Packets: 2051
* Time span: 34.917s
* Average pps: 58.7
* Average packet size: 61 B
* Bytes: 124206
* Average bytes/s: 3557
* Average bits/s: 28 k 
#### What are the two most common packet lengths? _________________________
40-79 (by far), 160-319
#### Look at statistics/I-O graph. What is the peak value? ____________________
692 packets/sec
#### When in the capture did it occur? ___________________
10 seconds
#### How long did it last? ________________________
The general peak was about 1.5 seconds
#### How does this data compare with the normal traffic statistics you obtained earlier? What are the
differences that might be able to identify a SYN SCAN/FLOOD? _________________
There was one defined spike of traffic as opposed to my normal browsing traffic which had a lot of ups and downs. It might stand out among other traffic due to the unacknowledged SYN packets, since I'm not seeing more packets per second than with my general web browsing I/O graph. 


