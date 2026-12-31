# Vendor Specific Information — HTB Introduction to Networking (17/21)

My note on Cisco devices, VLANs, VLAN tagging, VLAN attacks, VXLAN, CDP, and STP.

## 1. Cisco IOS

**Cisco IOS** is the operating system that runs Cisco routers and switches. Just as Windows runs a computer, IOS runs a network device. Different IOS versions and releases vary in features, support, and performance.

IOS can include:

- IPv6 support
- **QoS (Quality of Service)** — giving priority to important traffic
- Security features, including encryption and authentication
- **VPLS (Virtual Private LAN Service)** — a virtualization feature
- **VRF (Virtual Routing and Forwarding)** — separate virtual routing tables inside one device

Devices are usually configured through the **CLI (command-line interface)**. A GUI may also be available, depending on the device.

### Protocols and services to remember

| Type | Examples | Purpose |
|---|---|---|
| Routing protocols | OSPF, BGP | Decide which path packets take |
| Switching protocols | VTP, STP | Configure and manage switches |
| Network services | DHCP | Automatically give IP addresses and network configuration |
| Security features | ACLs | Control who can access network resources |

### Cisco IOS password types

- **User password** — the login password; it restricts access to the device.
- **Enable Password** — used to enter enable mode for advanced functions and configuration.
- **Secret** — secures access to particular functions or services.
- **Enable Secret** — an extra-secure password for enable mode, stored encrypted for additional protection.

Cisco devices may be configured for **SSH** or **Telnet** remote access. A Telnet connection can be recognized by this message:

```text
User Access Verification
Password:
```

Seeing that message usually means a Cisco device is on the other side.

## 2. What is a VLAN?

Imagine a company where Servers, Finance, HR, and Marketing are all on one network. When one computer sends a broadcast, everyone receives it. That creates extra traffic, lowers performance, and reduces security.

A **VLAN (Virtual Local Area Network)** logically splits one physical switch into several smaller switches.

Example:

| Department | VLAN ID | Subnet |
|---|---:|---|
| Servers | VLAN 10 | 192.168.1.0/24 |
| C-Level | VLAN 20 | 192.168.2.0/24 |
| Finance | VLAN 30 | 192.168.3.0/24 |
| HR | VLAN 40 | 192.168.4.0/24 |
| Marketing | VLAN 50 | 192.168.5.0/24 |
| Support | VLAN 60 | 192.168.6.0/24 |

Broadcast traffic in one VLAN does not reach another VLAN. Each VLAN is its own **broadcast domain**, so each VLAN needs its own subnet.

### Benefits of VLANs

- **Better organization** — group endpoints by team, department, or function.
- **Increased security** — traffic in another VLAN cannot easily be sniffed.
- **Simplified administration** — the physical location of an endpoint matters less.
- **Increased performance** — less broadcast traffic means more bandwidth is available.

### Cisco VLAN ID ranges

- Usable VLAN IDs: **1–4094**
- **0** and **4095** are reserved
- Normal range: **1–1005**
- **VLAN 1** is the default VLAN and cannot be altered or deleted
- **1002–1005** are reserved for Token Ring and FDDI VLANs
- Extended range: **1006–4094**
- Normal-range VLAN customizations are saved in the **`vlan.dat`** file; extended-range customizations are not saved there
- VLANs **2–1001** stored in `vlan.dat` can have parameters such as name, type, state, and MTU

## 3. VLAN membership

### Static assignment

The administrator manually assigns each switch port to a VLAN. For example, port 5 = VLAN 30.

- It is the simplest and most common method.
- It must be configured separately on each switch.
- Static VLANs are more secure because a port stays in its VLAN unless manually changed.
- Endpoints on different VLANs cannot communicate directly at Layer 2 just because they share a switch.

### Dynamic assignment

Membership is decided automatically from the device's MAC address or protocol. MAC addresses can be registered in a central database such as **VMPS (VLAN Membership Policy Server)**. The switch asks VMPS which VLAN the endpoint belongs to.

- It gives more flexibility and mobility.
- It creates more administrative overhead.
- Risk: an attacker can use `macchanger` to spoof a legitimate MAC address, join that VLAN, and sniff its traffic.

## 4. Access ports and trunk ports

An **access port** usually carries traffic for **one VLAN**. A computer connected to a switch normally uses an access port. Sometimes a second VLAN is allowed for voice traffic.

A **trunk port** carries **many VLANs** at the same time.

A **trunk link** connects trunk ports on two switches, or a switch and a router, so multiple VLANs can cross between devices.

One line to remember: **Access = 1 VLAN, Trunk = many VLANs.**

## 5. VLAN identification — ISL and 802.1Q

A normal 802.3 Ethernet frame contains no VLAN information. So when a frame crosses a trunk, a VLAN tag must be added so the next switch knows which VLAN it belongs to.

### ISL

- **ISL (Inter-Switch Link)** is Cisco's proprietary trunking protocol.
- It came before 802.1Q.
- It is now deprecated and rarely used on modern devices.
- It encapsulates the whole Ethernet frame, adding a **26-byte header** and a **4-byte trailer**.

### IEEE 802.1Q

- This is the modern standard that works across vendors.
- It inserts two 2-byte fields into the frame: **TPID** and **TCI**.
- The **TPID** is always `0x8100`, which identifies an 802.1Q-tagged frame.
- The **TCI** contains **PCP** (priority), **DEI** (drop eligible indicator), and **VID** (the VLAN ID).
- The VID is **12 bits**: 2^12 = 4096 values, minus reserved 0 and 4095, leaving **4094 usable VLAN IDs**.

Adding the tag is called **VLAN tagging**. Removing it before forwarding to the destination port is called **VLAN untagging**.

Putting more than one 802.1Q tag on a frame is **double tagging**. ISPs may use it legitimately, but attackers can abuse it.

## 6. VLANs on a computer NIC

Some NICs (network interface cards) support VLAN tagging themselves.

### Linux

On Linux, a virtual VLAN interface is created on top of the physical interface. Adding VLAN 20 to `eth0` creates **`eth0.20`**. It tags outgoing packets with VLAN 20 and untags returning packets.

Load the kernel 802.1Q module:

```bash
sudo modprobe 8021q
```

Create the VLAN 20 interface:

```bash
sudo ip link add link eth0 name eth0.20 type vlan id 20
```

Assign an IP address and bring it up:

```bash
sudo ip addr add 192.168.1.1/24 dev eth0.20
sudo ip link set up eth0.20
```

Verify it:

```bash
ip a | grep eth0.20
```

The old `vconfig` tool is deprecated; the `ip` command is preferred now.

### Windows

GUI method: Device Manager → Ethernet adapter Properties → Advanced tab → set **VLAN ID** → OK.

PowerShell method:

```powershell
Get-NetAdapter
Get-NetAdapterAdvancedProperty -DisplayName "vlan id"
Set-NetAdapter -Name "Ethernet 2" -VlanID 10
```

If the NIC does not support VLAN assignment, no tag is added and PowerShell may throw an error.

### Analyzing VLAN traffic in Wireshark/tshark

Wireshark display filters:

```text
vlan
vlan.id == 10
```

`vlan.id == 10` shows only VLAN 10 packets.

List all VLAN IDs in a packet capture:

```bash
tshark -r "capture.pcapng" -T fields -e vlan.id | sort -n -u
```

## 7. VLAN attacks

VLANs improve security, but if they are configured badly, an attacker can bypass VLAN defenses.

### VLAN hopping

VLAN hopping means seeing traffic from another VLAN without a router.

It abuses Cisco **DTP (Dynamic Trunking Protocol)**, which automatically negotiates trunk links. The attacker configures their host to **act like a switch** and physically connects to a switch port with DTP enabled. If the switch agrees to form a trunk, the attacker can see traffic from many or all VLANs instead of just one.

The **Yersinia** tool can perform this attack.

### Double-tagging VLAN hopping

The attacker puts two 802.1Q tags on one frame:

1. Outer tag = the attacker's own/native VLAN, for example **VLAN 10**
2. Inner hidden tag = the target VLAN, for example **VLAN 30**

The first switch removes the outer VLAN 10 tag. On the trunk, native VLAN traffic is not re-tagged, so the inner VLAN 30 tag stays. The next switch reads the inner tag and forwards the packet into VLAN 30.

Important condition: **the attacker must be in the trunk port's native VLAN.**

**Yersinia** and **Scapy** can perform double-tagging attacks.

## 8. VXLAN

802.1Q allows only **4094 VLANs**, which is not enough for a large data center.

There is another problem: in a traditional Layer 2 network, **STP** blocks some links to prevent loops, so redundant links cannot all be used at the same time.

**VXLAN (Virtual eXtensible Local Area Network)** extends a Layer 2 network over a Layer 3 network. This is called a **Layer 2 overlay on Layer 3**. VXLAN is defined in RFC 7348.

- Each overlay is a **VXLAN segment**.
- Only VMs in the same segment can communicate with each other.
- Each segment is identified by a **VNI (VXLAN Network Identifier)**.
- VXLAN supports about **16 million segments**.

That is why VXLAN scales much better for modern data centers.

## 9. CDP — Cisco Discovery Protocol

**CDP** is a Cisco Layer 2 protocol. A Cisco device shares information about itself with directly connected Cisco devices:

- Device name/ID
- IP address
- The port it is connected on
- Device capabilities
- Software version
- Platform/model
- VTP management domain
- Native VLAN
- Duplex

So a CDP packet reveals the neighboring Cisco device, its model, and its software version.

## 10. STP — Spanning Tree Protocol

**STP** prevents **loops** in a switch network. If there are many connections between switches, packets could circle forever. STP blocks some links to keep a loop-free topology.

An STP message contains:

- Root switch information and the root MAC address
- Root path cost
- Port role and port state
- Timers: Message Age, Max Age, Hello Time, and Forward Delay

## My practice answers

- Finance on VLAN 30 and HR on VLAN 40 are separate broadcast domains, so HR's broadcast will never reach Finance. ✅
- Carrying VLAN 10, 30, and 40 on one cable needs a **trunk port**. ✅
- The modern VLAN tagging standard is **IEEE 802.1Q**; ISL is old and deprecated. ✅
- In VLAN hopping, the attacker pretends to be a **switch** and abuses DTP. ✅
- Double-tagging only works when the attacker is in the trunk's **native VLAN**. ✅
- 802.1Q allows only **4094 VLANs**, which is why large data centers need VXLAN. I did not say this number myself at first; I learned it during practice.
- **CDP** shares a neighboring Cisco device's name, model, and software version. ✅
- **STP** prevents loops in a switch network. ✅

## One line to remember

**VLAN = separate small networks inside one switch; access = 1 VLAN, trunk = many VLANs, 802.1Q = the tag, CDP = the neighboring Cisco device's identity, STP = loop prevention.**
