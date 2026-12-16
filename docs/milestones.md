# Engineering milestones

[← Back to overview](../README.md)

Each milestone had a written brief, automated tests and a recorded verdict. The **Recorded result** column uses the wording of the milestone record. Automated tests passing is never treated as acceptance. The P1 milestones below (27 September to 8 October) closed on the creator's live test, as their records state. From mid-October the record distinguishes two states: **Live** (deployed and working) and **Owner-accepted** (the creator's own recorded acceptance).

## CIPHER P1 (current version)

| Milestone | Date (2026) | Scope | Recorded result |
|---|---|---|---|
| P1-00 | 27 Sep | Re-test of an off-the-shelf open-source assistant base as a foundation | **FAIL**: conversation loop, latency and reasoning did not meet requirements on the target Mac. Decision: build CIPHER P1 on its own core |
| P1-01 | 27 Sep | Local voice loop with CIPHER's own conversation layer | PASS (local target met; known gaps listed) |
| P1-02 | 27 Sep | Security core: identity, authorization, scope, approval, hash-chained evidence log | PASS; creator's live test passed (incl. a spoofed "already confirmed" being refused) |
| P1-03 | 27 Sep | Attention and silence: standby, mute, call detection, Emergency Stop, menu-bar control | PASS; creator's live test passed |
| P1-04 | 28 Sep | Identity and self-knowledge | PASS; creator's live test passed |
| P1-05 | 28 Sep | Research, documents and owner permissions; multi-brain routing; personality and voice | PASS declared by the creator after live test (10 of 11 items first time; voice item redone) |
| P1-06 | 29 Sep | Embodiment A: presence and placement on the desktop | PASS (creator's live test) |
| P1-07 | 1–5 Oct | Living embodiment and conversation core rebuild | PASS recorded after the creator's visual acceptance |
| P1-08 | 6 Oct | Study companion, memory, auto-start, approved desktop actions | Implemented and tested (585 of 586 unit tests); acceptance not recorded in the milestone report |
| P1-10A | 7 Oct | Security and access profiles (one policy engine: allow / confirm / read-only / deny) | PASS (creator, 7 Oct) |
| P1-10 | Oct | Full assistive computer control | **Open**: partial, not accepted |
| P1-11 | 8 Oct | Cybersecurity labs, exercises and analyst practice | Owner-accepted for use (experience-based acceptance, 8 Oct) |
| P1-11B | 8 Oct | Learning and visual explanation | Owner-accepted for use (experience-based acceptance, 8 Oct) |
| P1-11C | 8 Oct | Live-test fixes and context-aware visual teaching | Accepted under the same experience-based rule; issues reported from daily use |

## Since mid-October: live milestones

A milestone here is a breakthrough: a capability that works and is live on the creator's Mac, even while it is still being improved. **Live** means deployed. **Owner-accepted** is the creator's own recorded acceptance and is shown only where it exists. Among the milestones in this table, the 27 October brain fix and the 13 December privacy fix have a recorded acceptance; the acceptances recorded for the earlier P1 milestones above are unchanged. Dates are 2026.

| Date | Milestone | What works | Status |
|---|---|---|---|
| 23 Oct | Credit meter and screen controls | Paid-service credit tracking; governed screen controls; faster speech start | Live |
| 24 Oct | Authority tiers and disclosure rules | Different answers for the owner and for an audience | Live |
| 26 Oct | Understanding-first core (stages 1–4) | The assistant understands each turn in context before it acts | Live |
| 27 Oct | **Tool use by meaning (the brain fix)** | He understands the whole thought, then chooses tools; regression gate 22 of 22 | Live; **Owner-accepted** |
| 27 Oct | Owner gateway | Consequential actions pass a gate before they run | Live |
| 29 Oct | Cybersecurity intelligence engine | Engine behind the security control centre | Live |
| 30 Oct | **Anti-bloat guardrails** | A feature registry and clutter checks keep the prompt within its budget | Live |
| 30 Oct | Brain speed | Fast lead brain; the paid deep brain only when asked | Live |
| 31 Oct | Risk-based deploy gate | Sensitive changes need a real-path integration check and the creator's biometric approval | Live |
| 1 Nov | Early detection | Early detection signals | Live |
| 4 Nov | **One Mind** | Understanding by meaning and context decides each turn; only stop, mute and a few urgent controls are instant. Some older rule-based code remains and is being replaced under a controlled rebuild (below) | Live |
| 7 Nov | Security-first identity | Identity and behaviour that put security first | Live |
| 10 Nov | Connectome map | Interactive map of the project | Live |
| 25 Nov | **Trusted hands and rollback** | Previous-version rollback in the rebuild kit; protected milestone tag | Live |
| 29 Nov | **Rebirth production** | The rebuild kit and its production deployment are in place; the creator's Mac kit was checked equal to the original. A complete functional restoration on a separate Mac has not been verified | Live |
| 1 Dec | Approval clock | A spoken yes expires and works once | Live |
| 3 Dec | Hands and private mode | Everyday apps by voice; a private switch with no fake actions | Live |
| 4 Dec | Release 2 | More hands steps and a disclosure page ("Can I say this?") | Live |
| 6 Dec | Hands 3 | Desktop-control foundation (hands) with memory save by meaning, and approval protection on specific paths. It does not claim reliable control of every application; comprehensive approval binding is still being built (below) | Live |
| 8 Dec | Files and pages | Reads whole web articles and the owner's files and attachments; saves longer writing to Notes | Live |
| 9 Dec | **Recovery kit repaired** | The kit carries every required file, checked byte for byte | Live |
| 11 Dec | Model choice | The owner's choice of AI model is kept, with no silent switch | Live |
| 13 Dec | **Privacy fix** | A fault in what could be sent to cloud AI models was handled as an incident and fixed | Live; **Owner-accepted** |

Seven of these rows have recorded results on the [Engineering Milestones and Validation Evidence](milestone-evidence.md) page; five of them have directly attached system-generated records. The other rows are live but do not yet have records attached there; they are not presented as evidenced.

Still being built and not yet live: a controlled rebuild of the remaining rule-based code, security closure work (including binding every consequential approval to its exact action, target and content, and verifying the real outcome), and the next desktop-control package.

## Update, 13–14 December

- **Privacy protection, live and accepted.** A gap in what could be sent to cloud models was found, treated as an incident and fixed. The fix covers text sent to cloud AI models. A web search in the browser or a weather lookup during a private conversation still goes out; the creator decided to leave that as it is. [Case study](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-02-privacy-incident.md).
- **Rebirth test.** The creator reports that the restore test under a second user account on the same Mac passed: the face, hearing and speech worked. Memory after a restart and a separate Mac are still not verified.
- **Rebuild halted and under repair.** A rebuild of the rule layer passed its tests, but its enforcement had become weaker and its tests asked for less. It was stopped before release and has never been live. [Case study](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-01-rebuild-kept-on-hold.md).
- **Emergency stop and approval gaps, open.** Security tests found gaps in the live assistant. A repair went live on 15 December after the Owner's approval; it is not counted as passed until it is re-tested. [Case study](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-04-control-tests-that-failed.md).

## Before CIPHER P1

CIPHER went through earlier private prototypes in August and September 2026, including Ciphlet (Raspberry Pi) and Prototype I. They are used here only for chronology; current architecture and status come from CIPHER P1.
