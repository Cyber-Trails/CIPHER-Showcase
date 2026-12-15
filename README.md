<div align="center">

**@CIPHER**

# CIPHER
### Cybersecurity Intelligence Platform for Human Empowerment and Resilience

**Security-first AI engineering | Human authority | Evidence over claims**

*An independently developed, voice-first AI assistant for macOS, designed so that its actions are checked, recorded and, where it matters, approved by its owner.*

<img src="media/origin/09-final-embodiment.png" alt="CIPHER, final approved embodiment, designed by Mildred Owens" width="38%">

[Overview](#what-cipher-is) · [Security first](docs/security-first.md) · [Architecture](docs/architecture.md) · [Capabilities](docs/capabilities.md) · [Milestones](docs/milestones.md) · [Lessons](docs/lessons-learned.md) · [Roadmap](docs/roadmap.md) · [Tech stack](docs/tech-stack-and-licences.md) · [Origin & authorship](docs/origin-and-authorship.md) · [History](docs/history.md)

</div>

---

## At a glance

**Created and directed by Mildred Owens** · CompTIA Security+ · ISC2 CC

| What I did | Evidence |
|---|---|
| **Directed the recovery when the backup kit was missing CIPHER's faces.** 1,155 of 1,155 files then restored byte for byte | [Case study DE-05](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-05-recovering-the-missing-faces.md) |
| **Rescued the security layer.** I showed that my 14 controls were sound and that the implementation was at fault, then directed the repair | [Case study DE-07](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-07-rescuing-the-security-layer.md) |
| **Supervised AI coding agents**, and gave the direction for five faults they admitted on record | [Case study DE-08](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-08-supervising-ai-engineering.md) |
| **Broke a patching loop** by tracing it to added rules and returning to my approved design | [Case study DE-06](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-06-breaking-the-patching-loop.md) |
| **Designed a security-first AI assistant that runs every day on a real Mac**, from hand sketches to a working system | [Milestones](docs/milestones.md) · [Origin](docs/origin-and-authorship.md) |
| **Defined 14 security controls** and had them tested on purpose | [Security first](docs/security-first.md) |
| **Assessed it against all ten OWASP LLM risks.** On the live version, 54 of 54 unapproved actions were refused. Two other risks failed the live re-test and remain open | [OWASP assessment](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/tree/main/approved-evidence/owasp-assessment) |
| **Directed a privacy incident** from containment to an accepted fix in two days | [Case study DE-02](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-02-privacy-incident.md) |
| **Stopped a release that had passed 4,696 tests**, because a safeguard had become weaker | [Case study DE-01](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-01-rebuild-kept-on-hold.md) |
| **Ran a release gate for every sensitive change.** The current live version passed 4,776 tests with 0 failures | [Release record](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/RELEASE-RECORD.md) |

**Skills shown here:** root-cause troubleshooting · security control design · AI security testing · incident handling · risk-based release decisions · least privilege · evidence and documentation · directing AI coding agents

**My role:** I set the requirements, make the security decisions, test and approve. AI coding agents write the code and the automated tests under my direction.

**See the problems I solved myself: [What I personally solved](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/WHAT-I-SOLVED.md)**

---

## What CIPHER is

CIPHER is a persistent, security-first AI assistant that runs on its owner's Mac. It talks and listens, teaches, researches with sources, helps with cybersecurity analysis and practice, and carries out computer tasks, inside a governance layer designed to decide what it may do.

Its design motto: **one CIPHER platform, three capability domains, one security and governance control plane.**

| Capability domain | What it covers today |
|---|---|
| **Cybersecurity Intelligence** | A daily threat-intelligence pack, log and alert analysis, packet-capture labs, IOC extraction, MITRE ATT&CK mapping, vulnerability prioritization, threat-intelligence and incident-response exercises |
| **Human Empowerment** | Tutoring and study planning, quizzes and mastery tracking, visual teaching on a holographic HUD, research with citations, reading and writing with the owner's files, everyday Mac apps by voice |
| **Resilience** | Automatic fallback when an AI service is down, early fault detection, a health control center and a rebuild kit (full recovery not proven yet) |

Detail and status for each area: [Capabilities](docs/capabilities.md).

## Why security comes first

CIPHER's security foundation was built **before** its capabilities were expanded. The AI model may *suggest* an action; code decides whether it runs. Fourteen foundational controls cover identity, authorization, scope, risk, human approval, execution, outcome checks, a tamper-evident evidence log, containment and untrusted input. Destructive or external actions are designed to wait for the owner's confirmation, and there is an Emergency Stop and a hard mute. I keep testing these controls, and I publish what the tests find and what is being repaired: [Security first](docs/security-first.md).

## How it was built

- **Independent development.** CIPHER P1 is independently engineered according to its owner-defined requirements, with a security-first core and owner-verified milestones.
- **Owner-directed, AI-assisted engineering.** The creator sets requirements, makes the security and privacy decisions, runs live acceptance tests and approves or rejects every outcome. Claude-based AI coding agents write the implementation and automated tests and perform log and code analysis. The [Engineering Evidence portfolio](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence) documents that split case by case.
- **Milestone discipline.** Each milestone has a written brief, automated tests, a recorded verdict and a known-good rollback point. Passing tests is not the same as acceptance: only the owner's live test closes a milestone. See [Milestones](docs/milestones.md).

## Status vocabulary used on these pages

| Label | Meaning |
|---|---|
| **Owner-accepted** | The creator tested it live and recorded acceptance |
| **Live-deployed, pending Owner acceptance** | Running on the creator's Mac; acceptance not yet recorded |
| **Implemented / tested** | Built and covered by automated tests; not yet proven in live use |
| **Partial** | Part of the capability works; the limits are stated |
| **Planned** | A development goal, not a completed capability |

## Design and authorship

How the embodiment was designed, from hand sketches to the final form: [Origin & authorship](docs/origin-and-authorship.md).

## What this repository is (and is not)

This is a **public portfolio**, not a software distribution. CIPHER's source code, security-control implementations, prompts, voice design, embodiment production files, configuration and personal data are private and are not published here.

## Creator

**Cyber-Trails** · cybersecurity and AI engineering portfolio
[GitHub profile](https://github.com/Cyber-Trails) · [Engineering Evidence](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence) · [Publication status](PUBLICATION_STATUS.md)

---

*@CIPHER · CIPHER™ · © 2026 MILDRED OWENS. All rights reserved. The embodiment artwork is all rights reserved and is not covered by any software licence. The text and media in this repository are shared for viewing only; no licence to reuse CIPHER's name, design or materials is granted. Third-party components are credited in [Tech stack and licences](docs/tech-stack-and-licences.md).*
