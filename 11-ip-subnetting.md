ip subnetting.md
IP Subnetting – Complete Notes
1. Introduction to IP Subnetting
IP Subnetting is a networking technique used to divide a large network into smaller networks called subnets.

It helps network administrators manage IP addresses efficiently, improve network performance, and increase security.

Example:
A company has one large network with 200 computers. Instead of keeping all computers in one network, the administrator can divide them into smaller subnets.

2. What is a Subnet?
A subnet (subnetwork) is a smaller logical division of a larger IP network.

Each subnet has:

Network Address
Host Addresses
Broadcast Address
Subnet Mask
3. What is a Subnet Mask?
A subnet mask is a 32-bit number used in IPv4 networks to identify the network portion and host portion of an IP address.

Example:

IP Address: 192.168.1.10

Subnet Mask: 255.255.255.0

CIDR Notation: /24

Here:

First 24 bits represent the network portion.
Remaining 8 bits represent the host portion.
4. Why is Subnetting Used?
Subnetting is used for the following purposes:

Efficient IP Address Management
Improved Network Performance
Better Network Security
Reduced Network Traffic
Easy Network Management
Dividing Large Networks into Smaller Networks
Better Organization of Devices
5. Types of IP Addresses Used in Subnetting
There are three important types of addresses:

A. Network Address
The first address of a subnet that identifies the network.

Example: 192.168.1.0

B. Host Address
IP addresses assigned to computers and other devices within a subnet.

Example: 192.168.1.1

C. Broadcast Address
The last address of a subnet, used to send data to all devices in that subnet.

Example: 192.168.1.255

6. IPv4 Subnet Mask Classes
Class	Default Subnet Mask	CIDR
Class A	255.0.0.0	/8
Class B	255.255.0.0	/16
Class C	255.255.255.0	/24
7. CIDR (Classless Inter-Domain Routing)
CIDR is a method of allocating IP addresses using prefix notation.

It allows networks to be divided into different sizes without following traditional IP classes.

Examples:

/8 = 255.0.0.0
/16 = 255.255.0.0
/24 = 255.255.255.0
/25 = 255.255.255.128
/26 = 255.255.255.192
/27 = 255.255.255.224
/28 = 255.255.255.240
/29 = 255.255.255.248
/30 = 255.255.255.252
8. Important Subnetting Formulas
These formulas are commonly used in IPv4 subnetting.

1. Number of Subnets

Number of subnets = 2ⁿ

Here, n = number of borrowed host bits.

2. Number of Usable Hosts

Usable Hosts = 2ʰ - 2

Here, h = number of remaining host bits.

3. Total IP Addresses

Total IP Addresses = 2ʰ

Note: The usable-host formula applies to ordinary IPv4 subnets, with special cases such as /31 and /32.

9. Subnetting Example
Question: Divide the network 192.168.1.0/24 into 4 equal subnets.

Step 1: Given Information

IP Address: 192.168.1.0
Original Prefix: /24
Required Subnets: 4
Step 2: Calculate Borrowed Bits

Formula:

2ⁿ = Number of Subnets

2² = 4

Therefore, 2 bits are borrowed.

Step 3: Find New Subnet Mask

Original Prefix = /24

Borrowed Bits = 2

New Prefix = /26

New Subnet Mask:

255.255.255.192

Step 4: Calculate Hosts

Remaining Host Bits = 6

Total IP Addresses = 2⁶ = 64

Usable Hosts = 64 - 2 = 62

Step 5: Find Subnets

Subnet	Network Address	First Host	Last Host	Broadcast
1	192.168.1.0	192.168.1.1	192.168.1.62	192.168.1.63
2	192.168.1.64	192.168.1.65	192.168.1.126	192.168.1.127
3	192.168.1.128	192.168.1.129	192.168.1.190	192.168.1.191
4	192.168.1.192	192.168.1.193	192.168.1.254	192.168.1.255
Each subnet contains:

64 total IP addresses.
62 usable host addresses.
10. Subnetting Block Size
Block size is the number of IP addresses in each subnet.

Formula:

Block Size = 256 - Subnet Mask Value

Example:

Subnet Mask = 255.255.255.192

Block Size = 256 - 192

Block Size = 64

Therefore, subnet addresses increase by 64:

192.168.1.0
192.168.1.64
192.168.1.128
192.168.1.192
11. VLSM (Variable Length Subnet Mask)
VLSM is a subnetting technique that allows different subnet sizes within the same network.

It helps reduce IP address wastage.

Example:

A company needs:

Department A: 100 hosts
Department B: 50 hosts
Department C: 20 hosts
Using VLSM, each department can receive a subnet according to its requirements.

12. FLSM (Fixed Length Subnet Mask)
FLSM is a subnetting technique in which all subnets have the same subnet mask and equal sizes.

Features:

All subnets have equal sizes.
Simple to configure.
Easy to manage.
May waste IP addresses.
13. Difference Between FLSM and VLSM
FLSM	VLSM
Fixed subnet size	Variable subnet size
Same subnet mask	Different subnet masks
Simple configuration	More flexible configuration
More IP wastage	Less IP wastage
Less efficient	More efficient
14. Private IP Address Ranges
Private IP addresses are used inside local networks and are not directly routable over the public internet.

Class	Private IP Range
Class A	10.0.0.0 – 10.255.255.255
Class B	172.16.0.0 – 172.31.255.255
Class C	192.168.0.0 – 192.168.255.255
15. Advantages of Subnetting
Better network performance.
Improved security.
Efficient IP address utilization.
Reduced broadcast traffic.
Easy troubleshooting.
Better network organization.
Improved network management.
16. Disadvantages of Subnetting
Requires networking knowledge.
Configuration can be complex.
Requires proper planning.
Incorrect subnetting can cause communication problems.
Routing configuration may become more complicated.
17. Important Subnetting Terms
Term	Meaning
IP Address	Unique logical address of a device
Subnet	Smaller division of a network
Subnet Mask	Identifies network and host portions
Network Address	Identifies a particular network
Broadcast Address	Sends data to all hosts in a subnet
CIDR	Classless IP addressing method
VLSM	Variable Length Subnet Mask
FLSM	Fixed Length Subnet Mask
Host	Device connected to a network
Block Size	Number of IP addresses in a subnet
18. Conclusion
IP Subnetting is an important concept in computer networking. It divides large networks into smaller and manageable networks. It improves network performance, security, and IP address utilization. Subnetting is widely used in LANs, WANs, offices, schools, and large organizations.






