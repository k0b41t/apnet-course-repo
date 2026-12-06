# Lesson 3.4 · Building the Boundaries: Segmentation Security and Subnetting

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 8 periods |
| **CB topic** | 3.4 — LO 3.4.A, 3.4.B, 3.4.C (EK 3.4.A.1–3.4.C.6) |
| **Skills** | 2.A, 2.B, 2.C |
| **AI targets** | [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-3--choose-security-controls-with-and-without-ai)); assessed in Lab 3B |
| **AI type** | Chat assistant, Day 3 |
| **No-AI alternative** | A printed AI control list for the same threats |

## Objectives

Students will be able to:

- identify the impacts of common threats in a segmented LAN: poor separation, weak wireless security, unknown devices, lateral movement through weak firewall rules (3.4.A)
- choose security controls that follow least privilege: guest isolation, separate IP ranges or DHCP pools, physical or VLAN segmentation, strong wireless settings, MAC filtering, unused ports down, DHCP reservations, deny-by-default between segments (3.4.B)
- subnet a network: borrow host bits; hosts = 2ⁿ − 2; choose the smallest subnet that fits; assign non-overlapping subnets to VLANs; verify connectivity (3.4.C)

## Materials

- Team kits; RouterOS virtual machines
- Subnetting practice sets with answer keys
- A made-up small business network with threat cards

## Safeguards

- Day 3 AI prompts describe the made-up business only.

## Sequence

**Day 1 · Threats in a flat network**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** EK 3.4.A. Why "everyone on one network" is risky. |
| 30 min | **Threat cards:** for the made-up business, describe the impact of each threat: who could reach what. |
| 5 min | **Exit check.** |

**Day 2 · Least-privilege controls**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** EK 3.4.B.1–3.4.B.5. |
| 30 min | **Match:** a control for each threat card, and why it follows least privilege. |
| 5 min | **Exit check.** |

**Day 3 · Controls with and without AI**

| Time | Activity |
|---|---|
| 20 min | **Without AI:** a control plan for the business. |
| 20 min | **With AI:** a plan for the same case. Mark what you'd keep, what's missing, and what's wrong for this network. |
| 10 min | **Log** the AI use. This is practice for Lab 3B. |

**Days 4–6 · Subnetting**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** borrowing host bits; 2ⁿ − 2 hosts; network and broadcast addresses; the smallest subnet that fits (EK 3.4.C.1–3.4.C.4). |
| 115 min (over 3 days) | **Practice:** divide 192.168.10.0/24 for 4 departments of different sizes. Show the masks, ranges, network and broadcast addresses, and usable hosts. Check against the key. Add timed practice sets. |

**Days 7–8 · Subnets on VLANs**

| Time | Activity |
|---|---|
| 90 min (over 2 days) | **Build:** assign your subnets to VLANs on the team switch and router (gateway addresses per VLAN, a DHCP pool per VLAN). Verify devices in the same subnet reach each other, and record cross-subnet reachability before and after the firewall rules in Lesson 3.5 (EK 3.4.C.5–3.4.C.6). |

## College Board resource

AP Classroom Topic 3.4 questions, when available.

## Assessment

Threat analyses and control matches (formative); subnetting sets (formative, with a short quiz on Day 6); the VLAN/subnet build verification.

## Accessibility and print

Subnetting tables (powers of 2, mask conversions) are provided in print. Calculators are allowed for practice. Check exam rules before the AP Exam.

## Teacher notes

Space out subnetting practice. Revisit it with short warm-ups through Units 3 and 4.
