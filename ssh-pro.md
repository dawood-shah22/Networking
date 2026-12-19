SSH Protocol (Secure Shell)
1. Introduction
SSH (Secure Shell) is a network protocol used to securely access and manage remote computers over an unsecured network.

It allows users to connect to another computer, execute commands, transfer files, and manage servers securely.

SSH provides encrypted communication between two devices, protecting data from unauthorized access.

Example: A network administrator can use SSH to remotely manage a Linux server from another computer.
2. Full Form
SSH stands for Secure Shell.
3. Purpose of SSH
The main purposes of SSH are:
1. Remote login to another computer.
2. Securely execute commands on remote systems.
3. Transfer files between computers.
4. Manage servers remotely.
5. Protect communication through encryption.
6. Authenticate users securely.
4. How SSH Works
SSH works using a client-server architecture.

Working process:
1. The SSH client sends a connection request to the remote server.
2. The server responds to the client.
3. Both devices establish encryption parameters.
4. The server authenticates the user.
5. After successful authentication, a secure connection is established.
6. The user can execute commands and transfer files.
5. SSH Architecture
SSH consists of two main components:

1. SSH Client
- Runs on the user's computer.
- Initiates a connection to the remote server.
- Sends commands to the server.
2. SSH Server
- Runs on the remote computer.
- Accepts SSH connection requests.
- Authenticates users.
- Provides secure remote access.
6. SSH Port Number
The default port number of SSH is:

Port 22 (TCP)

SSH uses TCP to establish a reliable connection between the client and server.
7. Features of SSH
1. Encryption: Protects transmitted data from unauthorized access.
2. Authentication: Verifies the identity of users and servers.
3. Data Integrity: Ensures transmitted data is not modified.
4. Remote Access: Allows users to control remote computers.
5. Secure File Transfer: Supports secure file transfers.
6. Port Forwarding: Allows secure tunnelling of network connections.
8. Types of SSH Authentication
SSH mainly supports two authentication methods:
A. Password Authentication
- Users enter a username and password.
- The server verifies the credentials.
- Access is granted if the credentials are correct.
B. Public Key Authentication
- Uses a pair of cryptographic keys.
- One key is public, and the other is private.
- The public key is stored on the server.
- The private key remains with the user.
Public key authentication is commonly used for secure server access.
9. SSH Commands
Here are some commonly used SSH commands.
Command	Description
ssh username@hostname	Connect to a remote server
ssh user@192.168.1.10	Connect using an IP address
ssh -p 2222 user@host	Connect using a custom port
scp file.txt user@host:/path/	Securely copy a file
exit	Close the SSH connection
10. Difference Between SSH and Telnet
SSH	Telnet
Secure protocol	Insecure protocol
Encrypts communication	Sends data in plaintext
Uses port 22	Uses port 23
Supports authentication	Basic authentication
Protects transmitted information	Does not provide encryption
Recommended for remote access	Generally avoided for remote access
11. Advantages of SSH
1. Provides secure remote access.
2. Encrypts communication.
3. Protects sensitive information.
4. Supports secure file transfers.
5. Allows remote server management.
6. Supports public key authentication.
12. Disadvantages of SSH
1. Requires proper configuration.
2. Can be difficult for beginners.
3. Private keys must be protected.
4. Misconfiguration can create security risks.
13. Applications of SSH
SSH is commonly used in:
- Linux server administration.
- Cloud computing.
- Network administration.
- Remote system management.
- DevOps operations.
- Secure file transfers.
- GitHub authentication and repository operations.
14. SSH Diagram
       LOCAL COMPUTER
       (SSH CLIENT)
             |
             |
       Connection Request
             |
             |
       ENCRYPTED CONNECTION
             |
             |
       SSH SERVER
       (REMOTE COMPUTER)
             |
             |
       User Authentication
             |
             |
       Secure Remote Access
15. SSH in GitHub
SSH is also used with GitHub to securely connect a local computer to a GitHub account.

For example:
git clone git@github.com:username/repository.git
SSH keys allow Git operations without entering your GitHub password every time.
16. Conclusion
SSH (Secure Shell) is an important network protocol that provides secure communication between computers over an unsecured network. It uses encryption, authentication, and data integrity to protect information. It is widely used in Linux administration, cloud computing, networking, and DevOps.

Important Points to Remember
Property	Details
Full Form	Secure Shell
Protocol Type	Remote Access Protocol
Default Port	22
Transport Protocol	TCP
Security	Encrypted
Architecture	Client-Server
Main Purpose	Secure Remote Access
Alternative	Telnet (less secure)