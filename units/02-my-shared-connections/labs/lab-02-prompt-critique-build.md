# Lab 2 · Prompt, Critique, Build: An AI SOHO Design

| | |
|---|---|
| **Unit** | 2 · Managing My Shared Connections |
| **Duration** | 3 periods (after Lesson 2.6) |
| **CB topics / skills** | 2.3, 2.4 (LO 2.4.A), 2.5, 2.6; skills 1.B, 1.C, 1.D |
| **AI targets** | [NET-2](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs-cb) — **assessed** ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs)) |
| **AI type** | Chat assistant (district-provisioned) |
| **No-AI alternative** | Use the printed AI design for the same client card. Steps 2–5 are the same. |

## Goal

Students write a detailed prompt for a SOHO network, find what's wrong with the AI's design, correct it, and build the core of the corrected design.

## Safeguards

- The client is made up. Prompts include no real network details.
- Build in a RouterOS virtual machine first. Move to lab hardware only after the teacher checks the VM version.

## Client card (example)

*A three-person accounting office in a converted house: two desks upstairs, one downstairs, a shared printer, a NAS for client files, and visitors who need Wi-Fi. Budget: $600 for networking equipment. They have one ISP connection with a modem.*

## Steps (student)

1. **Prompt (Day 1):** write a prompt with users, devices, locations, performance needs, security needs and the budget. Save it.
2. **Run and critique (Day 1):** run it once, then mark up the design with the [Lesson 2.4 checklist](../lesson-04-ai-designs-and-media-server.md): unrealistic devices, overcomplication, addressing errors, coverage, cost, and fit.
3. **Correct (Day 2):** write the corrected design: device list, diagram, addressing plan (static and reserved vs. DHCP), media choices, guest network, and the security controls from Lesson 2.5.
4. **Build (Days 2–3):** build the core in a RouterOS VM, then on lab hardware: router LAN address, DHCP pool and reservations, guest network isolation, and hardened admin access.
5. **Verify (Day 3):** a client gets an address; the printer and NAS have their planned addresses; the guest can't reach the LAN. Record the evidence.
6. **Reflect:** which of your prompt details changed the AI's design the most? What did the AI get wrong that the client would have paid for?

## Record

| AI suggestion | Keep, change or reject | Reason (checklist item) |
|---|---|---|

Attach the prompt, the AI design, your corrected design, and the verification evidence. Credit the AI and log it.

## Assessment

Score with the **NET-2 rubric**. **Proficient:** the prompt includes users, devices and budget; errors, gaps and overcomplication in the AI's design are identified; a corrected design is built. **Advanced:** compares AI designs from different prompts and explains how prompt detail changed them.
