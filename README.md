# Network Security & Defense — Lab Portfolio

Hands-on lab work from a graduate **Network Security and Defense** course (Pace University). Each lab lives in its own folder under [`labs/`](./labs) with a full write-up: objectives, environment, step-by-step commands, observed results, and evidence screenshots.

All exercises were performed in virtual machines set up for coursework. Labs 01–07 are included so far.

## Labs

| # | Lab | Focus | Status |
|---|-----|-------|--------|
| 1 | [VM Environment Setup](./labs/lab-01-vm-environment-setup) | VirtualBox, SEED Ubuntu VM, Linux fundamentals | Done |
| 2 | [Docker Network Environment](./labs/lab-02-docker-network-environment) | Docker Compose, container networking, nmap scanning | Done |
| 3 | [Packet Sniffing and Spoofing](./labs/lab-03-packet-sniffing-and-spoofing) | Wireshark, Scapy, ICMP/UDP spoofing | Done |
| 4 | [TCP Attacks](./labs/lab-04-tcp-attacks) | SYN flooding, TCP resets, session hijacking | Done |
| 5 | [Firewalls and iptables](./labs/lab-05-firewalls-iptables) | iptables, stateless and stateful filtering, conntrack | Done |
| 6 | [Virtual Private Networks](./labs/lab-06-virtual-private-networks) | TUN interfaces, VPN client and server, tunnel routing | Done |
| 7 | [ARP Attacks](./labs/lab-07-arp-attacks) | ARP cache poisoning, MITM on Telnet, tcpdump | Done |

## Environment

- **Host OS:** macOS Monterey 12.7.6 (MacBook Air 13-inch, 2017 — 1.8 GHz Dual-Core Intel Core i5, 8 GB DDR3)
- **Hypervisor:** Oracle VirtualBox + Extension Pack
- **Lab VM:** pre-built SEED Ubuntu 20.04 VM from the [SEED Labs](https://seedsecuritylabs.org/) project

## Skills Demonstrated

- Virtualization basics for security lab environments
- Linux command-line fundamentals (`bash`, navigation, file management)
- Docker containers and multi-host lab networks with Docker Compose
- Network reconnaissance with nmap (host discovery, open-port scanning)
- Packet capture and analysis with Wireshark
- Packet crafting, sniffing, and spoofing with Scapy (Python)
- TCP attacks and defenses (SYN floods, resets, session hijacking, kernel tuning with sysctl)
- Linux firewalls with iptables (filter table, INPUT and FORWARD, stateful matching with conntrack)
- VPN tunnels with TUN interfaces (routing and encapsulation between lab subnets)
- ARP cache poisoning and man-in-the-middle attacks (forged ARP replies, IP forwarding control, Telnet interception)
- Network interface inspection and IP addressing (`ifconfig`)
- Documenting technical work with reproducible commands and evidence

## Repository Structure

```
network-security-defense-labs/
├── README.md                          # You are here
└── labs/
    ├── lab-01-vm-environment-setup/
    │   ├── README.md                  # Full lab write-up
    │   └── assets/                    # Evidence screenshots
    └── lab-02-docker-network-environment/
        ├── README.md                  # Full lab write-up
        └── assets/                    # Evidence screenshots
    └── lab-03-packet-sniffing-and-spoofing/
        ├── README.md                  # Full lab write-up
        └── assets/                    # Evidence screenshots
    └── lab-04-tcp-attacks/
        ├── README.md                  # Full lab write-up
        └── assets/                    # Evidence screenshots
    └── lab-05-firewalls-iptables/
        ├── README.md                  # Full lab write-up
        └── assets/                    # Evidence screenshots
    └── lab-06-virtual-private-networks/
        ├── README.md                  # Full lab write-up
        └── assets/                    # Evidence screenshots
    └── lab-07-arp-attacks/
        ├── README.md                  # Full lab write-up
        └── assets/                    # Evidence screenshots
```

## Acknowledgments

Labs are built on the [SEED Labs](https://seedsecuritylabs.org/) project, used in coursework at Pace University. The lab work, observations, and write-ups are my own.
