# Lab 07: ARP Attacks

**Course:** Network Security and Defense
**Goal:** Poison a host's ARP cache with a forged ARP reply, then use ARP cache poisoning on both ends of a Telnet session to sit in the middle and modify traffic in transit.

This write-up documents the commands run and the results captured in the screenshots under `assets/`. The environment is based on the [SEED Labs ARP attack lab](https://seedsecuritylabs.org/Labs_20.04/Networking/ARP_Attack/).

## Objectives

1. Deploy the three-host Docker lab: Host A, Host B, and Host M, the attacker.
2. Inject a fake ARP entry into Host A's cache and confirm it with `arp -n` and tcpdump.
3. Point the fake entry at the attacker's own MAC address and see how Host A's behaviour changes.
4. Poison both Host A and Host B so their traffic flows through Host M.
5. Test the man-in-the-middle position with IP forwarding off and on, then intercept and modify a live Telnet session.
6. Optional Exercise IV, the same attack against Netcat, was not completed.

## Environment

Docker Compose built one bridge network, `10.9.0.0/24`, with three hosts:

| Host | Role | Address | MAC address |
|------|------|---------|-------------|
| Host A | Victim / Telnet client | 10.9.0.5 | `02:42:0a:09:00:05` |
| Host M | Attacker | 10.9.0.105 | `02:42:0a:09:00:69` |
| Host B | Victim / Telnet server | 10.9.0.6 | `02:42:0a:09:00:06` |

![Lab topology: Host A, Host M the attacker, and Host B on 10.9.0.0/24](./assets/02-network-topology.png)

## Exercise I: Environment Setup

Before the lab network was built, `ifconfig` on the SEED Ubuntu 20.04 VM showed `docker0`. The lab setup was downloaded from SEED Labs, extracted to the home folder as `lab7`, and the Python programs were moved into the shared `volumes/` sub-folder.

```bash
cd lab7
ls
dockps
docker-compose build
docker-compose up
docker ps
```

![ls output showing docker-compose.yml and volumes](./assets/01-lab-folder-contents.png)

![dockps run before the build](./assets/03-dockps-before-build.png)

![docker-compose build](./assets/04-docker-compose-build.png)

![docker-compose up bringing the three hosts up](./assets/05-docker-compose-up.png)

![docker ps listing the three running containers](./assets/06-docker-ps-containers.png)

## Exercise II: ARP Cache Poisoning

A shell was opened on each host with `docksh`, and the network configuration and ARP table were checked on all three. No traffic had been sent yet, so every ARP table was empty.

```bash
ifconfig
arp -n
```

![Host A ARP table, empty before any traffic](./assets/07-host-a-arp-table-empty.png)

![Host M ARP table, empty before any traffic](./assets/08-host-m-arp-table-empty.png)

![Host B ARP table, empty before any traffic](./assets/09-host-b-arp-table-empty.png)

tcpdump was started on the VM to watch the Docker network while the attack ran.

```bash
sudo tcpdump -i <docker-network-interface> -n
```

![tcpdump monitoring the Docker network](./assets/10-tcpdump-monitoring.png)

On Host M, `arp_request.py` sent a forged ARP reply to Host A, claiming that `10.9.0.99`, a host that does not exist, lives at MAC address `aa:bb:cc:dd:ee:ff`.

```bash
sudo python arp_request.py
```

![arp_request.py run on Host M](./assets/11-arp-request-attack-run.png)

Two pieces of evidence show the attack worked. Host A's ARP table now holds the fake entry, and tcpdump captured the forged ARP request and reply.

![Host A ARP table with the fake 10.9.0.99 entry at aa:bb:cc:dd:ee:ff](./assets/12-host-a-fake-arp-entry.png)

![tcpdump capturing the ARP request and reply](./assets/13-tcpdump-arp-request-reply.png)

Pinging the nonexistent `10.9.0.99` from Host A changed the ARP table again. The host is unreachable because it is fake, so no communication was ever established and the entry could not be confirmed.

```bash
ping 10.9.0.99
arp -n
```

![Pinging 10.9.0.99 from Host A and rechecking the ARP table](./assets/14-ping-nonexistent-host.png)

The program was then revised so the spoofed MAC address is Host M's real MAC, `02:42:0a:09:00:69`, and run again.

```python
MAC_spoofed = "02:42:0a:09:00:69"
```

![arp_request.py revised with Host M MAC address](./assets/15-arp-request-code-revised.png)

![arp_request.py run again on Host M](./assets/16-arp-request-rerun.png)

Host A's ARP table now maps the fake `10.9.0.99` to Host M's MAC address. Traffic Host A sends to that address will be delivered to the attacker.

![Host A ARP table, 10.9.0.99 now pointing at Host M](./assets/17-host-a-arp-entry-points-to-m.png)

Pinging Host M itself from Host A worked normally. The packets were transmitted successfully, because this time the MAC address in the cache belongs to a real, reachable host.

```bash
ping 10.9.0.105
```

![Ping from Host A to Host M succeeding](./assets/18-ping-host-m-from-a.png)

## Exercise III: MITM Attack on Telnet Using ARP Cache Poisoning

In this scenario the attacker poisons both Host A and Host B, so each believes Host M is the other. Traffic between them flows through Host M, which can change the content while forwarding it.

![MITM diagram: Telnet packet intercepted by M and its payload changed](./assets/19-mitm-telnet-diagram.png)

First, the ARP tables of all three hosts were reviewed.

![Host A ARP table before the MITM attack](./assets/20-host-a-arp-table-before-mitm.png)

![Host B ARP table before the MITM attack](./assets/21-host-b-arp-table-before-mitm.png)

![Host M ARP table before the MITM attack](./assets/22-host-m-arp-table-before-mitm.png)

On Host M, `arp_poisoning_mitm.py` sends ARP spoofing packets to both victims every five seconds, keeping their caches poisoned.

```bash
sudo python arp_poisoning_mitm.py
```

![arp_poisoning_mitm.py running on Host M](./assets/23-arp-poisoning-mitm-running.png)

Host A's table now shows Host B, `10.9.0.6`, at Host M's MAC address `02:42:0a:09:00:69`. Host B's table shows the mirror image for Host A.

![Host A poisoned ARP table, 10.9.0.6 at Host M MAC](./assets/24-host-a-poisoned-arp-table.png)

![Host B poisoned ARP table](./assets/25-host-b-poisoned-arp-table.png)

Host A and Host B then pinged each other. Host M redirected the requests between them, and both hosts kept assuming Host M's MAC address for each other, so the pings still got through while passing through the attacker.

![Ping between Host A and Host B through the attacker](./assets/26-ping-a-to-b-poisoned.png)

![Ping in the other direction, ARP tables rechecked](./assets/27-ping-b-to-a-poisoned.png)

IP forwarding was then turned off on Host M, so it would no longer forward the intercepted packets to their real destination.

```bash
sysctl net.ipv4.ip_forward=0
```

![IP forwarding turned off on Host M](./assets/28-ip-forwarding-off.png)

With forwarding off, the picture changed. Pinging `10.9.0.6` lost 53.3% of its packets, while pinging `10.9.0.5` still showed zero loss. The ARP tables now held the actual MAC addresses for Host A and Host B again, with Host M's MAC address retained alongside them.

![Ping with IP forwarding off, first host](./assets/29-ping-no-forwarding-a.png)

![Ping with IP forwarding off, second host](./assets/30-ping-no-forwarding-b.png)

![ARP table after the no-forwarding ping, first host](./assets/31-arp-table-after-no-forwarding-a.png)

![ARP table after the no-forwarding ping, second host](./assets/32-arp-table-after-no-forwarding-b.png)

IP forwarding was turned back on so Host M would forward traffic again, restoring the man-in-the-middle position.

```bash
sysctl net.ipv4.ip_forward=1
```

![IP forwarding turned back on Host M](./assets/33-ip-forwarding-on.png)

Host A then opened a Telnet session to Host B, logging in with the lab account.

```bash
telnet 10.9.0.6
```

![Telnet session from Host A to Host B](./assets/34-telnet-a-to-b.png)

On Host M, `mitm_tcp.py` was run to sniff the Telnet traffic between A and B and change its content. Every keystroke typed in the Telnet client triggers a TCP packet, and the program prints each one it intercepts.

```bash
sudo python mitm_tcp.py
```

![mitm_tcp.py started on Host M](./assets/35-mitm-tcp-started.png)

![mitm_tcp.py intercepting a Telnet keystroke packet](./assets/36-mitm-tcp-intercepting-telnet.png)

The `spoof` function is the core of the MITM script. It intercepts, modifies, and forwards TCP packets between Host A and Host B: it receives each packet captured by the sniffing function and uses if logic on the IP addresses to decide how to process it.

## Countermeasure

Static ARP tables are an effective countermeasure against ARP poisoning because they remove the opportunity for attackers to inject false information. ARP poisoning works because the ARP protocol has no authentication and relies on dynamically updated caches, so a host accepts forged replies without checking where they came from.

## Exercise IV: MITM Attack on Netcat (Optional)

This optional extra-credit exercise repeats Exercise III against Netcat instead of Telnet. It was not completed.

## Cleanup

The Docker network was torn down and the containers confirmed stopped.

```bash
docker-compose down
docker ps
```

![docker ps after teardown](./assets/37-docker-ps-after-teardown.png)

## Reflection

What stood out in this lab was how interactive it was compared with earlier labs. Knowing what to expect, and what to look for when each command ran, made the attack much easier to understand. The hardest part was tcpdump: the interface to listen on was not clearly specified, and working that out took time. A little more guidance on what to expect from each step would help, especially for students new to this material, since figuring everything out alone is difficult and slows the learning process down.

## Skills Demonstrated

- ARP cache inspection and manipulation with `arp -n`
- Forging ARP replies with Scapy-based Python scripts
- Packet capture and attack verification with tcpdump
- Man-in-the-middle positioning through two-way ARP cache poisoning
- Controlling packet flow with `sysctl net.ipv4.ip_forward`
- Intercepting and modifying live TCP traffic in a Telnet session
- Explaining ARP's lack of authentication and static ARP tables as a countermeasure
