# Cyber Security Project — PKI, DNS, and SSL Configuration

This project demonstrates securing a networked system using **Public Key Infrastructure (PKI)**, **Apache web server with SSL/TLS**, **BIND9 DNS**, and **Snort IDS** on Ubuntu (Xubuntu) virtual machines.

---

## Technologies Used
- **Operating System:** Ubuntu / Xubuntu
- **Server Software:** Apache2, BIND9, OpenSSL
- **Security Tools:** Snort, Wireshark, UFW, iptables
- **Virtualization:** Oracle VM VirtualBox

---

## Major Components
### 1. PKI (Public Key Infrastructure)
- Created **Root CA (AcmeRootCA)**, **Intermediate CA (AcmeCA)**, and **Sub CA (AcmeSubCA)**.
- Generated SSL certificates for multiple sites:
  - `cnn.com`, `bbc.com`, `ewubdca.com`, `verysecureserver.com`, `prothomalo.com`

### 2. Apache Web Server
- Hosted multiple virtual sites with HTTPS redirection.
- Configured VirtualHost files for each domain.
- Enabled SSL and Rewrite modules.

### 3. DNS Server (BIND9)
- Configured **Forward** and **Reverse** zones.
- Created zone files for all domains and subdomains.
- Set up DNS forwarding and recursion control.

### 4. Intrusion Detection System
- Installed **Snort** on the server.
- Detected TCP SYN flood and DNS flood attacks.
- Used **UFW** and **iptables** to block malicious IPs.

### 5. Packet Analysis
- Used **Wireshark** to monitor TLS and TCP handshakes.
- Verified secure communication between client and server.


## Author
**Sumiaya Ahmed**  
Email: [sumaiyaahmedcse@gmail.com](mailto:sumaiyaahmedcse@gmail.com)  
---

## Learning Outcome
- Learned to establish a **complete PKI hierarchy**
- Configured **secure web hosting**
- Integrated **DNS + HTTPS + IDS**
- Strengthened understanding of **network security fundamentals**
