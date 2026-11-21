# TCP vs UDP (Transmission Control Protocol vs User Datagram Protocol)

TCP and UDP are two important Transport Layer protocols used in computer networks. They are responsible for transferring data between devices over a network.

Both protocols work at **Layer 4 (Transport Layer) of the OSI Model**.

## 1. What is TCP?

**TCP (Transmission Control Protocol)** is a connection-oriented protocol that provides reliable data transmission between devices.

### Features of TCP
- Data reaches the correct destination.
- Data packets arrive in the correct order.
- Lost packets are retransmitted.
- Errors are detected.
- Data is delivered reliably.

### Examples of TCP
- HTTP/HTTPS
- FTP
- SSH
- SMTP

## 2. What is UDP?

**UDP (User Datagram Protocol)** is a connectionless protocol that sends data without establishing a connection first.

It provides faster data transmission but does not guarantee delivery.

### Features of UDP
- No connection establishment.
- No guarantee of delivery.
- No guarantee of packet order.
- No automatic retransmission of lost packets.
- Low overhead and faster communication.

### Examples of UDP
- Online gaming
- Live video streaming
- Voice and video calls
- DNS queries

## 3. Difference Between TCP and UDP

| Feature | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Speed | Generally slower | Generally faster |
| Reliability | Reliable | No delivery guarantee |
| Data Order | Maintains packet order | No order guarantee |
| Error Checking | Yes | Yes |
| Acknowledgment | Yes | No |
| Retransmission | Yes | No |
| Header Size | 20 bytes minimum | 8 bytes |
| Flow Control | Yes | No |
| Congestion Control | Yes | No |
| Communication | Stream-based | Datagram-based |

## 4. How TCP and UDP Work

### TCP Working

TCP uses a three-way handshake to establish a connection.

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges the request.
3. ACK – Client confirms the connection.

After establishing the connection, data transmission begins.

### UDP Working

1. Sender prepares data packets.
2. Packets are sent directly to the destination.
3. Receiver processes the packets if they arrive.

UDP does not establish a connection before sending data.

## 5. TCP vs UDP Visualization

**TCP:** Packets are acknowledged, and missing packets can be retransmitted.

**UDP:** Packets are sent without delivery acknowledgments or automatic retransmission.

To add a visualization to GitHub, save an illustration of TCP vs UDP as `tcp_vs_udp.png` in your repository.

Then add this Markdown:

![TCP vs UDP Comparison](tcp_vs_udp.png)

## 6. Real-Life Examples

### TCP Examples
- Downloading files.
- Opening websites using HTTPS.
- Sending emails.
- Transferring documents.

### UDP Examples
- Online multiplayer games.
- Video conferencing.
- Live streaming.
- Internet voice calls.

## 7. Advantages and Disadvantages

### TCP Advantages
- Reliable communication.
- Error detection and recovery.
- Maintains data order.
- Provides flow and congestion control.

### TCP Disadvantages
- More overhead.
- Generally slower than UDP.
- Requires connection establishment.

### UDP Advantages
- Fast communication.
- Low overhead.
- No connection establishment required.
- Suitable for real-time applications.

### UDP Disadvantages
- No guaranteed delivery.
- No automatic retransmission.
- Packets may arrive out of order.
 

[tcp vs udp visualization](<./tcp vs udp/tcp_vs_udp_visualization.html>)


## 8. Conclusion

TCP and UDP are essential Transport Layer protocols.

- **TCP:** Used when reliable and accurate data delivery is important.
- **UDP:** Used when speed and low latency are more important than guaranteed delivery.

Both protocols play an important role in computer networking.

## 9. Important Points to Remember

- TCP and UDP operate at Layer 4 of the OSI Model.
- TCP is connection-oriented.
- UDP is connectionless.
- TCP uses a three-way handshake.
- TCP provides reliable data delivery.
- UDP has a smaller header (8 bytes).
- TCP has a minimum header size of 20 bytes.
- DNS commonly uses UDP, but can also use TCP.