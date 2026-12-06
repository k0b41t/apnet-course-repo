# Lesson 4.6 · Moving Forward: Designing for Reliability and Growth

| | |
|---|---|
| **Unit** | 4 · Managing Our Global Connections |
| **Duration** | 4 periods |
| **CB topic** | 4.6 — LO 4.6.A, 4.6.B (EK 4.6.A.1–4.6.A.3, 4.6.B.1–4.6.B.4) |
| **Skills** | 3.B |
| **AI targets** | [NET-6](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-6--ai-on-the-network-and-ai-in-network-jobs-ext) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-6--ai-on-the-network-and-ai-in-network-jobs)); assessed with Lesson 4.7 |
| **AI type** | None required |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- explain how IPv6 supports modern networks: 128-bit addresses in 8 hextets, a huge address space, and simpler headers and routing (4.6.A)
- identify ways to improve reliability and availability: redundancy (backup power, backup links and devices), monitoring and alerting, security controls, and documented updates and patches (4.6.B)
- plan the network side of adding an AI service (cloud or local) to a school network (NET-6)

## Materials

- IPv6 practice sheet (reading and shortening addresses)
- The 4-router VM topology from Lesson 4.4
- The school-wing plan from Lesson 3.1

## Sequence

**Day 1 · IPv6**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** EK 4.6.A. Hextets, shortening rules, why IPv6 is needed. |
| 20 min | **Practice:** read, shorten and expand addresses. Find the IPv6 link-local addresses on the lab devices (`/ipv6 address print`). |
| 10 min | **Exit check.** |

**Day 2 · Reliability**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** EK 4.6.B.1–4.6.B.4. |
| 30 min | **VM lab:** with the backup route from Lesson 4.4, fail the primary link and measure how long until traffic recovers. Document what monitoring would alert on. |
| 5 min | **Exit check.** |

**Days 3–4 · Plan note: adding an AI service (NET-6)**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** what AI services need from a network. Cloud services depend on uplink bandwidth, latency and availability, plus data leaving the network; a local model needs server capacity, internal bandwidth, power and cooling, and stays on site. |
| 70 min (over 2 days) | **Write the plan note** (one page): the school wants an AI tutor for 300 students. Compare the cloud and local options: bandwidth and latency estimates (from teacher-provided figures, dated), reliability (what happens if the uplink fails), segmentation and firewall changes, monitoring, and data privacy. Recommend one option. |

## College Board resource

AP Classroom Topic 4.6 questions, when available.

## Assessment

IPv6 practice and the failover lab (formative). The **plan note** is scored with the **NET-6 rubric** together with the Lesson 4.7 career brief.

## Accessibility and print

IPv6 sheets use large monospace print. The plan note template is printable.

## Teacher notes

Update the bandwidth figures for AI services each year, from current provider or district information, and date them.
