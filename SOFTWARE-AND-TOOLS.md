# Software and Tools Used During Cybersecurity Industrial Training

**Student:** Harkamalpreet Kaur  
**Branch:** Computer Science and Engineering (CSE)  
**Branch Roll Number:** 2415097  
**University Roll Number:** 243497  
**Training Organisation:** Sensation Software Solutions, Mohali  
**Training Domain:** Cybersecurity

---

## Introduction

During my four-week cybersecurity industrial training, I was introduced to different operating systems, networking tools, virtual lab environments and security-analysis applications. This document gives a brief overview of the software and tools covered during the training and explains their general purpose.

The descriptions below are intended as learning notes. They do not mean that every feature of each tool was independently tested.

## 1. Kali Linux

**Category:** Linux operating system

Kali Linux is a Debian-based Linux distribution commonly used for cybersecurity learning, penetration testing and security assessment. During training, I used its terminal to practise Linux commands, manage files, work with downloaded tools and explore networking utilities.

**Training topics:** Terminal commands, file management, package management, users and groups, permissions and system logs.

## 2. Oracle VirtualBox

**Category:** Virtualisation software

Oracle VirtualBox is virtualisation software that allows users to run virtual machines on a host computer. Virtual machines are useful for creating separate environments for operating-system practice and controlled cybersecurity labs.

**Training context:** Virtual lab environments and the use of a vulnerable practice machine.

## 3. Metasploitable 2

**Category:** Intentionally vulnerable practice virtual machine

Metasploitable 2 is a deliberately vulnerable virtual machine designed for security training and practice. It can be used as a target in an isolated lab to learn about services and security weaknesses.

**Training topics:** Introduction to vulnerable lab systems and controlled security practice.

## 4. Metasploit Framework

**Category:** Security testing framework

The Metasploit Framework is a platform used in penetration testing and security assessment. It provides modules and tools for working with security testing tasks.

**Training topics:** Introduction to the framework and its role in cybersecurity testing.

## 5. TryHackMe

**Category:** Online cybersecurity learning platform

TryHackMe provides guided cybersecurity learning rooms and practical exercises. It allows learners to study security topics through structured activities and lab environments.

**Training topics:** Exploring the platform and understanding how guided cybersecurity labs are organised.

## 6. OpenVPN

**Category:** VPN software

OpenVPN is software used to establish Virtual Private Network connections. During training, I learned about its use for connecting to the private lab network associated with TryHackMe.

**Training topics:** Purpose of VPN connectivity and the general process of connecting a client to a training network.

**Security reminder:** VPN configuration files may contain private connection details. Never upload them to a public repository.

## 7. RustScan

**Category:** Network port-scanning tool

RustScan is a tool used to scan network ports and identify open ports on a target system. During training, I downloaded RustScan material from GitHub and worked with it in Kali Linux.

**Training topics:** Introduction to port scanning, obtaining the tool from GitHub and handling its downloaded files.

## 8. Nmap

**Category:** Network discovery and security auditing tool

Nmap (Network Mapper) is used for host discovery, port scanning and service identification. It helps a security practitioner understand which hosts and services are visible on an authorised network.

**Training topics:** Introduction to Nmap and network scanning commands.

## 9. SSH (Secure Shell)

**Category:** Secure remote access protocol

SSH is a protocol used to access and administer remote systems through an encrypted connection.

**Training topics:** SSH login and the general command format:

```bash
ssh <username>@<host>
```

## 10. VSFTPD

**Category:** FTP server software

VSFTPD stands for Very Secure FTP Daemon. It is software that provides an FTP server service on Linux systems.

**Training topics:** Introduction to VSFTPD and the purpose of FTP services for file transfer.

## 11. Telnet

**Category:** Remote terminal protocol

Telnet is an older protocol used for remote terminal connections. Its communication is not encrypted by default, so it is not suitable for sending sensitive information over untrusted networks.

**Training topics:** Introduction to Telnet and network connection concepts.

## 12. Wireshark

**Category:** Network protocol analyser

Wireshark is used to capture and inspect network packets. It provides a packet list and detailed protocol information that can help learners understand network communication.

**Training topics:** Packet capture, packet inspection, protocol details and network traffic analysis.

## 13. Burp Suite

**Category:** Web application security testing platform

Burp Suite is used in web application security testing. It helps inspect HTTP requests and responses exchanged between a browser and a web application.

**Training topics:** Introduction to Burp Suite and web traffic inspection concepts.

## 14. GitHub

**Category:** Code hosting and collaboration platform

GitHub is used to host software projects and collaborate on source code. During training, I used GitHub as the source for downloading RustScan material. I am also using GitHub to publish this training diary.

## Summary Table

| Software / Tool | Main area | Training exposure |
|---|---|---|
| Kali Linux | Operating system | Linux terminal and system commands |
| Oracle VirtualBox | Virtualisation | Virtual lab environment |
| Metasploitable 2 | Practice machine | Introduction to vulnerable lab systems |
| Metasploit Framework | Security testing | Introduction to the framework |
| TryHackMe | Cybersecurity learning | Guided learning platform |
| OpenVPN | VPN connectivity | Connecting to a training lab |
| RustScan | Port scanning | Downloaded from GitHub and used in Kali Linux |
| Nmap | Network scanning | Introduction to host and port scanning |
| SSH | Remote access | SSH login |
| VSFTPD | FTP service | Introduction to FTP server software |
| Telnet | Remote terminal | Introduction to remote connections |
| Wireshark | Packet analysis | Packet capture and inspection |
| Burp Suite | Web security | Introduction to web traffic inspection |
| GitHub | Code hosting | Obtaining RustScan and hosting this diary |

## Responsible Use of Security Tools

Security tools should be used only in authorised training labs, on personally owned systems or on systems for which explicit permission has been granted.

Before publishing screenshots or practical outputs, remove passwords, authentication tokens, private keys, VPN configuration files, captured credentials and confidential network information.

---

*This document summarises the software and tools covered in my four-week training at Sensation Software Solutions, Mohali. It is a student learning record and not a claim of professional certification or advanced proficiency in every listed tool.*
