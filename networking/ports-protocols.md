# 🔌 Ports & Protocols

A **network protocol** is a set of rules that defines how devices communicate.

A **port** is a logical endpoint used to identify a network service on a device.

## 📊 Common Ports

| Port | Protocol | Transport | Common Use |
|---:|---|---|---|
| 20/21 | FTP | TCP | File Transfer |
| 22 | SSH | TCP | Secure Remote Access |
| 23 | Telnet | TCP | Remote Access |
| 25 | SMTP | TCP | Email Transfer |
| 53 | DNS | TCP/UDP | Domain Name Resolution |
| 80 | HTTP | TCP | Web Traffic |
| 110 | POP3 | TCP | Email Retrieval |
| 143 | IMAP | TCP | Email Retrieval |
| 443 | HTTPS | TCP | Secure Web Traffic |
| 3389 | RDP | TCP | Remote Desktop |

> Port assignments can vary depending on how a service is configured.

## 🔐 TCP vs UDP

### TCP

TCP is connection-oriented and provides reliable, ordered communication.

Examples:

- SSH
- HTTP
- HTTPS
- FTP

### UDP

UDP is connectionless and has lower communication overhead.

Examples:

- DNS
- DHCP
- Some streaming and real-time applications

## 🌐 Important Protocols

### HTTP

**HTTP (Hypertext Transfer Protocol)** is used for communication between web clients and servers.

Default port:

```text
TCP/80

