# Lesson 2.1 · Missed Connection: Troubleshooting My SOHO Network

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 6 periods |
| **CB topic** | 2.1 — LO 2.1.A, 2.1.B (EK 2.1.A.1–2.1.A.4, 2.1.B.1–2.1.B.5) |
| **Skills** | 3.A, 3.B, 3.C, 3.D |
| **AI targets** | [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) applied ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-1--troubleshoot-with-and-without-ai)) |
| **AI type** | Chat assistant, Day 5 |
| **No-AI alternative** | Printed saved AI suggestions for the same symptoms |

## Objectives

Students will be able to:

- identify likely root causes of a SOHO network issue: hardware failure from indicator lights, congestion or failure from `ping` response times and packet loss, incorrect IP configuration from `ipconfig`/`ifconfig` (2.1.A)
- recognize an APIPA address (169.254.x.x) as a failed DHCP lease and a loopback-only address as a disabled adapter
- choose and verify solutions: swap cables or ports; move from wireless to wired, pause large downloads or move closer when response times exceed 100 ms or packet loss is above 1–2%; release and renew the address; enable the adapter or restart (2.1.B)

## Materials

- One SOHO kit per team: a MikroTik router with DHCP serving the lab LAN, an access point, two client devices, cables
- RouterOS virtual machines for teams waiting for hardware
- Device manuals or labels for the indicator lights
- Course troubleshooting log

## Safeguards

- Lab network only. The `ping` target is a lab address or the teacher's approved uplink test address. Students don't ping or test outside hosts unless the teacher sets that up.
- Day 5 AI prompts: symptoms and redacted output only.

## Sequence

**Day 1 · Quick fixes and indicator lights**

| Time | Activity |
|---|---|
| 10 min | **Warm-up:** "The whole house lost Wi-Fi. What do you check first?" |
| 20 min | **Mini-lesson:** quick fixes (restart, reseat, replace cables), then reading indicator lights with the manual (EK 2.1.A.1–2.1.A.2). |
| 20 min | **Light hunt:** teams read and record the lights on their router and access point in normal and unplugged states. |

**Day 2 · ping**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** `ping` measures reachability, response time and packet loss. The rule of thumb: over 100 ms or more than 1–2% loss suggests congestion or a problem. RouterOS equivalent: `/ping <address> count=10`. |
| 30 min | **Measure:** ping the router, a lab server and the uplink test address from a client on Wi-Fi and on Ethernet, with and without a large lab download running. Record the times and loss. |
| 5 min | **Exit check:** "Your ping shows 240 ms and 5% loss. Name two things to try." |

**Day 3 · IP configuration**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** `ipconfig` (Windows) and `ifconfig`/`ip addr` (Linux, macOS). What a normal address looks like, what an APIPA address (169.254.x.x) means, and what a loopback-only address (127.0.0.1) means. `ipconfig /release` and `/renew`. On the RouterOS side: `/ip dhcp-server lease print`. |
| 30 min | **Cause it, fix it:** with the teacher's permission, disable the DHCP server on your team's router. Watch the client get an APIPA address. Re-enable DHCP, renew the client's address, and verify. |
| 5 min | **Exit check.** |

**Day 4 · Fault rotation**

| Time | Activity |
|---|---|
| 45 min | **Teams swap kits.** The teacher has added one fault per kit: a bad cable, the wrong access point passphrase, the DHCP pool exhausted, a client adapter disabled. Use the full process and log it. |
| 5 min | **Share** the hardest find. |

**Day 5 · AI as a second opinion**

| Time | Activity |
|---|---|
| 15 min | **Your theory first:** for a new fault, write your top causes. |
| 20 min | **Ask the chat assistant** with redacted symptoms and output. Test each suggestion with a command before changing anything. |
| 15 min | **Log:** what the AI got right or wrong, and the redaction check. |

**Day 6 · Verify and document**

| Time | Activity |
|---|---|
| 30 min | **Verification standards (EK 2.1.B.5):** for each fault from Days 4–5, prove it's fixed: Internet and lab resources reachable, no delay. If not, continue the process. |
| 20 min | **Exit check:** a short scenario quiz on choosing the cause and solution. |

## College Board resource

AP Classroom Topic 2.1 questions, when available. This lesson sets up Scenario 2A.

## Assessment

Logs and the Day 6 quiz (formative). The Day 5 AI comparison adds NET-1 evidence.

## Accessibility and print

Indicator light charts and command references are printable. Command output can be read aloud by a partner.

## Teacher notes

Keep the DHCP-off demo inside each team's kit so it doesn't affect other teams. Restore baselines after Day 4.
