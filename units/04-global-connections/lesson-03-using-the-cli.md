# Lesson 4.3 · Tools of Network Analysts: Using the CLI

| | |
|---|---|
| **Unit** | 4 · Managing Our Global Connections |
| **Duration** | 5 periods |
| **CB topic** | 4.3 — LO 4.3.A, 4.3.B (EK 4.3.A.1–4.3.A.7, 4.3.B.1–4.3.B.5) |
| **Skills** | 1.C, 1.D |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- read CLI prompts and paths (Linux `/` and `$`; Windows drive letters and `>`), and use the command–options–arguments syntax (4.3.A)
- navigate file systems with `pwd`, `ls` (including `-a` and a path), `dir`, `cd` (subdirectory, `..`, `~`, `/`), and get help with `help` and `man`
- transfer files securely with SFTP over SSH: `sftp user@host`, then `ls`, `cd`, `pwd`, `get` and `put` inside the session (4.3.B)

## Materials

- A Raspberry Pi per team, running SSH/SFTP with a student lab account (the teacher sets up the accounts)
- Student devices with a terminal (or a district-approved SSH/SFTP client)
- Sample files (made-up configuration notes and logs from the lab)
- Optional: RouterOS SSH access to a VM, to compare the RouterOS CLI

## Safeguards

- Connect only to your team's Pi, with your lab account. No connections to other hosts.
- Never type real passwords where others can see the screen. Lab passwords stay on the team card.

## Sequence

**Day 1 · Where am I?**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** prompts, paths, and the command–options–arguments pattern (EK 4.3.A.1–4.3.A.4). |
| 30 min | **Navigate:** `pwd`, `ls`, `ls -a`, `ls <path>`, `cd`, `cd ..`, `cd ~`, `cd /` on the Pi (over SSH) and on Windows (`dir`, `cd`). Complete a "find the file" scavenger hunt in a prepared directory tree. |
| 5 min | **Exit check.** |

**Day 2 · Help yourself**

| Time | Activity |
|---|---|
| 20 min | **`help` and `man`:** use them to learn two new options without searching the web (EK 4.3.A.7). |
| 25 min | **Speed round:** paired navigation challenges. |
| 5 min | **Exit check.** |

**Days 3–4 · SSH and SFTP**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** SSH encrypts remote sessions; SFTP uses SSH so files and logins are encrypted, unlike FTP (EK 4.3.B.1–4.3.B.2). |
| 75 min (over 2 days) | **Transfer:** `sftp labuser@<team-pi-address>`, navigate the remote files, `get` a log file, edit a local note, `put` it back to a submissions folder. Verify on the Pi with `ls`. Compare with RouterOS: connect over SSH to a VM and run `/file print`. |

**Day 5 · CLI practical**

| Time | Activity |
|---|---|
| 40 min | **Practical:** a written task list (navigate, find, download, upload, verify), done individually. |
| 10 min | **Review.** |

## College Board resource

AP Classroom Topic 4.3 questions, when available. The framework names `ls`, `cd`, `dir`, `pwd`, `help`, `man` and `sftp` (with `get` and `put`). Practice those exact commands.

## Assessment

The CLI practical (formative or quiz grade).

## Accessibility and print

A printed command reference card. Terminal font size can be increased, and a screen reader works with the terminal.

## Teacher notes

Create per-student lab accounts on each Pi, with home directories and no admin rights. Reset the Pis from an image after the unit.
