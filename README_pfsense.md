# 🧱 Configuring Firewall Interfaces with pfSense

**Author:** John Tucker  
**Category:** Network Security | Firewall Configuration | pfSense Administration  
**Date Completed:** August 2022  

---

## 🧠 Project Overview
This project demonstrates how to configure, verify, and secure firewall interfaces using **pfSense**, an open-source firewall and router platform.  

Through this lab, I implemented multiple network zones (LAN, WAN, and DMZ), verified packet routing and security rules, and configured advanced features like **Split DNS** and **Secure Shell (SSH)** access for administrative control.

---

## 🎯 Objectives
- Plan and implement a **multi-interface firewall** setup (LAN, WAN, and DMZ)
- Configure and test network communication between interfaces  
- Verify firewall rules and ICMP responses for each zone  
- Implement **Split DNS** using pfSense’s DNS Resolver  
- Enable and secure **SSH access** to the pfSense firewall  
- Validate configurations through connectivity and DNS testing  

---

## 🧰 Tools & Technologies
| Tool / Technology | Purpose |
|-------------------|----------|
| **pfSense Firewall** | Open-source firewall and routing platform used for configuration and testing |
| **DNS Resolver (Unbound)** | Implemented Split DNS for internal/external resolution |
| **SSH (Secure Shell)** | Enabled secure remote access to the firewall |
| **ICMP / Ping Tests** | Verified connectivity across LAN, WAN, and DMZ |
| **Web Browser & pfSense WebGUI** | Managed and configured all firewall interfaces |

---

## 📂 Repository Contents
| File | Description |
|------|-------------|
| `Configuring Firewall Interfaces with pfSense.pdf` | Full lab documentation with screenshots and analysis |
| `README.md` | Project overview and technical breakdown |
| *(Optional)* `/screenshots/` | Interface configurations, DNS Resolver entries, and SSH sessions |

---

## 🔧 Configuration Steps

### 1. **Plan Physical Configuration**
- Designed the LAN, WAN, and DMZ topology  
- Defined IP addressing and subnet schemes for each interface  

### 2. **Configure Interfaces**
- Configured **LAN**, **WAN**, and **DMZ** interfaces within the pfSense WebGUI  
- Verified successful ICMP responses between zones  

### 3. **Implement Split DNS**
- Added internal DNS records via **Host Overrides**  
- Verified resolution with `nslookup` for internal and external domains  

### 4. **Enable Secure Shell (SSH)**
- Enabled SSH access under *System → Advanced → Admin Access*  
- Tested remote SSH connection and verified authentication  

---

## 🧩 Skills Demonstrated
- Firewall planning and multi-zone configuration  
- pfSense WebGUI and command-line administration  
- Split DNS implementation and DNS Resolver tuning  
- SSH hardening and secure access control  
- Network testing (ping, traceroute, nslookup)  
- Logical troubleshooting and verification of firewall policies  

---

## 📊 Results Summary
- Successfully configured **LAN**, **WAN**, and **DMZ** interfaces in pfSense  
- Verified secure network communication across interfaces  
- Implemented **Split DNS** for proper name resolution  
- Secured administrative access using **SSH**  

---

## 💡 Key Takeaways
- Proper firewall segmentation enhances both security and network manageability.  
- pfSense offers enterprise-grade control through open-source flexibility.  
- Split DNS and SSH hardening are critical to balancing security and accessibility.  

---

## 🧾 License
This project is provided for **educational and professional portfolio purposes**.  
All testing was performed in a controlled lab environment.

---

### 🌐 Author
**John Tucker**  
📧 [john.a.tucker11@gmail.com](mailto:john.a.tucker11@gmail.com)  
🔗 [LinkedIn Profile (optional)](https://linkedin.com/in/your-profile)  
💻 [GitHub Portfolio](https://github.com/your-username)
