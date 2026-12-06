# Lesson 3.6 · Restored Connections: Document, Diagnose, Fix

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 5 periods |
| **CB topic** | 3.6 — LO 3.6.A, 3.6.B, 3.6.C (EK 3.6.A.1–3.6.C.6) |
| **Skills** | 3.A, 3.B, 3.C, 3.D |
| **AI targets** | [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) and [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext) applied |
| **AI type** | Chat or notebook assistant, Days 1 and 4 |
| **No-AI alternative** | Document by hand; use printed saved AI troubleshooting suggestions |

## Objectives

Students will be able to:

- document a segmented network: a diagram showing physical and logical segmentation, consistent device names and roles, the IP scheme with static devices marked, and the segments with firewall rules (3.6.A)
- identify root causes in a multi-segment LAN: DHCP unavailable or pool exhausted (APIPA), missing or wrong gateway or mask, firewall rules blocking traffic, weak wireless signal or interference, unstable power (3.6.B)
- choose and verify solutions: restart or expand the DHCP pool, correct the gateway or mask, reorder ACL rules, relocate the access point or change channels, add a UPS or change the power circuit (3.6.C)

## Materials

- Team networks from Lessons 3.3–3.5; RouterOS virtual machines
- Wireless signal analyzer (app or device); a power analyzer or UPS log (if available, teacher demo)
- [Redaction checklist](../../handouts/redaction-checklist.md); course troubleshooting log

## Safeguards

- Documentation drafted with AI uses only redacted information.
- The power demo is done by the teacher, using a UPS and outlet strips only. Students don't open electrical equipment.

## Sequence

**Day 1 · Document**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** what good documentation includes (EK 3.6.A). |
| 30 min | **Document** your team network. Then draft the summary page with AI from a redacted copy, check every line, and keep the real version in the class folder. Log it. |
| 5 min | **Partner check.** |

**Days 2–3 · Fault rotation**

| Time | Activity |
|---|---|
| 90 min (over 2 days) | **Swap networks.** The teacher adds 2 faults to each from EK 3.6.B: a DHCP pool exhausted, a wrong gateway on a static device, a deny rule above an allow rule, an access point on a crowded channel. Use the full process, with the other team's documentation as your map. |

**Day 4 · AI as a second opinion**

| Time | Activity |
|---|---|
| 20 min | **For one remaining fault:** your theory first, then ask the AI with redacted symptoms. Test every suggestion before acting. |
| 20 min | **Power problems (EK 3.6.B.6, 3.6.C.5):** a teacher demo or discussion. Brief outages under 5 seconds may not trigger alerts; a UPS and power logs help. |
| 10 min | **Log.** |

**Day 5 · Verify and review**

| Time | Activity |
|---|---|
| 30 min | **Verify** stable connections and reach to internal and external resources (EK 3.6.C.6). Return the networks. |
| 20 min | **Exit check:** a scenario quiz (cause, then solution). |

## College Board resource

AP Classroom Topic 3.6 questions, when available.

## Assessment

Documentation, troubleshooting logs and the quiz (formative). This adds NET-1 and NET-4 evidence.

## Accessibility and print

Documentation templates and logs are printable.

## Teacher notes

Faults must be fully reversible. Keep each team's last good backup.
