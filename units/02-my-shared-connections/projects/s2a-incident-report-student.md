---
title: S2A - Lab Down Mid-Class
subtitle: Scenario 2A · Network troubleshooting incident report
doc_type: Scenario
meta: [Scenario, 6 days, Teams of 3 to 4, AP Networking]
course: AP Networking
band: 9-12
updated: 2026-12-08
stats: ["1 | lab network", "4 | team roles", "6 | days"]
---

# S2A - Lab Down Mid-Class

> **Your mission**
>
> Get a broken computer lab working again as fast as you can, then explain what went wrong. Your team hands the principal an **incident report** with the root causes, the evidence, how you fixed it and how to keep it from happening again.

> **The situation**
>
> You are the student technology support team at Cedar Hollow High School. Ten minutes into a computer science class, Mr. Delgado's lab fell apart. One screen went black. Several computers lost the network, and students lost the work they were saving.
>
> Mr. Delgado sent this message to the support inbox: "Half the room can't get online and one station is just dark. I have the same class again after lunch. Can you get us running, and tell me what happened so I can explain it to the principal?"
>
> What broke, how did you fix it, and what should the school change so it doesn't happen again?

## At a glance

| | |
|---|---|
| Organization | Cedar Hollow High School, a made-up school |
| Your role | Student technology support team |
| Time | 6 days |
| Deliverable | An incident report with an AI collaboration appendix |

## What you have

- **The lab.** Your teacher sets up the "computer lab" from lab equipment: a router, an access point and several client stations. It has more than one hidden fault, and some faults may need more than one fix.
- **The user reports** below.
- **Your course logs:** the [troubleshooting log](https://github.com/k0b41t/apnet-course-repo/blob/main/handouts/troubleshooting-log.md), the [AI-use log](https://github.com/k0b41t/apnet-course-repo/blob/main/handouts/ai-use-log.md) and the [redaction checklist](https://github.com/k0b41t/apnet-course-repo/blob/main/handouts/redaction-checklist.md).

```text User reports, Room 214
Station 3   "My screen went black. The computer is still on, I think. The fan is running."
Station 5   "It says connected but nothing loads."
Station 6   "No internet. It was fine this morning."
Teacher     "The projector computer is fine."
```

## Team roles

Set your team's shared goals first, then give each person a role. Rotate from the roles you had in Unit 1.

| Role | Owns |
|---|---|
| Incident lead | The plan, the timeline and the team's shared goals |
| Diagnostics | Collecting and explaining the diagnostic data |
| Documentation | The report and the logs |
| Verifier and AI-use reviewer | Checking every fix and approving every AI prompt before it is sent |

## Constraints

- **Restore first, then explain.** The class needs the lab back. Fix what stops people working before you write anything long.
- **Your report must include** what users said stopped working and which devices were affected; your diagnostic data, explained (indicator lights, `ping` results, IP configurations); probable causes and the solutions you considered; proof that everything works again; and recommendations to prevent it.
- **The AI collaboration appendix.** Your team uses AI to help organize notes and draft sections. The appendix shows how you used it, your redacted prompts, your redaction check, and what you kept, checked or rejected.
- **The final report keeps the real values.** AI-assisted drafts use placeholders, and the team puts the real values back.
- **No AI? There is another path.** If your team writes the report without AI, your teacher gives you a redacted-summary task to show the same skill.

> **Heads up**
>
> Work only on the lab equipment assigned to your team. Change one thing at a time and log it. Nothing unredacted goes to AI: no passwords, real-looking addresses, device names or configuration exports. Your AI-use reviewer approves every prompt before it is sent.

## Checkpoints

| Day | By the end of the day | Show your teacher |
|---|---|---|
| 1 · Organize | Your team has shared goals and roles, and you have gathered every user report. | Goals, roles and the report list |
| 2–3 · Diagnose and fix | Every fault has a theory and a fix, each logged. | Troubleshooting logs |
| 4 · Verify | You have proof that every station works again. | Verification evidence |
| 5 · Draft | The report is drafted, with AI help from redacted inputs only. | Draft and AI-use log |
| 6 · Review and submit | Every AI-drafted section has been checked against your evidence. | Final report |

## Questions to investigate

1. Which reports describe the same problem, and which describe different ones?
2. What do the working devices have in common, and what is different about the broken ones?
3. Which fault would you fix first to get the most people working again?
4. Is any symptom misleading? What looks like one problem but is really another?
5. What did AI get right in your drafts, and what did your evidence prove wrong?

## Toolbox

Use what you need. You won't need all of these, and you may find others.

| Tool | What it's for |
|---|---|
| Indicator lights on the router, access point and stations | Power, link and activity at a glance |
| `ping` | Whether one device can reach another |
| `ipconfig` or `ip addr` | A station's IP address, subnet mask and gateway |
| Winbox, WebFig or SSH | Looking at the router and access point settings |
| Cable tester | Whether a cable works |

> **Tip**
>
> Fix the fault that stops the most people first, and log each change as you make it. Your log becomes most of your report.

## Turn in

- [ ] Your incident report, with the AI collaboration appendix (or the redacted-summary task).
- [ ] Your team's troubleshooting logs.
- [ ] Your AI-use log and redaction checks.
- [ ] Your reflection, typed in the boxes below.

## Reflection

1. Which fault was hardest to find, and what finally pointed you to it?
2. Describe one thing you kept out of an AI prompt, and why it had to stay out.
3. How did your role help the team, and what would you do differently next time?

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Diagnosis and fix | Faults not found | Some faults fixed | Every fault found, fixed and logged | Every fault fixed, with the reason each fix worked |
| Evidence and verification | No data | Data collected but not explained | Data explained; every station proven working | Also shows why a misleading symptom was not the cause |
| Incident report | Missing parts | Most parts, unclear | All parts, clear for the principal | Clear, with recommendations tied to each cause |
| AI and network data | Shared passwords, keys or internal details with AI | Avoided obvious secrets, but shared some internal details | Used AI for team work with all secrets kept out; redaction check shown | Wrote an AI-use guideline other teams could follow |
| Teamwork | No shared goals | Goals or roles unclear | Shared goals, clear roles, work finished | Roles rotated well and the team helped each other meet deadlines |

Credits: the school, its people and the user reports are made up for this course. The scenario follows the College Board's Unit 2 scenario, Computer Lab Disconnected. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
