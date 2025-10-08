<div align="center">
  <h1>🧠 Understanding Data Encapsulation</h1>
  <p><em>Based on CompTIA Network+, Chapter 6, Page 220</em></p>
</div>

---

### 🧩 Overview
Each layer in the OSI or TCP/IP model has its own role in the creation and encapsulation of a data stream.  
As data travels through the layers, each layer adds its own header (and sometimes trailer) that contains control information required for the next step in transmission.

---

### ⚙️ Concept of PDU
A **PDU (Protocol Data Unit)** acts like an *elevator*, carrying the data up and down through the layers:

- From top to bottom in the sender  
- From bottom to top in the receiver  

<div style="background:#e6f7ff; border-left:4px solid #00bfff; padding:10px; margin:10px 0;">
💡 <strong>Technical Note:</strong><br>
Each layer uses a different term for its PDU:
</div>

| Layer       | PDU Name             |
|------------|--------------------|
| Application | Data                |
| Transport   | Segment (TCP) / Datagram (UDP) |
| Internet    | Packet              |
| Data Link   | Frame               |
| Physical    | Bits                |

---

### 🌐 Example: Requesting `google.com`

<div style="background:#f0f8ff; border-left:4px solid #00bfff; padding:10px; margin:10px 0;">
<strong>Step 1 — Initial Request (DNS Resolution)</strong><br>
At the beginning, we only know the domain name — not its IP address.  
We need to contact a DNS server to resolve it.
</div>

> “Do you know the IP address for google.com?”  

💡 **Technical Note:** Even DNS queries are encapsulated through the Transport Layer (typically using UDP, port 53).

<div style="background:#f0f8ff; border-left:4px solid #00bfff; padding:10px; margin:10px 0;">
<strong>Step 2 — Transport Layer</strong><br>
Three-way handshake ensures the receiver is ready. Data is divided into segments.
</div>

- Sequence number (ensures proper reassembly)  
- Acknowledgment number  
- Window size  
- Error control and buffering  

💡 UDP skips the handshake and simply sends datagrams.

<div style="background:#f0f8ff; border-left:4px solid #00bfff; padding:10px; margin:10px 0;">
<strong>Step 3 — Internet Layer</strong><br>
Adds source & destination IP addresses.  
MAC addresses are only used for local delivery.
</div>

<div style="background:#f0f8ff; border-left:4px solid #00bfff; padding:10px; margin:10px 0;">
<strong>Step 4 — Data Link & Physical Layers</strong><br>
Frames are created, MAC addresses added, data converted to bits, transmitted through cable, light, or radio.
</div>

---

<div style="background:#e6f7ff; border-left:4px solid #00bfff; padding:15px; margin:10px 0;">
✅ <strong>Summary</strong><br>
Data encapsulation ensures each layer adds necessary information for proper delivery, while PDUs carry the data between layers. Logical addressing, segmenting, and local delivery mechanisms work together to move data reliably from sender to receiver.
</div>
