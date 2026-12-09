# Lab 06: Virtual Private Networks

**Course:** Network Security and Defense
**Goal:** Build a TUN interface on a lab host, then stand up a one-way VPN client and server so traffic from the external subnet can be encapsulated toward the internal subnet.

This write-up documents the commands run and the results captured in the screenshots under `assets/`. The environment is based on the [SEED Labs VPN tunnel lab](https://seedsecuritylabs.org/Labs_20.04/Networking/VPN_Tunnel/).

## Objectives

1. Deploy the two-subnet Docker lab: an external host, a VPN server/router, and internal hosts.
2. Confirm which pairs can already ping, and which cannot.
3. Create a TUN interface on the external host and see which packets the interface receives.
4. Run the VPN server and VPN client, and check whether a ping crosses the tunnel.
5. Make the tunnel bi-directional. This part was not completed.

## Environment

Docker Compose built two bridge networks, `net-10.9.0.0` (`10.9.0.0/24`) and `net-192.168.60.0` (`192.168.60.0/24`). The containers that came up:

| Container | Role | Address |
|-----------|------|---------|
| `client-10.9.0.5` | Host U, VPN client | 10.9.0.5 |
| `server-router` | VPN server / router | 10.9.0.11 on the external side |
| `host-192.168.60.5` | Host V | 192.168.60.5 |
| `host-192.168.60.6` | Internal host | 192.168.60.6 |

Before the lab network was built, `ifconfig` on the VM showed `docker0`. The lab folder also contained `docker-compose2.yml` as well as `docker-compose.yml`. The commands below used `docker-compose.yml`.

```
        10.9.0.0/24                         192.168.60.0/24
   client-10.9.0.5 (Host U)            host-192.168.60.5 (Host V)
                                       host-192.168.60.6
              server-router
           10.9.0.11        192.168.60.0/24 on eth1
```

## Exercise I: Environment Setup

The lab folder was extracted to `~/lab6`.

![ls output showing docker-compose.yml, docker-compose2.yml, and volumes](./assets/01-lab-folder-contents.png)

`dockps` was run before the build. That screenshot shows the command, not a container list.

![dockps typed before the build](./assets/02-dockps-before-build.png)

```bash
docker-compose build
docker-compose up
dockps
```

The build skipped `VPN_Client`, `Host1`, `Host2`, and `Router` because those images were already present.

![docker-compose build skipping existing images](./assets/03-docker-compose-build.png)

![docker-compose up creating both networks and four containers](./assets/04-docker-compose-up.png)

![dockps listing server-router, client-10.9.0.5, and the two internal hosts](./assets/05-dockps-containers.png)

## Exercise II: TUN Interface and VPN Client

Three shells were used: Host U (`2121a073c399`, `client-10.9.0.5`), the VPN server (`4509dbf999a6`, `server-router`), and Host V (`192.168.60.5`).

Before any tunnel, the three required checks:

| From | To | Result |
|------|----|--------|
| Host U | VPN server `10.9.0.11` | 5 transmitted, 5 received, 0% loss |
| VPN server | Host V `192.168.60.5` | 4 transmitted, 4 received, 0% loss |
| Host U | Host V `192.168.60.5` | 61 transmitted, 0 received, 100% loss |

![ping from Host U to the VPN server](./assets/06-ping-server-from-host-u.png)

![ping from the VPN server to Host V](./assets/07-ping-host-v-from-server.png)

![ping from Host U to Host V, 100 percent loss](./assets/08-ping-host-v-from-host-u-fails.png)

Host U could reach the server. The server could reach Host V. Host U could not reach Host V. That is the gap the tunnel is meant to cross.

On Host U, the shared `volumes/` folder listed `tun.py`. The program that was run was `tun-all.py`.

![ls in volumes showing tun.py](./assets/09-volumes-listing.png)

`ifconfig` before the program showed only `eth0` (`10.9.0.5`) and `lo`.

![ifconfig on Host U before the TUN program](./assets/10-ifconfig-before-tun.png)

```bash
python3 tun-all.py
```

The program printed `Interface Name: tun0` and waited.

![tun-all.py reporting tun0](./assets/11-tun-all-started.png)

A second shell on Host U then showed three interfaces. The new one was `tun0`, address `192.168.53.99/24`. That matches the address the lab report says is set in `tun-all.py`.

![ifconfig showing tun0 at 192.168.53.99](./assets/12-ifconfig-with-tun0.png)

```bash
route -n
```

| Destination | Interface |
|-------------|-----------|
| `0.0.0.0` via `10.9.0.1` | `eth0` |
| `10.9.0.0/24` | `eth0` |
| `192.168.53.0/24` | `tun0` |

A packet to `192.168.53.88` matches `192.168.53.0/24`, so it goes out `tun0`, not `eth0`.

![route -n with 192.168.53.0/24 on tun0](./assets/13-route-tun0.png)

The lab report records two ping results from Host U after `tun0` was up:

- Ping to `192.168.60.5`: no response. Host U is on the external network and still had no route into `192.168.60.0/24`.
- Ping to `192.168.53.88`: a response. That address is on the `tun0` route, not a host in the Docker network.

The `tun-all.py` window printed the packets it read from the interface. The captured lines are echo-requests, not echo-replies:

```
IP / ICMP 192.168.53.99 > 192.168.53.88 echo-request 0 / Raw
```

![tun-all.py printing echo-requests to 192.168.53.88](./assets/14-tun-all-echo-requests.png)

A later Host U screenshot, taken after the client route was in place, shows the ping to `192.168.53.88` finishing 5 transmitted, 5 received, 0% loss. That capture is in Exercise III, because the routing table in the same screenshot already includes `192.168.60.0/24` via `tun0`.

`tun-all.py` was then stopped with Ctrl+C.

## Exercise III: VPN Server and Client

On the VPN server, in `volumes/`:

```bash
python3 tun_server.py
```

It printed `Interface Name: tun0` and waited.

![tun_server.py reporting tun0](./assets/15-tun-server-started.png)

A second shell on the server showed `tun0` at `192.168.53.1/24`. `route -n` then had four routes:

| Destination | Interface |
|-------------|-----------|
| `0.0.0.0` via `10.9.0.1` | `eth0` |
| `10.9.0.0/24` | `eth0` |
| `192.168.53.0/24` | `tun0` |
| `192.168.60.0/24` | `eth1` |

![server ifconfig tail and route -n](./assets/16-server-route.png)

On Host U, `tun_client.py` was started after `tun-all.py` was stopped. It also printed `Interface Name: tun0` and waited.

![tun-all.py stopped, then tun_client.py started](./assets/17-tun-client-started.png)

The client routing table, captured on Host U:

| Destination | Interface |
|-------------|-----------|
| `0.0.0.0` via `10.9.0.1` | `eth0` |
| `10.9.0.0/24` | `eth0` |
| `192.168.53.0/24` | `tun0` |
| `192.168.60.0/24` | `tun0` |

The same screenshot shows the ping to `192.168.53.88` completing with 0% loss (5 transmitted, 5 received).

![ping to 192.168.53.88 succeeding, and the client route including 192.168.60.0/24 on tun0](./assets/18-ping-tun-address-and-client-route.png)

Host U then pinged Host V again:

```bash
ping 192.168.60.5
```

21 packets transmitted, 0 received, 100% packet loss. The route was in place. The ping still got no replies.

![ping from Host U to 192.168.60.5 after the client route, 100 percent loss](./assets/19-ping-host-v-after-tunnel.png)

The two program windows did show the ICMP requests entering the tunnel.

VPN server (`tun_server.py`), repeated for each packet:

```
10.9.0.5:34285 --> 0.0.0.0:9090
   Inside: 192.168.53.99 --> 192.168.60.5
```

![server log of encapsulated packets](./assets/20-server-tunnel-logs.png)

VPN client (`tun_client.py`):

```
IP / ICMP 192.168.53.99 > 192.168.60.5 echo-request 0 / Raw
```

![client log of echo-requests toward 192.168.60.5](./assets/21-client-tunnel-logs.png)

So the client encapsulated echo-requests from `192.168.53.99` to `192.168.60.5`, and the server printed those inner addresses. The ping on Host U still reported 100% loss. This write-up does not treat that ping as successful.

## Exercise IV: Bi-directional VPN

**This part was not completed.** The lab asked for modified `tun_server.py` and `tun_client.py`, plus evidence that a ping works in both directions. The written answer is blank. No modified programs and no screenshots of a working reverse ping were submitted.

The reflection says the code was modified, but it did not work as expected. That attempt is not shown here, and it is not presented as a working bi-directional VPN.

## Cleanup

```bash
docker-compose down
docker ps
```

`docker-compose down` stopped and removed `server-router`, `client-10.9.0.5`, `host-192.168.60.5`, and `host-192.168.60.6`, then removed `net-10.9.0.0` and `net-192.168.60.0`. `docker ps` was empty after that.

![docker ps after teardown](./assets/22-docker-ps-after-teardown.png)

## Takeaways

- Before the tunnel, the split was exactly as expected: Host U reached `10.9.0.11`, the server reached `192.168.60.5`, and Host U to Host V was 100% loss.
- `tun0` is a real interface once the program creates it. On Host U it came up as `192.168.53.99`, and `192.168.53.0/24` was routed there. A ping to `192.168.53.88` got replies. A ping to `192.168.60.5` did not, until a route for that subnet existed.
- After `tun_client.py`, Host U did have `192.168.60.0/24` via `tun0`. The server log shows the inner packets (`192.168.53.99` to `192.168.60.5`) arriving inside UDP to port 9090. The ping still finished 21 transmitted, 0 received. Encapsulation of the request is not the same as a completed round trip.
- The bi-directional change was left without evidence. The one-way setup in this lab is what the screenshots support.

## Acknowledgments

The environment and tasks are adopted from the SEED Labs 2.0 VPN tunnel lab (see the [lab page](https://seedsecuritylabs.org/Labs_20.04/Networking/VPN_Tunnel/)). The lab work, observations, and write-ups are my own.
