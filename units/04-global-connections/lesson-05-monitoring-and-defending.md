# Lesson 4.5 · From the Inside Out: Monitoring and Defending a Large Network

| | |
|---|---|
| **Unit** | 4 · Managing Our Global Connections |
| **Duration** | 7 periods |
| **CB topic** | 4.5 — LO 4.5.A, 4.5.B, 4.5.C, 4.5.D (EK 4.5.A.1–4.5.D.5) |
| **Skills** | 2.A, 2.B, 2.C, 3.A |
| **AI targets** | [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) applied; [NET-5](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-5--how-machine-learning-watches-the-network-ext) introduced ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-5--how-machine-learning-watches-the-network)); assessed in Lab 4 |
| **AI type** | Chat assistant (Day 3); AI-enabled detection tool (Lab 4) |
| **No-AI alternative** | A printed AI mitigation list; a printed alert set for Lab 4 |

## Objectives

Students will be able to:

- identify the impacts of threats in a managed network: physical access (tailgating, piggybacking), and lateral movement leading to widespread compromise, outages or loss of control (4.5.A)
- choose layered controls: policies and procedures, physical security (fences, cameras, card readers, access control vestibules, locked cabinets and cable locks), and access controls (strong password policy, lockouts, least privilege, segmentation) (4.5.B)
- identify indicators in IDS and IPS logs that suggest threats (failed logins, unusual access or transfers, scans) or performance and configuration problems (4.5.C)
- explain how to configure VLANs (a plan, IDs and names, access and trunk ports, verification) (4.5.D)
- explain how machine learning can watch a network for anomalies, as an extension of IDS (NET-5)

## Materials

- Made-up IDS/IPS log excerpts (prepared by the teacher, or from an open-source IDS running on a Raspberry Pi sensor watching the **isolated lab network only**)
- Team kits and RouterOS virtual machines
- A floor plan of a made-up company for the physical security walkthrough

## Safeguards

- Logs come only from made-up data or the isolated lab network.
- Students don't generate attack traffic. Any "suspicious" lab traffic is simulated by the teacher in the isolated lab.

## Sequence

**Day 1 · Physical threats and controls**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** EK 4.5.A.2 and 4.5.B.3. Tailgating, piggybacking, and physical controls. |
| 30 min | **Floor plan audit:** mark entry points, weak spots and controls for the made-up company. |
| 5 min | **Exit check.** |

**Day 2 · Policies and access controls**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** layered controls; likelihood and impact; policies (acceptable use, change management) (EK 4.5.B.1–4.5.B.4). |
| 25 min | **Write:** a one-page acceptable use policy for the lab network. |
| 5 min | **Exit check.** |

**Day 3 · Controls with and without AI**

| Time | Activity |
|---|---|
| 20 min | **Without AI:** a layered control plan for lateral movement in the made-up company. |
| 20 min | **With AI:** compare the AI's plan with yours (redacted, made-up details). What's missing or unrealistic? |
| 10 min | **Log.** |

**Days 4–5 · Reading IDS/IPS logs**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** IDS vs. IPS; reviewing logs; threat indicators vs. performance indicators (EK 4.5.C). |
| 70 min (over 2 days) | **Log review:** sort 20 log entries into threat, performance/configuration issue, or noise. For each threat entry, name the next step. |

**Day 6 · Beyond signatures: machine learning (NET-5)**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** a signature IDS matches known patterns; an anomaly detector learns "normal" and flags what's different. That's why it can catch new attacks, and why it raises false alarms. |
| 25 min | **Preview Lab 4:** look at one device's normal traffic chart. What would "unusual" look like? |
| 5 min | **Exit check.** |

**Day 7 · VLANs in a managed network**

| Time | Activity |
|---|---|
| 40 min | **Explain and verify (EK 4.5.D):** using the Unit 3 VLAN build, write the configuration steps as a procedure another technician could follow (plan, IDs and names, access and trunk ports, routing between VLANs, verification with `/interface bridge vlan print` and `ping`). |
| 10 min | **Exit check.** |

## College Board resource

AP Classroom Topic 4.5 questions, when available. The framework's VLAN verification example uses another vendor's command; know it for the exam, and use the RouterOS equivalent in the lab.

## Assessment

The floor plan audit, the policy, the log review and the VLAN procedure (formative). NET-5 is assessed in Lab 4.

## Accessibility and print

Logs and floor plans are printable. Log entries can be sorted as cards.

## Teacher notes

If you run an open-source IDS on a Pi, connect it only to a mirrored port on the isolated lab switch.
