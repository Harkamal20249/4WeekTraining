# Week 4 – Nmap, Telnet, Wireless Networking, Wireshark and Burp Suite

**Training Organisation:** Sensation Software Solutions, Mohali  
**Student:** Harkamalpreet Kaur  
**Branch:** Computer Science and Engineering (CSE)  
**Branch Roll Number:** 2415097  
**University Roll Number:** 243497  
**Training Domain:** Cybersecurity

---

## Weekly Introduction

During the fourth week of my cybersecurity industrial training, I studied network scanning, remote connections, wireless networking and network traffic analysis. The topics included Nmap, Telnet, network connection commands, wireless network adapters, Wireshark and Burp Suite. I also explored CybersecurityAcademy.net as a learning resource.

This week helped me understand how network devices and services can be examined and how network traffic can be observed and analysed.

## 1. Introduction to Nmap

Nmap stands for Network Mapper. It is a network discovery and security auditing tool used to identify hosts, open ports and services on a network.

I learned about the purpose of Nmap and how it can be used during network assessment in an authorised environment.

Some common Nmap command examples are:

```bash
nmap <target>
nmap -sn <authorised-network-or-subnet>
nmap -sV <authorised-target>
```

- `nmap <target>` performs a basic scan of the specified target.
- `-sn` performs host discovery without a port scan.
- `-sV` attempts to identify the services and versions running on open ports.

These are general examples for learning. Actual commands and scan results should be added only if they match the practical work performed during training.

## 2. Telnet

I studied Telnet and its use for remote terminal connections between systems over a network.

Telnet is an older remote-access protocol. Its communication is not encrypted by default, so sensitive information may be exposed if it is used on an untrusted network. SSH is generally preferred for secure remote administration.

## 3. Network Commands and Connections

I learned additional commands and concepts related to networks and connections. These helped me understand how devices communicate and how network connectivity and services can be examined.

Add the exact commands from your notebook or practical work here if you want to preserve the full command list.

## 4. Wireless Network Adapter

I was introduced to wireless network adapters and their role in connecting a computer to Wi-Fi networks.

I also learned about using a wireless adapter in the context of wireless network security assessment. A wireless adapter provides the hardware interface through which a computer communicates with wireless networks.

The exact wireless interface name and tool used during training should be confirmed from the practical notes before being added. In Linux, `wlan0` is one possible wireless interface name, but interface names can vary.

### Wi-Fi Security Awareness

I was introduced to the topic of assessing Wi-Fi password security. Wireless security testing must only be performed on a personally owned network or a network for which explicit permission has been granted.

Do not upload Wi-Fi passwords, captured credentials, private network details or sensitive wireless captures to a public repository.

## 5. Introduction to Wireshark

Wireshark is a network protocol analyser used to capture and inspect network packets.

I studied Wireshark in more detail during this week and learned about packet capture and packet inspection.

### Main concepts covered

- Capturing packets from a selected network interface.
- Viewing captured packets in the packet list.
- Selecting a packet to inspect its details.
- Understanding protocol information and packet fields.
- Observing communication between devices.
- Using packet analysis to understand and troubleshoot network activity.

Wireshark provides a detailed view of network communication and is useful for learning about protocols and traffic behaviour.

## 6. Introduction to Burp Suite

I was introduced to Burp Suite and its role in web application security testing.

Burp Suite is used to inspect web traffic exchanged between a browser and a web application. It helps security testers understand HTTP requests and responses during authorised web application testing.

I learned about the general idea of inspecting requests, responses and web traffic.

## 7. CybersecurityAcademy.net

I explored CybersecurityAcademy.net as a cybersecurity learning resource during this week.

The platform was part of the learning activities covered in training. Specific course names or exercises can be added after checking the exact material used.

## Learning Outcomes

By the end of Week 4, I had:

- Learned the basic purpose of Nmap in network discovery and scanning.
- Studied Telnet and remote terminal connections.
- Explored additional network commands and connection concepts.
- Learned about wireless network adapters and Wi-Fi security assessment concepts.
- Gained practical familiarity with Wireshark packet capture and inspection.
- Been introduced to Burp Suite and web traffic inspection.
- Explored CybersecurityAcademy.net as a learning resource.

## Challenges and Practice

During this week, I focused on understanding network scanning and traffic-analysis concepts. I also explored how wireless adapters are used and how tools such as Wireshark and Burp Suite help inspect network and web communication.

Add any actual errors, troubleshooting steps, wireless adapter details or specific exercises that you recorded during training.

## Screenshots to Add

Add your own screenshots in the repository's `Screenshots/Week-04/` folder.

Suggested screenshots:

1. Nmap command and actual authorised lab output.
2. Telnet or network connectivity practice.
3. Wireless adapter/interface information, with sensitive details hidden.
4. Wireshark packet list.
5. Wireshark packet details or protocol inspection.
6. Burp Suite interface or an authorised training exercise.
7. CybersecurityAcademy.net learning page.

Before sharing screenshots, hide passwords, authentication tokens, private IP information where sensitive, captured credentials and any personal or confidential data.

## Weekly Summary

During the fourth week, I learned about Nmap and Telnet and studied additional network commands and connection concepts. I was introduced to wireless network adapters and Wi-Fi security assessment. I also studied Wireshark in detail, including packet capture and packet inspection, and learned about Burp Suite and web traffic analysis. These activities improved my understanding of network scanning and traffic analysis in cybersecurity.

---

*This diary entry is based on the Week 4 topics described for the training. Add exact wireless tools, commands, exercises and scan results only after confirming them from your practical notes. All security testing must be performed in authorised environments.*
