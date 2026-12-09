DNS Protocol (Domain Name System)
1. Introduction
DNS (Domain Name System) is an application-layer protocol used to translate human-readable domain names into IP addresses.

Computers communicate with each other using IP addresses, but humans find it easier to remember website names such as www.google.com rather than numerical IP addresses.

DNS converts domain names into their corresponding IP addresses so that computers can locate websites on the internet.

Example:
- Domain Name: www.google.com
- IP Address: 142.250.183.14 (example; addresses can change)
2. Definition
DNS (Domain Name System) is a naming system that translates domain names into IP addresses and IP addresses into domain names.

It acts like a phonebook of the internet.
3. How DNS Works
When a user enters a website name in a browser, DNS performs the following steps:
1. The user enters a domain name, such as www.google.com.
2. The browser checks its DNS cache.
3. If the address is not available, a DNS query is sent to a DNS resolver.
4. The resolver searches for the IP address.
5. The DNS server returns the corresponding IP address.
6. The browser connects to the web server using that IP address.
7. The website is displayed to the user.
4. DNS Working Diagram
       User
        |
        |
  www.google.com
        |
        v
   Web Browser
        |
        v
   DNS Resolver
        |
        v
  Root DNS Server
        |
        v
  TLD DNS Server
        |
        v
 Authoritative DNS
        |
        v
   IP Address
        |
        v
  Web Server
        |
        v
  Website Displayed

5. Components of DNS
DNS consists of several important components:
1. DNS Resolver
- Receives DNS queries from users.
- Finds the IP address of a domain name.
- Communicates with other DNS servers.
2. Root DNS Server
- The highest level of the DNS hierarchy.
- Directs queries to the appropriate Top-Level Domain (TLD) servers.
3. TLD DNS Server
- Handles domain extensions such as .com, .org, .net, and .in.
- Directs queries to authoritative DNS servers.
4. Authoritative DNS Server
- Stores the official DNS records for a domain.
- Provides the correct IP address or other requested DNS information.
6. Types of DNS Records
DNS records contain information about domain names.
DNS Record	Description
A Record	Maps a domain name to an IPv4 address.
AAAA Record	Maps a domain name to an IPv6 address.
CNAME Record	Creates an alias for another domain name.
MX Record	Specifies mail servers for a domain.
NS Record	Identifies authoritative DNS servers.
TXT Record	Stores text information associated with a domain.
PTR Record	Maps an IP address to a domain name.
SOA Record	Contains administrative information about a DNS zone.


7. DNS Port Numbers
DNS mainly uses two transport protocols:
- UDP Port 53: Used for most regular DNS queries because it is faster and has lower overhead.
- TCP Port 53: Used for operations such as zone transfers and DNS responses that require TCP.
DNS can also operate over HTTPS and TLS.
8. Types of DNS Queries
There are three main types of DNS queries:

1. Recursive Query
- The client asks the DNS resolver for a complete answer.
- The resolver must return the answer or an error.
2. Iterative Query
- The DNS server provides the best available answer or refers the client to another DNS server.
3. Non-Recursive Query
- The DNS server returns an answer from its existing cache or records without performing further searches.
9. Advantages of DNS
1. Easy to remember website names.
2. Eliminates the need to remember IP addresses.
3. Makes internet navigation easier.
4. Supports load distribution.
5. Provides a hierarchical naming system.
6. Supports both IPv4 and IPv6.
10. Disadvantages of DNS
1. DNS server failures can affect website access.
2. DNS queries can be targeted by attackers.
3. Incorrect DNS configuration can cause connectivity problems.
4. DNS cache poisoning can redirect users to incorrect destinations.
11. DNS vs IP Address
DNS	IP Address
Converts domain names into IP addresses.	Identifies a device or network interface.
Uses human-readable names.	Uses numerical addresses.
Example: google.com	Example: 142.250.183.14
Works as a naming system.	Works as an addressing system.


12. Real-Life Example
Suppose you want to visit YouTube.
1. Open your web browser.
2. Enter www.youtube.com.
3. Your computer sends a DNS query.
4. DNS finds the IP address associated with the domain.
5. Your browser connects to the server.
6. YouTube opens on your screen.
13. Conclusion
DNS (Domain Name System) is an important application-layer protocol that makes internet communication easier. It translates human-readable domain names into IP addresses, allowing users to access websites without remembering numerical addresses.

Important Points to Remember:
- Full Form: Domain Name System
- OSI Layer: Application Layer (Layer 7)
- Default Port: 53
- Transport Protocols: UDP and TCP
- Main Function: Domain name resolution
- Example: www.google.com → IP address