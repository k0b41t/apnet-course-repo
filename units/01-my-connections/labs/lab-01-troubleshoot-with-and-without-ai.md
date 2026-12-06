# Lab 1 · Troubleshoot With and Without AI

| | |
|---|---|
| **Unit** | 1 · Managing My Connections |
| **Duration** | 3 periods (after Lesson 1.4) |
| **CB topics / skills** | 1.1, 1.2, 1.4; skills 3.A, 3.B, 3.C, 3.D |
| **AI targets** | [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) — **assessed** ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-1--troubleshoot-with-and-without-ai)) |
| **AI type** | Chat assistant (district-provisioned) |
| **No-AI alternative** | A printed packet of saved AI responses to each fault's symptoms. Students still test every suggestion. |

## Goal

Students diagnose and fix faults on lab devices: first without AI, then with AI as a helper. They verify every AI suggestion with a diagnostic check before acting.

## Safeguards

- Only the devices at your station. Change one thing at a time, and undo what doesn't help.
- AI prompts describe symptoms only. Run the [redaction checklist](../../../handouts/redaction-checklist.md) first.
- Never follow advice to disable security software, run unknown commands or download tools.

## Setup (teacher)

Prepare six reversible fault stations, each with a symptom card a "user" would report:

| Station | Hidden fault | Symptom card |
|---|---|---|
| A | Device set to a wrong static IP (no DHCP) | "Wi-Fi says connected but nothing loads." |
| B | Client trying to join the team AP with an old passphrase | "It keeps asking for the password." |
| C | Runaway process using the CPU | "Everything is super slow." |
| D | Storage nearly full | "Files take forever to open, and I can't save." |
| E | Client far from the AP behind a wall | "Videos keep buffering in the back room." |
| F | Two faults: a wrong DNS setting and low storage | "Some sites won't load, and the laptop is slow." |

## Steps (student)

**Part A · Without AI (Day 1)**

1. For stations A–C: use the full process in your troubleshooting log. Gather information, try quick fixes, collect diagnostic data, form a theory, fix, verify.

**Part B · With AI (Day 2)**

2. For stations D–F: write your own top-3 causes first.
3. Ask the chat assistant for likely causes and fixes (symptoms only).
4. For each AI suggestion: what check would confirm or rule it out? Run it **before** changing anything. Record the evidence.
5. Fix, verify, and log the AI use.

**Part C · Reflect (Day 3)**

6. Station F has two faults. Did you or the AI catch both? How did you know you weren't done after the first fix? (EK 1.1.A.6.)
7. Write a short paragraph: where did AI help, where did it slow you down or mislead you, and why must AI suggestions be verified by hand? (EK 1.1.A.7.)

## Record

Use the course troubleshooting log, one per station. Mark each hypothesis "me" or "AI."

## Assessment

Score the logs and the Part C reflection with the **NET-1 rubric**. **Proficient:** troubleshoots with and without AI, explains how the AI helped diagnose the problem, and verifies every suggestion with standard tools before acting. **Advanced:** explains a case where the AI's suggestion was wrong, why, and how the structured method caught it.
