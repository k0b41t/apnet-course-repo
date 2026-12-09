# Project · Scenario 4A: Grocery Store Downtime

| | |
|---|---|
| **Unit** | 4 · Managing Our Global Connections |
| **Duration** | 3 days (pairs or teams of 3) |
| **CB topics / skills** | 4.1, 4.2, 4.5; skills 2.A, 3.A, 3.B, 4.C |
| **AI targets** | [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) and [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext) applied |
| **AI type** | Chat or notebook assistant (optional), with redacted, made-up evidence only |
| **No-AI alternative** | Complete the report without AI |

**Student version:** [Scenario 4A student scenario (PDF)](https://github.com/k0b41t/apnet-course-repo/blob/main/units/04-global-connections/projects/s4a-grocery-store-downtime-student.pdf), with fillable reflection boxes; the same scenario as a [web page](s4a-grocery-store-downtime-student.md). Give it to each team. It frames the task as a request from a made-up grocery store's manager and lists what is in the evidence packet; you still provide the packet itself, and states the mission, the constraints, the checkpoints and the scoring, and leaves the process to the team. The rest of this page is the teacher version. To change the student version, edit the `-student.md` file and regenerate the PDF with the AI Education guide's `resources/brand/documents/tools/md2pdf.py`.

## The task (student-facing)

Based on the College Board's **Scenario 4A · Grocery Store Downtime**. You're an IT support intern at a local grocery store. On a busy Saturday morning, prices are wrong, the inventory system shows items as out of stock, and payments are unreliable. The manager fears a security incident affecting confidentiality, integrity and availability all at once.

Investigate what happened, identify which parts of the CIA triad were compromised, and judge the short- and long-term impacts. Compile your findings into an **incident evidence and impact report** for store management.

The teacher gives you an evidence packet (made-up): register and inventory logs, IDS/IPS alerts, network monitoring graphs, staff reports, and a timeline.

## The report must include

- **Incident summary:** what happened, when, and which systems or services were affected
- **CIA triad analysis, with evidence for each:**
  - Confidentiality: what sensitive data may have been accessed or exposed? What supports this?
  - Integrity: were records or systems changed without authorization? What's the proof?
  - Availability: were services down or degraded? What symptoms were seen?
- **Impact assessment:** short-term disruptions to customers, staff and operations; long-term impacts on sales, reputation and customer trust
- **Recommendations:** controls from Lessons 4.5–4.6 (segmentation of the payment systems, monitoring, redundancy, policies)
- **If AI was used:** the redacted prompts, what you kept, and what you checked against the evidence

## Milestones

| Day | Milestone |
|---|---|
| 1 | Read the evidence packet; build the timeline; sort the evidence into C, I and A |
| 2 | Draft the analysis and impacts; recommendations |
| 3 | Review every claim against the evidence; finalize; submit |

## Safeguards

- The evidence is made up and contains no real people's data.
- If you use AI, give it only summarized evidence, with no names or card-like numbers, even made-up ones.

## Scoring

- **Report checklist** (the College Board scenario suggestions above), with evidence-based claims.
- NET-1 and NET-4 evidence where AI was used.

## Teacher notes

Plant one red herring in the evidence: a performance alert unrelated to the incident (EK 4.5.C.4). Strong reports explain why it's not part of the attack.
