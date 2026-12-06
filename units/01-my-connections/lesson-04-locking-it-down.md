# Lesson 1.4 · Locking It Down: Securing My Device

| | |
|---|---|
| **Unit** | 1 · Managing My Connections |
| **Duration** | 5 periods |
| **CB topic** | 1.4 — LO 1.4.A, 1.4.B, 1.4.C (EK 1.4.A.1–1.4.A.5, 1.4.B.1–1.4.B.6, 1.4.C.1–1.4.C.4) |
| **Skills** | 2.C, 2.D |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- implement strong passwords and passphrases: length, complexity, no personal information or common words, and lockout after failed attempts (1.4.A)
- implement device and account security practices: verify message sources, use secure connections (VPN, HTTPS), keep software and firmware updated, use unique passwords, change default credentials, and configure MFA, screen locks and app permissions (1.4.B)
- configure wireless security on an access point: WPA3 recommended and WPA2 the minimum (WEP and WPA are insecure), a unique SSID, and a long, complex, unique passphrase (1.4.C)

## Materials

- A lab MikroTik access point (or a RouterOS virtual machine for the configuration walkthrough), one per team
- Student devices
- Password-strength practice sheet (made-up passwords only)

## Safeguards

- **Never** type or share your real passwords in class activities. Strength practice uses made-up examples.
- Lab access point passphrases are written on the team's lab card only. They don't go in screenshots, docs or AI prompts.
- Teams configure only their assigned access point.

## Sequence

**Day 1 · Passwords and passphrases**

| Time | Activity |
|---|---|
| 10 min | **Warm-up:** "Which is stronger: `P@ssw0rd!` or `purple tractor sings at noon`?" |
| 25 min | **Mini-lesson:** what makes a password strong (EK 1.4.A.1–1.4.A.5): length, complexity, no personal information, passphrases, and lockouts that stop guessing. |
| 15 min | **Practice:** rate and improve 10 made-up passwords, and write two passphrases you could remember (don't use them for anything real). |

**Day 2 · Account and device practices**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** EK 1.4.B.1–1.4.B.6. Phishing checks, secure connections, updates, unique passwords, default credentials (including IoT devices), MFA, screen lock, app permissions. |
| 25 min | **Hardening checklist:** students check their own school device's settings (screen lock, updates, permissions) without sharing any results that are private. |
| 5 min | **Exit check:** "Why change the default password on a smart speaker?" |

**Days 3–4 · Configure wireless security**

| Time | Activity |
|---|---|
| 15 min | **Concept:** wireless encryption and authentication (EK 1.4.C.1–1.4.C.4). Why WEP and WPA are insecure. |
| 15 min | **Walkthrough (RouterOS VM or projector):** where wireless security lives in RouterOS (Winbox or WebFig): the SSID, the authentication types (WPA2-PSK and WPA3-PSK) and the passphrase. Also changing the device's default admin password and user. |
| 60 min (over 2 days) | **Configure:** each team sets its access point to a unique lab SSID, WPA3 (or WPA2/WPA3 mixed if older clients must connect), and a long, unique passphrase. Then change the admin password, connect a client and verify. Record each setting in the documentation (passphrase written only on the team lab card). |

**Day 5 · Verify and swap**

| Time | Activity |
|---|---|
| 30 min | **Peer audit:** teams swap documentation (not passwords) and check each other's configuration against the checklist: encryption level, a non-default SSID, a non-default admin password, a strong passphrase. |
| 15 min | **Fix and re-verify** any findings (skill 2.D). |
| 5 min | **Reset** the access points to the lab baseline if the teacher says so. |

## College Board resource

AP Classroom Topic 1.4 questions, when available.

## Assessment

The access point configuration and the peer audit, plus the password practice (formative). Practices from this lesson are checked again in Scenario 1A.

## Accessibility and print

The checklists are printable. Configuration can be done in Winbox, WebFig or the command line, whichever works best for the student.

## Teacher notes

- Exact menu names vary by RouterOS version and wireless package. Check the walkthrough against your devices' version before class.
- Keep a baseline backup of each access point so teams can be reset quickly.
