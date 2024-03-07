# LAB NOTES
* Open VPN: https://openvpn.net/community-downloads/
* Server generates key: Windows > Generate a static OpenVPN Key > Run as Administrator
* "key.txt" in server and client C:\Program Files\OpenVPN\config
* "server.ovpn" or "client.ovpn" in C:\Program Files\OpenVPN\config
* * dev tun <br></br>
remote 192.168.1.Z <br></br>
ifconfig 10.1.99.1 10.1.99.2
secret C:\\Program\ Files\\OpenVPN\\config\\key.txt <br></br>
--float <br></br>
* * dev tun  <br></br>
remote 192.168.1.Z  <br></br>
ifconfig 10.1.99.2 10.1.99.1  <br></br>
secret C:\\Program\ Files\\OpenVPN\\config\\key.txt  <br></br>
--float
* openVPN icon on taskbar (or open OpenVPN GUI) > connect
### Snips of both Server & Client renamed TAP-Windows Adapters.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/2127b632-bf72-4b6f-b384-297e800c3e06) <br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/e97d3d49-9d37-4b38-a2c0-49a718b25d03)
### Snips of both Server & Client VPN config files.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/8a957206-2c3e-4055-a222-fd996a3a6a21) <br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/e72655f4-0b63-4f35-83b3-74683d8303a8)
### Snips of both VPN’s Ethernet adapter names, IPv4 addresses, subnet mask & gateway from the CLI.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/5cdd7bd9-b002-4801-a634-b89d8a7314f9) <br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/059014ad-aedc-4998-ae0e-1927e0ab4a68)
### Snips of both successfully pinging each other’s VPN IPs via CLI.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/0d7b4146-b615-4535-a46b-9940355ef6f5) <br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/4b53cedb-e5e8-4c44-a537-34840cc98951)
### Snips of both successfully browsing each other’s websites via VPN IPs.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/92c5b35f-daeb-41d1-81fb-d7a7713cbb75)<br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/87eb02a7-1006-4fa3-a628-1c26902d08e2)
### Stop the Wireshark capture and set a filter for <ip.addr == 192.168.1.X>, where X is your LAN address.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/1197011e-08dd-4025-a375-761d1563f0d2)
### Snip of the UDP Stream.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/f4c56c48-d963-42e1-9377-5d5fad663f16)

# Reflections
### 1. Describe in language someone from a non-technical program at Champlain College could understand, the reason and method used to create a VPN.
VPN's are a private, secure channel of communications. It is in the name: a "Virtual Private Network" in which a secret key is shared between two users and only the users who have the key can read communications passed through the VPN. The benefits of VPN's are plenty, a user can ensure that their communications are encrypted (private, confidential). Even if a person was on an unsecured network such as public Wi-Fi, they have a way to transmit data privately. There are a variety of VPN software to look into for general use. If a person is looking for a peer-to-peer VPN (that is, a "secret tunnel" between them and one other system), they could look into an open source VPN such as OpenVPN. Using this software, one person would act as the "server" and generate a key (string of text used to hide data) to give the the other person, called the "client". A shared key would allow the two systems to use this key to communicate privately to each other. 
### 2. In one of steps above, you were asked to note the subnet mask and default gateway for your VPN. What was the subnet mask and can you explain why it makes sense?
The subnet masks ie 255.255.255.252, which is the subnet mask for a network eith 2 machines on it. Since I was creating a peer-to-peer connections with one other machine, this is the appropriate subnet mask to use since my IP and my partner's IP are the only existing IPs on the subnet. 
### 3. In one of steps above, what was the nature of the data in the UDP stream?
The UDP stream seemed to be nonsense characters, implying that the message was encrypted and could not be read without using the key. 
### 4. Do some research on the Internet. How much more difficult would it be to setup asymmetric encryption? Explain what would that look like.
Most VPNs use a mix of both asymmetric and symmetric encryption to protect data. Even OpenVPN uses asymmetric encryption to establish the tunnel through the VPN server and a symmetric key encrypt data. While OpenVPN allows you to [change the encryption algorithm](https://openvpn.net/vpn-server-resources/change-encryption-cipher-in-access-server/), there are no asymmetric options other than creating your own asymmetric algorithm. [IPSec encryption methods](https://www.newsoftwares.net/blog/the-ultimate-guide-to-ipsec-vpn-encryption-modes) state that RSA (an asymmetric encryption mode used in SSL/TLS) is an asymmetric encryption mode that has its part in an encryption scheme. DH or ECC can be used to secure messaging protocols using IPSec. Also, there are [different types of VPNs](https://subscription.packtpub.com/book/cloud-and-networking/9781783553136/1/ch01lvl1sec09/types-of-vpns), of which some have more flexible parameters, but often use the same double-channel method of having an asymmetric channel to send a symmetric key through. From my research, it would require a large technological skillset to implement a fully asymmetric encryption scheme into a VPN that would not provide much security benefit since the implementation of both symmetric and asymmetric encryption in nearly all modern VPNs is secure. 