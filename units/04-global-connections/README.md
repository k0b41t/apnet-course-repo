# Unit 4 · Managing Our Global Connections

| | |
|---|---|
| **Grade band** | 9–12 (AP Networking, usually grade 10 or 11) |
| **Duration** | ~40 days (50-minute periods), March–April |
| **Learning objectives** | Students will be able to: <br>• identify evidence of compromised confidentiality, integrity or availability, and explain the impacts of unreliable connectivity <br>• describe common protocols and the OSI and TCP/IP models, and use them to troubleshoot <br>• navigate systems and transfer files securely with the CLI <br>• explain routing, NAT, metrics and paths, and trace them <br>• choose layered controls for a managed network, read IDS/IPS logs, configure VLANs, and explain how machine learning flags unusual traffic <br>• explain IPv6 and design for reliability, including the network needs of AI services, and how AI is changing network jobs |
| **Materials** | MikroTik equipment and RouterOS virtual machines (a 4-router topology); Raspberry Pis (an SFTP server, an optional IDS sensor, the anomaly lab); student devices with a terminal; district-provisioned chat and notebook assistants; printed no-AI materials; course [handouts](../../handouts/) |
| **Standards alignment** | College Board topics 4.1–4.6 (LOs 4.1.A–4.6.B); skills 1.A, 1.C, 1.D, 2.A–2.C, 3.A, 3.B, 4.C, 4.D · AI targets [NET-5](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-5--how-machine-learning-watches-the-network-ext) and [NET-6](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-6--ai-on-the-network-and-ai-in-network-jobs-ext) (assessed), [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb), [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) and [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext) (applied) |

## What this means for…

- **Students:** you follow data across the Internet, use the command line like an analyst, defend a large network, and see how machine learning watches for trouble, including why it sometimes cries wolf.
- **Families:** students analyze made-up or lab-only traffic and never run attack tools. Career lessons connect this work to jobs and the AP Networking credential.

## Lessons

| # | Lesson | CB topic (LOs) | Skills | AI targets | Days |
|---|---|---|---|---|---|
| 4.1 | [What happens when networks break or fail?](lesson-01-when-networks-fail.md) | 4.1 (4.1.A, 4.1.B) | 2.A, 3.A | NET-1 | 4 |
| 4.2 | [The language of the network: protocols and models](lesson-02-protocols-and-models.md) | 4.2 (4.2.A–4.2.C) | 1.A, 3.B | NET-1 | 6 |
| 4.3 | [Tools of network analysts: using the CLI](lesson-03-using-the-cli.md) | 4.3 (4.3.A, 4.3.B) | 1.C, 1.D | — | 5 |
| 4.4 | [How data travel the Internet: routing, metrics and paths](lesson-04-routing-and-paths.md) | 4.4 (4.4.A–4.4.C) | 1.A, 1.C, 3.A | — | 6 |
| 4.5 | [Monitoring and defending a large network](lesson-05-monitoring-and-defending.md) | 4.5 (4.5.A–4.5.D) | 2.A–2.C, 3.A | NET-3, NET-5 | 7 |
| 4.6 | [Designing for reliability and growth](lesson-06-reliability-and-growth.md) | 4.6 (4.6.A, 4.6.B) | 3.B | NET-6 | 4 |
| 4.7 | [AI in network jobs](lesson-07-ai-in-network-jobs.md) | Pathway extension | 4.D | NET-6 (assessed) | 2 |

## Labs and projects

| Item | Covers | AI targets | Days |
|---|---|---|---|
| [Lab 4 · How machine learning watches the network](labs/lab-04-how-machine-learning-watches-the-network.md) ([tools](labs/lab-04-tools.md)) | Extends 4.5 | NET-5 (assessed) | 3 |
| [Project · Scenario 4A: Grocery Store Downtime](projects/scenario-4a-grocery-store-downtime.md) | 4.1, 4.2, 4.5 | NET-1, NET-4 | 3 |

Exam review (about 10 days in May) follows this unit. See [pacing](../../course-guide/pacing.md).

## College Board resources

- **Unit scenario:** 4A · Grocery Store Downtime (the unit project).
- **AP Classroom:** Unit 4 practice questions and checks, as available.
- **Framework commands:** `ls`, `cd`, `dir`, `pwd`, `help`, `man`, `sftp` (`get`/`put`), `ping`, `traceroute`/`tracert`, and a switch command for showing VLANs. Practice them as written, plus the RouterOS equivalents.

## AI in this unit

| AI type | Used in | No-AI alternative |
|---|---|---|
| Chat assistant | Lessons 4.1, 4.2, 4.5 | Printed saved AI responses |
| AI-enabled detection tool (machine-learning anomaly detector, run locally) | Lab 4 | Printed alert set |
| Notebook assistant | Lesson 4.7 | Printed reading packet |

## Responsible use

The real-world stakes of outages in food supply, healthcare and emergency services (4.1); professional norms for analysts who can see traffic and logs (4.3, 4.5); false alarms and the human judgment they require (Lab 4); data leaving the network when AI services run in the cloud (4.6); AI and jobs (4.7).

## Assessment

- **Formative:** exit checks, lab procedures, the CLI practical, log reviews.
- **Scored on the AI target rubrics:** [NET-5](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-5--how-machine-learning-watches-the-network) in Lab 4; [NET-6](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-6--ai-on-the-network-and-ai-in-network-jobs) in the Lesson 4.6 plan note and the Lesson 4.7 career brief.
- **Summative:** the Scenario 4A report and the unit check.
