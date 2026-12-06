# College Board Resources

College Board resources are used as published, and the lessons in this repo are built around them. Lessons name the resource and topic; they don't copy it. Teachers reach these through AP Classroom and AP Central.

| Resource | What it is | How this course uses it |
|---|---|---|
| AP Networking Course Framework (2026–27 pilot) | Topics, learning objectives (LOs), essential knowledge (EK) and course skills | Source of every code in this repo |
| Unit scenarios | One real-world scenario per unit with suggested deliverables. Teachers may use their own scenarios instead of the provided ones or alongside them. | Each unit's project is built on its scenario |
| AP Classroom | Practice questions and checks (as they become available for the national launch) | Exit checks and unit checks |
| Exam information | The first national AP Networking Exam is in May 2028, fully digital in Bluebook. Format and weightings are not yet published. | Update the review plan when published |
| AP Networking credential | Available to students with qualifying exam scores, starting in 2027–28 | Mentioned in career lessons |

## Unit scenarios

| Unit | Scenario | Suggested deliverable | Our project |
|---|---|---|---|
| 1 | 1A · The Case of the Sluggish Device | Device recovery walkthrough | [Unit 1 project](../units/01-my-connections/projects/scenario-1a-device-recovery-walkthrough.md) |
| 2 | 2A · Computer Lab Disconnected | Network troubleshooting incident report | [Unit 2 project](../units/02-my-shared-connections/projects/scenario-2a-incident-report.md) |
| 3 | 3A · Game Day Network Design | Event network document | [Unit 3 project](../units/03-many-connections/projects/scenario-3a-game-day-network.md) |
| 4 | 4A · Grocery Store Downtime | Incident evidence and impact report | [Unit 4 project](../units/04-global-connections/projects/scenario-4a-grocery-store-downtime.md) |

## Professional and legal norms

The framework expects teachers to introduce professional norms (for example, from ISC2) and the laws and regulations on sensitive data (PII, health information, student records, financial records, PCI DSS) throughout the course. In this repo, the norms first appear in Lesson 1.0 and come back in each unit's security lessons.

## Commands in the framework vs. RouterOS

The framework names generic and other-vendor commands, such as `ping`, `ipconfig`/`ifconfig`, `traceroute`/`tracert`, `ls`, `cd`, `sftp`, and a switch command for showing VLANs. Lessons teach the concept and the command as the framework shows it, then the RouterOS equivalent (for example, `/ping`, `/tool traceroute`, `/ip address print`, `/interface bridge vlan print`). On the exam, students should expect the framework's commands.

*Last verified: 2026-12-06.*
