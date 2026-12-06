# Lab Safety and Setup

Every lab in this course follows this page. Teachers review it with students in Lesson 1.0, and students sign the lab agreement at the end.

## The lab network

- **Isolated:** the lab network is physically separate from the school network. Lab equipment never plugs into school wall ports or school switches unless district IT has set up a dedicated, isolated uplink for the lab.
- **Internet access** (for updates and downloads), if any, goes through one teacher-controlled uplink router. Students don't change it.
- **Addresses:** the lab uses its own private address ranges, which are documented on the lab map and posted in the room.
- **Wireless:** lab access points use lab-only SSIDs, broadcast at low power, and are turned off at the end of class.

## Equipment

| Equipment | Used for |
|---|---|
| MikroTik routers (RouterOS) | SOHO and branch routers, DHCP, NAT, firewall, routing (Units 2–4) |
| MikroTik switches (RouterOS or SwitchOS) | Switching, VLANs, segmentation (Units 3–4) |
| MikroTik wireless access points | Secure wireless, guest and internal networks (Units 1–3) |
| RouterOS in virtual machines (Cloud Hosted Router, or CHR) | Individual practice; larger topologies; testing AI-suggested configurations before they touch hardware |
| Raspberry Pis | Small servers and projects: media server (2.4.B), SFTP server (4.3.B), syslog or monitoring host, IDS sensor (4.5) |
| Student devices | Troubleshooting (Unit 1), management through Winbox, WebFig or SSH |
| Cabling kit | Cable stripper, RJ45 connectors, crimping tool, tester, labeling tools, safety glasses (3.3.C) |
| Console and serial cables | Out-of-band management and recovery |

**RouterOS virtual machines:** CHR runs at the free license level with no time limit. The free level limits each interface's upload speed to 1 Mbps, which is plenty for configuration labs. Paid levels and a 60-day trial raise the limit if needed. Check MikroTik's current CHR licensing page before setup. Licenses for physical MikroTik devices come preinstalled.

## Before every lab (teacher)

- [ ] Devices reset to the lab baseline (a saved, known-good configuration, or a reset with no default configuration where the lab needs it)
- [ ] The lab map matches what's cabled
- [ ] Student lab accounts work; default admin passwords have been changed
- [ ] Virtual machines are reset to their snapshots

## Rules for students

1. **Lab network only.** Never connect lab equipment to the school network or a home network. Never configure, scan or capture traffic on any network except the isolated lab.
2. **Authorization.** Only work on the devices assigned to your team for that lab. Ask before touching any other device.
3. **Captures and logs stay in the lab.** Packet captures and logs contain data. Store them only in the class folder, and never upload them to outside tools or AI.
4. **Secrets stay secret.** Lab passwords stay off screenshots, shared docs and AI prompts (see the [network-data rule](ai-in-this-course.md#the-network-data-rule-net-4)).
5. **Change one thing at a time,** and record it in your troubleshooting log. Save a working configuration before big changes.
6. **Electrical safety.** Power off before moving equipment. Don't open power supplies. Keep liquids away. Report damaged cords.
7. **Cabling safety.** Wear safety glasses when cutting and crimping. Cut away from your body. Dispose of cable scraps in the bin.
8. **Leave it as you found it.** Reset or restore your devices at the end of the lab unless the teacher says otherwise.

## Professional norms

Network professionals have elevated access to systems and data, so they follow professional codes of ethics and data laws. Discuss examples from professional organizations in Lesson 1.0, and return to them in every security lesson.

## Lab agreement

*I will follow the lab safety rules. I will only configure or monitor the isolated lab network and the devices I'm assigned. I will keep lab passwords, captures and logs private, and I will never share them with outside AI tools.*

Student: ____________________ Date: __________ Family signature: ____________________

*Sources: MikroTik CHR licensing documentation (last verified 2026-12-06).*
