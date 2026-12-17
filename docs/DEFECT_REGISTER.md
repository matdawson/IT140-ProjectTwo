# Defect Register

## 1. Purpose and scope

Record reproducible functional defects and acceptance criteria for a separate modernized implementation. The original academic file must remain unchanged.

## 2. Original application baseline

Original source: [TextBasedGame.py](../TextBasedGame.py), 4,447 bytes; Git blob SHA `e3dc4a467910c2cd18ff47d4b40910410d471343`. Baseline change CHG-IT140-001 was accepted and closed on 2026-12-17. This document describes the original application, not a completed modernization.

See [Functional Baseline Test Results](TEST_RESULTS.md) for methodology and evidence.

## 3. Severity and priority

| Severity | Definition |
|---|---|
| S1 Critical | Complete application failure, serious security exposure or irreversible data loss |
| S2 High | Major functional failure, core mechanic violation or reproducible crash |
| S3 Medium | Incorrect behavior or degraded reliability without generally preventing normal play |
| S4 Low | Minor usability or maintainability issue |

| Priority | Definition |
|---|---|
| P1 Immediate | Earliest appropriate modernization implementation |
| P2 High | Before modernization acceptance and release |
| P3 Normal | Planned improvement |
| P4 Deferred | Optional future enhancement |

Severity measures impact; priority measures remediation urgency. All seven defects must be resolved before the first accepted modernized release.

## 4. Defect lifecycle

Identified → Reproduced → Assigned / In Progress → Resolved → Verified → Closed. Failed verification returns a defect to open status. Closure requires regression evidence and owner acceptance.

## 5. Defect summary

| ID | Title | Severity | Priority | Status |
|---|---|---|---|---|
| [DEF-001](#def-001) | Duplicate inventory collection | S2 | P1 | Open — Reproduced |
| [DEF-002](#def-002) | Invalid command verb accepted | S3 | P2 | Open — Reproduced |
| [DEF-003](#def-003) | Invalid direction causes crash | S2 | P1 | Open — Reproduced |
| [DEF-004](#def-004) | False victory using duplicate collectibles | S2 | P1 | Open — Reproduced |
| [DEF-005](#def-005) | Villain encounter bypass | S2 | P1 | Open — Reproduced |
| [DEF-006](#def-006) | Unhandled end-of-input exception | S3 | P2 | Open — Reproduced |
| [DEF-007](#def-007) | Unhandled keyboard interruption | S3 | P2 | Open — Reproduced |

Four high-severity and three medium-severity defects; no critical or low-severity defects identified in this baseline.

## 6. Detailed defect records

Each reproduction starts a fresh original game. Commands are entered one per line unless a signal or EOF is specified.

### DEF-001

**Duplicate inventory collection** — S2, P1; Open — Reproduced.

- Baseline test: TC-005; requirement: MOD-001.
- Original source lines: 52–54.
- Expected: Retain one Rainbow only.
- Observed: Inventory contains two RAINBOW entries.
- Root cause: Collection checks room availability but not existing inventory membership.
- Process return code: `0`.

Reproduction:

```text
go east
get rainbow
get rainbow
exit
```

Resolution acceptance criteria: Repeated collection, including after revisiting a room, cannot increase inventory; give clear feedback.

Verification: repeat TC-005 against the modernized implementation using approved behavioral assertions; retain logs and add targeted regression coverage.

### DEF-002

**Invalid command verb accepted** — S3, P2; Open — Reproduced.

- Baseline test: TC-006; requirement: MOD-002.
- Original source lines: 59–71.
- Expected: Reject fly north without moving.
- Observed: Player moves to Gallery.
- Root cause: The conjunction of invalid verb and invalid directions permits an invalid verb paired with a valid direction.
- Process return code: `0`.

Reproduction:

```text
fly north
exit
```

Resolution acceptance criteria: Reject unsupported verbs and malformed commands without changing state; provide clear feedback.

Verification: repeat TC-006 against the modernized implementation using approved behavioral assertions; retain logs and add targeted regression coverage.

### DEF-003

**Invalid direction causes crash** — S2, P1; Open — Reproduced.

- Baseline test: TC-009; requirement: MOD-003.
- Original source lines: 59–73.
- Expected: Reject ITEM and remain in Bedroom.
- Observed: KeyError: Rainbow; exit 1.
- Root cause: Movement iterates over all room keys, including item metadata, then looks up the item name as a room.
- Process return code: `1`.

Reproduction:

```text
go east
go item
exit
```

Resolution acceptance criteria: Accept only cardinal directions; reject metadata and blocked routes without exceptions or state corruption.

Verification: repeat TC-009 against the modernized implementation using approved behavioral assertions; retain logs and add targeted regression coverage.

### DEF-004

**False victory using duplicate collectibles** — S2, P1; Open — Reproduced.

- Baseline test: TC-012; requirement: MOD-001, MOD-004.
- Original source lines: 76–79.
- Expected: Defeat with fewer than seven unique required items.
- Observed: Seven copies of Rainbow trigger victory.
- Root cause: Victory checks inventory length rather than required set membership.
- Process return code: `0`.

Reproduction:

```text
go east
get rainbow
get rainbow
get rainbow
get rainbow
get rainbow
get rainbow
get rainbow
go west
go south
go east
```

Resolution acceptance criteria: Require all seven specific unique collectibles; duplicates and unexpected entries cannot substitute for missing items.

Verification: repeat TC-012 against the modernized implementation using approved behavioral assertions; retain logs and add targeted regression coverage.

### DEF-005

**Villain encounter bypass** — S2, P1; Open — Reproduced.

- Baseline test: TC-013; requirement: MOD-001, MOD-004.
- Original source lines: 76–87.
- Expected: Defeat with incomplete required inventory.
- Observed: Eight copies of Rainbow allow continued play in Lounge; Count Chocula is offered as an item.
- Root cause: Neither villain condition handles inventory lengths above seven, allowing item discovery.
- Process return code: `0`.

Reproduction:

```text
go east
get rainbow
get rainbow
get rainbow
get rainbow
get rainbow
get rainbow
get rainbow
get rainbow
go west
go south
go east
exit
```

Resolution acceptance criteria: Every villain encounter ends in victory or defeat; villain is never collectible; excess or malformed inventory cannot bypass encounter.

Verification: repeat TC-013 against the modernized implementation using approved behavioral assertions; retain logs and add targeted regression coverage.

### DEF-006

**Unhandled end-of-input exception** — S3, P2; Open — Reproduced.

- Baseline test: TC-014; requirement: MOD-005.
- Original source lines: 44.
- Expected: Graceful EOF termination.
- Observed: Unhandled EOFError; exit 1.
- Root cause: Input operation does not catch EOFError.
- Process return code: `1`.

Reproduction:

Run with empty standard input (EOF).

Resolution acceptance criteria: Handle EOF explicitly, without traceback, using the separately approved exit policy.

Verification: repeat TC-014 against the modernized implementation using approved behavioral assertions; retain logs and add targeted regression coverage.

### DEF-007

**Unhandled keyboard interruption** — S3, P2; Open — Reproduced.

- Baseline test: TC-017; requirement: MOD-005.
- Original source lines: 44.
- Expected: Graceful interruption.
- Observed: Unhandled KeyboardInterrupt; subprocess return code -2.
- Root cause: Input operation does not catch KeyboardInterrupt.
- Process return code: `-2`.

Reproduction:

Send SIGINT after the input prompt, with stdin open.

Resolution acceptance criteria: Handle interruption explicitly, without traceback, using the separately approved exit policy.

Verification: repeat TC-017 against the modernized implementation using approved behavioral assertions; retain logs and add targeted regression coverage.

## 7. Requirements traceability

| Requirement | Defects | Tests |
|---|---|---|
| MOD-001 | DEF-001, DEF-004, DEF-005 | TC-005, TC-012, TC-013 |
| MOD-002 | DEF-002 | TC-006, TC-015, TC-016 |
| MOD-003 | DEF-003 | TC-002, TC-007, TC-008, TC-009 |
| MOD-004 | DEF-004, DEF-005 | TC-010, TC-011, TC-012, TC-013 |
| MOD-005 | DEF-006, DEF-007 | TC-014, TC-017 |

The full twelve-requirement matrix is in [TEST_RESULTS.md](TEST_RESULTS.md#10-requirements-traceability).

## 8. Resolution acceptance criteria

All defect-specific criteria above must pass in the separate modernized implementation. Preserve the nine-room map, seven required collectibles (Rainbow, Moon, Star, Clover, Horseshoe, Hourglass, Heart), normal navigation, legitimate victory and defeat. Verify source integrity and retain regression evidence. The original baseline harness is not a complete modernized acceptance suite; adapt assertions to approved behavior.

## 9. Known limitations

The baseline is not exhaustive. Native Windows execution, comprehensive security review and future architecture remain outside this change. EOF and interrupt exit-code policy is pending design approval. No defect correction is claimed.

## 10. Change management references

CHG-IT140-001: accepted functional baseline. CHG-IT140-002: defect documentation and traceability only. External reference evidence and independent logs are retained privately.
