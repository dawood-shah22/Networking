# LAN Topologies

## 1. Introduction to LAN Topology

A **LAN (Local Area Network)** is a computer network that connects computers and other devices within a limited geographical area, such as a home, school, office, laboratory, or building.

**Network topology** refers to the physical or logical arrangement of computers, cables, switches, routers, and other networking devices in a network.

In simple words, LAN topology describes how different devices are connected and how data travels between them.

### Definition

LAN topology is the arrangement or structure of devices and communication links within a Local Area Network.

## 2. Types of LAN Topologies

The main types of network topologies are:

1. Bus Topology
2. Star Topology
3. Ring Topology
4. Mesh Topology
5. Tree Topology
6. Hybrid Topology
7. Point-to-Point Topology

---

## 3. Bus Topology

### Definition

Bus topology is a network arrangement in which all computers and devices are connected to a single main cable called the backbone cable.

Data travels along the main cable and reaches the connected devices.

### Diagram

```text
       Computer 1       Computer 2
           |                |
===========|================|===========
           |                |
       Computer 3       Computer 4

          Backbone Cable
```

### Working

1. All devices are connected to one main cable.
2. When a computer sends data, the data travels through the backbone cable.
3. All connected devices can receive the transmitted signal.
4. The intended receiver accepts the data.
5. Terminators are placed at both ends of the cable to prevent signal reflection.

### Advantages

- Easy to install.
- Requires less cable than some other topologies.
- Low installation cost.
- Suitable for small networks.
- Does not require a central connecting device.

### Disadvantages

- Failure of the backbone cable can stop the entire network.
- Network performance decreases when more devices are added.
- Troubleshooting can be difficult.
- Limited cable length.
- Data collisions can occur.

### Example

Older Ethernet networks using coaxial cables commonly used bus topology.

---

## 4. Star Topology

### Definition

Star topology is a network arrangement in which all computers and devices are connected to a central networking device, such as a switch or hub.

All communication between devices passes through the central device.

### Diagram

```text
              Computer 1
                  |
                  |
Computer 2 --- [Switch] --- Computer 3
                  |
                  |
              Computer 4
```

### Working

1. Every computer is connected to a central switch or hub.
2. When one computer sends data, it first reaches the central device.
3. The switch forwards the data to the intended destination.
4. Other devices continue communicating through the central device.

### Advantages

- Easy to install and manage.
- Easy to identify network problems.
- Failure of one cable does not affect other devices.
- Easy to add or remove computers.
- Provides good performance with switches.
- Widely used in modern LAN networks.

### Disadvantages

- Failure of the central switch or hub can stop the entire network.
- Requires more cable than bus topology.
- Installation cost can be higher.
- Network performance depends on the central device.

### Example

- School computer laboratories.
- Office networks.
- Home Ethernet networks.

**Note:** Star topology is one of the most commonly used topologies in modern LAN networks.

---

## 5. Ring Topology

### Definition

Ring topology is a network arrangement in which every computer is connected to two neighbouring computers, forming a circular communication path.

Data travels from one device to another around the ring.

### Diagram

```text
        Computer 1
        /        \
       /          \
 Computer 4    Computer 2
       \          /
        \        /
        Computer 3
```

### Working

1. Each computer is connected to two neighbouring devices.
2. Data travels around the circular network.
3. Each device passes the data to the next device.
4. The destination computer receives the data.
5. Some ring networks use a token-passing mechanism to control transmission.

### Advantages

- Orderly data transmission.
- Token passing can prevent data collisions.
- Each device gets an opportunity to transmit.
- Predictable network performance under suitable conditions.

### Disadvantages

- Failure of a device or connection can disrupt a basic ring.
- Adding or removing devices can interrupt communication.
- Troubleshooting can be difficult.
- Data may travel through several devices before reaching its destination.

### Example

- Token Ring networks.
- Some industrial communication networks.

---

## 6. Mesh Topology

### Definition

Mesh topology is a network arrangement in which devices are connected through multiple communication links.

In a full mesh topology, every device has a direct connection to every other device.

There are two main types:

1. Full Mesh Topology
2. Partial Mesh Topology

### Full Mesh Diagram

```text
       Computer 1
        / |  \
       /  |   \
      /   |    \
Computer 2---Computer 3
      \        /
       \      /
       Computer 4
```