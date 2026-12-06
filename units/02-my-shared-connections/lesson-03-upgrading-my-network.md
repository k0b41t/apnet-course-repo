# Lesson 2.3 · Smart Moves: Upgrading My Network

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 6 periods |
| **CB topic** | 2.3 — LO 2.3.A, 2.3.B, 2.3.C (EK 2.3.A.1–2.3.C.4) |
| **Skills** | 1.B, 1.C |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- choose endpoint devices for user needs: computers, IoT devices, mobile devices, and specialized endpoints such as printers, VoIP phones and point-of-sale systems (2.3.A)
- choose transmission media by device location, performance, interference, ease of installation and cost: twisted pair (UTP and STP), wireless, coaxial, fiber (2.3.B)
- explain when to use dynamic addressing (DHCP) or static addressing, and configure both (2.3.C)

## Materials

- Team SOHO kits; RouterOS virtual machines
- Cable samples: UTP, STP, coax, fiber patch cable
- Client scenario cards: a dentist's office, a family with gamers, a small coffee shop

## Sequence

**Day 1 · Endpoints**

| Time | Activity |
|---|---|
| 15 min | **Sort:** a device pile (pictures) sorted into computers, IoT, mobile and specialized endpoints. |
| 30 min | **Scenario cards:** list the endpoints each client needs and why. |
| 5 min | **Exit check.** |

**Days 2–3 · Transmission media**

| Time | Activity |
|---|---|
| 20 min | **Hands-on:** pass around the cable samples. Compare cost, interference, installation and speed (EK 2.3.B.1–2.3.B.5). |
| 25 min | **Decide:** for each device in the scenario cards, choose wired (UTP or STP), wireless, coax or fiber, and justify it. |
| 45 min (Day 3) | **Measure:** compare wired and wireless throughput between two lab clients through the team router (a large lab file transfer, or RouterOS `/tool bandwidth-test` between lab devices). |

**Days 4–5 · Static and dynamic addressing**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** DHCP, leases and pools; when static addressing is right (servers, printers, cameras) and when dynamic is right (laptops, guests) (EK 2.3.C.1–2.3.C.4). |
| 30 min | **Configure DHCP on RouterOS:** set up a DHCP server for the team LAN (`/ip dhcp-server setup` or the Winbox wizard): the pool range, gateway and DNS. Verify a client gets an address. |
| 45 min (Day 5) | **Static and reserved addresses:** give a printer or server device a static address outside the pool, then make a DHCP static lease (a reservation) for another device. Document which approach you used, and why. |

**Day 6 · Upgrade plan**

| Time | Activity |
|---|---|
| 40 min | **Plan:** for one scenario card, write an upgrade plan with endpoints, media and an addressing plan (which devices are static or reserved, and the pool range). |
| 10 min | **Peer review.** |

## College Board resource

AP Classroom Topic 2.3 questions, when available.

## Assessment

Media choices, the DHCP configuration and the upgrade plan (formative). The upgrade plan feeds into Lab 2.

## Accessibility and print

Cable samples are tactile. Scenario cards and plan templates are printable.

## Teacher notes

Watch for address conflicts when students set static addresses inside the DHCP pool. It's a good teachable moment for EK 2.3.C.4.
