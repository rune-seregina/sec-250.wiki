## Mechanisms to protect networks:
* firewalls
* dmzs
* ids/ips
* but what about a WAN?

## dedicated lease lines:
* physically private WAN connections
* * expensive, not always available

## shared (public) lines
* how is it confidential if its public?
* VPN: "virtual" tunnel
* * encrypts data before passing through "tunnel"
* * remote access: host to site
* * * VPN client connects to VPN gateway server
* * * tunnel between host and gateway
* * * secured channel
* * site-to-site: intranet to extranet 
* * * intranet: single internal LAN within an org
* * * extranet: multiple orgs create (limited) access to share resources 
* * * tunnel created between 2 site-to-site gateways

## VPN advantages
* cost
* easy integrations
* secure remote connections (network-network, host-host, client-server, etc)
* low maintanance
* use alongside firewall for security

## Tunneling
* encapsulation of a data packet within another data packet
* * ex IP packet wrapped around PPTP packet

## Site to Site protocols
* IPSec (Internet Protocol Security)
* GRE (Generic Routing Encapsulation)
* MPLS (Multi-Protocol Label Switch)

## Remote Access
* PPTP (Point To Point Transport Protocol)
* L2TP (Layer 2 Protocol)
* Cisco LTF
* SSL/TLS

## Protocol
* PPP (point-to-point protocol) - simple link to transport packets, layer 2
* PPTP allows PPP to be tunneled through IP network + control & encryption
* RIP PPTP (not used anymore)
* L2TP =  extension of PPP, connection made of tunnel and session but does NOT authenticate or encrypt data
* Paired with IPSec (authentication, encryption, key management; technically a protocol suite)
* * IPSEC 101:
* * * Main protocols: 
* * * * AH (authentication header): supports data integrity, authentication, and optional anti-replay services, uses HMAC
* * * * ESP (encapsulating security protocol): provides data confidentiality (encryption)
* * * * * designed for use with symmetric encryptionalgorithms: DES, 3DES, RC5, RC4, & AES
* * * * together called Security Association (SA)
* * * * Key Management: IKE (internet key exchange)
* * * * * both sender and receiver need to negotiate on keys
* * * * * IKE uses Asymmetric Keys to establish secure connection, which then exchanges shared Symmetric Key for IPSec

* * * Main modes
* * * * Tunnel Mode
* * * * * AH: New IPv4 header encapsulated in original IPv4 packet
* * * * * ESP: Entire original IP datagram is encrypted. However, new IP header is not included in the authmechanism
* * * * Transport Mode
* * * * * AH: Source IP not modified, & AH added after original IP header
* * * * * ESP: IP payload is encrypted and theoriginal headers are left intact


