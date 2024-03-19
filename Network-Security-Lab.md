### In the first packet, what is the source (browser, or web client) IP address? 
145.254.160.237
### What is the destination (web server) IP address? 
65.208.228.223
### What is the length? (value in length Column)?
62
### Can you find the TCP 3-way handshake? What packet numbers does it use? ________________
![image](https://github.com/rune-seregina/sec-250/assets/143445394/ef028213-d8f2-4856-a082-2378b9ecb3d2) <br></br>
packets 1-3
### What packet does the HTTP protocol show up in? ___________________
![image](https://github.com/rune-seregina/sec-250/assets/143445394/3dba9301-a24b-4a9a-acf3-8d024bd46709) <br></br>
packet 4 <br></br>
_This is the start of the http conversation_ <br></br>
_After that, there is a series of TCP segments containing the web page data_ <br></br>
_Packet 38 is the end of the http conversation (HTTP 200 OK)_ <br></br>
_Packets 40-43 are the TCP FIN sequence to end the connection_ <br></br> 
### What Web Server application is in use here? (Hint: Packet Details) ___________
