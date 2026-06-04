# Cyber Security Internship - Task 4: Firewall Configuration

## Objective
Configure and test basic firewall rules to allow or block traffic using UFW on Kali Linux.

## Commands Used
1. `sudo apt install ufw -y` - Installed UFW.
2. `sudo ufw enable` - Activated the firewall.
3. `sudo ufw status verbose` - Checked current rules.
4. `sudo ufw deny 23/tcp` - Blocked inbound Telnet traffic.
5. `telnet localhost 23` - Tested the connection (resulted in timeout).
6. `sudo ufw allow 22/tcp` - Allowed inbound SSH traffic.
7. `sudo ufw delete deny 23/tcp` - Removed the Telnet block rule.

## How a Firewall Filters Traffic
A firewall acts as a digital bouncer. It inspects incoming and outgoing network packets and filters them based on a predefined set of rules (Access Control Lists). It looks at packet headers to determine the source IP, destination IP, protocol (TCP/UDP/ICMP), and port numbers, dropping or allowing traffic accordingly.

## Interview Questions

**1. What is a firewall?**
A network security system that monitors and controls incoming and outgoing network traffic based on predetermined security rules, establishing a barrier between a trusted internal network and an untrusted external network (like the Internet).

**2. Difference between stateful and stateless firewall?**
* **Stateless:** Inspects individual packets in isolation based on static rules (like port or IP). It has no memory of the connection.
* **Stateful:** Tracks the operating state and characteristics of network connections. It remembers if a packet is part of an established, ongoing session, making it much more secure against spoofing attacks.

**3. What are inbound and outbound rules?**
* **Inbound:** Rules controlling traffic attempting to enter your network/device from the outside.
* **Outbound:** Rules controlling traffic originating from your device heading out to another network.

**4. How does UFW simplify firewall management?**
It abstracts the complex syntax of `iptables` into simple, human-readable commands (like `ufw allow 22` instead of `iptables -A INPUT -p tcp --dport 22 -j ACCEPT`).

**5. Why block port 23 (Telnet)?**
Telnet is an obsolete protocol that sends all data, including authentication credentials, in clear text. It is highly susceptible to Man-in-the-Middle (MitM) and packet sniffing attacks.

**6. What are common firewall mistakes?**
* Allowing "Any to Any" rules (overly permissive).
* Forgetting to put specific rules above general rules (rule order matters).
* Locking oneself out of a remote server by forgetting to allow SSH (port 22) before enabling the firewall.

**7. How does a firewall improve network security?**
It reduces the attack surface by closing unnecessary ports, stops unauthorized external access, and can prevent compromised internal systems from calling back to attacker-controlled servers (Command and Control).

**8. What is NAT in firewalls?**
Network Address Translation (NAT) maps multiple private internal IP addresses to a single public IP address before packets leave the network. It conserves IPv4 addresses and adds a layer of security by hiding internal network architecture.
