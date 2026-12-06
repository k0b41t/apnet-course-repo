# Lab 4 · How Machine Learning Watches the Network

| | |
|---|---|
| **Unit** | 4 · Managing Our Global Connections |
| **Duration** | 3 periods (after Lesson 4.5) |
| **CB topics / skills** | Extends 4.5 (LO 4.5.C, IDS/IPS logs); skills 2.A, 3.A |
| **AI targets** | [NET-5](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-5--how-machine-learning-watches-the-network-ext) — **assessed** ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-5--how-machine-learning-watches-the-network)) |
| **AI type** | AI-enabled detection tool: an open-source machine-learning anomaly detector, run locally ([Lab 4 tools](lab-04-tools.md)) |
| **No-AI alternative** | A printed alert set (the same 5 alerts with traffic summaries) and the "normal week" summary charts. Every step is the same, except running the tool. |

## Goal

Students see how a machine-learning model learns "normal" traffic and flags anomalies. They sort its alerts into true and false alarms, explain each decision, and see how changing the sensitivity changes the false alarms.

## Safeguards

- The data is **made up** (or exported only from the isolated lab network). No school or home traffic.
- The tool runs locally and sends nothing anywhere.
- This lab is about **detecting** attacks. Students don't run scans or password-guessing tools; the events in the data are simulated.

## Steps (student)

**Day 1 · What does "normal" look like?**

1. Open `normal_week.csv` and chart one device's traffic by hour (a spreadsheet is fine). Describe its normal: when it's busy, how much it sends, how many connections it makes.
2. Compare a camera, the printer and a student PC. Why does the model learn a separate "normal" for each device?
3. Read the comment at the top of `watch_network.py`. In your own words: what is the model learning, and what makes a window "unusual"?

**Day 2 · Sort the alerts**

4. Run `make_lab_flows.py`, then `watch_network.py`.
5. For each alert, look at the row's features and decide: **true alarm** (likely an attack or a compromise) or **false alarm** (unusual but harmless). Write the evidence, and what you'd check next on a real network (logs, the device owner, a schedule).
6. Connect your alerts to the IDS/IPS indicators in Lesson 4.5 (EK 4.5.C.3–4.5.C.4): failed logins, scans, unusual transfers, performance problems.

**Day 3 · Tune it**

7. Predict what will happen if you raise the sensitivity to 0.01. Then run `python watch_network.py 0.01` and compare.
8. Explain the tradeoff: catching more vs. false alarms that waste an analyst's time. Which setting would you choose for a school network, and why?
9. Propose one change that would reduce false alarms without missing attacks (more training weeks, telling the model about scheduled jobs, a separate model for overnight hours) and predict its effect.

## Record

| Alert (window, device) | Features that stand out | True or false alarm | Evidence and next check |
|---|---|---|---|

## Assessment

Score with the **NET-5 rubric**. **Proficient:** explains how the model learns normal traffic and flags anomalies, sorts the alerts into true and false alarms, and explains each decision. **Advanced:** proposes a tuning change (more training data, a different threshold) and predicts its effect on false alarms (Day 3, steps 7–9).
