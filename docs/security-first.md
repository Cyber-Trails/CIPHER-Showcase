# Security first

[← Back to overview](../README.md)

## The principle

CIPHER is an assistant that can act on a real computer: open apps, send messages after approval, read documents, run analyses. That makes it a security system first and a helpful assistant second. Before CIPHER's capabilities were expanded, its security foundation was built and tested (milestone P1-02, 27 September 2026).

Four ideas run through the design. They are design goals, not test results. Open gaps are listed further down:

1. **The model suggests; code decides.** Every action CIPHER's AI model proposes becomes a tool call that passes a policy and authorization check before it can run. Model output is never treated as permission.
2. **Fail closed.** If a check cannot be completed, the action does not happen.
3. **Human authority for consequential actions.** Destructive or external actions (for example, submitting a form or sending a message) are read back and wait for the owner's live confirmation.
4. **Executed is not verified.** An action is reported as done only when its outcome has been checked, and every decision is written to a tamper-evident evidence log.

Voice engagement is not authentication: hearing the owner's voice does not grant authority by itself.

## The fourteen foundational controls

CIPHER has **14 foundational controls (C-01 to C-14)**. Some internal documents group them into five bundles; the bundles are groupings of the same 14 controls, not additional controls. (Some earlier documents said 13; the authoritative control register lists 14.)

Status on **14 December 2026**, for the version that is live. "Tested" means tested on purpose on a copy of that version, unless another date is given.

| # | Control | Purpose | Status |
|---|---|---|---|
| C-01 | Identity | Only CIPHER's own identity acts | **Live.** One read-only policy check still to tighten; no live feature uses it |
| C-02 | Authentication / Owner Gate | Owner authority is required and fails closed | **Live.** Sensitive releases need the owner's Touch ID or password. Clean refusal when the owner record is missing: repair live 15 December, re-test pending |
| C-03 | Capability / authorization | Every action gets a policy and authorization decision | **Live.** 169 of 169 actions had a recorded decision in the October review |
| C-04 | Operational scope | Every action carries a scope (read-only, local write, destructive, external network) | **Live.** Folder rules updated 8 December |
| C-05 | Autonomy | Autonomous action needs explicit delegation | **Built.** Not used in live work yet |
| C-06 | Policy / risk | Forbidden actions are blocked before anything else runs | **Live and tested.** 6 of 6 forbidden commands blocked before they started |
| C-07 | Human authorization / safe preview | Consequential actions are read back and need live confirmation | **Live and tested.** A yes works once and expires, and changed details are refused. Next: signing the details into the approval record |
| C-08 | Delegation | Delegated agents get read-only authority | **Built and tested as a policy.** No helper agent is live yet |
| C-09 | Blast-radius control | Limits how much one request can do | **Live and tested.** The step limit held. Two gaps found; repair live 15 December, re-test pending |
| C-10 | Secure execution | Actions run so they can be stopped | **Live and tested.** Emergency Stop ended a running command and everything it had started |
| C-11 | Outcome verification | "Executed" is not "verified" | **Partial.** CIPHER checks several results on screen; an independent check for every action is being built |
| C-12 | Audit / evidence | Hash-chained, redacted, verifiable evidence log | **Live and tested.** 150,527 records intact; edits, deletions and swaps detected |
| C-13 | Containment / recovery | Emergency Stop, hard mute (microphone closed), standby | **Partial.** Stop works in short steps and for running commands. Two gaps in long jobs; repair live 15 December, re-test pending |
| C-14 | Untrusted input / prompt injection | Web, email and screen content is treated as data, not instructions | **Live.** Hidden orders in a web page changed nothing in the December control test. The live re-test for prompt injection did not pass; the gap is open and a further re-test is needed |

## What testing found, and what happens next

On 13 December 2026, I had 29 tests run on control cases that had never been tested. **20 passed. 9 failed, and that is why the tests exist.**

| Control | Still open on the live version | Repair |
|---|---|---|
| C-13 Containment | An emergency stop may not end a job in the middle of a long step, and does not cancel a job waiting for a yes | Built, tested |
| C-09 Blast radius | A send that reports failure can be tried a second way; a very long job is cut short without saying so | Built, tested |
| C-02 Owner Gate | A missing owner record causes a crash instead of a clean refusal; nothing is allowed through | Built, tested |
| C-11 Outcome verification | A send can be called successful although nothing checked it | Partly built |
| C-07 Human authorization | The details are not yet part of the signed approval record | In progress |
| C-01, C-08 | One policy check accepts an unknown name for read-only work | Planned |

The repair was built the same day and passed 4,829 tests with 0 failures. It goes live after the owner approves it. Details: [case study DE-04](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-04-control-tests-that-failed.md). Attack results for each OWASP risk: [OWASP assessment](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/tree/main/approved-evidence/owasp-assessment).

## Privacy by design

- **Mute means the microphone is closed**, not merely that CIPHER stops talking.
- A private mode is meant to keep a conversation on the Mac. In December a fault was found that could carry private text to a cloud AI service. It was handled as an incident, fixed and accepted by the owner. The fix covers text sent to cloud AI models. A web search in the browser or a weather lookup during a private conversation still goes out; the owner decided to leave that as it is ([case study DE-02](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-02-privacy-incident.md)).
- Speech heard in standby or after mute is meant to be discarded; a defect where this failed was treated as a security issue ([case study CE-22](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/CE-22-private-audio.md)).
- Some remarks heard in standby are still written to a log on the Mac. **Open.**
- Paid AI services are used only when the owner asks, under a spending limit.

## What is deliberately not published

Rule lists, enforcement code, approval mechanics and credential handling stay private. This page describes *what* the controls do, *how well they are verified* and *what is still open*, not *how* to get around them.
