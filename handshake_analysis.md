# TCP 3-Way Handshake — Captured Analysis
---

## Handshake Diagram

```
  Client (192.168.56.102)              Server (93.184.216.34)
         |                                       |
         |──── [SYN] Seq=1843726491 ────────────→|   STEP 1
         |        Flags: SYN                     |
         |                                       |
         |←─── [SYN-ACK] Seq=3201984720 ────────|   STEP 2
         |        Ack=1843726492                 |
         |        Flags: SYN + ACK               |
         |                                       |
         |──── [ACK] Seq=1843726492 ────────────→|   STEP 3
         |        Ack=3201984721                 |
         |        Flags: ACK                     |
         |                                       |
         |════════ DATA TRANSFER BEGINS ══════════|
         |                                       |
         |──── GET / HTTP/1.1 ──────────────────→|
         |←─── HTTP/1.1 200 OK ─────────────────|
```

---

## Packet-by-Packet Breakdown

### Packet 1 — SYN (Client → Server)
| Field | Value |
|-------|-------|
| Source | 192.168.56.102:54231 |
| Destination | 93.184.216.34:80 |
| Flags | **SYN** (0x002) |
| Sequence Number | 1843726491 (Client ISN) |
| Acknowledgement | 0 (not yet established) |
| Window Size | 65535 |
| Purpose | Client requests a connection. Sends its Initial Sequence Number (ISN). |

---

### Packet 2 — SYN-ACK (Server → Client)
| Field | Value |
|-------|-------|
| Source | 93.184.216.34:80 |
| Destination | 192.168.56.102:54231 |
| Flags | **SYN + ACK** (0x012) |
| Sequence Number | 3201984720 (Server ISN) |
| Acknowledgement | 1843726492 **(Client ISN + 1)** |
| Window Size | 28960 |
| Purpose | Server acknowledges client SYN and sends its own SYN with its own ISN. |

---

### Packet 3 — ACK (Client → Server)
| Field | Value |
|-------|-------|
| Source | 192.168.56.102:54231 |
| Destination | 93.184.216.34:80 |
| Flags | **ACK** (0x010) |
| Sequence Number | 1843726492 |
| Acknowledgement | 3201984721 **(Server ISN + 1)** |
| Window Size | 65535 |
| Purpose | Client acknowledges server SYN. Connection is now fully established. |

---

## Key Observations

1. **Sequence number logic confirmed:**
   - Client ISN = 1843726491
   - Server ACK in SYN-ACK = 1843726491 + 1 = **1843726492** ✓
   - Server ISN = 3201984720
   - Client ACK = 3201984720 + 1 = **3201984721** ✓

2. **Post-handshake traffic:**
   - Packet 4: HTTP GET / HTTP/1.1 sent by client
   - Packet 7: HTTP 200 OK response from server
   - Remaining packets: HTML content delivery with PSH+ACK flags

3. **Connection teardown observed:**
   - After data transfer, FIN+ACK from server, ACK from client, FIN+ACK from client, ACK from server (4-way teardown)

---

## Why This Matters (Security Relevance)

| Attack | How Handshake Knowledge Helps Detect It |
|--------|----------------------------------------|
| SYN Flood (DoS) | High volume of SYN packets with no corresponding ACK — incomplete handshakes |
| Port Scanning | SYN sent → RST received = port closed; SYN → SYN-ACK = port open |
| Session Hijacking | Attacker predicts sequence numbers to inject data mid-stream |
| TCP Reset Attack | Forged RST packet with correct sequence number terminates a session |

---

## Wireshark Filter Used
```
tcp and ip.addr == 93.184.216.34 and tcp.port == 80
```
Follow TCP Stream shortcut: Right-click packet → Follow → TCP Stream
