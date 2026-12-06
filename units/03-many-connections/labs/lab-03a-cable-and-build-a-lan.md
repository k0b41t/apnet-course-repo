# Lab 3A · Cable and Build a LAN

| | |
|---|---|
| **Unit** | 3 · Managing Many Connections |
| **Duration** | 3 periods (before Lesson 3.3, Days 4–5) |
| **CB topics / skills** | 3.3 (LO 3.3.C; EK 3.3.C.1–3.3.C.2); skills 1.C, 1.D |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Goal

Students make and test straight-through Ethernet cables, label them, and cable the team LAN to their design.

## Safeguards

- **Safety glasses** while stripping, cutting and crimping. Cut away from your body. Put scraps in the bin.
- Equipment is **powered off** while cabling. Power on only after the teacher checks the layout.
- Label every cable at both ends.

## Materials

UTP cable, RJ45 connectors, cable or wire strippers, crimpers, a cable tester, a labeling tool, safety glasses, the team kit (router, switch, access point), the team's design from Lessons 3.1–3.2.

## Steps (student)

**Day 1 · Make a cable**

1. Strip about 1 inch of jacket without nicking the wires.
2. Untwist and order the wires to the T568B standard (or the standard the teacher assigns), and use the same standard at both ends.
3. Trim them evenly, insert them into the RJ45 connector with every wire reaching the end, and crimp.
4. Repeat on the other end, then test with the cable tester. Record pass or fail, and remake failed cables.

**Day 2 · Cable the LAN**

5. Check the layout against your design: which ports go to which devices, and which ports are trunks or VLAN access ports.
6. Cable it, label both ends, and record the port map.
7. The teacher checks it, then you power on.

**Day 3 · Verify**

8. Check the link lights on every port, then confirm the links in RouterOS (`/interface print`).
9. Fix any bad cable or wrong port. Update the port map.

## Record

| Cable label | From (device, port) | To (device, port) | Tester result | Link verified |
|---|---|---|---|---|

## Assessment

Cable test results, the labeled port map and link verification (completion and accuracy).
