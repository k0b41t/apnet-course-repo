# Lesson 2.4 · Leveling Up: AI Designs and a Media Server

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 6 periods |
| **CB topic** | 2.4 — LO 2.4.A, 2.4.B (EK 2.4.A.1–2.4.A.3, 2.4.B.1–2.4.B.6) |
| **Skills** | 1.B, 1.C, 1.D |
| **AI targets** | [NET-2](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs)); assessed in Lab 2 |
| **AI type** | Chat assistant, Days 1–3 |
| **No-AI alternative** | Printed AI designs (from a vague prompt and a detailed prompt) to evaluate |

## Objectives

Students will be able to:

- write a detailed prompt for a SOHO design and evaluate the AI's suggestion for unrealistic devices, overcomplicated setups, incorrect IP addressing, and choices that are technically correct but wrong for this network (2.4.A)
- judge a design on performance, ease of setup, wireless coverage and cost-effectiveness
- configure a media server: choose a host, enable file-sharing software, organize the shared files, give it a static IP or hostname, and verify access from another device (2.4.B)

## Materials

- Chat assistant
- A Raspberry Pi per team (the media/file server host), with storage
- Team SOHO kits; client devices
- Design evaluation checklist (in the sequence below)

## Safeguards

- Prompts describe a made-up client and requirements, never real network details.
- The media server shares only teacher-provided, licensed or public-domain sample media, on the lab network only. It isn't exposed beyond the lab.

## Sequence

**Day 1 · Prompts matter**

| Time | Activity |
|---|---|
| 10 min | **Warm-up:** "Design my home network." What's missing from that request? |
| 20 min | **Vague vs. detailed:** the teacher shows the AI's design for a vague prompt, then for a detailed one (users, devices, rooms, budget, performance needs). Compare them. |
| 20 min | **Write a detailed prompt** for the Lesson 2.3 scenario card you didn't plan for. |

**Days 2–3 · Evaluate the AI's design**

| Time | Activity |
|---|---|
| 45 min | **Evaluate (EK 2.4.A.2–2.4.A.3):** run your prompt, then mark up the AI's design with the checklist. |
| 45 min (Day 3) | **Fix it:** write the corrected design, with every change explained. Credit and log the AI use. |

Design evaluation checklist:

| Check | Question |
|---|---|
| Realistic devices | Are these devices available, sized right, and needed? |
| Simplicity | Is it more complex than a SOHO network can manage? |
| Addressing | Is the IP plan valid (correct ranges, no conflicts, gateway in the subnet)? |
| Coverage | Will the Wi-Fi reach where users are? |
| Cost | Does it fit the budget? |
| Fit | Is anything technically correct but wrong for *this* client? |

**Days 4–6 · Media server on a Raspberry Pi**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** local media server vs. cloud: control, speed and privacy (EK 2.4.B.1). |
| 30 min | **Host and software:** set up the Pi as the host, enable a file-sharing service or media server software (teacher-provided image), and create organized shared folders. |
| 45 min (Day 5) | **Addressing:** give the server a fixed address with a DHCP reservation or static address on the team router, and a hostname. Connect from two clients and stream or open a sample file. |
| 45 min (Day 6) | **Verify and document:** show access from another device (EK 2.4.B.6), update the network diagram, and write a short "how to connect" note for users. |

## College Board resource

AP Classroom Topic 2.4 questions, when available.

## Assessment

The marked-up AI design (NET-2 practice; assessed in Lab 2) and the media server verification (formative).

## Accessibility and print

The design checklist is printable. Media server steps include screenshots with text descriptions.

## Teacher notes

Prepare one Pi image with the file-sharing software installed, to save setup time. Keep sample media in the public domain or properly licensed.
