---
title: S4A - Grocery Downtime
subtitle: Scenario 4A · Incident evidence and impact report
doc_type: Scenario
meta: [Scenario, 3 days, Pairs or teams of 3, AP Networking]
course: AP Networking
band: 9-12
updated: 2026-12-08
stats: ["1 | evidence packet", "3 | parts of the CIA triad", "3 | days"]
---

# S4A - Grocery Downtime

> **Your mission**
>
> Work out what happened to a grocery store's systems on a busy Saturday and how much damage it did. Hand store management an **incident evidence and impact report** that shows, with evidence, which parts of the CIA triad were hit and what the store should do next.

> **The situation**
>
> You are an IT support intern at Fresh Basket Market, a neighborhood grocery store. Saturday morning is its busiest time of the week. This Saturday, the shelf prices didn't match the register prices, the inventory system showed items as out of stock while they sat on the shelves, and card payments kept failing.
>
> The store manager, Mr. Haddad, met you at the door: "Customers walked out with full carts. I'm worried this was an attack and that someone saw our customers' card data. I need to know what really happened, how bad it is, and what we change so it never happens again."
>
> Was the store attacked, which parts of the CIA triad were affected, and what should the store do now?

## At a glance

| | |
|---|---|
| Organization | Fresh Basket Market, a made-up grocery store |
| Your role | IT support intern |
| Time | 3 days |
| Deliverable | An incident evidence and impact report for store management |

## What you have

Your teacher gives you the store's **evidence packet**. Everything in it is made up.

| Evidence | What it is |
|---|---|
| Register and inventory logs | What the payment and stock systems recorded |
| IDS and IPS alerts | What the store's intrusion detection and prevention flagged |
| Network monitoring graphs | Traffic and device health over the morning |
| Staff reports | What cashiers, stockers and managers saw |
| Timeline | When each problem was first noticed |

## Constraints

- **Your report must include:** an incident summary (what happened, when, and which systems were affected); a **CIA triad analysis** with evidence for each part (confidentiality, integrity and availability); an impact assessment, short-term and long-term; and recommendations using the controls from Lessons 4.5 and 4.6.
- **Every claim needs evidence.** If the packet doesn't support it, it's a question, not a finding.
- **Not every alert is part of the incident.** Explain anything you decide to leave out.
- **AI is optional.** If you use your district-provisioned assistant, give it only your own summaries of the evidence, and record what you kept and what you checked against the packet. You can do the whole scenario without AI.

> **Heads up**
>
> Even though the evidence is made up, never paste names or card-like numbers into an AI tool. Summarize first. Keep the packet in the class folder.

## Checkpoints

| Day | By the end of the day | Show your teacher |
|---|---|---|
| 1 · Sort the evidence | You have built the timeline and sorted the evidence into confidentiality, integrity and availability. | Timeline and sorted evidence |
| 2 · Analyze | Your CIA analysis, impacts and recommendations are drafted. | Draft report |
| 3 · Check and submit | Every claim in the report points to evidence. | Final report |

## Questions to investigate

1. What happened first, and what followed from it?
2. Which evidence shows data was **seen**, which shows data was **changed**, and which shows systems were **down**?
3. Does any evidence point to an attack rather than an accident? How sure can you be?
4. Who is hurt this week, and who is hurt a year from now if customers stop trusting the store?
5. Which one change would have made the biggest difference?

## Toolbox

Use what you need. You won't need all of these, and you may find others.

| Tool | What it's for |
|---|---|
| The CIA triad notes from Lesson 4.5 | Sorting the evidence |
| A timeline or spreadsheet | Putting events in order |
| Controls from Lessons 4.5 and 4.6 | Segmentation, monitoring, redundancy and policies for your recommendations |
| Your AI-use log | Recording any AI help |

> **Tip**
>
> Write each finding as a claim, then the evidence, then why it supports the claim. If you can't fill in all three, you don't have a finding yet.

## Turn in

- [ ] Your incident evidence and impact report.
- [ ] Your timeline and sorted evidence.
- [ ] Your AI-use log, if you used AI.
- [ ] Your reflection, typed in the boxes below.

## Reflection

1. Which piece of evidence changed your mind about what happened?
2. Which alert did you decide was not part of the incident, and why?
3. What would you say to a customer who asks whether their card data is safe?

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Incident summary and timeline | Missing | Events out of order or incomplete | Clear summary; accurate timeline | Shows how one event led to the next |
| CIA triad analysis | Parts missing | Each part named, little evidence | Each part supported with evidence | Evidence weighed, including what is uncertain |
| Impact assessment | Missing | Short-term only | Short- and long-term impacts for customers, staff and the store | Impacts ranked, with reasons |
| Recommendations | Missing | General advice | Controls from the unit, each tied to a finding | Prioritized, with cost and trade-offs |
| Use of evidence | Claims without evidence | Some claims supported | Every claim supported; unrelated alerts explained | Explains why a misleading alert is not part of the attack |
| AI use (if used) | Applied AI output without checking | Checked some of it | Summaries only; every AI claim checked against the evidence | Shows an AI claim that the evidence proved wrong |

Credits: the store, its people and the evidence packet are made up for this course. The scenario follows the College Board's Unit 4 scenario, Grocery Store Downtime. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
