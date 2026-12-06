# Troubleshooting Log

Used all year (it continues the log from AP CSP Unit 5). Change **one thing at a time**, undo what doesn't help, and write everything down.

**Problem / scenario:** ____________________ **Device(s):** ____________ **Date:** ________

## 1. Gather information

- What exactly happens? Who reported it, and when?
- What still works? What changed recently?
- Quick fixes tried first (restart, check cables, reconnect), and their results:

## 2. Diagnostic data

| Check | Tool or command | Result |
|---|---|---|
| Physical: lights, cables, power | Look | |
| Device resources: CPU, RAM, storage, temperature | Task manager / `/system resource print` | |
| Address settings | `ipconfig` / `ifconfig` / `/ip address print` | |
| Reachability | `ping` / `/ping` | |
| Path | `tracert` / `traceroute` / `/tool traceroute` | |
| Wireless: signal, SSID, security | Network icon / signal analyzer / `/interface wifi registration-table print` (`/interface wireless …` on older devices) | |

## 3. Theory of probable cause

| # | Hypothesis | Source: me or AI? | How I'll test it | Result |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

**AI rule:** describe the symptoms, not the secrets (see the [redaction checklist](redaction-checklist.md)). Every AI hypothesis gets tested with a command or check **before** anything changes.

## 4. Plan and implement

Rank possible solutions by time, difficulty and cost. Try simple, nondisruptive ones first.

| # | Change made (one at a time) | Saved config before? | Result | Kept or undone? |
|---|---|---|---|---|

## 5. Verify

How did you confirm it's fixed? (Apps respond normally; the network and the Internet are reachable; the user confirms.)

## 6. Prevent

What would stop this from happening again?
