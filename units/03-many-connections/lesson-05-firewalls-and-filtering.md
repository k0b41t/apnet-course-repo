# Lesson 3.5 · Controlling the Traffic: Firewalls and Filtering

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 7 periods |
| **CB topic** | 3.5 — LO 3.5.A, 3.5.B, 3.5.C (EK 3.5.A.1–3.5.C.5) |
| **Skills** | 2.B, 2.C, 2.D |
| **AI targets** | [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-3--choose-security-controls-with-and-without-ai)); assessed in Lab 3B |
| **AI type** | None in the lesson (Lab 3B follows) |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- explain how limiting MAC addresses per switch port and MAC filtering increase security, including against MAC flooding of the CAM table (3.5.A)
- choose an appropriate firewall: stateless vs. stateful; perimeter, internal (including a screened subnet) or host-based (3.5.B)
- configure ordered firewall rules (ACLs) for different segments: direction, criteria, action, first match wins, close unused and vulnerable ports, and verify both allowed and blocked access (3.5.C)

## Materials

- Team kits and RouterOS virtual machines, with the VLANs and subnets from Lesson 3.4
- An ACL ordering puzzle (printed)

## Safeguards

- Rules go only on your team's devices. Keep a management "allow" rule so you don't lock yourself out, and save a backup first.

## Sequence

**Day 1 · Port and MAC controls**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** EK 3.5.A. MAC flooding and why limiting MACs per port helps. |
| 25 min | **Configure (VM or switch):** disable unused ports and restrict a port to approved devices, following the teacher's RouterOS walkthrough for your switch. Test with an unapproved device. |
| 5 min | **Exit check.** |

**Day 2 · Choosing a firewall**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** stateless vs. stateful; perimeter, internal and host-based; screened subnets (EK 3.5.B). Note that RouterOS firewall filters are stateful (connection-state). |
| 25 min | **Scenario cards:** pick the firewall types for 4 organizations, and justify each choice. |
| 5 min | **Exit check.** |

**Days 3–4 · ACLs and order**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** ACLs are checked top to bottom, and the first match wins; direction, criteria, action; vulnerable ports and protocols to close (EK 3.5.C.1–3.5.C.4). |
| 25 min | **Ordering puzzle (on paper):** predict which packets pass with the rules in one order, then reorder them. |
| 45 min (Day 4) | **Read RouterOS rules:** chains (`input`, `forward`), `connection-state`, `src-address`, `dst-port` and `action`, with `/ip firewall filter print` and its counters. Translate each rule into plain English. |

**Days 5–6 · Segment rules**

| Time | Activity |
|---|---|
| 90 min (over 2 days) | **Configure:** staff can reach the server; students can reach only the printer service and the Internet; IoT can reach only its controller; everything else between segments is denied. Then verify each allowed path and each blocked path with `ping` and service tests (EK 3.5.C.5). Record the counters. |

**Day 7 · Break it, fix it**

| Time | Activity |
|---|---|
| 40 min | **Swap:** teams move one rule in another team's VM (an order bug) and give it back. Find and fix it from the symptoms. |
| 10 min | **Exit check:** "Why did moving one rule change what was allowed?" |

## College Board resource

AP Classroom Topic 3.5 questions, when available.

## Assessment

The rule translations, the segment rule set and its verification, and the break-it log (formative).

## Accessibility and print

ACL puzzles are printable. Rule translations can be done orally.

## Teacher notes

The "Break it" swap only happens inside VMs, never on shared hardware. Keep VM snapshots ready.
