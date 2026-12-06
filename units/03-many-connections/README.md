# Unit 3 · Managing Many Connections

| | |
|---|---|
| **Grade band** | 9–12 (AP Networking, usually grade 10 or 11) |
| **Duration** | ~50 days (50-minute periods), January–March |
| **Learning objectives** | Students will be able to: <br>• plan the devices and connections for a segmented network, including what AI services need from it <br>• explain how data travels through a segmented network; choose segmentation methods and topologies; evaluate an AI-generated LAN configuration <br>• configure and verify IP addressing, build and cable a LAN, and configure guest and internal wireless networks <br>• identify segmentation threats and controls, and subnet a network <br>• choose firewalls and write ordered firewall rules; limit unknown devices <br>• document, diagnose and fix a LAN with multiple segments |
| **Materials** | MikroTik routers, switches and access points; RouterOS virtual machines; cabling kit (UTP, RJ45 connectors, stripper, crimper, tester, labels, safety glasses); console cables; Raspberry Pis (servers); district-provisioned chat and notebook assistants; printed no-AI materials; course [handouts](../../handouts/) |
| **Standards alignment** | College Board topics 3.1–3.6 (LOs 3.1.A–3.6.C, including LO 3.2.D on AI-generated configurations); skills 1.A–1.D, 2.A–2.D, 3.A–3.D, 4.A–4.D · AI targets [NET-2](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs-cb) (developed), [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) (assessed), [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) and [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext) (applied), [NET-6](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-6--ai-on-the-network-and-ai-in-network-jobs-ext) (introduced) |

## What this means for…

- **Students:** you plan, cable, build, secure and fix a multi-segment network like the ones in schools and businesses. AI is a design partner you double-check, not an autopilot.
- **Families:** students build real networks on the isolated lab equipment and practice cabling with safety gear.

## Lessons

| # | Lesson | CB topic (LOs) | Skills | AI targets | Days |
|---|---|---|---|---|---|
| 3.1 | [Planning a network](lesson-01-planning-a-network.md) | 3.1 (3.1.A, 3.1.B) | 1.B | NET-6 (intro) | 5 |
| 3.2 | [Creating a network: switching, topologies and AI configurations](lesson-02-switching-and-topologies.md) | 3.2 (3.2.A–3.2.D) | 1.A, 1.B | NET-2 | 6 |
| 3.3 | [Making it work: addressing, LAN and wireless](lesson-03-configuring-and-verifying.md) | 3.3 (3.3.A–3.3.D) | 1.C, 1.D | — | 6 |
| 3.4 | [Building the boundaries: segmentation security and subnetting](lesson-04-segmentation-and-subnetting.md) | 3.4 (3.4.A–3.4.C) | 2.A, 2.B, 2.C | NET-3 | 8 |
| 3.5 | [Controlling the traffic: firewalls and filtering](lesson-05-firewalls-and-filtering.md) | 3.5 (3.5.A–3.5.C) | 2.B, 2.C, 2.D | NET-3 | 7 |
| 3.6 | [Restored connections: document, diagnose, fix](lesson-06-document-diagnose-fix.md) | 3.6 (3.6.A–3.6.C) | 3.A–3.D | NET-1, NET-4 | 5 |

## Labs and projects

| Item | Covers | AI targets | Days |
|---|---|---|---|
| [Lab 3A · Cable and build a LAN](labs/lab-03a-cable-and-build-a-lan.md) | 3.3 (3.3.C) | — | 3 |
| [Lab 3B · Mitigation plans with and without AI](labs/lab-03b-mitigations-with-and-without-ai.md) | 3.4, 3.5 | NET-3 (assessed) | 3 |
| [Project · Scenario 3A: Game Day network design](projects/scenario-3a-game-day-network.md) | 3.1–3.6 | NET-2, NET-4, NET-6 | 5 |
| Review and unit check | 3.1–3.6 | — | 2 |

## College Board resources

- **Unit scenario:** 3A · Game Day Network Design (the unit project).
- **AP Classroom:** Unit 3 practice questions and checks, as available.
- **Equipment list:** the framework's LAN build tools for 3.3.C are covered in Lab 3A.

## AI in this unit

| AI type | Used in | No-AI alternative |
|---|---|---|
| Chat assistant | Lessons 3.1, 3.2 (LO 3.2.D), 3.4, 3.6; Lab 3B; project | Printed saved AI configurations and plans |
| Notebook assistant | Project documentation | Template filled in by hand |
| Agentic tool (optional) | Only inside a RouterOS virtual lab, with teacher approval, to apply a reviewed configuration | Students apply it themselves |

## Responsible use

Least privilege and who should reach what (3.4); guest access that respects visitors (3.3); the cost of a misconfigured firewall rule to real users (3.5); AI configurations that look right but leave a segment exposed (3.2).

## Assessment

- **Formative:** exit checks, subnetting checks, lab verifications.
- **Scored on the AI target rubrics:** [NET-3](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-3--choose-security-controls-with-and-without-ai) in Lab 3B. NET-2 evidence from Lesson 3.2 adds to the Unit 2 score.
- **Summative:** the Scenario 3A event network document and the unit check.
