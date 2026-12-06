# Lesson 2.2 · Identification Needed: Documenting My Network

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 8 periods |
| **CB topic** | 2.2 — LO 2.2.A, 2.2.B, 2.2.C, 2.2.D (EK 2.2.A.1–2.2.D.7) |
| **Skills** | 1.A, 1.C, 4.C |
| **AI targets** | [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data)); assessed in the Scenario 2A project |
| **AI type** | Notebook or chat assistant, Days 7–8 |
| **No-AI alternative** | Fill in the documentation template by hand |

## Objectives

Students will be able to:

- explain how MAC addresses are structured (48 bits; OUI and device half; hexadecimal formats) and used, including by a switch's CAM table (2.2.A)
- explain how IPv4 addresses are structured (32 bits, four octets, network and host IDs), classful addressing, subnet masks, and how ARP maps IP addresses to MAC addresses (2.2.B)
- identify public, private, APIPA and loopback IPv4 addresses (2.2.C)
- document an existing network, including devices, addresses and connections, with a network diagram (2.2.D)
- use AI to help draft documentation from redacted information only

## Materials

- Team SOHO kits; RouterOS virtual machines
- Hex and binary conversion practice sheets
- Diagram tool (any district-approved drawing tool) or paper
- [Redaction checklist](../../../handouts/redaction-checklist.md)

## Safeguards

- Documentation stays in the class folder. The version shared with AI is redacted (placeholders for passwords, real addresses and device names), even though the lab is isolated, because this is the habit for the workplace.

## Sequence

**Days 1–2 · MAC addresses and hexadecimal**

| Time | Activity |
|---|---|
| 20 min | **Hex:** base 16, 0–9 and A–F; converting between decimal, binary and hex (EK 2.2.A.4). |
| 25 min | **MAC addresses:** 48 bits, OUI and device half, and the three common formats. Find the MACs on the lab devices' labels and in RouterOS (`/interface print detail`). Look up an OUI in a vendor list. |
| 45 min (Day 2) | **CAM table:** how a switch learns which MAC is on which port. In RouterOS, view the bridge host table (`/interface bridge host print`) before and after plugging in a client. |

**Days 3–4 · IPv4 addresses and masks**

| Time | Activity |
|---|---|
| 20 min | **Structure:** 32 bits and four octets; network ID and host ID; classes A, B and C and the reserved D and E; masks 255.0.0.0, 255.255.0.0, 255.255.255.0 (EK 2.2.B.1–2.2.B.5). |
| 25 min | **Practice:** for 12 addresses, give the class, the default mask, the network ID and the number of hosts. |
| 45 min (Day 4) | **ARP:** how a device finds a MAC for an IP address on the same LAN (EK 2.2.B.6). View the ARP table on a client (`arp -a`) and on the router (`/ip arp print`), then ping a new device and watch the entry appear. |

**Day 5 · Address types**

| Time | Activity |
|---|---|
| 30 min | **Sort:** public, private (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16), APIPA (169.254.0.0/16) and loopback (127.0.0.1). Why routers drop private addresses on the Internet, and the security that adds. |
| 15 min | **Find them:** which address types appear in your kit? |
| 5 min | **Exit check.** |

**Day 6 · Diagrams**

| Time | Activity |
|---|---|
| 15 min | **SOHO parts:** router (often combined with a modem), switch, access point, wireless gateway, endpoints, cabling types (EK 2.2.D.1–2.2.D.7). |
| 30 min | **Diagram your kit:** every device, its role, its MAC and IP, and the cable or wireless link between them. |

**Days 7–8 · Documentation with AI, redacted (Collaborate 4.C)**

| Time | Activity |
|---|---|
| 20 min | **Redact:** copy your documentation and replace secrets, real addresses and names with placeholders, using the checklist. A partner checks it. |
| 25 min | **Draft with AI:** give the redacted version to the notebook or chat assistant and ask for a clean "network summary" page for a new technician. |
| 45 min (Day 8) | **Review:** check every line of the AI draft against your real documentation. Fix errors, mark what came from AI, and file the final version (real values in the class folder only). Log it, including the redaction check. |

## College Board resource

AP Classroom Topic 2.2 questions, when available.

## Assessment

Conversions, address practice, the diagram and the AI-assisted documentation (formative). The redaction step is NET-4 practice for the Scenario 2A project.

## Accessibility and print

Conversion sheets include a hex/binary/decimal table. Diagrams can be drawn by hand.

## Teacher notes

Students often think a MAC address changes with the network. Contrast it with IP addresses, which do (EK 2.2.B.1).
