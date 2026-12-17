# Functional Baseline Test Results

## 1. Purpose and scope

Establish a reproducible functional baseline for the original academic game before modernization.

## 2. Original source integrity

Original source: [TextBasedGame.py](../TextBasedGame.py), 4,447 bytes; Git blob SHA `e3dc4a467910c2cd18ff47d4b40910410d471343`. Baseline change CHG-IT140-001 was accepted and closed on 2026-12-17. This document describes the original application, not a completed modernization.

Reference and independent pre/post-execution Git blob hashes match. Reference SHA-256 manifest verification succeeded before and after independent execution. The source remains protected.

## 3. Testing methodology

The external CHG-IT140-001 evidence package contains a standard-library Python harness, original source, manifest, run summary, JSON results and raw stdout/stderr logs. Each case launches a fresh subprocess using Python `-I -u`, with a three-second execution timeout (SIGINT has separate prompt and completion deadlines). The harness checks expected output, forbidden output, selected final room assertions, exit status and empty stderr. SIGINT is sent after the prompt while stdin is open.

To reproduce on Linux or WSL, extract the private evidence package outside any Git working tree, then run:

```sh
sha256sum -c SHA256SUMS.txt
git hash-object TextBasedGame.py
python3 baseline.py TextBasedGame.py --output reproduced
echo $?
```

Stop if checksums or source hash differ. Use a fresh output directory to avoid overwriting earlier logs. Harness exit 1 is expected for this baseline; exit 2 indicates post-run integrity failure. A pre-run hash mismatch aborts execution. The harness is external, not currently part of the repository.

## 4. Original testing environment

Python 3.13.5; Git 2.47.3 (previous environment record); Linux kernel 6.18.64, x86_64, glibc 2.41.

## 5. Independent testing environment

Python 3.10.12; Git 2.34.1; Ubuntu 22.04.4 LTS (WSL 2); kernel 6.18.58.1-microsoft-standard-WSL2; x86_64. Non-root account. Personal identifiers and paths omitted.

## 6. Functional test scenarios

All cases expect process return code 0, empty stderr and no timeout under the original harness policy. The following are the exact command sequences (arrows indicate newlines), plus case-specific assertions.

| ID | Scenario | Input / event | Additional expected assertions |
|---|---|---|---|
| TC-001 | Normal exit | exit | Contains: Thanks for playing |
| TC-002 | Navigation | go north → go south → exit | Contains: You are in the Gallery, You are in the Great Hall; Final room: Great Hall |
| TC-003 | Collection | go east → get rainbow → exit | Contains: Inventory: ['RAINBOW'] |
| TC-004 | Unavailable item | get rainbow → exit | Contains: Invalid item, Inventory: [] |
| TC-005 | Duplicate collection | go east → get rainbow → get rainbow → exit | Contains: Inventory: ['RAINBOW']; Excludes: 'RAINBOW', 'RAINBOW' |
| TC-006 | Invalid verb | fly north → exit | Contains: Invalid move; Excludes: You are in the Gallery |
| TC-007 | Unsupported direction | go up → exit | Contains: You can't go that way!; Final room: Great Hall |
| TC-008 | Blocked movement | go north → go north → exit | Contains: You can't go that way!; Final room: Gallery |
| TC-009 | Metadata direction | go east → go item → exit | Final room: Bedroom |
| TC-010 | Defeat | go south → go east | Contains: GAME OVER!; Excludes: Congratulations! |
| TC-011 | Legitimate victory | go north → get hourglass → go east → get heart → go west → go south → go east → get rainbow → go north → get moon → go south → go west → go west → get star → go east → go south → get clover → go west → get horseshoe → go east → go east | Contains: Congratulations!, Inventory: ['HOURGLASS', 'HEART', 'RAINBOW', 'MOON', 'STAR', 'CLOVER', 'HORSESHOE']; Excludes: GAME OVER! |
| TC-012 | False victory | go east → get rainbow → get rainbow → get rainbow → get rainbow → get rainbow → get rainbow → get rainbow → go west → go south → go east | Contains: GAME OVER!; Excludes: Congratulations! |
| TC-013 | Excess inventory | go east → get rainbow → get rainbow → get rainbow → get rainbow → get rainbow → get rainbow → get rainbow → get rainbow → go west → go south → go east → exit | Contains: GAME OVER!; Excludes: You found a COUNT CHOCULA |
| TC-014 | EOF | EOF | Common assertions only |
| TC-015 | Blank input | (blank line) → exit | Contains: Invalid move |
| TC-016 | Case and whitespace | Mixed case and extra whitespace (see harness) | Contains: Inventory: ['RAINBOW'] |
| TC-017 | SIGINT | SIGINT at prompt | Signal delivered |

## 7. Original execution results

17 executed; 10 passed; 7 failed; zero timeouts; harness exit 1.

## 8. Independent execution results

17 executed; 10 passed; 7 failed; harness exit 1. All case classifications and process return codes match the reference run, as observed in the independent terminal summary. No timeouts reported.

## 9. Cross-environment comparison

| Test | Reference | Independent | Process return code (both) | Defect |
|---|---|---|---|---|
| TC-001 | PASS | PASS | 0 | — |
| TC-002 | PASS | PASS | 0 | — |
| TC-003 | PASS | PASS | 0 | — |
| TC-004 | PASS | PASS | 0 | — |
| TC-005 | FAIL | FAIL | 0 | DEF-001 |
| TC-006 | FAIL | FAIL | 0 | DEF-002 |
| TC-007 | PASS | PASS | 0 | — |
| TC-008 | PASS | PASS | 0 | — |
| TC-009 | FAIL | FAIL | 1 | DEF-003 |
| TC-010 | PASS | PASS | 0 | — |
| TC-011 | PASS | PASS | 0 | — |
| TC-012 | FAIL | FAIL | 0 | DEF-004 |
| TC-013 | FAIL | FAIL | 0 | DEF-005 |
| TC-014 | FAIL | FAIL | 1 | DEF-006 |
| TC-015 | PASS | PASS | 0 | — |
| TC-016 | PASS | PASS | 0 | — |
| TC-017 | FAIL | FAIL | -2 | DEF-007 |

Agreement: 17/17 classifications and return codes (100%). Return code -2 denotes SIGINT termination in the Linux subprocess API, not a shell exit code. Seven failing assertions are successful defect reproductions, not failed baseline acceptance.

## 10. Requirements traceability

| ID | Requirement | Related defects | Baseline tests / planned verification |
|---|---|---|---|
| MOD-001 | Prevent duplicate inventory collection | DEF-001, DEF-004, DEF-005 | TC-005, TC-012, TC-013 |
| MOD-002 | Enforce strict command validation | DEF-002 | TC-006, TC-015, TC-016 |
| MOD-003 | Validate movement directions | DEF-003 | TC-002, TC-007, TC-008, TC-009 |
| MOD-004 | Require all seven unique collectibles for victory | DEF-004, DEF-005 | TC-010, TC-011, TC-012, TC-013 |
| MOD-005 | Handle unexpected input termination gracefully | DEF-006, DEF-007 | TC-014, TC-017 |
| MOD-006 | Implement reusable modular functions | — | Architecture and code review |
| MOD-007 | Follow PEP 8 conventions | — | Source review |
| MOD-008 | Implement automated regression tests | All seven | Future unittest suite; baseline harness available |
| MOD-009 | Include type hints and docstrings | — | Source review |
| MOD-010 | Document original defects | All seven | Documentation and evidence review |
| MOD-011 | Preserve original academic source | — | Git blob SHA and byte count |
| MOD-012 | Use Python standard library only | — | Import review and isolated execution |

MOD-001–005: defects reproduced, remediation pending. MOD-006–009: implementation and verification pending (external baseline available for MOD-008). MOD-010: addressed by this documentation change, pending acceptance. MOD-011: verified for original baseline. MOD-012: original source uses no external packages; future implementation compliance remains pending. See [Defect Register](DEFECT_REGISTER.md).

## 11. Evidence retention

Reference package `CHG-IT140-001-evidence.zip` is retained externally. Each run retains 17 stdout logs, 17 stderr logs and one structured JSON result. Independent file counts, JSON syntax validation, source SHA and reference manifest checks were confirmed via terminal screenshots. Reference logs were checked against structured results; independent raw log contents have not been reviewed.

## 12. Testing limitations

The harness is not exhaustive and checks selected observable behavior. TC-007 accepts the original blocked-direction message; it does not establish strict direction validation. TC-009, TC-014 and TC-017 rely on common assertions (plus room or signal checks where applicable). Modernized EOF/SIGINT exit policy remains pending. Native Windows execution and comprehensive security auditing are not claimed. Agreement does not imply byte-identical logs.

## 13. Final baseline disposition

CHG-IT140-001 accepted and closed on 2026-12-17 after independent reproduction and evidence integrity verification. All seven defects remain open. No application changes were made.

## 14. Change management references

CHG-IT140-001: functional baseline and external evidence. CHG-IT140-002: documentation only. Future remediation requires separate authorization.
