# 🛜 University Network Design & Configuration

This project focuses on designing and implementing a scalable network for a university comprising four academic departments and a central server room, using Cisco Packet Tracer for simulation and configuration.

---

## 📌 Overview
- Subnetting using **VLSM** (Variable Length Subnet Masking)  
- **DHCP** for dynamic IP allocation  
- **DNS** and **Web Server** integration  
- **OSPF** (Open Shortest Path First) for efficient inter-department routing

---

## 🖥️ Network Diagram

- **Routers**:  
  - CSE  
  - EEE  
  - BBA  
  - Pharmacy  
  - Server Data Center  

- **Switches**:  
  - One for each department  
  - One for the server data center  

- **End Devices**:  
  - PCs in each department  
  - Servers in the data center  

- **IP Addressing Scheme**:  
  - Base network: `192.168.10.0/24`  
  - Subdivided into **15 subnets** using VLSM
 
<img width="1811" height="737" alt="Screenshot 2024-12-08 231600" src="https://github.com/user-attachments/assets/5c905561-f917-4387-9d57-678b7b39a00b" />


---

## 🌐 IP Addressing Scheme

| Department / Device | Subnet / Address      | Subnet Size | Usable Hosts |
|---------------------|----------------------|-------------|--------------|
| **CSE**             | `192.168.10.0/29`    | 8 IPs       | 6 usable     |
| **EEE**             | `192.168.10.8/29`    | 8 IPs       | 6 usable     |
| **BBA**             | `192.168.10.24/29`   | 8 IPs       | 6 usable     |
| **Pharmacy**        | `192.168.10.32/29`   | 8 IPs       | 6 usable     |
| **Server Room**     | `192.168.10.16/29`   | 8 IPs       | 6 usable     |
| **Database Server** | `192.168.10.76`      | Host IP     | -            |
| **DNS Server**      | `192.168.10.19`      | Host IP     | -            |

---

## 🔐 Security Configuration

Secure router console access using console password with the following commands:  
```
Router> enable
Router# config t
Router(config)# line console 0
Router(config-line)# password abedl23
Router(config-line)# login
Router(config-line)# exit
Router(config)# end
```

---

## 📡 DHCP Configuration

Automatic IP address assignment to end devices.

Example: CSE Router
```
Router(config)# ip dhcp pool a
Router(dhcp-config)# network 192.168.10.0 255.255.255.248
Router(dhcp-config)# default-router 192.168.10.1
Router(dhcp-config)# exit
```
Other routers follow a similar configuration adapted for their respective subnets.

---

## 🌍 DNS & Web Server Configuration

### 1. DNS Server

- Location: Server Data Center
- IP Address: 192.168.10.19

Configure DNS in DHCP pool:
```
Router(config)# ip dhcp pool e
Router(dhcp-config)# dns-server 192.168.10.19
Router(dhcp-config)# exit
```

### 2. Web Server
- Hosts university website (BLC) and Database
- BLC Website: 192.168.10.20
- Database Server: 192.168.10.78

---

## 🔄 Routing Protocol – OSPF

Purpose: Enable efficient inter-subnet communication.

Example Configuration:
```
Router> enable
Router# config terminal
Router(config)# router ospf 1
Router(config-router)# network 192.168.10.0 0.0.0.7 area 0
Router(config-router)# network 192.168.10.60 0.0.0.3 area 0
Router(config-router)# network 192.168.10.52 0.0.0.3 area 0
Router(config-router)# exit
Router(config)# exit
```

Advantage: OSPF dynamically updates routing tables, ensuring efficient packet delivery across all department routers.

---

## 📷 Achievements
<img width="545" height="108" alt="Screenshot 2024-12-08 231715" src="https://github.com/user-attachments/assets/85dde67c-cdb2-41f0-9ce0-e5686cbe0143" />
<img width="700" height="709" alt="Screenshot 2024-12-08 231828" src="https://github.com/user-attachments/assets/23fe50a3-ebb5-46bd-8d27-3a7b7391504e" />
<img width="698" height="704" alt="Screenshot 2024-12-08 231807" src="https://github.com/user-attachments/assets/b7bbccd2-bef5-425d-b6e9-36fb1e0eff78" />
<img width="702" height="707" alt="Screenshot 2024-12-08 231741" src="https://github.com/user-attachments/assets/8300e064-9d0f-4743-8864-44c873476dd7" />



---

## 📜 License
This project is open source and available under the MIT License.
Feel free to use and modify it for personal use.

> Developed as a part of the Computer Network Lab Project at Daffodil International University.

