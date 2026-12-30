# Day 20 — Nmap Enumeration

### Objectives:
- Run a basic TCP port scan with nmap and interpret the results
- Use -p- to scan all 65535 TCP ports
- Detect service names and version strings with -sV
- Grab a raw service banner using netcat (nc)
- Run a UDP scan with nmap -sU and understand why it behaves differently
- Perform a port knock sequence to open a gated TCP port

### Commands

### Observations
- Port scanning is the art of finding out which doors on a target machine are open and what's listening behind them.
---
### What I learned

- **Nmap:**
  - Sends packets to each port and watches for responses that indicate whether a port is open, closed, or filtered.

  1. **Default TCP Scan:**
 
     - By default, Nmap scans the 1000 most commonly used TCP ports. [**nmap IP_Addr**]

  2. To cover every possible TCP port, add **-p-** [**nmap -p- (IP_Addr)**] (takes longer but covers all the ports)

  - **curl (http://....)** or " View Page Source " on a web page to read any potentially existing comments.

  3. **Banner Grabbing:**
 
     - Version detection with -sV works by sending standardised probes. Banner grabbing is the raw alternative - you connect directly to a port and read whatever the service sends back the moment you connect.

     - Netcat -> **nc (IP_Addr) (Port)**


  4. **UDP Scanning:**
      - UDP is connectionless, so there is no handshake.
      - When Nmap sends a UDP probe and gets no reply, it can't tell whether the port is open and silent or simply not there. So, UDP scanning is slower, and the results are less definitive than TCP.
      - Elevated privileges are needed to scan raw UDP probes.
      - **sudo nmap -sUVC -p (Port) (IP_Addr)**
        - U: puts nmap into UDP mode.
        - V: starts service versioning.
        - C: runs default scripts to aid in fingerprinting the service.


  5. **Port Knocking to Open Port:**
      - Port knocking is a firewall technique where a specific sequence of connection attempts to closed ports triggers a firewall rule that temporarily opens a new port.
      - The firewall daemon watches silently for the pattern. When it sees the right ports hit in the right order, it opens the gated port for your IP address only.
      - **nmap -Pn -n -p (1st part of the Sequence) (IP_Addr) && nmap -Pn -n -p (2nd part of the sequence) (IP_Addr) && nmap -Pn -n -p (3rd part of the sequence) (IP_Addr)**
      - The && operator runs each command strictly in order. That matters, because the knock daemon expects the ports to arrive in the right sequence. If they arrive out of order, the knock fails and the port stays shut.
      - **-Pn** skips host discovery and **-n** skips DNS resolution, so each scan completes almost instantly rather than pausing on a slow lookup. The knock daemon expects the full sequence within a tight window. If your scans are slow, the sequence can time out before the last knock lands and the whole thing fails.

 


-----
### Things to revisit
- UDP Scanning
- Port Knocking
