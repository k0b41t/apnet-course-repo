# Lesson 4.2 · The Language of the Network: Protocols and the OSI and TCP/IP Models

| | |
|---|---|
| **Unit** | 4 · Managing Our Global Connections |
| **Duration** | 6 periods |
| **CB topic** | 4.2 — LO 4.2.A, 4.2.B, 4.2.C (EK 4.2.A.1–4.2.C.2) |
| **Skills** | 1.A, 3.B |
| **AI targets** | [NET-1](https://ai-ed.omegabluecs.com/cte-ap-networking/#net-1--troubleshoot-with-and-without-ai-cb) applied |
| **AI type** | Chat assistant, Day 6 |
| **No-AI alternative** | Printed saved AI suggestions for the fault |

## Objectives

Students will be able to:

- describe the purpose of common protocols: identifying devices and networks (MAC, ARP, IP), packaging and verifying data (ICMP, TCP, UDP), and services (FTP and SFTP, HTTP and HTTPS, DNS, DHCP, and others in the framework) (4.2.A)
- describe the OSI model's seven layers and the TCP/IP model's four layers, how they correspond, and the protocol data unit at each layer (4.2.B)
- use the models to troubleshoot, choosing bottom-up, top-down or divide-and-conquer approaches based on the symptoms (4.2.C)

## Materials

- Protocol cards; OSI/TCP-IP layer mat
- Team kits and RouterOS virtual machines
- Optional: a packet capture of **lab traffic only**, prepared by the teacher on the isolated lab network

## Safeguards

- Captures are made only on the isolated lab network, by the teacher or with teacher supervision, and stay in the class folder.

## Sequence

**Days 1–2 · Protocols by job**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** EK 4.2.A, with protocols grouped by job. |
| 70 min (over 2 days) | **Protocol hunt:** in the lab, see each protocol in action: ARP table, ICMP (`ping`), DHCP leases, DNS lookups (`nslookup`), and HTTP vs. HTTPS to a lab web page. If using the teacher's lab capture, find each protocol in it. |

**Days 3–4 · The models**

| Time | Activity |
|---|---|
| 20 min | **Mini-lesson:** OSI layers 1–7 and TCP/IP layers, how they map, and PDUs (bits, frames, packets, segments, data) (EK 4.2.B). |
| 70 min (over 2 days) | **Layer mat:** place devices, protocols, PDUs and problems on the layer mat. Then follow a web request down the sender's stack and up the receiver's. |

**Days 5–6 · Troubleshoot by layer**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** bottom-up, top-down and divide-and-conquer approaches; which to choose for which symptoms (EK 4.2.C). |
| 30 min | **Practice:** 8 symptom cards. Pick an approach and the first layer to check. |
| 45 min (Day 6) | **Live faults:** two faults in the VM lab (a DNS server misconfigured; an interface disabled). Write your layer-based plan, then compare it with the chat assistant's suggestions (redacted symptoms). Test, fix, log. |

## College Board resource

AP Classroom Topic 4.2 questions, when available.

## Assessment

The protocol hunt, the layer mat and the troubleshooting plans (formative).

## Accessibility and print

The layer mat and cards are printable and tactile. Captures are also described in text.

## Teacher notes

Expect the exam to use OSI layer numbers and names. Build quick daily warm-ups around them.
