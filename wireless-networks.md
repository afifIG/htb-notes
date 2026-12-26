# Wireless Networks — my note (2026-12-26)

HTB Academy, Introduction to Networking, section 15/21

## What wireless means

- Wireless = data goes by radio wave, no cable. This is called RF communication.
- WiFi = small area LAN, like home or university. Bands: 2.4 GHz and 5 GHz. Range is a few hundred feet. Standard: IEEE 802.11.
- Cellular (3G, 4G LTE, 5G) = big area network, called WWAN.
- RF range depends on adapter power, obstacles like walls, and interference from other devices. Packet loss happens, so CRC check is needed to see if data arrived correct.

## How WiFi connects

- My phone/laptop associates with the WAP (Wireless Access Point).
- WAP = bridge. It connects my wireless device to the wired network and the Internet.
- Protecting the network is not the WAP's main job. That is the firewall and encryption's job.
- During association, MAC address, SSID, channel, and security type are exchanged.
- SSID = the WiFi name.
- Hidden SSID: the name does not show in the WiFi list, but it is not fully safe. When someone connects, the name goes in authentication traffic, and an attacker can capture it.

## Security features (3)

1. Encryption — data is locked so outsiders cannot read it.
2. Access Control — who is allowed to connect (password, MAC filtering).
3. Firewall — router filters traffic by IP address, port, and protocol.

## WEP — old and weak

- WEP is the old WiFi lock. I connect with a password and data is encrypted.
- Problem: the lock is weak. An attacker sits nearby and captures my WiFi packets. After collecting many packets, using WEP's flaw he can break the password itself.
- Then he connects himself, enters my network, and can see data.
- So with WEP, WiFi connects and everything works — but it is not safe. Attacker breaks the password and enters.
- WEP handshake: 4-step challenge-response between client and WAP. WEP-40 key is only 40-bit.

## WPA / WPA2 / WPA3 — safe

- WPA is WEP's replacement. AES encryption, 128-bit key.
- WPA-Personal = home and small business. One password for everyone (pre-shared key).
- WPA-Enterprise = big office/university. Separate authentication server, each user logs in separately (802.1X).

## Authentication protocols

- LEAP = old, shared key, weak.
- PEAP = login inside a TLS tunnel, safe.
- EAP-TLS = login with certificate, not password. Client and WAP both have certificates and verify each other, so fake WAP / MITM is hard. Needs PKI and a trusted CA.
- TACACS+ / RADIUS = central server checks authentication.

## Disassociation attack

- Attacker sends a fake disassociation frame.
- My device disconnects from WiFi.
- When it reconnects, the attacker gets a chance for MITM attack.

## Wireless hardening — how to keep it safe

- Use WPA2/WPA3, never WEP.
- MAC filtering: WAP has an allowed MAC address list. My MAC in the list = connect allowed. Not in the list = reject, even if I know the password.
- Disable SSID broadcast (helps a little, not full safety).
- In office: EAP-TLS with certificates.

## At a glance: 

- WEP problem: attacker breaks the password and enters. Not "connect hobe na".
- Hidden SSID: not fully safe.
- Disassociation attack: fake frame.
- WAP: bridge to Internet, not protect.
- Home WiFi: WPA-Personal.
- MAC not in list + password known: still cannot connect.
- EAP-TLS: certificate.
- WiFi bands: 2.4 GHz and 5 GHz.

**One line: WEP weak, WPA2/WPA3 safe.**