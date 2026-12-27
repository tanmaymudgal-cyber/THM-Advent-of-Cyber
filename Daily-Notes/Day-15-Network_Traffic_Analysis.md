# Day 15 — Network Traffic Analysis

### Objectives:
- Explain what a packet is and what a packet capture actually contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to only the traffic that matters
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them for us
- Spot an attacker's signature repeated across many packets

### Commands
None

### Observations

---
### What I learned
#### <ins>Packets</ins>
- Every time a computer sends data to another, the data gets broken up and wrapped into small chunks called packets.
- Packets, like envelopes, have from and to addresses, and a small amount of content inside.
- A single web page is split into smaller packets, each one sent separately, and reassembled at the other end.
- An attacker cannot send a command without it showing up as one or more packets.

- **Packet Captures:**
  - A packet capture, often called a **PCAP**, is a file that stores every packet that crossed a network during a given window of time, in the exact order it arrived.
  - Closest thing to CCTV footage for a network.
  - Nothing summarised or interpreted, it is a raw recording
  

#### <ins>IP Adresses</ins>
- Every device on the network has an IP address, like a postal address.
- When a packet travels across the network, it carries the source and destination IPs.

#### <ins>Protocols</ins>
- Computers agree on a shared language (protocol) first before sending the data.
1. **HTTP:** Used for loading web-based control panels.
2. **DNS:** Used for turning domain names into IP addresses. (Network's phonebook)
3. **TCP:**  Used as the underlying connection that carries HTTP from one end to the other.

- Every packet captured tags the protocol it is using, and *Wireshark* shows that tag directly.


#### <ins>**Wireshark**</ins>
- Wireshark is a free tool that opens a packet capture and lays out every packet in a legible format.
- Wireshark opens every pcap file in 3 sections:
  1. **Packet list (top)**: one packet per row
  2. **Packet details (bottom-left)**: All details about the above selected packet
  3. **Packet Bytes (Bottom-right)**: the raw data behind that packet

<ins>Packet List:</ins>
1. <ls>No. -> the packet's position in the capture</ls>
2. Time: The time at which it was captured, relative to the start.
3. Source: The IP address that sent the packet
4. Destination: The IP address the packet was sent to
5. Protocol: The language the packet is speaking. Eg: HTTP or DNS
6. Info: A short, human-readable summary of what the packet is doing.

- The search bar at the top can be used to filter for a specific type of packets, like http.
- A single packet does not contain the whole conversation. To read the whole conversation reassembled in plain text, right-click the packet row and choose **Follow -> HTTP Stream** (For HTTP packets). A new window appears to show the entire conversation as plain text, exactly as it was sent.

<ins>Headers:</ins>
- Every request carries a **User-Agent** header, which identifies the program that sent it.
- Eg: User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36

- Attackers not always bother to imitate a real browser and leave it unchanged. This can be crucial evidence to look for.
- Some logins send their password inside a request header called *Authorization*. <ins>Filter to use: /login</ins>

- Click a login request that succeeded. Open it in the details pane, find the line called Hypertext Transfer Protocol, and click the arrow to expand. Find the line called *Authorization* and open it.
- A line appears below it called *Credentials*. The data sent in that header is in base64 format. Use text conversion tools to convert it to human-readable text.

-----
### Things to revisit
- Follow HTTP-stream
- Investigating network source logs using Wireshark
