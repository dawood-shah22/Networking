DHCP (Dynamic Host Configuration Protocol)
1. Introduction
DHCP stands for Dynamic Host Configuration Protocol.

DHCP is a network management protocol used to automatically assign IP addresses and other network configuration information to devices connected to a network.

It eliminates the need to manually configure an IP address on every device.

For example, when you connect your laptop or mobile phone to Wi-Fi, the DHCP server automatically assigns an IP address to your device.
2. Definition
DHCP is an application-layer protocol that automatically provides IP addresses, subnet masks, default gateways, and DNS server addresses to devices on a network.
3. Why Do We Need DHCP?
DHCP is used because:
1. It automatically assigns IP addresses.
2. It reduces manual configur  ation.
3. It prevents IP address conflicts.
4. It makes network management easier.
5. It saves time for network administrators.
6. It allows devices to connect easily to a network.
4. How Does DHCP Work?
DHCP works through a four-step process known as DORA.

DORA stands for:
- D – Discover
- O – Offer
- R – Request
- A – Acknowledgement
DHCP DORA Process
       DHCP Client                 DHCP Server
            |                           |
            |------ Discover ---------->|
            |                           |
            |<------- Offer ------------|
            |                           |
            |------- Request ---------->|
            |                           |
            |<------ Acknowledgement ---|
            |                           |
            |                           |
       IP Address Assigned
Explanation of DORA
1. DHCP Discover

The client broadcasts a message to find available DHCP servers on the network.

2. DHCP Offer

The DHCP server responds by offering an available IP address to the client.

3. DHCP Request

The client sends a request to accept the offered IP address.

4. DHCP Acknowledgement (ACK)

The DHCP server confirms the assignment and provides the network configuration.

After this process, the device can communicate over the network.
5. Important Information Provided by DHCP
DHCP provides the following information:
Parameter	Description
IP Address	Unique address assigned to a device
Subnet Mask	Identifies the network and host portions
Default Gateway	Address used to communicate outside the local network
DNS Server	Converts domain names into IP addresses
Lease Time	Duration for which an IP address is assigned
6. DHCP Ports
DHCP uses UDP (User Datagram Protocol).
Port	Purpose
UDP 67	DHCP Server
UDP 68	DHCP Client
Important: DHCP uses UDP rather than TCP.
7. Types of DHCP Allocation
There are three main types of DHCP allocation.
1. Dynamic Allocation
- IP addresses are assigned automatically.
- Addresses are assigned for a limited lease period.
- They can be reused by other devices.
2. Automatic Allocation
- The DHCP server automatically assigns an available IP address.
- The address is generally assigned permanently to that client.
3. Manual Allocation (Reservation)
- The administrator reserves a specific IP address for a particular device.
- The device receives the same reserved IP address whenever it connects.
8. Advantages of DHCP
1. Automatic IP address assignment.
2. Reduces network administration work.
3. Prevents duplicate IP addresses when properly configured.
4. Easy network management.
5. Efficient use of IP addresses.
6. Supports devices joining and leaving networks.
9. Disadvantages of DHCP
1. If the DHCP server fails, new devices may not receive IP addresses.
2. Incorrect DHCP configuration can cause network problems.
3. Unauthorized DHCP servers can create security risks.
4. DHCP requires proper network management.
10. DHCP vs Static IP Address
DHCP	Static IP
Automatically assigns IP addresses	Manually configured
Easy to manage	Requires manual configuration
IP addresses can change	IP address generally remains fixed
Suitable for client devices	Useful for servers and network devices
Uses a DHCP server	Does not require DHCP
11. Real-Life Example
Suppose you connect your mobile phone to your home Wi-Fi.

The following process happens:
1. Your mobile phone searches for a DHCP server.
2. Your Wi-Fi router offers an available IP address.
3. Your mobile phone requests that IP address.
4. The router confirms the IP address.
5. Your mobile phone can now communicate over the network.
Example configuration:
IP Address:       192.168.1.10
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.1.1
DNS Server:       8.8.8.8
12. Important DHCP Facts
Feature	Details
Full Form	Dynamic Host Configuration Protocol
Protocol Layer	Application Layer
Transport Protocol	UDP
Server Port	67
Client Port	68
Communication	Client-Server
Main Process	DORA
Main Purpose	Automatic IP Configuration
Standard	RFC 2131
13. Conclusion
DHCP (Dynamic Host Configuration Protocol) is an important networking protocol that automatically assigns IP addresses and other network configuration details to devices.

It simplifies network administration, reduces manual work, and helps devices communicate efficiently.

Remember for exams:
- DHCP = Dynamic Host Configuration Protocol.
- DHCP works at the Application Layer.
- DHCP uses UDP.
- Server Port = 67.
- Client Port = 68.
- DORA = Discover, Offer, Request, Acknowledgement.
end