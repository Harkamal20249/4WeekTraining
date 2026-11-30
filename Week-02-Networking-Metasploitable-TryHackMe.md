# Week 2 – Networking Fundamentals, Metasploitable 2 and TryHackMe

**Training Organisation:** Sensation Software Solutions, Mohali  
**Student:** Harkamalpreet Kaur  
**Branch:** Computer Science and Engineering (CSE)  
**Branch Roll Number:** 2415097  
**University Roll Number:** 243497  
**Training Domain:** Cybersecurity

---

## Weekly Introduction

During the second week of my cybersecurity industrial training, I studied important networking fundamentals and explored cybersecurity learning environments. The topics included IPv4 and IPv6 addressing, traditional IPv4 address classes, MAC addresses and the OSI model.

I was also introduced to Metasploitable 2, the Metasploit Framework, the TryHackMe learning platform and OpenVPN connectivity.

## 1. IPv4 Addressing

IPv4 stands for Internet Protocol version 4. It uses a 32-bit address, generally represented as four decimal numbers separated by dots.

Example:

```text
192.168.1.10
```

I learned that an IP address is used to identify a device or network interface for communication over an IP network.

## 2. IPv4 Address Classes

I studied the traditional IPv4 address classes and their general ranges.

| Class | First-octet range | Traditional purpose |
|---|---:|---|
| Class A | 1–126 | Large networks |
| Class B | 128–191 | Medium-sized networks |
| Class C | 192–223 | Smaller networks |
| Class D | 224–239 | Multicasting |
| Class E | 240–255 | Experimental/reserved |

This was an introduction to classful addressing. Modern networks generally use CIDR and subnet masks rather than relying on the old class-based system.

## 3. IPv6 Addressing

IPv6 stands for Internet Protocol version 6. It uses 128-bit addresses and provides a much larger address space than IPv4.

Example:

```text
2001:db8::1
```

I learned that IPv6 addresses are written using hexadecimal values separated by colons.

## 4. MAC Address

A MAC (Media Access Control) address is a link-layer address associated with a network interface. It is used for communication within a local network.

Example format:

```text
00:1A:2B:3C:4D:5E
```

I learned the basic difference between an IP address and a MAC address:

- An IP address is a logical address used at the network layer.
- A MAC address is used at the data-link layer for local network communication.

## 5. OSI Model

I studied the seven layers of the OSI reference model and their basic functions.

| Layer | Name | Main function |
|---:|---|---|
| 7 | Application | Provides network services to applications |
| 6 | Presentation | Handles data representation and formatting |
| 5 | Session | Manages communication sessions |
| 4 | Transport | Supports end-to-end data transport |
| 3 | Network | Handles logical addressing and routing |
| 2 | Data Link | Handles frames and MAC addressing |
| 1 | Physical | Transmits raw bits over a physical medium |

The OSI model helped me understand how communication in a network can be divided into different layers.

## 6. Introduction to Metasploitable 2

I was introduced to Metasploitable 2, an intentionally vulnerable virtual machine designed for cybersecurity training and lab practice.

It is used as a target system in a controlled environment so that learners can understand security weaknesses without testing real production systems.

## 7. Introduction to Metasploit Framework

I learned about the Metasploit Framework and its role in security testing. It provides a structured environment for working with modules used in penetration testing and vulnerability validation.

The framework should be used only in authorised labs or on systems for which permission has been granted.

## 8. TryHackMe Learning Platform

I explored TryHackMe, an online platform that provides guided cybersecurity learning rooms and practical exercises.

The platform helps learners understand security concepts through structured activities and lab-based practice.

## 9. OpenVPN

I learned about OpenVPN in connection with TryHackMe. A VPN connection can provide access to a private training network so that a learner's computer can communicate with the assigned lab environment.

I was introduced to the purpose of using an OpenVPN client and a VPN configuration file to establish the connection.

**Security note:** VPN configuration files may contain sensitive information. They should not be uploaded to a public GitHub repository.

## Learning Outcomes

By the end of Week 2, I had:

- Learned the basic concepts of IPv4 and IPv6.
- Studied the traditional IPv4 address classes.
- Understood the purpose of a MAC address.
- Learned the seven layers of the OSI model.
- Been introduced to Metasploitable 2 as a controlled practice machine.
- Learned the basic purpose of the Metasploit Framework.
- Explored TryHackMe as a cybersecurity learning platform.
- Understood the role of OpenVPN in connecting to a private training lab.

## Challenges and Practice

During this week, I focused on understanding networking terminology and how different network concepts relate to each other. I also explored the purpose of virtual lab machines and VPN connectivity for cybersecurity learning.

Add any specific connection issues or practical difficulties here if you recorded them during training.

## Screenshots to Add

Add your own screenshots in the repository's `Screenshots/Week-02/` folder.

Suggested screenshots:

1. IPv4 and IPv6 address examples or notes.
2. IPv4 address classes.
3. MAC address information from a lab system.
4. OSI seven-layer model diagram.
5. Metasploitable 2 virtual machine.
6. TryHackMe learning page or room.
7. OpenVPN connected status (hide configuration details, keys and credentials).

## Weekly Summary

The second week helped me build a foundation in computer networking and cybersecurity lab environments. I studied IP addressing, MAC addresses and the OSI model, and explored Metasploitable 2 and the Metasploit Framework. I also became familiar with TryHackMe and learned how OpenVPN can be used to connect to a private training environment.

---

*This diary entry is based on the Week 2 topics shared for this training. Add exact room names, commands, screenshots and practical results only when they match the activities actually completed. All security testing must be performed in authorised environments.*
