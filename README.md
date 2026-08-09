# DeepPacket Inspector

### Deep Packet Inspection & Network Traffic Analyzer

**DeepPacket Inspector** is a C++17-based Deep Packet Inspection (DPI) engine that analyzes PCAP network captures, parses packet headers, tracks network flows, identifies applications using HTTP/TLS metadata, and applies configurable traffic-blocking rules.

The project demonstrates practical concepts in **computer networking, packet parsing, traffic classification, TLS/SNI inspection, flow tracking, and network traffic filtering**.

---

## 🚀 Key Features

* 📦 Read and process PCAP files without external packet-processing libraries
* 🔍 Parse Ethernet, IPv4, TCP, and UDP packet headers
* 🔗 Track connections using a five-tuple:

  * Source IP
  * Destination IP
  * Source port
  * Destination port
  * Protocol
* 🔐 Extract TLS Server Name Indication (SNI) from Client Hello packets
* 🌐 Detect applications/domains such as:

  * YouTube
  * Facebook
  * Instagram
  * Twitter/X
  * TikTok
  * Telegram
  * Discord
  * GitHub
  * Amazon
  * Google
  * Spotify
  * Zoom
  * Apple
  * Cloudflare
* 🚫 Block traffic based on:

  * Application
  * Source IP
  * Domain/SNI substring
* 📊 Generate an application breakdown and processing report
* 🦈 Verify processed PCAP files using Wireshark

---

## 🏗️ Architecture

```text
             Input PCAP
                 │
                 ▼
        ┌─────────────────┐
        │   PCAP Reader   │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Packet Parser   │
        │ Ethernet/IP/    │
        │ TCP/UDP         │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Flow Tracking   │
        │   Five-Tuple    │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ SNI / Host      │
        │ Extraction      │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Application     │
        │ Classification  │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Blocking Rules  │
        │ App/IP/Domain   │
        └────────┬────────┘
                 │
          ┌──────┴──────┐
          ▼             ▼
      Forwarded       Dropped
       Packet          Packet
          │
          ▼
     Output PCAP
          │
          ▼
       Wireshark
```

---

## 🔐 How DPI Identifies HTTPS Traffic

HTTPS encrypts application data, but the implementation uses information available during the TLS handshake.

For supported TLS traffic, the engine examines the **Client Hello** and extracts the **Server Name Indication (SNI)**.

Example:

```text
TLS Client Hello
      │
      └── Extensions
            │
            └── SNI
                 │
                 └── www.youtube.com
                         │
                         ▼
                    YouTube
```

The extracted hostname is then mapped to an `AppType`.

For example:

```cpp
if (sni.find("youtube") != std::string::npos)
    return AppType::YOUTUBE;
```

This allows the engine to classify supported applications without decrypting the HTTPS payload.

> **Note:** This implementation relies on SNI/host information that is available in the captured traffic. It is not a general-purpose HTTPS decryption system.

---

## 🔗 Flow Tracking

Each network flow is identified using a five-tuple:

| Field            | Description              |
| ---------------- | ------------------------ |
| Source IP        | Sending host             |
| Destination IP   | Receiving host           |
| Source Port      | Source application port  |
| Destination Port | Destination service port |
| Protocol         | TCP or UDP               |

Example:

```text
192.168.1.100 : 54321
        │
        │ TCP
        ▼
142.250.185.110 : 443
```

The flow state stores information such as:

* Application type
* SNI
* Packet count
* Byte count
* Blocking state

---

## 🚫 Traffic Blocking

Blocking rules can be supplied from the command line.

### Block an application

```powershell
.\dpi_simple.exe test_dpi.pcap blocked.pcap --block-app YouTube
```

### Block a source IP

```powershell
.\dpi_simple.exe test_dpi.pcap blocked.pcap --block-ip 192.168.1.100
```

### Block a domain

```powershell
.\dpi_simple.exe test_dpi.pcap blocked.pcap --block-domain youtube
```

Multiple rules can be combined:

```powershell
.\dpi_simple.exe test_dpi.pcap blocked.pcap `
    --block-app YouTube `
    --block-ip 192.168.1.100 `
    --block-domain facebook
```

When a packet matches an active rule, the DPI engine does not write that packet to the output PCAP.

---

## 🧪 Tested Result

The project was tested using `test_dpi.pcap`.

### Normal processing

```powershell
.\dpi_simple.exe test_dpi.pcap output.pcap
```

Observed result:

```text
Total Packets: 77
Forwarded:     77
Dropped:        0
Active Flows:  43
```

The engine classified traffic including HTTPS, DNS, HTTP, YouTube, TikTok, Telegram, Amazon, Instagram, Discord, Facebook, GitHub, YouTube, Zoom, Google, Spotify, Cloudflare, and Apple.

### YouTube blocking test

Command:

```powershell
.\dpi_simple.exe test_dpi.pcap blocked.pcap --block-app YouTube
```

The engine detected and blocked:

```text
[Rules] Blocked app: YouTube

[BLOCKED] 192.168.1.100 -> 142.250.185.110
          (YouTube: www.youtube.com)
```

Processing result:

```text
Total Packets: 77
Forwarded:     76
Dropped:        1
Active Flows:  43
```

This demonstrates that the application classification and packet filtering path are working on the supplied test capture.

---

## 🦈 Wireshark Verification

The generated PCAP files can be opened in Wireshark for independent inspection.

### Normal output

```text
output.pcap
```

### Blocked output

```text
blocked.pcap
```

Open the files in Wireshark and compare the packet lists.

For the blocking test, the DPI engine reported:

```text
1 packet dropped
76 packets forwarded
```

The blocked packet was associated with:

```text
Source:      192.168.1.100
Destination: 142.250.185.110
Application: YouTube
SNI:         www.youtube.com
```

Wireshark can then be used to inspect the corresponding TCP/TLS traffic and verify the generated PCAP.

---

## 🛠️ Technologies

* **C++17**
* **Raw PCAP parsing**
* **TCP/IP networking**
* **Ethernet / IPv4 parsing**
* **TCP / UDP**
* **TLS Client Hello / SNI**
* **Hash-based flow tracking**
* **Wireshark**
* **PowerShell**
* **MinGW / g++**

No external packet-processing library is required by the simple implementation.

---

## 📁 Project Structure

```text
DeepPacket-Inspector/
│
├── include/
│   ├── packet_parser.h
│   ├── pcap_reader.h
│   ├── sni_extractor.h
│   └── types.h
│
├── src/
│   ├── main_working.cpp
│   ├── packet_parser.cpp
│   ├── pcap_reader.cpp
│   ├── sni_extractor.cpp
│   └── types.cpp
│
├── test_dpi.pcap
├── README.md
└── .gitignore
```

Generated files such as `.exe` and `.pcap` output files are excluded from version control.

---

## 💻 Build on Windows

The demonstrated build environment uses **PowerShell + MinGW g++**.

First verify that `g++` is available:

```powershell
g++ --version
```

From the project root:

```powershell
g++ -std=c++17 -O2 -I include -o dpi_simple.exe `
    src/main_working.cpp `
    src/pcap_reader.cpp `
    src/packet_parser.cpp `
    src/sni_extractor.cpp `
    src/types.cpp
```

If compilation succeeds, the executable will be:

```text
dpi_simple.exe
```

---

## ▶️ Run the Analyzer

### Display usage

```powershell
.\dpi_simple.exe
```

### Analyze a PCAP

```powershell
.\dpi_simple.exe test_dpi.pcap output.pcap
```

### Analyze and block YouTube

```powershell
.\dpi_simple.exe test_dpi.pcap blocked.pcap --block-app YouTube
```

### Check generated files

```powershell
dir output.pcap
dir blocked.pcap
```

Then open the resulting PCAP in Wireshark.

---

## 📊 Processing Report

The engine reports:

```text
Total Packets
Forwarded
Dropped
Active Flows
Application Breakdown
Detected Applications/Domains
```

Example:

```text
Total Packets: 77
Forwarded:     76
Dropped:        1
Active Flows:   43
```

The application breakdown provides a quick view of how packets were classified.

---

## 🎯 What This Project Demonstrates

This project demonstrates practical understanding of:

* Network packet structure
* Ethernet and IPv4 parsing
* TCP/UDP protocol handling
* PCAP file processing
* Five-tuple flow identification
* Stateful flow tracking
* TLS Client Hello inspection
* SNI-based application classification
* Rule-based traffic filtering
* Packet forwarding and dropping
* Wireshark-based packet verification
* C++17 systems/network programming

---

## 🔮 Future Improvements

Potential extensions include:

1. **Expanded application signatures**

   * Add more domain/application patterns.

2. **QUIC / HTTP/3 support**

   * Extend classification beyond the current TCP/TLS-oriented inspection.

3. **Live packet capture**

   * Process traffic directly from a network interface instead of only PCAP files.

4. **Persistent rule configuration**

   * Load blocking rules from a configuration file.

5. **Traffic statistics dashboard**

   * Display live flow and application statistics.

6. **Improved protocol coverage**

   * Add support for additional protocols and packet formats.

---

## ⚠️ Limitations

This is an educational and experimental DPI implementation.

* Classification depends on the protocols and signatures implemented by the project.
* HTTPS payload contents are not decrypted.
* Application detection is based on available metadata such as SNI/Host information and implemented signatures.
* Modern privacy mechanisms may reduce or hide hostname information.
* The current demonstrated workflow processes **offline PCAP files** rather than acting as a live network firewall.

---

## 📌 Project Status

**Working prototype**

The simple DPI engine has been successfully compiled and tested on Windows using MinGW g++.

Demonstrated capabilities:

```text
✓ PCAP input
✓ Packet parsing
✓ Flow tracking
✓ Application classification
✓ TLS/SNI inspection
✓ Application blocking
✓ Packet filtering
✓ Output PCAP generation
✓ Wireshark verification
```

---

## 👩‍💻 Author

**Shreya Lakhera**

Built as a networking and cybersecurity project to explore **Deep Packet Inspection, protocol parsing, traffic classification, and rule-based packet filtering**.
