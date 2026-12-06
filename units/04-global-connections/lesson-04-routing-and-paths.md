# Lesson 4.4 · How Data Travel the Internet: Routing, Metrics and Paths

| | |
|---|---|
| **Unit** | 4 · Managing Our Global Connections |
| **Duration** | 6 periods |
| **CB topic** | 4.4 — LO 4.4.A, 4.4.B, 4.4.C (EK 4.4.A.1–4.4.C.3) |
| **Skills** | 1.A, 1.C, 3.A |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- explain how data travel between networks: NAT for private addresses, routing tables, hops through gateways and ISP routers, and final delivery on the destination network (4.4.A)
- explain how static routes and dynamic routing protocols choose paths using metrics, and why paths change when conditions change (4.4.B)
- determine the path of data with `traceroute`/`tracert`: count hops, and find delays and points of failure (4.4.C)

## Materials

- RouterOS virtual machines: a 4-router topology with two paths between two networks
- Team router (NAT on the uplink)
- Student devices for `tracert`/`traceroute`

## Safeguards

- Routing changes happen only in the VM lab. Traces go to lab addresses and to destinations the teacher has approved.

## Sequence

**Day 1 · NAT and the gateway**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** private addresses and NAT; the first hop is the gateway (EK 4.4.A.1–4.4.A.5). |
| 30 min | **Observe:** on the team router, view the NAT rule (`/ip firewall nat print`) and active connections (`/ip firewall connection print`) while a client browses an approved test page. |
| 5 min | **Exit check.** |

**Days 2–3 · Routing tables and static routes**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** routing table entries: destination and mask, next hop, interface, metric (EK 4.4.B.1). |
| 70 min (over 2 days) | **VM lab:** add static routes (`/ip route add dst-address=… gateway=…`) so network A reaches network B. Read the table (`/ip route print`), test with `ping`, and add a second path with a higher distance as a backup. |

**Day 4 · Dynamic routing and metrics**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** routing protocols, metrics (distance, speed, bandwidth), lowest metric wins, and metrics change with conditions (EK 4.4.B.2–4.4.B.4). |
| 30 min | **Demo (teacher-built VM lab with a dynamic routing protocol such as OSPF):** disable the preferred link and watch the routes change. |
| 5 min | **Exit check:** "Why did traffic switch paths?" |

**Days 5–6 · traceroute**

| Time | Activity |
|---|---|
| 20 min | **Read output:** hops, addresses or names, response times; finding delays and failures (EK 4.4.C). |
| 70 min (over 2 days) | **Trace:** in the VM lab (`/tool traceroute` and from clients), trace before and after a link failure, and count the hops. From a lab client, trace an approved outside destination. Explain where delays appear. |

## College Board resource

AP Classroom Topic 4.4 questions, when available.

## Assessment

The static route lab, the trace explanations and the exit checks (formative).

## Accessibility and print

Topology diagrams and trace outputs are printable, with text descriptions.

## Teacher notes

Build and snapshot the 4-router VM topology ahead of time. It's reused in Lesson 4.6 for redundancy.
