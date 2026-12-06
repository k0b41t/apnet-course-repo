# Skip Check: NET-1 to NET-5

In this pathway, a student may go from AP CSP straight to AP Cybersecurity with the teacher's approval. Approval includes this short **practical check** of AI targets NET-1 to NET-5, scored at **Proficient** on the [AP Networking rubrics](https://ai-ed.omegabluecs.com/rubrics-ap-networking/). (Policy: see the AP Cybersecurity targets, [students who skip AP Networking](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#students-who-skip-ap-networking).)

The check covers the AI targets only. It doesn't replace AP Networking content. Students who skip should also review the networking basics that AP Cybersecurity assumes, such as IP addressing, segmentation, firewalls and the OSI model. The teacher decides how.

## Format

- About two class periods, done individually in the lab with the teacher present.
- The same safety rules and AI rules as the course ([lab safety](lab-safety-and-setup.md), [AI in this course](ai-in-this-course.md)).
- AI tools: the district-provisioned chat assistant. The no-AI path uses printed saved responses.

## Tasks

| Task | Target | What the student does | Proficient means (see rubric) |
|---|---|---|---|
| A · Fix a fault | [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) | Diagnose and fix a fault set up on a RouterOS VM or lab device (for example, a wrong default gateway or a DHCP pool problem). Ask the AI for possible causes, then verify each one with commands before acting. Fill in the troubleshooting log. | Troubleshoots with and without AI, explains how the AI helped and verifies every suggestion before acting |
| B · Critique an AI design | [NET-2](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs-cb) | Write a prompt for a small-office network (users, devices, budget), then find errors, gaps and overcomplication in the AI's design. Fix it and build the core of it in a RouterOS VM. | Detailed prompt; errors and gaps identified; corrected design built |
| C · Choose controls | [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) | For a given small network with three threats, write a mitigation plan without AI, then with AI. Compare them and choose. | Both plans, compared against the threats, with a justified final choice |
| D · Redact and collaborate | [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext) | Take a provided configuration export full of secrets and real-looking addresses, redact it with the checklist, then use AI to draft documentation from the redacted version. | No secrets or internal details shared; the redaction check is shown |
| E · Read the alerts | [NET-5](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-5--how-machine-learning-watches-the-network-ext) | Sort 10 alerts from an anomaly-detection tool (with traffic summaries) into true and false alarms, and explain what "normal" the model learned. | Explains how the model flags anomalies; sorts the alerts and explains each one |

## Scoring and decision

- Each task is scored on its NET rubric. **All five at Proficient** means the check is passed.
- If a task falls short, the teacher may assign targeted practice from the matching lessons and recheck that task.
- Record the result and the approval in the student's pathway plan (AP CSP Lesson 5.5).

## Teacher materials (to prepare)

- RouterOS VM snapshot with the Task A fault, and its answer key
- Task B scenario card
- Task C network diagram and threat list
- Task D configuration export (made-up, full of secrets for practice)
- Task E alert set with traffic summaries and an answer key
