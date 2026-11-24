
Encryption Basics
1. What is Encryption?
Encryption is a security technique used to protect data by converting readable information (Plaintext) into an unreadable format (Ciphertext).

Only authorized users with the correct decryption key can convert the encrypted data back into its original readable form.

Example:

Original message (Plaintext): HELLO
Encrypted message (Ciphertext): KHOOR
This is a simple Caesar cipher example where each letter is shifted by three positions.

2. Important Terms in Encryption
Term	Meaning
Plaintext	Original readable data
Ciphertext	Encrypted, unreadable data
Encryption	Process of converting plaintext into ciphertext
Decryption	Process of converting ciphertext into plaintext
Encryption Key	A key used to encrypt data
Decryption Key	A key used to decrypt data
Cipher	An algorithm used for encryption and decryption
3. How Does Encryption Work?
Encryption generally follows these steps:

A sender creates a readable message.
The encryption algorithm processes the message.
An encryption key is used to convert the message into ciphertext.
The encrypted message is transmitted.
The receiver uses the appropriate decryption key.
The original message is recovered.
Encryption Visualization
       ORIGINAL MESSAGE
           (Plaintext)
                |
                |
                v
       +----------------+
       |   ENCRYPTION   |
       |   ALGORITHM    |
       +----------------+
                |
          Encryption Key
                |
                v
       ENCRYPTED MESSAGE
          (Ciphertext)
                |
                |
                v
       +----------------+
       |   DECRYPTION   |
       |   ALGORITHM    |
       +----------------+
                |
          Decryption Key
                |
                v
       ORIGINAL MESSAGE
           (Plaintext)
4. Types of Encryption
There are two major types of encryption:

A. Symmetric Encryption
Symmetric encryption uses the same key for both encryption and decryption.

How it works:

The sender encrypts the data using a secret key.
The receiver uses the same secret key to decrypt the data.
Advantages:

Fast encryption and decryption.
Efficient for large amounts of data.
Requires less computing power.
Disadvantages:

Securely sharing the secret key can be difficult.
If someone obtains the key, they may access the encrypted data.
Examples:

AES (Advanced Encryption Standard)
DES (Data Encryption Standard)
B. Asymmetric Encryption
Asymmetric encryption uses two different keys:

Public Key
Private Key
The public key can be shared with others, while the private key must remain secret.

How it works:

The sender encrypts data using the receiver's public key.
The receiver decrypts the data using their private key.
Advantages:

More secure key distribution.
Supports digital signatures.
Useful for secure communication.
Disadvantages:

Slower than symmetric encryption.
Requires more computing resources.
Examples:

RSA
ECC (Elliptic Curve Cryptography)
5. Symmetric vs Asymmetric Encryption
Feature	Symmetric Encryption	Asymmetric Encryption
Keys	One shared key	Two different keys
Speed	Faster	Slower
Security	Depends on protecting the shared key	Depends on protecting the private key
Key Sharing	Secret key must be shared securely	Public key can be shared openly
Examples	AES, DES	RSA, ECC
6. What is AES?
AES stands for Advanced Encryption Standard.

It is a widely used symmetric encryption algorithm that protects sensitive information.

AES supports three key sizes:

AES-128
AES-192
AES-256
AES is commonly used in:

Wi-Fi security
File encryption
Database protection
Secure communication
7. What is RSA?
RSA stands for Rivest–Shamir–Adleman.

It is an asymmetric encryption algorithm that uses public and private keys.

RSA is commonly used for:

Secure key exchange
Digital signatures
Secure communication
8. What is Hashing?
Hashing is a process that converts data into a fixed-length output called a hash value.

Unlike encryption, hashing is designed to be a one-way process. It is not normally reversed to recover the original data.

Examples:

SHA-256
SHA-3
SHA-512
Uses of Hashing:

Password verification
Data integrity checking
Digital signatures
File verification
Encryption vs Hashing

Encryption	Hashing
Reversible using a key	Designed to be one-way
Protects data confidentiality	Helps verify data integrity
Uses encryption algorithms	Uses hash functions
Example: AES	Example: SHA-256
9. Applications of Encryption
Encryption is used in many areas of technology:

Online Banking – Protects financial information.
Messaging Applications – Protects private conversations.
HTTPS Websites – Protects information exchanged with websites.
Wi-Fi Networks – Protects wireless communication.
Cloud Storage – Protects stored files.
Password Protection – Helps protect authentication data.
10. Advantages of Encryption
Protects sensitive information.
Prevents unauthorized access to data.
Provides confidentiality.
Helps secure online transactions.
Protects communication over networks.
Supports data privacy.
11. Disadvantages of Encryption
Requires additional computing resources.
Losing encryption keys can make data inaccessible.
Key management can be complicated.
Encryption and decryption can add processing time.
12. Conclusion
Encryption is an important part of cybersecurity. It protects sensitive information by converting readable data into an unreadable format. Symmetric encryption uses one shared key, whereas asymmetric encryption uses public and private keys. Encryption helps maintain data confidentiality, privacy, and security in modern computer networks.

13. Important Interview Questions
What is encryption?
What is the difference between plaintext and ciphertext?
What is decryption?
What are the two main types of encryption?
What is symmetric encryption?
What is asymmetric encryption?
What is AES?
What is RSA?
What is hashing?
What is the difference between encryption and hashing?
What is a public key?
What is a private key?
Why is encryption important in cybersecurity?
What is the difference between AES and RSA?
Suggested GitHub filename: encryption_basics.md

You can copy this entire document into VS Code and upload it to your GitHub networking and cybersecurity notes repository.





