# Project · Scenario 2A: Network Troubleshooting Incident Report

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 6 days (teams of 3–4) |
| **CB topics / skills** | 2.1–2.6; skills 3.A–3.D, 4.A–4.D |
| **AI targets** | [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext) — **assessed** ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data)); [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) applied |
| **AI type** | Notebook or chat assistant, as a team collaboration tool |
| **No-AI alternative** | The team writes the report without AI. NET-4 is then shown through the redaction exercise in Lesson 2.2 plus a redacted-summary task the teacher assigns. |

**Student version:** [Scenario 2A student scenario (PDF)](https://github.com/k0b41t/apnet-course-repo/blob/main/units/02-my-shared-connections/projects/s2a-incident-report-student.pdf), with fillable reflection boxes; the same scenario as a [web page](s2a-incident-report-student.md). Give it to each team. It frames the task as a support request from a made-up school, and states the mission, the constraints, the checkpoints and the scoring, and leaves the process to the team. The rest of this page is the teacher version. The user reports list general symptoms; edit them in the `-student.md` file to match the faults you plant. To change the student version, edit the `-student.md` file and regenerate the PDF with the AI Education guide's `resources/brand/documents/tools/md2pdf.py`.

## The task (student-facing)

Based on the College Board's **Scenario 2A · Computer Lab Disconnected**. You're the school technology support team. During a computer science class, things go wrong: a screen goes black, and several computers lose connectivity. Investigate, restore functionality as quickly as possible, and deliver an **incident report** on the root causes and the steps you took.

The teacher builds the "computer lab" from the lab equipment (a router, an access point, several client stations) with several hidden faults from this unit.

## The report must include

- user descriptions of what stopped working and which devices were affected
- the diagnostic data you gathered, with explanations: indicator lights, `ping` results, IP configurations
- probable causes and possible solutions
- verification that functionality was restored
- recommendations to avoid similar issues
- an **AI collaboration appendix:** how the team used AI (for example, organizing notes, drafting sections, suggesting causes), the redacted prompts, the redaction check, what you kept, and what you verified or rejected

## Team roles (Collaborate 4.A–4.D)

Set shared objectives, then assign roles: incident lead, diagnostics, documentation, and verifier/AI-use reviewer. Roles rotate from Unit 1.

## Milestones

| Day | Milestone |
|---|---|
| 1 | Team objectives and roles; gather user reports |
| 2–3 | Diagnose and fix; troubleshooting logs |
| 4 | Verify; collect evidence |
| 5 | Draft the report with AI as a collaboration tool (redacted inputs only) |
| 6 | Review every AI-drafted section against the evidence; finalize; submit |

## Safeguards

- Lab equipment only. Change one thing at a time and log it.
- **Nothing unredacted goes to AI:** no passwords, real-looking addresses, device names or configuration exports. The AI-use reviewer signs off on every prompt before it's sent.
- The final report keeps the real values. The AI-assisted drafts use placeholders.

## Scoring

- **NET-4 rubric:** Proficient means AI supported the team's work and documentation while all secrets and internal network details stayed out, and the redaction check is shown.
- **Report checklist** (College Board scenario suggestions): user descriptions, diagnostic data, causes and solutions, verification, recommendations.
- **Team skills:** objectives, roles, completed work (4.A, 4.B, 4.D), from peer and teacher observation.

## Teacher notes

Plant at least one fault that needs two fixes (EK 1.1.A.6), plus one AI-tempting red herring (for example, a symptom that looks like a driver problem but is really an APIPA address).
