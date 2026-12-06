# Lab 3B · Mitigation Plans With and Without AI

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 3 periods (after Lesson 3.5) |
| **CB topics / skills** | 3.4, 3.5; skills 2.A, 2.B, 2.C, 2.D |
| **AI targets** | [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) — **assessed** ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-3--choose-security-controls-with-and-without-ai)) |
| **AI type** | Chat assistant (district-provisioned) |
| **No-AI alternative** | Use the printed AI plan for the same scenario. All other steps are the same. |

## Goal

Students write a mitigation plan for a segmented LAN on their own, then with AI support. They compare the plans against the threats, choose a justified final plan, and implement the key controls.

## Safeguards

- The scenario is made up. Prompts include no real details.
- Implement only in a RouterOS VM or on your team's kit, with a backup saved first.

## Scenario (example)

*A small clinic: a front desk (2 PCs, a printer), 3 exam rooms (tablets), a records server, smart thermostats and cameras, and patient Wi-Fi. Threats found in an audit: one flat network for everything; the patient Wi-Fi uses the same password as the staff Wi-Fi; unused wall jacks are live in the waiting room; the cameras use their default logins; and any device can reach the records server.*

## Steps (student)

1. **Without AI (Day 1):** list each threat, its impact (EK 3.4.A) and your controls (EK 3.4.B, 3.5): segments and VLANs, subnet ranges, wireless settings, port and MAC controls, firewall rule set (in order), and least-privilege access to the records server.
2. **With AI (Day 1):** ask the chat assistant for a plan for the same scenario. Save it.
3. **Compare (Day 2):** a side-by-side table. For each threat: does each plan address it? Which AI controls are wrong or overkill for this clinic, or would fail here, and why? What did the AI catch that you missed?
4. **Final plan (Day 2):** choose, justify each control by the threat it addresses, and credit the AI.
5. **Implement and verify (Day 3):** in a VM (or on the kit), build the segments, the patient Wi-Fi isolation and the firewall rules. Show that records-server access works only from the front desk, and that patient devices reach only the Internet.

## Record

| Threat | Impact | My control | AI control | Final choice and why |
|---|---|---|---|---|

Attach the AI plan, the final plan, the rule list and the verification evidence. Log the AI use.

## Assessment

Score with the **NET-3 rubric**. **Proficient:** builds mitigation plans with and without AI, compares them against the threats, and chooses a justified final plan. **Advanced:** explains which AI-suggested controls would fail in this network and why, and layers controls to cover the gap.
