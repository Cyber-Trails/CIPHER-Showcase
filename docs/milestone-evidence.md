# Engineering Milestones and Validation Evidence

[← Back to overview](../README.md) · [Engineering milestones](milestones.md)

This page shows what stands behind the live milestones: recorded test results and system checks, copied from the engineering records. Numbers are exactly as recorded. Where a result was not clean, it is shown as it was. **Live** and **Owner-accepted** stay separate: among the milestones listed here, only the 27 October brain fix has a recorded acceptance by the creator. Seven milestones have recorded results; five have directly attached system-generated evidence.

| Milestone | Recorded evidence | Result |
|---|---|---|
| **Tool use by meaning (the brain fix)**, 27 Oct | Regression gate of 22 items on the deployed build; the acceptance commit carries the gate result in its message. | 22 of 22 passed. **Owner-accepted.** |
| **Anti-bloat guardrails**, 30 Oct | Three new standing checks (feature registry, a strangulation test of 16 feature combinations, a clutter check) added to the regression gate. Full gate on the deployed build. Deployment test run. | New checks: all 3 passed (1 s, 18 s, 14 s). Full gate: 26 of 27 passed; the one item that did not pass was an unrelated engine check, recorded and fixed afterwards. Deployment run: 2,025 passed, 7 skipped. |
| **Brain speed**, 30 Oct | Regression gate and the runtime test run after restart. | Gate 27 of 27 passed; 2,046 passed, 7 skipped. The 2-second response target was **not** met: the record shows about 2.6 s from the parts that cannot be shortened, and says what would be needed. |
| **One Mind**, 4 Nov (understanding-first architecture; some legacy rule-based code remains and is being rebuilt) | Test suite on the finished build in an isolated copy; first deployment attempt refused by the gate. | Refused attempt: 1 failed, 2,826 passed (the gate worked). Fixed build: **2,827 passed, 0 failed**, 134 skipped, 3 expected failures. Two replay cases recorded as still open (6 of 8 and 5 of 8). |
| **Rebirth production**, 29 Nov (production implementation and deployment; restoration on a separate Mac not verified) | Full suite, and a real-path integration check (real brain calls through an egress allowlist, voice rendering, 99 live tests). | Suite: **4,000 passed, 0 failed**, 135 skipped, 12 expected failures. Integration: **passed** 29 Nov 12:05; both brains answered; nothing denied. This general integration check does not demonstrate an independent restoration on a separate Mac. |
| **Approval clock**, 30 Nov (protects the specific approval paths it covers; comprehensive binding of every approval is still under construction) | Suite and the same real-path integration check on the exact build. | Suite: 4,022 passed, 0 failed. Integration: passed 30 Nov 19:42; 99 live tests; both brains answered; nothing denied. |
| **Hands 3**, 6 Dec (desktop-control foundation; not a claim of reliable control in every application) | Suite at deployment; an independent final review before it went live. | Suite: **4,259 passed**, 135 skipped, 12 expected failures. The review found the code safe and found one claim in the report that was false (a self-knowledge file did not do what the report said); the wording was corrected before the build went live. |

## Attached records

These are sanitized copies of the system-generated records and test outputs: the creator's home folder is shortened to `~`, and two lines of program code were removed from one test log (marked in the file). Nothing else was changed. The hashes below describe these published files, not the unredacted originals. The integration records are written by the real-path check (real calls to the two brains through an allowlist that denies anything unlisted, a real voice render, and 99 live tests). The first column links to the file; the last column is the full SHA-256 of the published file.

| File | What it is | SHA-256 |
|---|---|---|
| [deploy_record_a2a8eba.json](evidence/deploy_record_a2a8eba.json) | Hands 3: the deployment record (live commit, time, test result) | `1b901dd49284aa5e0b0d002700d32db1d735493763d1b6de4b757b9c5ee3adbe` |
| [integration_record_122e473.json](evidence/integration_record_122e473.json) | Hands 3: real-path integration record (the build deployed as a2a8eba) | `29fed8a71610349d22c974dc2435808355013c79478724840250120f887f95ce` |
| [integration_record_14de6d9.json](evidence/integration_record_14de6d9.json) | Rebirth production: real-path integration record | `659a0482f48a26f7b72ccb4187857c185d275e91b711a7720132783525369cb7` |
| [integration_record_3bc35fc.json](evidence/integration_record_3bc35fc.json) | Approval clock: real-path integration record | `19492632eac06cd982c2dc702faf4613f966b12e85dc6015ba6639d4868b1173` |
| [integration_record_9d04321.json](evidence/integration_record_9d04321.json) | One Mind: real-path integration record (system-generated) | `5ec1d00de95768058c28ccf0a9d480bb8ea76b737f12dba126f1cb0ff1487989` |
| [integration_record_a2a8eba.json](evidence/integration_record_a2a8eba.json) | Hands 3 live build: real-path integration record | `a0a3a9f7c02667fa5c9865ac388385fd81a7a039b87c548381d2f5152700bb13` |
| [regression_gate_edaad4b.log](evidence/regression_gate_edaad4b.log) | Anti-bloat: the whole regression gate output, including the one item that did not pass | `360d0514612852fac0742cd6e30cb3877cba00b9b7f9a812e73efca4de456d3b` |
| [suite_run_14de6d9_tail.txt](evidence/suite_run_14de6d9_tail.txt) | Rebirth production: end of the full test run (4,000 passed) | `7f694cdf85fb834c032596747705c4ee3e723e920062103c175b8371ca68afce` |
| [suite_run_3bc35fc_tail.txt](evidence/suite_run_3bc35fc_tail.txt) | Approval clock: end of the full test run (4,022 passed) | `06d252c9d87f19c6057141c3323413f1d213e218ecfaf3e35ac3c1de8e6dee90` |

**Honest notes on these files**

- `regression_gate_edaad4b.log` shows `FAIL cip_engine` and `GATE EXIT 1`. That is the real output of the anti-bloat run, kept as it was.
- The test-run excerpts show warnings and a leaked-memory message printed at exit by a third-party audio library. They did not fail any test.
- The integration record for the hands 3 build lists the hands check with a one-character detail (`}`). That is how the system wrote it; the check is recorded as passed.
- Attached files exist for the anti-bloat, rebirth production, approval clock, One Mind (integration record only) and hands 3 rows. For the brain fix (gate 22 of 22), brain speed (gate 27 of 27) and the One Mind test run (2,827 passed) the numbers come from the written reports; their raw logs are not attached yet.
- Supporting evidence consists of system-generated integration records, deployment records, regression test outputs and documented engineering results. Additional evidence will be incorporated as verification progresses.

## Later releases

Releases from December 2026 are listed in the [release test record](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/RELEASE-RECORD.md). Control tests that failed, and the gaps still open, are in [case study DE-04](https://github.com/Cyber-Trails/CIPHER-Engineering-Evidence/blob/main/case-studies/DE-04-control-tests-that-failed.md).

## What is not claimed

- Passing tests is not acceptance. Acceptance is the creator's own recorded decision. Test evidence is not proof of real-world capability.
- Most of the tests are automated and use test doubles. The real-path integration check is run separately, on the exact build, before every sensitive release.
- Open items are listed in the records and are not hidden here (for example the replay cases above).

## Records you can check

The test counts above come from the run logs and reports kept with each milestone; the milestone tags in the engineering repository mark the exact builds.

## Disclosure review

The attached files contain repository-relative code file names, test names and counts, model names, timings, and the creator's home folder shortened to `~`. They contain no credentials, personal data or bypass instructions.
