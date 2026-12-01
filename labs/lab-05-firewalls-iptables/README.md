# Lab 05: Firewalls and iptables

**Course:** Network Security and Defense
**Goal:** Put a Linux router between two lab networks and use iptables to decide what is allowed to cross. Cover stateless filtering on INPUT and FORWARD, then connection tracking and a stateful TCP policy.

This write-up documents the commands run and the results captured in the screenshots under `assets/`. The environment is based on the [SEED Labs firewall lab](https://seedsecuritylabs.org/Labs_20.04/Files/Firewall/Firewall.pdf).

## Objectives

1. Deploy the two-subnet Docker lab: an external network, an internal network, and a router between them.
2. Read and flush iptables rules, then allow only ICMP echo to the router itself.
3. Filter forwarded ICMP so outside hosts can ping the router but not internal hosts.
4. Design stateless rules to protect internal telnet servers. This part was not completed.
5. Watch a TCP flow with `conntrack`.
6. Apply a stateful TCP policy and test it.
7. Rate limiting and load balancing were not attempted.

## Environment

Docker Compose built two bridge networks, `net-10.9.0.0` (`10.9.0.0/24`) and `net-192.168.60.0` (`192.168.60.0/24`). The containers that came up:

| Container | Role | Address |
|-----------|------|---------|
| `hostA-10.9.0.5` | External host | 10.9.0.5 |
| `seed-router` | Router between the two networks | 10.9.0.11 on the external side |
| `host1-192.168.60.5` | Internal host | 192.168.60.5 |
| `host2-192.168.60.6` | Internal host | 192.168.60.6 |
| `host3-192.168.60.7` | Internal host | 192.168.60.7 |

On the router, the interface toward `10.9.0.0/24` was recorded as `eth0`. The interface toward `192.168.60.0/24` was recorded as `eth1`. Before the lab network was built, `ifconfig` on the VM showed `docker0`.

```
        10.9.0.0/24                    192.168.60.0/24
   hostA-10.9.0.5                  host1-192.168.60.5
                                   host2-192.168.60.6
              seed-router          host3-192.168.60.7
           eth0          eth1
        10.9.0.11
```

## Exercise I: Environment Setup

The lab folder was extracted to `~/lab5`. It contained `docker-compose.yml`, plus `Files/`, `router/`, and `volumes/`.

![ls output showing docker-compose.yml, Files, router, and volumes](./assets/01-lab-folder-contents.png)

`dockps` showed no leftover containers. The router image is built locally (it installs `kmod` on top of `handsonsecurity/seed-ubuntu:large`). The hosts reuse that base image.

```bash
docker-compose build
docker-compose up
docker network ls
docker ps
```

![docker-compose build, including the router image step](./assets/02-docker-compose-build.png)

![docker-compose up creating both networks and five containers](./assets/03-docker-compose-up.png)

![docker network ls showing net-10.9.0.0 and net-192.168.60.0](./assets/04-docker-network-ls.png)

![docker ps showing the running lab containers](./assets/05-docker-ps.png)

## Exercise II: iptables Basics

Work from here is on `seed-router` (`b1777c499c99`), entered with `docksh b1`.

![shell on the router](./assets/06-shell-into-router.png)

`iptables -L` showed an empty filter table. INPUT, FORWARD, and OUTPUT all had policy ACCEPT and no rules.

![iptables -L with empty ACCEPT chains](./assets/07-iptables-list-empty.png)

```bash
iptables -F
iptables -t filter -L -n --line-numbers
```

The first listing attempt used `--kine-numbers` and failed with `unknown option`. The corrected command confirmed the filter table was still empty.

![iptables -F on the router](./assets/08-iptables-flush.png)

![filter table listed with line numbers, still empty](./assets/09-filter-table-line-numbers.png)

With no rules and INPUT set to ACCEPT, telnet from Host A (`10.9.0.5`) to the router (`10.9.0.11`) succeeded. That matches an empty INPUT chain whose policy is ACCEPT.

The next step was to allow only ICMP echo to the router, and drop everything else on INPUT and OUTPUT:

```bash
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
iptables -A OUTPUT -p icmp --icmp-type echo-reply -j ACCEPT
iptables -P OUTPUT DROP
iptables -P INPUT DROP
```

Two early attempts failed on syntax (`echo request` without the hyphen, and `-p icmp-type` instead of `-p icmp --icmp-type`). The corrected commands were then applied.

![ICMP allow rules and DROP policies, after the syntax errors](./assets/10-icmp-input-rules.png)

Telnet from Host A to the router did not connect after that. Only ICMP echo-request in and echo-reply out were accepted. Other input and output was dropped by the new policies.

Before the next exercise, the table was flushed and the policies restored:

```bash
iptables -F
iptables -P OUTPUT ACCEPT
iptables -P INPUT ACCEPT
```

![policies restored to ACCEPT](./assets/11-restore-default-policies.png)

## Exercise III: Protecting the Internal Network

Before any FORWARD rules, Host A could reach both the router and an internal host.

```bash
# on hostA-10.9.0.5
ping 10.9.0.11
ping 192.168.60.7
```

The ping to `10.9.0.11` finished 8 transmitted, 8 received, 0% loss. The ping to `192.168.60.7` was receiving replies (icmp_seq 1 through 4 visible in the capture).

![pings from Host A succeeding before the FORWARD rules](./assets/12-ping-before-forward-rules.png)

The FORWARD rules were then set on the router. Direction comes from the interface: `-i eth0` is traffic arriving from the external network, `-i eth1` is traffic arriving from the internal network.

```bash
iptables -A FORWARD -i eth0 -p icmp --icmp-type echo-request -j DROP
iptables -A FORWARD -i eth1 -p icmp --icmp-type echo-request -j ACCEPT
iptables -A FORWARD -p icmp --icmp-type echo-reply -j ACCEPT
iptables -P FORWARD DROP
```

![FORWARD rules on the router](./assets/13-forward-icmp-rules.png)

The same pings from Host A, after the rules:

![ping to the router still works, ping to 192.168.60.7 does not](./assets/14-ping-after-forward-rules.png)

| Target | Result |
|--------|--------|
| Router `10.9.0.11` | 5 transmitted, 5 received, 0% loss |
| Internal host `192.168.60.7` | 73 transmitted, 0 received, 100% loss |

Outside hosts could still ping the router. They could not ping the internal host. That is what these rules are for: drop echo-request that arrives on `eth0` (outside toward inside), accept echo-request that arrives on `eth1` (inside toward outside), accept echo-reply either way, and drop every other forwarded packet.

The table was flushed and FORWARD restored to ACCEPT before the next exercise.

```bash
iptables -F
iptables -P OUTPUT ACCEPT
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
```

![FORWARD policy restored to ACCEPT](./assets/15-restore-after-forward-rules.png)

## Exercise IV: Protecting an Internal Server

This exercise asked for a stateless rule set on the router FORWARD chain, at least five rules, with a written explanation of which goal each rule covers. The goals were:

- Internal hosts run telnet on port 23.
- Outside hosts may reach telnet only on `192.168.60.5`, not on the other internal hosts.
- Outside hosts may not reach other internal servers.
- Internal hosts may reach internal servers.
- Internal hosts may not reach external servers.

**This part was not completed.** The written answer in the lab report was left blank. No finished set of five rules, and no per-rule explanation, was submitted.

The screenshot from that step is an incomplete trial on the router, not a completed design. The commands used `192.168.0.0/24` and `192.168.0.5`, not the lab network `192.168.60.0/24`. Several lines failed (`Bad argument`, `event not found` on an unquoted `!`). The trial was then flushed. Those commands are not a solution, and this write-up does not fill in the missing rules.

![incomplete rule trial, then errors](./assets/16-incomplete-stateless-attempt.png)

![flush and ACCEPT policies after the incomplete trial](./assets/17-flush-after-incomplete-attempt.png)

## Exercise V: Connection Tracking

`conntrack -L` on the router did not show an empty table. One flow was already there: an ESTABLISHED telnet session from `10.9.0.5:48082` to `10.9.0.11:23`, marked ASSURED.

```bash
conntrack -L
```

![conntrack showing the existing telnet flow](./assets/18-conntrack-existing-telnet.png)

A netcat listener was started on the internal host `192.168.60.5` (`c4a54de723a7`). The first `docksh` attempt used the wrong id prefix (`0e`) and failed with `No such container`.

```bash
# on host1-192.168.60.5
nc -l 9090
```

![netcat listening on port 9090](./assets/19-netcat-listener.png)

A second `conntrack -L` on the router, taken while that listener was waiting, still showed only the same telnet flow. The timeout had dropped from 425397 to 424912. No new flow for port 9090 was listed yet.

![conntrack still showing only the telnet flow](./assets/20-conntrack-still-telnet.png)

From Host A, a client was pointed at that listener:

```bash
# on hostA-10.9.0.5
nc 192.168.60.5 9090
```

![netcat client from Host A](./assets/21-netcat-client.png)

The next `conntrack -L` showed two flows:

| State | Flow |
|-------|------|
| TIME_WAIT (timeout 71) | `10.9.0.5:48556` to `192.168.60.5:9090`, ASSURED |
| ESTABLISHED (timeout 431373) | `10.9.0.5:48082` to `10.9.0.11:23`, ASSURED |

The netcat flow was already in TIME_WAIT when this listing was taken, so the capture shows the connection after it had closed, not while it was still ESTABLISHED. The older telnet flow was still ESTABLISHED.

![conntrack after the netcat session](./assets/22-conntrack-after-netcat.png)

Both netcat processes were then stopped with Ctrl+C.

## Exercise VI: Stateful Firewall

These rules were run on the router. They are the rules from the lab instructions, not a new design.

```bash
iptables -A FORWARD -i eth0 -d 192.168.60.5 -p tcp --dport 23 --syn -j ACCEPT
iptables -A FORWARD -i eth1 -p tcp --syn -j ACCEPT
iptables -A FORWARD -p tcp -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -p tcp -j DROP
iptables -P FORWARD ACCEPT
```

Written explanation of each rule, from the lab report:

1. Append to FORWARD, match interface `eth0`, destination `192.168.60.5`, TCP, destination port 23, and the SYN flag, then ACCEPT. The report describes this as allowing external telnet to that internal host. (The written note said `192.168.0.5`. The command that was run, shown below, uses `192.168.60.5`.)
2. Accept TCP SYN packets that arrive on `eth1`. The report describes this as the rule for internal outbound connections.
3. Accept TCP packets whose conntrack state is RELATED or ESTABLISHED.
4. Drop every other TCP packet on FORWARD.
5. Set the FORWARD policy to ACCEPT. The report describes this as overriding the default policy. The DROP rule above it still matches other TCP before the policy is consulted.

Two tests were captured.

From Host A (`7db6552f797b`, `hostA-10.9.0.5`):

```bash
telnet 192.168.60.5 23
# telnet: Unable to connect to remote host: Connection timed out
```

![telnet from Host A to 192.168.60.5:23 timing out](./assets/23-telnet-from-hosta-timed-out.png)

That is the opposite of what the first rule is written to allow. The lab report records the failure. The capture does not show a follow-up test that got external telnet through.

The second capture is the rule set being entered on the router, then telnet run on the router itself:

```bash
# on seed-router
telnet 192.168.60.5 23
# Connected to 192.168.60.5.
```

![stateful rules entered on the router, then telnet from the router](./assets/24-stateful-rules-and-router-telnet.png)

That connection reached the login prompt on `c4a54de723a7` (`host1-192.168.60.5`). It was started on the router, so it does not by itself show forwarded traffic from another internal host. The lab report described this second test as a connection from an internal host. The screenshot shows the command on `seed-router`.

## Exercise VII: Rate Limiting and Load Balancing

**Not attempted.** The lab report has no rules, no commands, and no screenshots for the optional rate-limiting and load-balancing tasks. The reflection names those tasks as the hard part of the lab. They are not presented here as done.

## Cleanup

```bash
docker-compose down
docker ps
```

`docker-compose down` stopped and removed `hostA-10.9.0.5`, `host1-192.168.60.5`, `host2-192.168.60.6`, `host3-192.168.60.7`, and `seed-router`, then removed `net-10.9.0.0` and `net-192.168.60.0`. `docker ps` was empty after that.

![docker ps after teardown](./assets/25-docker-ps-after-teardown.png)

## Takeaways

- An empty iptables table is not a locked-down host. With policy ACCEPT, telnet to the router worked until INPUT and OUTPUT were set to DROP and only ICMP echo was allowed back in.
- FORWARD is where the router protects the network behind it. After the ICMP rules, Host A could still ping `10.9.0.11` and could not ping `192.168.60.7` (100% loss).
- Small syntax errors stop a rule from loading at all: a missing hyphen in an ICMP type, a doubled command name, and an unquoted `!` each failed before any policy changed.
- `conntrack` shows state the packet filter can later match on. In this run the table was not empty at the start, and the netcat flow was already TIME_WAIT by the time it was listed.
- The stateless server-protection design was left blank. The stateful test that was captured did not fully match the written description: external telnet to `192.168.60.5` timed out, and the successful telnet in the second screenshot was run on the router.

## Acknowledgments

The environment and tasks are adopted from the SEED Labs 2.0 firewall lab (see the [lab PDF](https://seedsecuritylabs.org/Labs_20.04/Files/Firewall/Firewall.pdf)). The lab work, observations, and write-ups are my own.
