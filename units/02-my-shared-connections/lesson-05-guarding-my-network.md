# Lesson 2.5 · Guarding My Network: Identifying Security Needs

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 4 periods |
| **CB topic** | 2.5 — LO 2.5.A, 2.5.B (EK 2.5.A.1–2.5.A.4, 2.5.B.1–2.5.B.5) |
| **Skills** | 2.A, 2.B |
| **AI targets** | [NET-3](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-3--choose-security-controls-with-and-without-ai-cb) developed ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-3--choose-security-controls-with-and-without-ai)) |
| **AI type** | Chat assistant, Day 3 |
| **No-AI alternative** | A printed AI mitigation list for the same scenario |

## Objectives

Students will be able to:

- identify the impacts of SOHO vulnerabilities: unauthorized changes through default credentials and settings; data loss or malware from outdated firmware or untrusted devices; lateral movement through insecure IoT or guest devices (2.5.A)
- choose controls: change default credentials, use WPA2 or WPA3, disable WPS, update firmware, isolate IoT devices, and set up a separate guest network (2.5.B)

## Materials

- Team SOHO kits (restored to a deliberately "weak" baseline by the teacher: a default admin user, WPS on where the hardware supports it, old firmware noted)
- Made-up SOHO scenario: a family with smart cameras, a smart TV and frequent guests

## Safeguards

- Audit only your team's kit. These are lab devices set up to be weak on purpose.
- Day 3 prompts use the made-up scenario only.

## Sequence

**Day 1 · What's weak, and so what?**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** EK 2.5.A.1–2.5.A.4, with the impacts in plain terms. |
| 30 min | **Audit your kit:** list each weakness and its possible impact (who could do what). |
| 5 min | **Exit check.** |

**Day 2 · Fix it on RouterOS**

| Time | Activity |
|---|---|
| 45 min | **Harden:** create a new admin user with a strong password and disable or remove the default one; set WPA2/WPA3; disable WPS if your hardware has it; check for updates (`/system package update check-for-updates`, with the teacher controlling the actual update); document each change. |
| 5 min | **Verify** that you can still log in and that clients still connect. |

**Day 3 · Mitigations with and without AI**

| Time | Activity |
|---|---|
| 15 min | **Without AI:** a mitigation plan for the family scenario. |
| 20 min | **With AI:** ask for a plan for the same scenario. Compare: what fits a family, and what's overkill? |
| 15 min | **Final plan:** justified and credited. Log the AI use. |

**Day 4 · Guest network preview**

| Time | Activity |
|---|---|
| 30 min | **Why guest networks:** isolate visitors and unknown devices (EK 2.5.B.5). Sketch how your kit would add a guest SSID kept separate from the main LAN. You build it in Lesson 2.6. |
| 20 min | **Exit check:** match five vulnerabilities to controls. |

## College Board resource

AP Classroom Topic 2.5 questions, when available.

## Assessment

The audit, hardening documentation and Day 3 plan (formative NET-3 evidence).

## Accessibility and print

Audit and plan templates are printable.

## Teacher notes

Prepare the weak baseline as a saved configuration so it can be restored quickly. Firmware updates on lab gear are done by the teacher, on the teacher's schedule.
