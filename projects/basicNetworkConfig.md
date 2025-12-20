# Basic Network Configuration

## 📘 Project Overview
This project documents my learning journey in computer networking using **Cisco Packet Tracer**.  
The goal of this project is to understand how devices within the same **Local Area Network (LAN)** communicate .

---

## 🎯 Objectives
- Understand basic LAN communication
- Connect a PC and a Server using a switch
- Configure IP addresses and subnet masks
- Configure DNS and web services
- Test and verify network connectivity

---

## 🛠 Tools Used
- Cisco Packet Tracer
- Windows PC

---

## 🧩 Network Components
- 1 PC 
- 1 Server 
- 1 Switch
- Ethernet straight-through cables

---

## ⚙️ Configuration Steps

### 1. Device Placement
- Placed one **PC**, one **Server**, and one **Switch** in the Packet Tracer workspace.

### 2. Device Connections
- Connected the PC to the switch using a straight-through cable.
- Connected the Server to the switch using a straight-through cable.

![Connection Setup](../images/connec.jpg)

### 3. IP Address Configuration
- Assigned an IP address and subnet mask to the PC.
- Assigned an IP address and subnet mask to the Server.
- Ensured both devices were in the **same subnet**.

### 4. DNS Configuration
- Enabled the **DNS service** on the Server.
- Added a DNS record mapping a domain name to the server’s IP address.
- Configured the PC to use the Server as its DNS server.

### 5. Web Server Configuration
- Enabled the **HTTP service** on the Server.
- Created or verified the default web page.

![Web Page](../images/web.jpg)

### 6. Link Verification
- Confirmed all connections were active (green).
- Ensured all devices were powered on.

![Verified connections](../images/finalConnec.jpg)

---

## ✅ Testing & Verification
- Successfully pinged the Server from the PC.
- Opened a web browser on the PC.
- Entered the configured domain name.
- The web page loaded successfully using **DNS name resolution**.

![Ping Results](../images/ping.jpg)
---

## 🧠 Key Learnings
- Devices on the same LAN can communicate using a switch.
- DNS translates human-readable domain names into IP addresses.
- A web page can be accessed without typing an IP address.
- Correct service configuration prevents connectivity errors.


---

## 🚧 Challenges Faced
- Understanding how DNS works behind the scenes.
- Ensuring the PC was pointing to the correct DNS server.

---

## 🏁 Conclusion
This project strengthened my understanding of LAN networking and DNS functionality.  
By accessing a web page using a domain name, I learned how networking supports real-world internet usage.

---
