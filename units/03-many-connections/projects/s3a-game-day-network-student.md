---
title: S3A - Game Day Network
subtitle: Scenario 3A · Event network design
doc_type: Scenario
meta: [Scenario, 5 days, Teams of 3 to 4, AP Networking]
course: AP Networking
band: 9-12
updated: 2026-12-08
stats: ["340 | expected users", "5 | user groups", "5 | days"]
---

# S3A - Game Day Network

> **Your mission**
>
> Design the network for a one-day gaming tournament with a live audience and an online livestream. Hand the event director an **event network document** that covers every device, every user group and how you keep the stream and the matches running.

> **The situation**
>
> Mesa Verde High School is hosting the Inland Valley Esports Invitational in its gym next month. Eight teams will play in front of a live crowd, and the matches will stream online.
>
> The event director, Ms. Nakamura, wrote to your team: "Last year another school ran this event, and their Wi-Fi dropped during the final. The stream froze and a match had to be replayed. I need a plan that keeps players, the stream and the judges connected no matter how many people show up. Tell me what to buy and how to set it up."
>
> What network does the tournament need, and how will you prove it can handle game day?

## At a glance

| | |
|---|---|
| Organization | Mesa Verde High School, a made-up school |
| Your role | Network design team |
| Time | 5 days |
| Deliverable | An event network document, and one piece of it built and verified in a RouterOS virtual machine |

## What you have

The event details from Ms. Nakamura:

| User group | People | Devices | Needs |
|---|---|---|---|
| Players | 32 (8 teams of 4) | 32 gaming PCs at fixed stations | Low, steady delay; no drops during a match |
| Coaches | 8 | 8 laptops | Watch their team's games; message players between matches |
| Judges and officials | 4 | 4 laptops, 1 scoreboard display | A connection players can't reach; match results |
| Stream crew | 3 | 2 production PCs, 3 network cameras | About 20 Mbps of steady upload for the livestream |
| Staff | 5 | 2 ticket and snack payment stations, 3 phones | Payments always work |
| Spectators | about 300 | Their own phones | Guest internet access |

```text Venue notes
Space:    Main gym. Player stations on the floor along one wall;
          stream desk and judges' table on the stage; bleachers on both sides.
Wiring:   Two network wall jacks on the stage. No other wired drops in the gym.
Internet: One school uplink to the gym, 500 Mbps down / 100 Mbps up.
Power:    Enough outlets for the player stations; extension cords allowed on the floor.
```

## Constraints

- **Your document must include:** a device list by user group; wired or wireless for each device, with a reason; a segmentation diagram (VLANs, subnets, SSIDs); how many switches, ports and access points you need; an addressing plan (subnets, gateways, DHCP pools, static devices); firewall rules between segments, in order, and guest controls.
- **The AI section.** Ask an AI chat assistant for a design, then evaluate it: what you kept, changed or rejected, and why. If your team works without AI, your teacher gives you a printed AI design to evaluate.
- **Network needs for streaming and AI services.** Show the upload bandwidth the livestream and any cloud services need, and how your design protects them.
- **Build one piece.** Build one critical part of your design in a RouterOS virtual machine, such as the player segment and its firewall rules, and prove it works.
- **Documentation help from AI uses placeholders.** The final document keeps your real design values.

> **Heads up**
>
> The event is made up. Prompts to AI include only the event details on this page, never real network details from the lab or your school. Build and test only in your assigned virtual machines.

## Checkpoints

| Day | By the end of the day | Show your teacher |
|---|---|---|
| 1 · Requirements | Roles are set, the requirements are listed, and your prompt for an AI design is written. | Requirements list and prompt |
| 2 · Design | You have evaluated the AI's design and drawn your own. | Evaluation notes and diagram |
| 3 · Details | Addressing plan, firewall rules, and device and port counts are done. | Plan, rules and counts |
| 4 · Build | One critical piece works in a RouterOS virtual machine. | Your test results |
| 5 · Document and submit | The document is finished and checked by the whole team. | Final document |

## Questions to investigate

1. Which devices should never share a network segment, and why?
2. Which devices need a cable, and which can use wireless? What happens to wireless when 300 phones arrive?
3. Is the 100 Mbps upload enough for the stream, the players and the guests at the same time? What gets priority?
4. What did the AI's design get wrong, leave out or make too complicated?
5. What happens if one switch or one access point fails during the final?

## Toolbox

Use what you need. You won't need all of these, and you may find others.

| Tool | What it's for |
|---|---|
| A network diagram app | Drawing your segmentation diagram |
| A subnet calculator, or the method from Lesson 3.4 | Sizing your subnets |
| RouterOS virtual machine (Cloud Hosted Router) | Building and testing one piece of the design |
| `ping` and `/tool traceroute` | Proving what can and can't reach what |
| Your AI-use log and redaction checklist | Recording your AI design prompt and evaluation |

> **Tip**
>
> Start from the user groups, not the equipment. Once you know who must be kept apart and who needs what, the segments and rules follow.

## Turn in

- [ ] Your event network document, with the AI section.
- [ ] Proof that your RouterOS piece works (screenshots or exported test results, with passwords removed).
- [ ] Your AI-use log and redaction checks.
- [ ] Your reflection, typed in the boxes below.

## Reflection

1. Which design choice would you defend first if the event director pushed back, and why?
2. What did evaluating the AI's design teach you about writing a good prompt?
3. How is AI changing the job of someone who designs networks like this one?

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Devices and connections | Incomplete list | Most devices, few reasons | Every device, with a reason for its connection | Also plans for failures and growth |
| Segmentation and addressing | Missing | Segments or addresses don't match the needs | Segments, subnets and DHCP pools fit every group | Sized with room to grow, with reasons |
| Firewall and guest controls | Missing | Rules out of order or with gaps | Ordered rules keep groups apart; guests controlled | Rules tested in the VM, with results |
| Evaluating the AI design | Accepted the AI's design as given | Caught obvious errors only | Found errors, gaps and overcomplication; built a corrected design | Compared designs from different prompts |
| Streaming and AI network needs | Missing | Bandwidth named but not protected | Bandwidth calculated and protected in the design | Compares cloud and local processing for the event |
| Protecting network data | Shared real network details with AI | Shared some internal details | AI drafts used placeholders; redaction check shown | Wrote an AI-use guideline other teams could follow |
| Teamwork | No shared goals | Goals or roles unclear | Shared goals, clear roles, work finished | Roles worked well and the team met every checkpoint |

Credits: the school, the event, its people and the event details are made up for this course. The scenario follows the College Board's Unit 3 scenario, Game Day Network Design. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
