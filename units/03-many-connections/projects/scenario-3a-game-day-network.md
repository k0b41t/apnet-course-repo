# Project · Scenario 3A: Game Day Network Design

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 5 days (teams of 3–4) |
| **CB topics / skills** | 3.1–3.6; skills 1.B, 1.C, 2.B, 4.A–4.D |
| **AI targets** | [NET-2](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs-cb), [NET-4](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-4--collaborate-with-ai-and-protect-network-data-cb--ext), [NET-6](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-6--ai-on-the-network-and-ai-in-network-jobs-ext) applied |
| **AI type** | Chat assistant (design suggestions, evaluated); notebook assistant (documentation from redacted inputs) |
| **No-AI alternative** | Design and document without AI. Use the printed AI design to complete the evaluation section. |

**Student version:** [Scenario 3A student scenario (PDF)](https://github.com/k0b41t/apnet-course-repo/blob/main/units/03-many-connections/projects/s3a-game-day-network-student.pdf), with fillable reflection boxes; the same scenario as a [web page](s3a-game-day-network-student.md). Give it to each team. It frames the task as a request from a made-up school's event director and includes the event details (user groups, devices, venue and uplink), and states the mission, the constraints, the checkpoints and the scoring, and leaves the process to the team. The rest of this page is the teacher version. To change the event details, edit them in the `-student.md` file. To change the student version, edit the `-student.md` file and regenerate the PDF with the AI Education guide's `resources/brand/documents/tools/md2pdf.py`.

## The task (student-facing)

Based on the College Board's **Scenario 3A · Game Day Network Design**. Your school is hosting a regional gaming tournament with a live audience and an online livestream. Players, coaches, staff, judges and spectators all need the network. Slow or dropped connections could disrupt the stream, delay matches, or even change the outcome. Plan a network that supports every device and user type.

The teacher gives you the event details: the space, the user groups and the performance needs.

## The event network document must include

- a device list by user role
- the connection type (wired or wireless) for each device, with justification
- a network segmentation diagram that separates the user types (VLANs, subnets, SSIDs)
- the number of switches, ports and wireless access points needed
- the addressing plan: subnets per segment, gateways, DHCP pools, static devices
- firewall rules between segments (in order) and the guest controls
- **AI section:** your prompt, the AI's suggested design, and your evaluation (EK 3.2.D): what you kept, changed or rejected, and why
- **Network needs for AI or streaming services (NET-6):** the uplink bandwidth the livestream and any cloud services need, and how your design protects them

## Milestones

| Day | Milestone |
|---|---|
| 1 | Roles; requirements from the event details; prompt for the AI design |
| 2 | Evaluate the AI design; your own design and diagram |
| 3 | Addressing plan, firewall rules, device and port counts |
| 4 | Build one critical piece in a RouterOS VM (for example, the player segment and the firewall rules) and verify it |
| 5 | Documentation (AI-assisted from redacted inputs, then checked), final review, submit |

## Safeguards

- Event details are made up. Prompts include no real network details.
- Documentation drafts made with AI use placeholders. The final document keeps the real values.

## Scoring

- **Document checklist** (from the College Board scenario suggestions, plus the sections above).
- **AI target evidence:** NET-2 (evaluation of the AI design), NET-4 (redaction and collaboration), NET-6 (network needs for streaming and AI).
- **Team skills** (4.A–4.D).

## Teacher notes

Have one team present each design choice to the "event director" (the teacher), who asks "what happens if this switch fails?"
