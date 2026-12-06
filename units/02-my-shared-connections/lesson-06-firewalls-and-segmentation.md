# Lesson 2.6 · Applying Defense: Firewalls and Segmentation

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 4 periods |
| **CB topic** | 2.6 — LO 2.6.A, 2.6.B (EK 2.6.A.1–2.6.A.4, 2.6.B.1–2.6.B.5) |
| **Skills** | 2.B, 2.C |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- explain how firewalls (rules on IP addresses, ports and protocols) and network segmentation create security zones and limit lateral movement (2.6.A)
- group devices for segmentation by role, risk level, performance needs or user type (2.6.B)
- set up a separate guest network on a SOHO router

## Materials

- Team SOHO kits; RouterOS virtual machines
- Device group cards for a made-up small business

## Sequence

**Day 1 · Zones and rules**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** firewalls as rule lists (allow or deny, by address, port and protocol); segments as zones (EK 2.6.A.1–2.6.A.4). |
| 25 min | **Read the rules:** in RouterOS, look at the default firewall filter rules (`/ip firewall filter print`). What does each one allow or block? Translate them into plain English. |
| 5 min | **Exit check.** |

**Day 2 · Grouping devices**

| Time | Activity |
|---|---|
| 45 min | **Card sort:** group a small business's 20 devices by role, then by risk, then by performance. Which grouping would you use, and why (EK 2.6.B.1–2.6.B.5)? |
| 5 min | **Exit check.** |

**Days 3–4 · Build a guest network**

| Time | Activity |
|---|---|
| 15 min | **Plan:** a guest SSID on its own bridge and subnet, with its own DHCP pool, Internet-only access, and no access to the main LAN. |
| 60 min (over 2 days) | **Configure** on the team router and access point, following the teacher's RouterOS walkthrough for your hardware: add a guest wireless interface, a guest bridge and address, a guest DHCP server, and a firewall rule that blocks guest traffic to the main LAN. |
| 15 min | **Verify:** a guest client reaches the Internet test address but can't reach the media server or the router's management interface. Document it. |

## College Board resource

AP Classroom Topic 2.6 questions, when available.

## Assessment

The rule translations, the grouping justification and the verified guest network (formative). The guest network is reused in Scenario 2A and expanded with VLANs in Unit 3.

## Accessibility and print

Card sorts and rule translation sheets are printable.

## Teacher notes

RouterOS guest network steps differ between wireless packages and versions. Prepare and test a walkthrough for your exact hardware before class.
