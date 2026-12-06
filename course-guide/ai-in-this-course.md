# AI in This Course

How students use AI in AP Networking, and the rules that keep that use safe. The pathway-wide best practices are on the guide's [AI tool access](https://ai-ed.omegabluecs.com/cte-ai-tool-access/#best-practices) page. Each lesson adds its own safeguards.

## What the College Board expects

The framework builds AI into three course skills (1.B, 2.B, 3.B: determine configurations, mitigations, and causes and solutions "with and without the support of AI") and into the Collaborate skill (4.C: implement AI as a collaboration tool). Three places in the course content deal with AI directly:

- **EK 1.1.A.7:** AI tools can help with troubleshooting, but they're used alongside traditional diagnostics and human judgment, and AI-suggested solutions are verified by hand.
- **LO 2.4.A:** evaluate an AI-generated SOHO network design, configuration or troubleshooting suggestion.
- **LO 3.2.D:** evaluate an AI-generated network configuration for a LAN with multiple segments.

## Access

- **District-approved, district-provisioned only.** Students use school-managed accounts. No personal accounts, and no tools outside district policy.
- **Age terms.** Pathway students are 13 or older. Confirm each provider's terms allow school-managed use by students 13–17, and turn on education or teen settings.
- **Individual sign-ins.** No shared class logins.

## AI types used

| AI type | Where it's used | No-AI alternative |
|---|---|---|
| Chat assistant | Troubleshooting help (NET-1), design and configuration suggestions (NET-2), mitigation plans (NET-3) | Printed saved AI responses the teacher prepared from the same prompt |
| Notebook assistant (source-grounded) | Team documentation and research (NET-4, NET-6) | Teacher-curated reading packet |
| AI-enabled detection tool (open-source, run locally on lab traffic) | Unit 4 IDS and anomaly lab (NET-5) | A printed alert set with traffic summaries |
| Agentic tool | Optional, only inside the isolated lab or a RouterOS virtual lab, never with real accounts or the school network | Not needed |

## The network-data rule (NET-4)

**Never put these into an outside AI tool:** passwords, Wi-Fi keys, API keys or certificates; real usernames; the school's or a home network's real IP addresses, device names or MAC addresses; full router or switch configurations; packet captures; logs from any network other than the isolated lab.

Before sharing anything about a network with AI, students run the [redaction checklist](../handouts/redaction-checklist.md): replace real values with placeholders (`<WIFI-PASSWORD>`, `10.X.X.0/24`, `SW-1`), remove secrets from exported configs, and describe the problem instead of pasting raw output. If something can't be redacted, a local model is used, or no AI at all.

## Verify before you act

AI suggestions are **never** applied straight to equipment. Students:

1. write down what the AI suggested
2. predict what it will do
3. check it against documentation or with a diagnostic command
4. test it in a RouterOS virtual machine when possible
5. apply it to lab hardware, then verify and record the result in the troubleshooting log

## Logging and credit

Students keep the course [AI-use log](../handouts/ai-use-log.md). In documentation and reports, AI help is credited ("Configuration draft suggested by a chat assistant; the firewall rules were rewritten by our team after testing").

## Teacher setup checklist

- [ ] District approval and provisioning confirmed for each AI type
- [ ] Provider age terms checked; education or teen settings on
- [ ] Printed no-AI materials ready for each unit
- [ ] Detection tool installed on the lab monitoring host, with access only to the isolated lab network
- [ ] Family letter sent (links to the [AP Networking targets](https://ai-ed.omegabluecs.com/cte-ap-networking/))
