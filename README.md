# TCP-3-Way-Handshake-Analysis-using-Wireshark
#### Objective
Capture and analyze the complete TCP 3-way handshake between a client machine and a destination web server, observing the TCP flags, sequence numbers, and acknowledgement numbers involved in establishing a reliable connection.

#### Tool
- Wireshark

#### Target
- http://example.com (Port 80)

#### Steps
1. Started packet capture on the active network interface using Wireshark.
2. Applied the display filter:
   ```text
   tcp.flags.syn == 1 or tcp.flags.ack == 1
   ```
3. Opened a web browser and navigated to **http://example.com**.
4. Identified the three packets responsible for the TCP handshake.
5. Expanded the TCP header to examine flags, sequence numbers, and acknowledgement numbers.
6. Followed the TCP stream to observe the HTTP request exchanged after the connection was established.

#### Observations
- Successfully captured the complete TCP 3-way handshake.
- The client initiated the connection with a **SYN** packet.
- The server responded with a **SYN, ACK** packet.
- The client completed the handshake by sending an **ACK** packet.
- Sequence and acknowledgement numbers progressed as expected, confirming reliable connection establishment.
- Immediately after the handshake, the client transmitted an HTTP GET request to the web server.

#### Artifacts
- **handshake_analysis.md** - Detailed packet-by-packet analysis of the TCP handshake, including flags, sequence numbers, acknowledgement numbers, and communication flow.
- **tcp_flags_reference.txt** - Quick reference guide describing all TCP control flags (SYN, ACK, FIN, RST, PSH, URG, ECE, and CWR) and their purposes.
