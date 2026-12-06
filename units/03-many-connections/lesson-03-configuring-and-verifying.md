# Lesson 3.3 · Making It Work: Addressing, LAN and Wireless

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 6 periods (plus Lab 3A for cabling) |
| **CB topic** | 3.3 — LO 3.3.A, 3.3.B, 3.3.C, 3.3.D (EK 3.3.A.1–3.3.D.6) |
| **Skills** | 1.C, 1.D |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- configure an IP address on a device (static or DHCP), configure a DHCP pool, and verify the IP address, mask, gateway and MAC address (3.3.A)
- determine whether two devices are on the same network by comparing their network bits, using binary and CIDR notation (3.3.B)
- configure a LAN: management address and password on the switch, router as default gateway, access point, and endpoint addressing; verify with `ping` (ICMP) (3.3.C)
- configure an access point for an internal network and a guest network, with guest limits, and verify the guest network can reach the Internet but not internal resources (3.3.D)

## Materials

- Team hardware kits (router, switch, access point); RouterOS virtual machines
- Binary and CIDR practice sheets

## Safeguards

- Configure only your team's devices. Save a backup before major changes.

## Sequence

**Day 1 · Static, DHCP, verify**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** EK 3.3.A.1–3.3.A.5. |
| 30 min | **Configure:** set a static address on a lab client, then switch it to DHCP; configure the router's DHCP pool (`/ip pool`, `/ip dhcp-server network`); verify with `ipconfig`/`ifconfig` and on the router. |
| 5 min | **Exit check.** |

**Days 2–3 · Same network or not?**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** octets in binary; network and host bits; CIDR (/24, /16, /8, /26…); comparing network portions (EK 3.3.B). |
| 70 min (over 2 days) | **Practice:** 20 pairs of addresses. Same network or not? Show the binary AND for at least 5. Then test 4 pairs in the VM lab with `ping`. |

**Days 4–5 · Configure the LAN**

| Time | Activity |
|---|---|
| 90 min (over 2 days) | **Build on the cabled kit from Lab 3A:** set the switch management address and password; set the router LAN address as the gateway; enable DHCP; connect the access point with an internal SSID (WPA2/WPA3, strong passphrase); address the endpoints; verify every device with `ping`. Document it. |

**Day 6 · Guest network**

| Time | Activity |
|---|---|
| 40 min | **Configure** the guest SSID on its own segment (building on Lesson 2.6), with a strong password and at least two extra guest controls (a device limit, no internal access, time limits; EK 3.3.D.5). |
| 10 min | **Verify:** the guest device reaches the Internet test address but not the internal server (EK 3.3.D.6). |

## College Board resource

AP Classroom Topic 3.3 questions, when available.

## Assessment

The configuration verifications and the same-network practice (formative).

## Accessibility and print

Binary sheets include place-value headers. Configuration checklists are printable.

## Teacher notes

Teach the binary method before the shortcuts. The exam may ask students to reason about masks they haven't memorized.
