### LAB NOTES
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
![image](https://github.com/rune-seregina/sec-250/assets/143445394/8a957206-2c3e-4055-a222-fd996a3a6a21) <br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/e72655f4-0b63-4f35-83b3-74683d8303a8)
### Snips of both VPN’s Ethernet adapter names, IPv4 addresses, subnet mask & gateway from the CLI.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/5cdd7bd9-b002-4801-a634-b89d8a7314f9) <br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/059014ad-aedc-4998-ae0e-1927e0ab4a68)
### Snips of both successfully pinging each other’s VPN IPs via CLI.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/0d7b4146-b615-4535-a46b-9940355ef6f5) <br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/4b53cedb-e5e8-4c44-a537-34840cc98951)
### Snips of both successfully browsing each other’s websites via VPN IPs.
![image](https://github.com/rune-seregina/sec-250/assets/143445394/92c5b35f-daeb-41d1-81fb-d7a7713cbb75)<br></br>
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/87eb02a7-1006-4fa3-a628-1c26902d08e2)
### Stop the Wireshark capture and set a filter for <ip.addr == 192.168.1.X>, where X is your LAN address.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/1197011e-08dd-4025-a375-761d1563f0d2)
### Snip of the UDP Stream.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/f4c56c48-d963-42e1-9377-5d5fad663f16)

