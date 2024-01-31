## Things To Remember
* Computer Management > User Settings > Actions > Add User for adding users on a computer
* "Turn Windows features on or off" for legacy features and such

### Save it to “C:\inetpub\wwwroot as web1.html” (Q: How did you save the file?)
File > Save As > input directory on top bar > input file name in bottom bar > select file type as all

### Test it out by entering localhost/web1.html . You should see your web page. Snip & save it for later
![image](https://github.com/rune-seregina/sec-250/assets/143445394/227c7105-50e6-4d22-8d17-985f38744f68)

### Enter http://ThierActualIPaddressHere/web1.html and see if you get their page
![image](https://github.com/rune-seregina/sec-250/assets/143445394/80885cb9-92f9-48e8-9362-1255e0b04685)

### Set the firewall rules so that one neighbor cannot access your web server
![image](https://github.com/rune-seregina/sec-250/assets/143445394/f09b78b1-ad3c-4e81-a238-45773bb760c5)

### Create a new rule so that nobody can ping (icmp) your system.
![image](https://github.com/rune-seregina/sec-250/assets/143445394/c47d669c-36b7-4819-b9be-642cb271408f)

### Show the instructor your working firewall rules. (Or take a Snip of it ‘working’).
![image](https://github.com/rune-seregina/sec-250/assets/143445394/91114696-2f12-4d9f-ab1a-9edb9ce28d2e) <br></br>
^ Me unable to ping my neighbor due to his firewall

### The users should try to modify the document. Show the instructor that this worked.
user "nathan" was given read & write privileges, he was able to edit the document. <br></br>
![snip4](https://github.com/rune-seregina/sec-250/assets/143445394/36822608-848c-49f0-90f7-78544f44be50) <br></br>
user "neighbor2" was only given read privileges, and was given an error when trying to edit the document. <br></br>
![image](https://github.com/rune-seregina/sec-250/assets/143445394/ccf83c13-1a55-4284-bf4f-6cb1703feeaa)

