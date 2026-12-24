# Common Protocols

TCP is reliable. It follows the three-way handshake before sending packets. If a packet does not reach, TCP sends it again. This takes more time, but no data is lost. Example: file download, website.

UDP is fast. It does not check if packets reach. Delay is not okay, so some packets can be lost and the video may blur a little. Example: live video, online game.

Important ports I learned:
- SSH: 22
- DNS: 53
- HTTP: 80
- HTTPS: 443

ICMP is used for ping. It checks if a device is online. It does not send normal data.
