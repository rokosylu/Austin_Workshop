# Lab Reference

Everything you need to find and log in to the lab in one place. Keep this page open while you work.
If the SecureCRT script from [Lab Access](LAB-ACCESS.md) does not work, use [Connect without the script](#connect-without-the-script).

## CML Access

The lab runs in Cisco Modeling Labs (CML). Open it in a web browser to see the topology and the state of each device.

| What | Value |
|---|---|
| Address | [https://198.18.134.1/login](https://198.18.134.1/login) |
| Username | `admin` |
| Password | `C1sco12345` |

You must be connected to the VPN first. Your browser may warn about the certificate, because the address is an IP number; this is expected in the lab.

## Logins

| What | Value |
|---|---|
| Username (every router and host) | `cisco` |
| Password (every router and host) | `cisco` |
| Connection | SSH, port 22 |
| VPN | `dcloud-rtp-anyconnect.cisco.com`, group **Anyconnect-to-dCloud** (username and password are on your credential sheet) |

You must be connected to the VPN before any device answers.

## Devices

The management address ends in the device number: R3 is `198.18.1.13`, alpine-3 is `198.18.1.23`.

### Routers (Cisco IOS XR 25.1.1)

| Router | Management IP | Loopback0 | Prefix-SID label | Host on its Gi0/0/0/5 |
|---|---|---|---|---|
| R1 | `198.18.1.11` | `1.1.1.1/32` | 16001 | alpine-1 |
| R2 | `198.18.1.12` | `2.2.2.2/32` | 16002 | alpine-2 |
| R3 | `198.18.1.13` | `3.3.3.3/32` | 16003 | alpine-3 |
| R4 | `198.18.1.14` | `4.4.4.4/32` | 16004 | alpine-4 |
| R5 | `198.18.1.15` | `5.5.5.5/32` | 16005 | alpine-5 |
| R6 | `198.18.1.16` | `6.6.6.6/32` | 16006 | alpine-6 |

- The management interface is in the `management` VRF. You log in to it, and you never configure it in these tasks.
- The Prefix-SID label is **16000 + the router number** (index = router number, from the default SRGB 16000 to 23999).
- The diagram label `G0/N` means `GigabitEthernet0/0/0/N`.
- **R2 to R6 are already configured.** R1 starts with its ports shut and no configuration. You build it in Tasks 1 to 3.

### Hosts (Linux, Alpine)

| Host | Management IP | Connected to | Data address (eth1) | Static routes (already set) |
|---|---|---|---|---|
| alpine-1 | `198.18.1.21` | R1 Gi0/0/0/5 | `172.16.1.1/24` | none |
| alpine-2 | `198.18.1.22` | R2 Gi0/0/0/5 | `eth1.10` `192.168.10.2/24` | 192.168.11.0/24 and 192.168.12.0/24 via 192.168.10.3 |
| alpine-3 | `198.18.1.23` | R3 Gi0/0/0/5 | `eth1.10` `192.168.10.3/24`, `eth1.11` `192.168.11.3/24` | 192.168.12.0/24 via 192.168.11.5 |
| alpine-4 | `198.18.1.24` | R4 Gi0/0/0/5 | `172.16.1.4/24` | none |
| alpine-5 | `198.18.1.25` | R5 Gi0/0/0/5 | `eth1.11` `192.168.11.5/24`, `eth1.12` `192.168.12.5/24` | 192.168.10.0/24 via 192.168.11.3 |
| alpine-6 | `198.18.1.26` | R6 Gi0/0/0/5 | `eth1.12` `192.168.12.6/24` | 192.168.10.0/24 and 192.168.11.0/24 via 192.168.12.5 |

- Every host's management address (`eth0`) is `198.18.1.2X/24`, gateway `198.18.1.1`.
- `eth1.10`, `eth1.11` and `eth1.12` are VLAN 10, 11 and 12 on `eth1`.
- alpine-3 and alpine-5 have IP forwarding on, so they act as routers between the VLANs in Task 4.
- The hosts keep these settings. You do not need to change anything on them.

## Core links

All core links are `/31`. The addresses follow one rule: **`10.<lower router>.<higher router>.x`**, where the lower-numbered router
gets the even address. You will see this when you configure R1 in Task 2.

| Link | One end | Other end | Subnet |
|---|---|---|---|
| R1 to R2 | R1 Gi0/0/0/0 `10.1.2.0` | R2 Gi0/0/0/0 `10.1.2.1` | `10.1.2.0/31` |
| R2 to R3 | R2 Gi0/0/0/1 `10.2.3.0` | R3 Gi0/0/0/0 `10.2.3.1` | `10.2.3.0/31` |
| R3 to R4 | R3 Gi0/0/0/1 `10.3.4.0` | R4 Gi0/0/0/0 `10.3.4.1` | `10.3.4.0/31` |
| R4 to R5 | R4 Gi0/0/0/1 `10.4.5.0` | R5 Gi0/0/0/0 `10.4.5.1` | `10.4.5.0/31` |
| R5 to R6 | R5 Gi0/0/0/1 `10.5.6.0` | R6 Gi0/0/0/0 `10.5.6.1` | `10.5.6.0/31` |
| R2 to R5 | R2 Gi0/0/0/2 `10.2.5.0` | R5 Gi0/0/0/2 `10.2.5.1` | `10.2.5.0/31` |
| R1 to R6 | R1 Gi0/0/0/1 `10.1.6.0` | R6 Gi0/0/0/1 `10.1.6.1` | `10.1.6.0/31` |

The Gi0/0/0/5 port on each router faces its host. It carries Layer 2 traffic only, so it has **no IP address**.

## Routing and signaling

| Item | Value |
|---|---|
| IGP | OSPF process `1`, area `0`, point-to-point on the core links |
| Router-ID | the Loopback0 address |
| Transport | SR-MPLS (segment routing), with TI-LFA fast reroute |
| Pseudowire signaling | targeted LDP between loopbacks (not on the core interfaces) |

## Pseudowires you build

| PW | Type | Between | Port | pw-id | Hosts and subnet | Task |
|---|---|---|---|---|---|---|
| PW1 | Port-based | R1 and R4 | Gi0/0/0/5 | `100` | alpine-1 and alpine-4, `172.16.1.0/24` | [3](TASK3.md) |
| PW2 | VLAN-based | R2 and R3 | Gi0/0/0/5.10 | `10` | VLAN 10, `192.168.10.0/24` | [4](TASK4.md) |
| PW3 | VLAN-based | R3 and R5 | Gi0/0/0/5.11 | `11` | VLAN 11, `192.168.11.0/24` | [4](TASK4.md) |
| PW4 | VLAN-based | R5 and R6 | Gi0/0/0/5.12 | `12` | VLAN 12, `192.168.12.0/24` | [4](TASK4.md) |

The pw-id must be the **same on both ends**. In Task 4, alpine-2 reaches alpine-6 through all three VLAN pseudowires, with
alpine-3 and alpine-5 routing between them.

## Which devices each task uses

| Task | You work on | Hosts used |
|---|---|---|
| [1 - XR Basics](TASK1.md) | R1 | none |
| [2 - Underlay](TASK2.md) | R1 (look at R2 if you want to compare) | none |
| [3 - Port-Based PW](TASK3.md) | R1 and R4 | alpine-1, alpine-4 |
| [4 - VLAN-Based PWs](TASK4.md) | R2, R3, R5, R6 | alpine-2, 3, 5, 6 |

## Connect without the script

If `Create-Sessions.py` does not work, you can still reach every device.

**In SecureCRT:** **File > Quick Connect...**, then set Protocol to **SSH2**, Hostname to the device's management IP (from the
tables above), Port `22`, Username `cisco`, and click **Connect**. Enter `cisco` when asked for the password.

**From a terminal** (Terminal on a Mac, or PowerShell on Windows):

```
ssh cisco@198.18.1.11
```

Use the management IP of the device you want. Answer `yes` if asked about the host key, then enter the password `cisco`.

!!! tip ""
    **First attempt failed or dropped?** The routers sometimes reset the very first SSH connection while they are busy. Connect again.
    If it still fails, check that the VPN is connected, then try `ping 198.18.1.11`.

Check you are on the right device by looking at the prompt: routers show `RP/0/RP0/CPU0:R1#`, and on a host the `hostname` command
prints `alpine-1`.
