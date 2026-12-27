# Virtual Private Networks — my note (2026-12-27)

HTB Academy, Introduction to Networking, section 16/21

## What a VPN is

- VPN = Virtual Private Network.
- It makes an encrypted tunnel over the public Internet between my device and a private network.
- Example: from home, I connect to my office network safely, as if I am inside the office. Email, file server — everything works through the tunnel.
- Branch offices can also join into one secure network with VPN.
- Data inside the tunnel is encrypted, so outsiders on the Internet cannot read it.

## What a VPN needs (4 things)

1. VPN Client — software on my device, makes and keeps the connection.
2. VPN Server — accepts my connection and gives access to the private network.
3. Encryption — locks the data, for example AES and IPsec.
4. Authentication — client and server verify each other, with shared secret, certificate, or another method.

## IPsec

- IPsec = Internet Protocol Security. Main security protocol for VPN.
- It gives encryption and authentication for Internet communication.
- 2 parts:
    - AH (Authentication Header, IP protocol 51): only integrity and authenticity check — confirms data was not changed and came from the real sender. No encryption, data can be read.
    - ESP (Encapsulating Security Payload, IP protocol 50): encryption + authentication. Data cannot be read or changed in transit.

## IPsec modes (2)

- Transport Mode: only the data (payload) is encrypted. IP header stays visible.
    - Like a letter: inside writing is hidden, but the address on the envelope is visible to everyone.
    - Used mainly host-to-host.
- Tunnel Mode: the whole packet is encrypted, including the original IP header, then put inside a new packet.
    - Like hiding the full envelope inside another envelope. Real IP is also hidden.
    - This is the mode used for VPN.

## Ports to remember

- IKE (Internet Key Exchange) = UDP 500. VPN connection starts here, keys are exchanged here.
- NAT-T = UDP 4500. When a NAT/router is in the middle, ESP traffic goes through this port so it does not get blocked.
    - 500 = tunnel is created. 4500 = data travels when NAT is present.
- PPTP = TCP 1723. Old protocol, do not use.
- ESP = IP protocol 50, AH = IP protocol 51. These are protocol numbers, not ports.
- Firewall in the middle must allow these ports/protocols, otherwise VPN traffic will not pass.

## PPTP — old and insecure

- PPTP = Point-to-Point Tunneling Protocol. Came from PPP.
- It makes a tunnel between VPN client and server and puts data inside it.
- Problem: known vulnerabilities. Its authentication (MSCHAPv2) uses old DES encryption, which can be cracked easily with special hardware.
- Since 2012 it is treated as insecure. Do not use PPTP.
- Replaced by: L2TP/IPsec, IPsec/IKEv2, OpenVPN.

## At a glance: 

- VPN = encrypted tunnel, not a guard standing and protecting.
- ESP encrypts data. AH only checks, data can be read. (First I said AH — wrong.)
- Tunnel Mode: full packet with header encrypts.
- PPTP: bad, do not use. DES is easy to crack.
- IKE = UDP 500. (TCP 1723 is PPTP, not IKE.)
- UDP 4500 also exists — that is NAT-T, for ESP traffic when NAT is in the middle.
- Transport Mode: payload encrypts, IP header visible.
- VPN uses Tunnel Mode.

One line: VPN = encrypted tunnel, ESP hides data, PPTP is old and insecure.