# Lesson 3.2 · Creating a Network: Switching, Topologies and AI Configurations

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 6 periods |
| **CB topic** | 3.2 — LO 3.2.A, 3.2.B, 3.2.C, 3.2.D (EK 3.2.A.1–3.2.D.3) |
| **Skills** | 1.A, 1.B |
| **AI targets** | [NET-2](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs-cb) developed ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-networking/#net-2--prompt-for-and-evaluate-ai-network-designs)) — LO 3.2.D |
| **AI type** | Chat assistant, Days 5–6 |
| **No-AI alternative** | A printed AI-generated LAN configuration to evaluate |

## Objectives

Students will be able to:

- explain how data travels through a segmented network: packet headers with source and destination IPs, comparing the destination with the local network, the default gateway, and routing tables (3.2.A)
- choose segmentation methods: physical segmentation, VLANs, subnetting, and wireless segmentation with multiple SSIDs (3.2.B)
- explain why star, mesh or hybrid topologies would be chosen, based on reliability, cost and ease of setup (3.2.C)
- evaluate an AI-generated configuration for a LAN with multiple segments: missing segments, requirements only partly met, and poor device or connection choices (3.2.D)

## Materials

- RouterOS virtual machines (two segments and a router); team hardware kits
- Topology cards and a reliability/cost/maintenance comparison sheet
- Chat assistant

## Safeguards

- AI prompts describe the made-up scenario's requirements, never real network details.
- AI configurations are tested **only** in a RouterOS VM first. An agentic tool, if used, works only inside the VM lab, with teacher approval.

## Sequence

**Day 1 · How a packet finds its way**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** local or remote? The host compares the destination with its own network, then sends it directly or to the gateway. The router checks its routing table (EK 3.2.A). |
| 25 min | **Trace:** on a two-segment VM lab, ping across segments. View the routing table (`/ip route print`) and the connected routes, then trace each hop. |
| 5 min | **Exit check.** |

**Days 2–3 · Segmentation methods**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** physical segmentation vs. VLANs vs. subnets vs. multiple SSIDs, and when to use each (EK 3.2.B.1–3.2.B.5). |
| 70 min (over 2 days) | **VLAN intro on RouterOS (VM, then a switch):** create a bridge with VLAN filtering, assign access ports to VLANs 10 and 20, set a trunk, and check it with `/interface bridge vlan print` (the RouterOS counterpart of the framework's switch VLAN command). Verify that devices in different VLANs can't talk until routing is added. |

**Day 4 · Topologies**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** star, mesh, hybrid; single points of failure (EK 3.2.C). |
| 25 min | **Choose:** for 4 scenarios (a small office, a hospital wing, a campus, a shop), choose a topology and justify it by reliability, cost and maintenance. |
| 5 min | **Exit check.** |

**Days 5–6 · Evaluate an AI LAN configuration (LO 3.2.D)**

| Time | Activity |
|---|---|
| 15 min | **Prompt:** write a detailed prompt for a 3-segment LAN (staff, student and IoT), with traffic flow, security policy, redundancy needs and physical layout (EK 3.2.D.1). |
| 30 min | **Evaluate:** check the AI's configuration for missing segments, requirements only partly met, and poor device or connection choices (EK 3.2.D.2). |
| 45 min (Day 6) | **Test in a VM:** apply the parts you'd keep (corrected) in a RouterOS VM. Does it meet every requirement? Write what you changed, and why. Log the AI use. |

## College Board resource

AP Classroom Topic 3.2 questions, when available.

## Assessment

The packet traces, VLAN verification, topology choices and the AI configuration evaluation (formative; the evaluation adds NET-2 evidence).

## Accessibility and print

Trace and topology sheets are printable. VLAN steps include a written checklist.

## Teacher notes

VLAN configuration differs between MikroTik switch models (bridge VLAN filtering vs. switch chip settings). Prepare the walkthrough for your hardware, and use VMs for the first pass.
