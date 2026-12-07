# Network Protocols

## 1. Introduction to Network Protocols

A network protocol is a set of rules and standards that allows computers, servers, routers and other network devices to communicate with each other.

Protocols define how data is:
- Transmitted
- Received
- Formatted
- Addressed
- Routed
- Checked for errors
- Secured during communication

Without network protocols, devices from different manufacturers would not be able to communicate properly.

### Example

When you open a website:
1. Your browser uses HTTP or HTTPS to request a webpage.
2. DNS helps find the website's IP address.
3. TCP or QUIC helps transport the data.
4. IP helps deliver packets across networks.
5. Ethernet or Wi-Fi carries the data over the local network.

---

## 2. How Network Protocols Work

Network protocols define the communication process between two devices.

### Diagram

```text
          COMPUTER A
               |
               |
       +---------------+
       | Application   |
       |   Protocol    |
       +---------------+
               |
               v
       +---------------+
       | Transport     |
       |   Protocol    |
       +---------------+
               |
               v
       +---------------+
       | Internet      |
       |   Protocol    |
       +---------------+
               |
               v
       +---------------+
       | Network       |
       | Access Layer  |
       +---------------+
               |
               v
          NETWORK
               |
               v
       +---------------+
       | Network       |
       | Access Layer  |
       +---------------+
               |
               v
       +---------------+
       | Internet      |
       |   Protocol    |
       +---------------+
               |
               v
       +---------------+
       | Transport     |
       |   Protocol    |
       +---------------+
               |
               v
       +---------------+
       | Application   |
       |   Protocol    |
       +---------------+
               |
               v
          COMPUTER B
```

---

## 3. Main Types of Network Protocols

Network protocols can be divided into several categories.

### A. Communication Protocols

These protocols help devices exchange information.

Examples:
- TCP
- UDP
- HTTP
- HTTPS

### B. Security Protocols

These protocols help protect information during communication.

Examples:
- TLS
- SSH
- IPsec

### C. Routing Protocols

These protocols help routers determine paths through networks.

Examples:
- OSPF
- BGP
- RIP

### D. Network Management Protocols

These protocols help administrators monitor and manage network devices.

Examples:
- SNMP
- Syslog
- NTP

### E. Address Resolution Protocols

These protocols help devices identify network addresses.

Examples:
- ARP
- NDP

---

## 4. Important Network Protocols

### 1. HTTP (Hypertext Transfer Protocol)

HTTP is an application-layer protocol used for communication between web browsers and web servers.

**Functions:**
- Transfers webpages.
- Sends HTTP requests.
- Receives HTTP responses.
- Supports communication between clients and servers.

**Default port:** 80

### 2. HTTPS (Hypertext Transfer Protocol Secure)

HTTPS is the secure version of HTTP.

It uses TLS to protect communication between browsers and web servers.

**Functions:**
- Protects data confidentiality.
- Provides server authentication.
- Protects data integrity.

**Default port:** 443

### 3. FTP (File Transfer Protocol)

FTP is a protocol used to transfer files between computers over a network.

**Functions:**
- Uploads files.
- Downloads files.
- Manages remote files.

**Common control port:** 21

Note: Traditional FTP does not encrypt its communication. Secure alternatives include SFTP and FTPS.

### 4. SFTP (SSH File Transfer Protocol)

SFTP is a secure file-transfer protocol that operates over SSH.

**Functions:**
- Secure file transfers.
- File management.
- Encrypted communication.

**Common port:** 22

### 5. SMTP (Simple Mail Transfer Protocol)

SMTP is used to send and relay email messages.

**Functions:**
- Sends outgoing emails.
- Transfers messages between mail servers.
- Supports email delivery.

**Common ports:** 25, 587 and 465.

### 6. POP3 (Post Office Protocol Version 3)

POP3 is an email retrieval protocol used to download messages from a mail server.

**Common ports:**
- 110 – Standard POP3
- 995 – POP3 over TLS

### 7. IMAP (Internet Message Access Protocol)

IMAP is used to access and manage emails stored on a mail server.

**Common ports:**
- 143 – Standard IMAP
- 993 – IMAP over TLS

### 8. DNS (Domain Name System)

DNS translates domain names into IP addresses.

Example:

```text
www.google.com
       |
       v
      DNS
       |
       v
142.250.x.x
```

**Functions:**
- Resolves domain names.
- Helps locate servers.
- Supports internet communication.

**Port:** 53 (UDP and TCP)

### 9. DHCP (Dynamic Host Configuration Protocol)

DHCP automatically assigns network configuration to devices.

It can provide:
- IP address
- Subnet mask
- Default gateway
- DNS server address

**Ports:**
- Server: UDP 67
- Client: UDP 68

### 10. TCP (Transmission Control Protocol)

TCP is a connection-oriented transport-layer protocol.

**Functions:**
- Reliable data delivery.
- Error detection.
- Retransmission of lost data.
- Data ordering.
- Flow control.

### 11. UDP (User Datagram Protocol)

UDP is a connectionless transport-layer protocol.

**Functions:**
- Fast data transmission.
- Low communication overhead.
- No built-in retransmission.
- No guarantee of delivery or ordering.

Common applications include:
- Online gaming
- Live streaming
- Voice and video communication
- DNS queries

### 12. SSH (Secure Shell)

SSH is a protocol used for secure remote access to computers and servers.

**Functions:**
- Remote login.
- Secure command execution.
- Encrypted communication.
- Secure file transfer through SFTP.

**Default port:** 22

### 13. Telnet

Telnet is a protocol used for remote command-line communication.

**Default port:** 23

It does not encrypt communication and is generally avoided for modern remote administration.

### 14. SNMP (Simple Network Management Protocol)

SNMP is used to monitor and manage network devices.

**Functions:**
- Monitors routers.
- Monitors switches.
- Collects network information.
- Helps administrators manage devices.

**Common ports:**
- UDP 161 – Queries
- UDP 162 – Notifications

### 15. NTP (Network Time Protocol)

NTP synchronizes the clocks of computers and network devices.

**Default port:** UDP 123

### 16. ICMP (Internet Control Message Protocol)

ICMP is used for network error reporting and diagnostic information.

Common uses:
- Ping
- Network troubleshooting
- Destination unreachable messages
- Time exceeded messages

ICMP does not use TCP or UDP ports.

### 17. ARP (Address Resolution Protocol)

ARP is used in IPv4 local networks to discover the MAC address associated with an IPv4 address.

Example:

```text
IP Address
    |
    v
   ARP
    |
    v
MAC Address
```

### 18. IP (Internet Protocol)

IP is responsible for addressing and routing packets between networks.

Two major versions are:

- IPv4
- IPv6

---

## 5. Network Protocols and OSI Model

The OSI model contains seven layers.

Different protocols operate at different layers.

| OSI Layer | Layer Name | Examples |
|---|---|---|
| 7 | Application | HTTP, HTTPS, DNS, SMTP, FTP |
| 6 | Presentation | Data formatting, encryption |
| 5 | Session | Session management protocols |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, ICMP, OSPF |
| 2 | Data Link | Ethernet, Wi-Fi, ARP |
| 1 | Physical | Physical transmission standards |

Note: Some protocols and technologies span multiple layers, and ARP is commonly described as operating between the data-link and network layers.

---

## 6. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery | No delivery guarantee |
| Speed | More overhead | Lower overhead |
| Ordering | Maintains data order | No ordering guarantee |
| Error Handling | Error detection and retransmission | Error detection, no built-in retransmission |
| Use | Web, email, file transfer | Streaming, gaming, DNS |

---

## 7. Common Network Protocol Ports

| Protocol | Port Number | Transport |
|---|---:|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| FTP | 21 | TCP |
| SSH | 22 | TCP |
| Telnet | 23 | TCP |
| SMTP | 25 | TCP |
| DNS | 53 | UDP/TCP |
| DHCP Server | 67 | UDP |
| DHCP Client | 68 | UDP |
| POP3 | 110 | TCP |
| NTP | 123 | UDP |
| IMAP | 143 | TCP |
| SNMP | 161 | UDP |
| SNMP Trap | 162 | UDP |
| HTTPS alternative HTTP/3 | 443 | UDP (QUIC) |

---

## 8. Real-Life Example of Network Protocols

Imagine you open a website using your browser.

The following protocols help make this possible:

```text
          USER
            |
            v
       WEB BROWSER
            |
            v
           DNS
     Finds IP Address
            |
            v
          HTTPS
     Secure Web Request
            |
            v
           TCP
      Data Transport
            |
            v
            IP
      Packet Routing
            |
            v
       ETHERNET/WI-FI
      Network Delivery
            |
            v
        WEB SERVER
            |
            v
       WEBPAGE DISPLAY
```

For HTTP/3, QUIC operates over UDP instead of TCP.

---

## 9. Advantages of Network Protocols

1. Standardized communication.
2. Reliable data transmission where supported.
3. Improved network security.
4. Efficient data transfer.
5. Device compatibility.
6. Network troubleshooting.
7. Better network management.
8. Organized communication between devices.

---

## 10. Why Network Protocols Are Important

Network protocols are essential because they:

- Allow different devices to communicate.
- Make internet communication possible.
- Help transfer files and emails.
- Support secure online transactions.
- Enable remote server management.
- Help routers forward network traffic.
- Support network monitoring and troubleshooting.

---

## 11. Conclusion

Network protocols are the foundation of computer networking. They define the rules that allow devices to communicate and exchange information.

Protocols such as TCP, UDP, HTTP, HTTPS, DNS, DHCP, FTP and SSH perform different functions in a network.

Understanding network protocols is essential for learning computer networking, system administration, cybersecurity and ethical hacking.

---

## 12. Quick Revision

| Protocol | Full Form | Main Purpose |
|---|---|---|
| HTTP | Hypertext Transfer Protocol | Web communication |
| HTTPS | Hypertext Transfer Protocol Secure | Secure web communication |
| FTP | File Transfer Protocol | File transfer |
| SFTP | SSH File Transfer Protocol | Secure file transfer |
| SMTP | Simple Mail Transfer Protocol | Sending emails |
| POP3 | Post Office Protocol 3 | Retrieving emails |
| IMAP | Internet Message Access Protocol | Managing emails |
| DNS | Domain Name System | Domain name resolution |
| DHCP | Dynamic Host Configuration Protocol | Automatic IP configuration |
| TCP | Transmission Control Protocol | Reliable data transmission |
| UDP | User Datagram Protocol | Connectionless data transmission |
| SSH | Secure Shell | Secure remote access |
| Telnet | Teletype Network | Remote terminal access |
| SNMP | Simple Network Management Protocol | Network monitoring |
| NTP | Network Time Protocol | Time synchronization |
| ICMP | Internet Control Message Protocol | Error reporting and diagnostics |
| ARP | Address Resolution Protocol | IPv4-to-MAC resolution |
| IP | Internet Protocol | Addressing and routing |
| OSPF | Open Shortest Path First | Routing |
| BGP | Border Gateway Protocol | Routing between autonomous systems |

---

**End of Notes**