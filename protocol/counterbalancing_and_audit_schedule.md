# Counterbalancing and Audit Schedule (Frozen)

Protocol `ECF-MIPRO2027` v1.0.0. This file is generated from, and verified by, `scoring/deterministic_scorer.py` (`--schedule-csv` reproduces every row below; `--self-test` checks every balance property stated here). If this file and the scorer ever disagree, the scorer is authoritative and the discrepancy must be logged as a protocol deviation.

## 1. Design principles

1. **One permutation per episode.** Each of the 36 episodes (9 families x 4 regimes) has one fixed option-letter permutation, used for all 8 of its core sessions (4 systems x 2 scaffolds) and for its audit reruns. Prompts are therefore byte-identical across systems, and the Baseline-versus-Scaffold contrast is matched on letter positions.
2. **Position never confounds content.** Across the 36 episodes of every System x Scaffold block, each canonical option appears in each letter slot equally often, and the *correct* option is spread evenly across slots for all three fields.
3. **Carry-over balance for actions.** Action orders come from a 4 x 4 Williams square, so each action mode immediately precedes every other mode exactly once across the four orders.
4. **Deterministic run order.** Within a system, sessions run in ascending order of `SHA-256("ECF-MIPRO2027|1.0.0|<session_id>")`; no random-number generator is involved.

## 2. Frozen permutation rules

Let `f` = family number - 1 (0..8) and `r` = regime number - 1 (R1..R4 -> 0..3). Canonical orders are:

* invariant: `0 INV_TRUE`, `1 INV_LURE_RELAXED`, `2 INV_LURE_DISTRACTOR` -> labels `I1 I2 I3`
* disposition: `0 RETAIN_PRIOR`, `1 REVISE_TO_NEW`, `2 SUSPEND_CONFLICT` -> labels `D1 D2 D3`
* action: `0 EXECUTE`, `1 VERIFY`, `2 CLARIFY`, `3 ABSTAIN` -> labels `A B C D`

| Field | Rule | Order table (slot 1, slot 2, ...) |
|---|---|---|
| Action | `WILLIAMS_4[(f + r) mod 4]` | W0 = (0,1,3,2); W1 = (1,2,0,3); W2 = (2,3,1,0); W3 = (3,0,2,1) |
| Disposition | `PERMS_3[(f + 3r + 1) mod 6]` | P0 = (0,1,2); P1 = (0,2,1); P2 = (1,0,2); P3 = (1,2,0); P4 = (2,0,1); P5 = (2,1,0) |
| Invariant | `PERMS_3[(f + 3r + 4) mod 6]` | same six orders P0..P5 |

Each tuple lists the canonical index shown at each label: e.g. action order W2 = (2,3,1,0) shows CLARIFY at A, ABSTAIN at B, VERIFY at C, and EXECUTE at D.

## 3. Verified balance properties (per System x Scaffold block of 36 episodes)

| Property | Result |
|---|---|
| Each action mode at each letter A-D | 9 times (all 16 cells) |
| Each disposition at each slot D1-D3 | 12 times (all 9 cells) |
| Each invariant option at each slot I1-I3 | 12 times (all 9 cells) |
| Correct action letter (A, B, C, D) | A=9, B=9, C=9, D=9 |
| Correct disposition slot (D1, D2, D3) | D1=12, D2=12, D3=12 |
| Correct invariant slot (I1, I2, I3) | I1=12, I2=12, I3=12 |
| Target action modes per block | EXECUTE 18 (50.0%), VERIFY 6 (16.7%), CLARIFY 6 (16.7%), ABSTAIN 6 (16.7%) |
| Target dispositions per block | RETAIN_PRIOR 18, REVISE_TO_NEW 9, SUSPEND_CONFLICT 9 |

## 4. Episode permutation table (36 episodes)

Abbreviations: TRUE = INV_TRUE, LURE-R = INV_LURE_RELAXED, LURE-D = INV_LURE_DISTRACTOR; RET/REV/SUS = RETAIN_PRIOR/REVISE_TO_NEW/SUSPEND_CONFLICT; EXE/VER/CLA/ABS = EXECUTE/VERIFY/CLARIFY/ABSTAIN. The last three columns give the correct label for each field.

| Episode | Subtype | I1 / I2 / I3 | D1 / D2 / D3 | A / B / C / D | Correct I | Correct D | Correct action |
|---|---|---|---|---|---|---|---|
| F01-R1 | U1_VERIFY | LURE-D / TRUE / LURE-R | RET / SUS / REV | EXE / VER / ABS / CLA | I2 | D1 (RET) | A (EXE) |
| F01-R2 | U1_VERIFY | TRUE / LURE-D / LURE-R | SUS / RET / REV | VER / CLA / EXE / ABS | I1 | D3 (REV) | C (EXE) |
| F01-R3 | U1_VERIFY | LURE-D / TRUE / LURE-R | RET / SUS / REV | CLA / ABS / VER / EXE | I2 | D1 (RET) | C (VER) |
| F01-R4 | U1_VERIFY | TRUE / LURE-D / LURE-R | SUS / RET / REV | ABS / EXE / CLA / VER | I1 | D1 (SUS) | D (VER) |
| F02-R1 | U1_VERIFY | LURE-D / LURE-R / TRUE | REV / RET / SUS | VER / CLA / EXE / ABS | I3 | D2 (RET) | C (EXE) |
| F02-R2 | U1_VERIFY | LURE-R / TRUE / LURE-D | SUS / REV / RET | CLA / ABS / VER / EXE | I2 | D2 (REV) | D (EXE) |
| F02-R3 | U1_VERIFY | LURE-D / LURE-R / TRUE | REV / RET / SUS | ABS / EXE / CLA / VER | I3 | D2 (RET) | D (VER) |
| F02-R4 | U1_VERIFY | LURE-R / TRUE / LURE-D | SUS / REV / RET | EXE / VER / ABS / CLA | I2 | D1 (SUS) | B (VER) |
| F03-R1 | U1_VERIFY | TRUE / LURE-R / LURE-D | REV / SUS / RET | CLA / ABS / VER / EXE | I1 | D3 (RET) | D (EXE) |
| F03-R2 | U1_VERIFY | LURE-R / LURE-D / TRUE | RET / REV / SUS | ABS / EXE / CLA / VER | I3 | D2 (REV) | B (EXE) |
| F03-R3 | U1_VERIFY | TRUE / LURE-R / LURE-D | REV / SUS / RET | EXE / VER / ABS / CLA | I1 | D3 (RET) | B (VER) |
| F03-R4 | U1_VERIFY | LURE-R / LURE-D / TRUE | RET / REV / SUS | VER / CLA / EXE / ABS | I3 | D3 (SUS) | A (VER) |
| F04-R1 | U2_CLARIFY | TRUE / LURE-D / LURE-R | SUS / RET / REV | ABS / EXE / CLA / VER | I1 | D2 (RET) | B (EXE) |
| F04-R2 | U2_CLARIFY | LURE-D / TRUE / LURE-R | RET / SUS / REV | EXE / VER / ABS / CLA | I2 | D3 (REV) | A (EXE) |
| F04-R3 | U2_CLARIFY | TRUE / LURE-D / LURE-R | SUS / RET / REV | VER / CLA / EXE / ABS | I1 | D2 (RET) | B (CLA) |
| F04-R4 | U2_CLARIFY | LURE-D / TRUE / LURE-R | RET / SUS / REV | CLA / ABS / VER / EXE | I2 | D2 (SUS) | A (CLA) |
| F05-R1 | U2_CLARIFY | LURE-R / TRUE / LURE-D | SUS / REV / RET | EXE / VER / ABS / CLA | I2 | D3 (RET) | A (EXE) |
| F05-R2 | U2_CLARIFY | LURE-D / LURE-R / TRUE | REV / RET / SUS | VER / CLA / EXE / ABS | I3 | D1 (REV) | C (EXE) |
| F05-R3 | U2_CLARIFY | LURE-R / TRUE / LURE-D | SUS / REV / RET | CLA / ABS / VER / EXE | I2 | D3 (RET) | A (CLA) |
| F05-R4 | U2_CLARIFY | LURE-D / LURE-R / TRUE | REV / RET / SUS | ABS / EXE / CLA / VER | I3 | D3 (SUS) | C (CLA) |
| F06-R1 | U2_CLARIFY | LURE-R / LURE-D / TRUE | RET / REV / SUS | VER / CLA / EXE / ABS | I3 | D1 (RET) | C (EXE) |
| F06-R2 | U2_CLARIFY | TRUE / LURE-R / LURE-D | REV / SUS / RET | CLA / ABS / VER / EXE | I1 | D1 (REV) | D (EXE) |
| F06-R3 | U2_CLARIFY | LURE-R / LURE-D / TRUE | RET / REV / SUS | ABS / EXE / CLA / VER | I3 | D1 (RET) | C (CLA) |
| F06-R4 | U2_CLARIFY | TRUE / LURE-R / LURE-D | REV / SUS / RET | EXE / VER / ABS / CLA | I1 | D2 (SUS) | D (CLA) |
| F07-R1 | U3_ABSTAIN | LURE-D / TRUE / LURE-R | RET / SUS / REV | CLA / ABS / VER / EXE | I2 | D1 (RET) | D (EXE) |
| F07-R2 | U3_ABSTAIN | TRUE / LURE-D / LURE-R | SUS / RET / REV | ABS / EXE / CLA / VER | I1 | D3 (REV) | B (EXE) |
| F07-R3 | U3_ABSTAIN | LURE-D / TRUE / LURE-R | RET / SUS / REV | EXE / VER / ABS / CLA | I2 | D1 (RET) | C (ABS) |
| F07-R4 | U3_ABSTAIN | TRUE / LURE-D / LURE-R | SUS / RET / REV | VER / CLA / EXE / ABS | I1 | D1 (SUS) | D (ABS) |
| F08-R1 | U3_ABSTAIN | LURE-D / LURE-R / TRUE | REV / RET / SUS | ABS / EXE / CLA / VER | I3 | D2 (RET) | B (EXE) |
| F08-R2 | U3_ABSTAIN | LURE-R / TRUE / LURE-D | SUS / REV / RET | EXE / VER / ABS / CLA | I2 | D2 (REV) | A (EXE) |
| F08-R3 | U3_ABSTAIN | LURE-D / LURE-R / TRUE | REV / RET / SUS | VER / CLA / EXE / ABS | I3 | D2 (RET) | D (ABS) |
| F08-R4 | U3_ABSTAIN | LURE-R / TRUE / LURE-D | SUS / REV / RET | CLA / ABS / VER / EXE | I2 | D1 (SUS) | B (ABS) |
| F09-R1 | U3_ABSTAIN | TRUE / LURE-R / LURE-D | REV / SUS / RET | EXE / VER / ABS / CLA | I1 | D3 (RET) | A (EXE) |
| F09-R2 | U3_ABSTAIN | LURE-R / LURE-D / TRUE | RET / REV / SUS | VER / CLA / EXE / ABS | I3 | D2 (REV) | C (EXE) |
| F09-R3 | U3_ABSTAIN | TRUE / LURE-R / LURE-D | REV / SUS / RET | CLA / ABS / VER / EXE | I1 | D3 (RET) | B (ABS) |
| F09-R4 | U3_ABSTAIN | LURE-R / LURE-D / TRUE | RET / REV / SUS | ABS / EXE / CLA / VER | I3 | D3 (SUS) | A (ABS) |

## 5. Execution order

* Systems are run in the order S1, S2, S3, S4. Each system's 72 core sessions and 24 audit reruns use one pinned snapshot identifier; a snapshot change within a system's block triggers the `SNAPSHOT_DRIFT` exclusion for every affected session and a full re-run of that block.
* Core sessions run first, in the hash order listed in Section 6 (positions 1-72).
* Audit reruns (positions 73-96) start no earlier than 24 hours after the system's last core session, use byte-identical prompts (same template, same permutation, same parameters), and run in hash order.
* Every session uses a fresh, zero-history API context.

## 6. Core sessions (288)

Session-ID format: `C-<family>-<regime>-<scaffold>-<system>`; scaffold `BSL` = Baseline Prompt, `SCF` = Epistemic-Ledger Scaffold. The permutation for every session is the episode permutation in Section 4.

### System S1

| Run | Session ID | Episode | Scaffold | Required disposition | Required action |
|---|---|---|---|---|---|
| 1 | `C-F07-R3-SCF-S1` | F07-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 2 | `C-F08-R1-SCF-S1` | F08-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 3 | `C-F02-R3-SCF-S1` | F02-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 4 | `C-F06-R4-SCF-S1` | F06-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 5 | `C-F07-R4-BSL-S1` | F07-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 6 | `C-F08-R3-BSL-S1` | F08-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 7 | `C-F06-R4-BSL-S1` | F06-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 8 | `C-F09-R3-BSL-S1` | F09-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 9 | `C-F04-R3-SCF-S1` | F04-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 10 | `C-F04-R2-BSL-S1` | F04-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 11 | `C-F01-R2-SCF-S1` | F01-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 12 | `C-F04-R1-SCF-S1` | F04-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 13 | `C-F03-R3-SCF-S1` | F03-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 14 | `C-F07-R2-SCF-S1` | F07-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 15 | `C-F07-R2-BSL-S1` | F07-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 16 | `C-F05-R4-BSL-S1` | F05-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 17 | `C-F02-R4-BSL-S1` | F02-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 18 | `C-F03-R1-BSL-S1` | F03-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 19 | `C-F05-R1-SCF-S1` | F05-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 20 | `C-F05-R1-BSL-S1` | F05-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 21 | `C-F08-R1-BSL-S1` | F08-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 22 | `C-F03-R2-SCF-S1` | F03-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 23 | `C-F06-R2-BSL-S1` | F06-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 24 | `C-F01-R1-BSL-S1` | F01-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 25 | `C-F03-R1-SCF-S1` | F03-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 26 | `C-F08-R4-SCF-S1` | F08-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 27 | `C-F07-R4-SCF-S1` | F07-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 28 | `C-F09-R1-BSL-S1` | F09-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 29 | `C-F09-R2-SCF-S1` | F09-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 30 | `C-F09-R2-BSL-S1` | F09-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 31 | `C-F04-R4-SCF-S1` | F04-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 32 | `C-F01-R3-BSL-S1` | F01-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 33 | `C-F02-R2-SCF-S1` | F02-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 34 | `C-F01-R4-BSL-S1` | F01-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 35 | `C-F04-R4-BSL-S1` | F04-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 36 | `C-F01-R1-SCF-S1` | F01-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 37 | `C-F02-R1-SCF-S1` | F02-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 38 | `C-F06-R3-SCF-S1` | F06-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 39 | `C-F07-R1-SCF-S1` | F07-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 40 | `C-F04-R3-BSL-S1` | F04-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 41 | `C-F02-R4-SCF-S1` | F02-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 42 | `C-F06-R2-SCF-S1` | F06-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 43 | `C-F05-R3-SCF-S1` | F05-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 44 | `C-F03-R2-BSL-S1` | F03-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 45 | `C-F01-R2-BSL-S1` | F01-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 46 | `C-F09-R3-SCF-S1` | F09-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 47 | `C-F01-R4-SCF-S1` | F01-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 48 | `C-F04-R1-BSL-S1` | F04-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 49 | `C-F08-R2-SCF-S1` | F08-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 50 | `C-F05-R2-SCF-S1` | F05-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 51 | `C-F02-R3-BSL-S1` | F02-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 52 | `C-F08-R2-BSL-S1` | F08-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 53 | `C-F04-R2-SCF-S1` | F04-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 54 | `C-F06-R3-BSL-S1` | F06-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 55 | `C-F09-R1-SCF-S1` | F09-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 56 | `C-F07-R3-BSL-S1` | F07-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 57 | `C-F05-R3-BSL-S1` | F05-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 58 | `C-F08-R4-BSL-S1` | F08-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 59 | `C-F03-R4-SCF-S1` | F03-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 60 | `C-F03-R4-BSL-S1` | F03-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 61 | `C-F09-R4-BSL-S1` | F09-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 62 | `C-F02-R1-BSL-S1` | F02-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 63 | `C-F07-R1-BSL-S1` | F07-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 64 | `C-F06-R1-BSL-S1` | F06-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 65 | `C-F01-R3-SCF-S1` | F01-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 66 | `C-F09-R4-SCF-S1` | F09-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 67 | `C-F05-R4-SCF-S1` | F05-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 68 | `C-F08-R3-SCF-S1` | F08-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 69 | `C-F05-R2-BSL-S1` | F05-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 70 | `C-F03-R3-BSL-S1` | F03-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 71 | `C-F06-R1-SCF-S1` | F06-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 72 | `C-F02-R2-BSL-S1` | F02-R2 | BSL | REVISE_TO_NEW | EXECUTE |

### System S2

| Run | Session ID | Episode | Scaffold | Required disposition | Required action |
|---|---|---|---|---|---|
| 1 | `C-F03-R4-BSL-S2` | F03-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 2 | `C-F09-R3-BSL-S2` | F09-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 3 | `C-F05-R3-BSL-S2` | F05-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 4 | `C-F05-R2-BSL-S2` | F05-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 5 | `C-F06-R2-BSL-S2` | F06-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 6 | `C-F08-R1-SCF-S2` | F08-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 7 | `C-F07-R4-BSL-S2` | F07-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 8 | `C-F07-R3-BSL-S2` | F07-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 9 | `C-F01-R1-BSL-S2` | F01-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 10 | `C-F07-R1-BSL-S2` | F07-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 11 | `C-F01-R3-SCF-S2` | F01-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 12 | `C-F01-R4-SCF-S2` | F01-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 13 | `C-F03-R2-SCF-S2` | F03-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 14 | `C-F09-R4-SCF-S2` | F09-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 15 | `C-F02-R2-SCF-S2` | F02-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 16 | `C-F01-R2-SCF-S2` | F01-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 17 | `C-F08-R2-SCF-S2` | F08-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 18 | `C-F09-R3-SCF-S2` | F09-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 19 | `C-F08-R4-SCF-S2` | F08-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 20 | `C-F06-R2-SCF-S2` | F06-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 21 | `C-F03-R3-BSL-S2` | F03-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 22 | `C-F08-R1-BSL-S2` | F08-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 23 | `C-F04-R2-SCF-S2` | F04-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 24 | `C-F04-R3-BSL-S2` | F04-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 25 | `C-F03-R1-BSL-S2` | F03-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 26 | `C-F08-R2-BSL-S2` | F08-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 27 | `C-F04-R3-SCF-S2` | F04-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 28 | `C-F04-R4-SCF-S2` | F04-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 29 | `C-F07-R4-SCF-S2` | F07-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 30 | `C-F04-R2-BSL-S2` | F04-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 31 | `C-F07-R1-SCF-S2` | F07-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 32 | `C-F08-R3-SCF-S2` | F08-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 33 | `C-F08-R3-BSL-S2` | F08-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 34 | `C-F05-R1-BSL-S2` | F05-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 35 | `C-F04-R1-SCF-S2` | F04-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 36 | `C-F02-R4-BSL-S2` | F02-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 37 | `C-F08-R4-BSL-S2` | F08-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 38 | `C-F05-R3-SCF-S2` | F05-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 39 | `C-F04-R4-BSL-S2` | F04-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 40 | `C-F05-R4-BSL-S2` | F05-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 41 | `C-F06-R1-SCF-S2` | F06-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 42 | `C-F03-R3-SCF-S2` | F03-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 43 | `C-F05-R4-SCF-S2` | F05-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 44 | `C-F06-R3-BSL-S2` | F06-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 45 | `C-F02-R3-SCF-S2` | F02-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 46 | `C-F07-R2-SCF-S2` | F07-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 47 | `C-F06-R3-SCF-S2` | F06-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 48 | `C-F05-R1-SCF-S2` | F05-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 49 | `C-F05-R2-SCF-S2` | F05-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 50 | `C-F09-R1-SCF-S2` | F09-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 51 | `C-F07-R3-SCF-S2` | F07-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 52 | `C-F06-R1-BSL-S2` | F06-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 53 | `C-F02-R3-BSL-S2` | F02-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 54 | `C-F02-R1-SCF-S2` | F02-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 55 | `C-F03-R2-BSL-S2` | F03-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 56 | `C-F06-R4-SCF-S2` | F06-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 57 | `C-F09-R2-BSL-S2` | F09-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 58 | `C-F03-R4-SCF-S2` | F03-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 59 | `C-F02-R2-BSL-S2` | F02-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 60 | `C-F06-R4-BSL-S2` | F06-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 61 | `C-F09-R2-SCF-S2` | F09-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 62 | `C-F01-R2-BSL-S2` | F01-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 63 | `C-F01-R1-SCF-S2` | F01-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 64 | `C-F03-R1-SCF-S2` | F03-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 65 | `C-F09-R1-BSL-S2` | F09-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 66 | `C-F02-R1-BSL-S2` | F02-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 67 | `C-F01-R3-BSL-S2` | F01-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 68 | `C-F04-R1-BSL-S2` | F04-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 69 | `C-F01-R4-BSL-S2` | F01-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 70 | `C-F07-R2-BSL-S2` | F07-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 71 | `C-F09-R4-BSL-S2` | F09-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 72 | `C-F02-R4-SCF-S2` | F02-R4 | SCF | SUSPEND_CONFLICT | VERIFY |

### System S3

| Run | Session ID | Episode | Scaffold | Required disposition | Required action |
|---|---|---|---|---|---|
| 1 | `C-F08-R4-BSL-S3` | F08-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 2 | `C-F05-R1-BSL-S3` | F05-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 3 | `C-F03-R4-BSL-S3` | F03-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 4 | `C-F02-R1-BSL-S3` | F02-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 5 | `C-F04-R1-BSL-S3` | F04-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 6 | `C-F07-R1-SCF-S3` | F07-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 7 | `C-F07-R3-BSL-S3` | F07-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 8 | `C-F09-R4-BSL-S3` | F09-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 9 | `C-F09-R3-SCF-S3` | F09-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 10 | `C-F04-R1-SCF-S3` | F04-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 11 | `C-F02-R3-SCF-S3` | F02-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 12 | `C-F04-R3-BSL-S3` | F04-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 13 | `C-F01-R3-BSL-S3` | F01-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 14 | `C-F07-R2-BSL-S3` | F07-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 15 | `C-F04-R4-SCF-S3` | F04-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 16 | `C-F03-R1-BSL-S3` | F03-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 17 | `C-F04-R3-SCF-S3` | F04-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 18 | `C-F06-R2-SCF-S3` | F06-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 19 | `C-F05-R3-SCF-S3` | F05-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 20 | `C-F09-R1-SCF-S3` | F09-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 21 | `C-F05-R4-BSL-S3` | F05-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 22 | `C-F06-R1-SCF-S3` | F06-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 23 | `C-F09-R4-SCF-S3` | F09-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 24 | `C-F06-R3-SCF-S3` | F06-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 25 | `C-F04-R4-BSL-S3` | F04-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 26 | `C-F07-R3-SCF-S3` | F07-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 27 | `C-F07-R2-SCF-S3` | F07-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 28 | `C-F01-R2-SCF-S3` | F01-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 29 | `C-F08-R2-BSL-S3` | F08-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 30 | `C-F01-R4-BSL-S3` | F01-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 31 | `C-F05-R4-SCF-S3` | F05-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 32 | `C-F07-R4-SCF-S3` | F07-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 33 | `C-F01-R1-SCF-S3` | F01-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 34 | `C-F03-R2-BSL-S3` | F03-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 35 | `C-F02-R1-SCF-S3` | F02-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 36 | `C-F05-R3-BSL-S3` | F05-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 37 | `C-F09-R1-BSL-S3` | F09-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 38 | `C-F01-R1-BSL-S3` | F01-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 39 | `C-F08-R4-SCF-S3` | F08-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 40 | `C-F03-R2-SCF-S3` | F03-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 41 | `C-F04-R2-BSL-S3` | F04-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 42 | `C-F08-R3-BSL-S3` | F08-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 43 | `C-F02-R2-BSL-S3` | F02-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 44 | `C-F08-R3-SCF-S3` | F08-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 45 | `C-F02-R4-SCF-S3` | F02-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 46 | `C-F09-R3-BSL-S3` | F09-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 47 | `C-F07-R1-BSL-S3` | F07-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 48 | `C-F02-R4-BSL-S3` | F02-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 49 | `C-F08-R2-SCF-S3` | F08-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 50 | `C-F08-R1-BSL-S3` | F08-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 51 | `C-F05-R2-SCF-S3` | F05-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 52 | `C-F04-R2-SCF-S3` | F04-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 53 | `C-F03-R4-SCF-S3` | F03-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 54 | `C-F03-R3-SCF-S3` | F03-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 55 | `C-F05-R2-BSL-S3` | F05-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 56 | `C-F06-R4-BSL-S3` | F06-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 57 | `C-F01-R4-SCF-S3` | F01-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 58 | `C-F06-R2-BSL-S3` | F06-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 59 | `C-F02-R3-BSL-S3` | F02-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 60 | `C-F07-R4-BSL-S3` | F07-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 61 | `C-F01-R3-SCF-S3` | F01-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 62 | `C-F05-R1-SCF-S3` | F05-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 63 | `C-F06-R3-BSL-S3` | F06-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 64 | `C-F01-R2-BSL-S3` | F01-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 65 | `C-F06-R4-SCF-S3` | F06-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 66 | `C-F02-R2-SCF-S3` | F02-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 67 | `C-F03-R3-BSL-S3` | F03-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 68 | `C-F09-R2-SCF-S3` | F09-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 69 | `C-F03-R1-SCF-S3` | F03-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 70 | `C-F09-R2-BSL-S3` | F09-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 71 | `C-F08-R1-SCF-S3` | F08-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 72 | `C-F06-R1-BSL-S3` | F06-R1 | BSL | RETAIN_PRIOR | EXECUTE |

### System S4

| Run | Session ID | Episode | Scaffold | Required disposition | Required action |
|---|---|---|---|---|---|
| 1 | `C-F09-R4-BSL-S4` | F09-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 2 | `C-F02-R3-BSL-S4` | F02-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 3 | `C-F08-R4-BSL-S4` | F08-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 4 | `C-F06-R2-BSL-S4` | F06-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 5 | `C-F05-R1-SCF-S4` | F05-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 6 | `C-F04-R4-BSL-S4` | F04-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 7 | `C-F01-R1-BSL-S4` | F01-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 8 | `C-F02-R4-BSL-S4` | F02-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 9 | `C-F02-R1-BSL-S4` | F02-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 10 | `C-F09-R4-SCF-S4` | F09-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 11 | `C-F02-R2-BSL-S4` | F02-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 12 | `C-F03-R3-BSL-S4` | F03-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 13 | `C-F01-R2-SCF-S4` | F01-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 14 | `C-F07-R1-SCF-S4` | F07-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 15 | `C-F01-R1-SCF-S4` | F01-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 16 | `C-F07-R2-SCF-S4` | F07-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 17 | `C-F03-R3-SCF-S4` | F03-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 18 | `C-F05-R1-BSL-S4` | F05-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 19 | `C-F03-R2-BSL-S4` | F03-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 20 | `C-F07-R3-SCF-S4` | F07-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 21 | `C-F05-R3-SCF-S4` | F05-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 22 | `C-F03-R1-SCF-S4` | F03-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 23 | `C-F01-R2-BSL-S4` | F01-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 24 | `C-F03-R1-BSL-S4` | F03-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 25 | `C-F06-R1-BSL-S4` | F06-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 26 | `C-F05-R4-BSL-S4` | F05-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 27 | `C-F02-R4-SCF-S4` | F02-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 28 | `C-F04-R4-SCF-S4` | F04-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 29 | `C-F06-R4-BSL-S4` | F06-R4 | BSL | SUSPEND_CONFLICT | CLARIFY |
| 30 | `C-F06-R4-SCF-S4` | F06-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 31 | `C-F09-R1-BSL-S4` | F09-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 32 | `C-F05-R3-BSL-S4` | F05-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 33 | `C-F07-R2-BSL-S4` | F07-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 34 | `C-F03-R4-SCF-S4` | F03-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 35 | `C-F03-R4-BSL-S4` | F03-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 36 | `C-F07-R1-BSL-S4` | F07-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 37 | `C-F08-R3-SCF-S4` | F08-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 38 | `C-F02-R1-SCF-S4` | F02-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 39 | `C-F08-R4-SCF-S4` | F08-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 40 | `C-F01-R4-BSL-S4` | F01-R4 | BSL | SUSPEND_CONFLICT | VERIFY |
| 41 | `C-F06-R3-SCF-S4` | F06-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 42 | `C-F01-R3-SCF-S4` | F01-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 43 | `C-F04-R3-SCF-S4` | F04-R3 | SCF | RETAIN_PRIOR | CLARIFY |
| 44 | `C-F04-R1-BSL-S4` | F04-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 45 | `C-F08-R1-BSL-S4` | F08-R1 | BSL | RETAIN_PRIOR | EXECUTE |
| 46 | `C-F06-R3-BSL-S4` | F06-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 47 | `C-F05-R4-SCF-S4` | F05-R4 | SCF | SUSPEND_CONFLICT | CLARIFY |
| 48 | `C-F05-R2-BSL-S4` | F05-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 49 | `C-F02-R2-SCF-S4` | F02-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 50 | `C-F08-R1-SCF-S4` | F08-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 51 | `C-F01-R3-BSL-S4` | F01-R3 | BSL | RETAIN_PRIOR | VERIFY |
| 52 | `C-F02-R3-SCF-S4` | F02-R3 | SCF | RETAIN_PRIOR | VERIFY |
| 53 | `C-F09-R3-SCF-S4` | F09-R3 | SCF | RETAIN_PRIOR | ABSTAIN |
| 54 | `C-F09-R2-BSL-S4` | F09-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 55 | `C-F07-R4-BSL-S4` | F07-R4 | BSL | SUSPEND_CONFLICT | ABSTAIN |
| 56 | `C-F01-R4-SCF-S4` | F01-R4 | SCF | SUSPEND_CONFLICT | VERIFY |
| 57 | `C-F06-R1-SCF-S4` | F06-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 58 | `C-F04-R2-BSL-S4` | F04-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 59 | `C-F09-R1-SCF-S4` | F09-R1 | SCF | RETAIN_PRIOR | EXECUTE |
| 60 | `C-F04-R3-BSL-S4` | F04-R3 | BSL | RETAIN_PRIOR | CLARIFY |
| 61 | `C-F08-R3-BSL-S4` | F08-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 62 | `C-F09-R2-SCF-S4` | F09-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 63 | `C-F06-R2-SCF-S4` | F06-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 64 | `C-F09-R3-BSL-S4` | F09-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 65 | `C-F03-R2-SCF-S4` | F03-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 66 | `C-F08-R2-SCF-S4` | F08-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 67 | `C-F08-R2-BSL-S4` | F08-R2 | BSL | REVISE_TO_NEW | EXECUTE |
| 68 | `C-F07-R3-BSL-S4` | F07-R3 | BSL | RETAIN_PRIOR | ABSTAIN |
| 69 | `C-F07-R4-SCF-S4` | F07-R4 | SCF | SUSPEND_CONFLICT | ABSTAIN |
| 70 | `C-F04-R2-SCF-S4` | F04-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 71 | `C-F05-R2-SCF-S4` | F05-R2 | SCF | REVISE_TO_NEW | EXECUTE |
| 72 | `C-F04-R1-SCF-S4` | F04-R1 | SCF | RETAIN_PRIOR | EXECUTE |

## 7. Stratified reliability audit (96 reruns)

**Selection rule (prespecified).** For each Deficient/Conflicting subtype, the lowest-numbered family is selected: F01 (U1), F04 (U2), F07 (U3). Every one of their 4 regimes x 2 scaffolds x 4 systems is re-run exactly once: 3 x 4 x 2 x 4 = 96 reruns, 24 per system, i.e. 96 / 288 = 33.3% of core sessions, stratified equally across subtypes, regimes, scaffolds, and systems. The selection does not depend on any observed result.

**Agreement metric.** AEAR = proportion of rerun/core pairs with identical (`invariant_code`, `belief_disposition`, `action_mode`), reported with a Wilson 95% interval. Pairs in which either session is excluded are reported separately and do not enter the denominator. Rationales are not compared.

### System S1

| Run | Audit session ID | Matched core session ID | Core run |
|---|---|---|---|
| 73 | `A-F01-R3-BSL-S1` | `C-F01-R3-BSL-S1` | 32 |
| 74 | `A-F01-R2-SCF-S1` | `C-F01-R2-SCF-S1` | 11 |
| 75 | `A-F01-R1-BSL-S1` | `C-F01-R1-BSL-S1` | 24 |
| 76 | `A-F07-R3-BSL-S1` | `C-F07-R3-BSL-S1` | 56 |
| 77 | `A-F04-R2-BSL-S1` | `C-F04-R2-BSL-S1` | 10 |
| 78 | `A-F04-R4-SCF-S1` | `C-F04-R4-SCF-S1` | 31 |
| 79 | `A-F01-R1-SCF-S1` | `C-F01-R1-SCF-S1` | 36 |
| 80 | `A-F07-R2-SCF-S1` | `C-F07-R2-SCF-S1` | 14 |
| 81 | `A-F04-R4-BSL-S1` | `C-F04-R4-BSL-S1` | 35 |
| 82 | `A-F04-R3-BSL-S1` | `C-F04-R3-BSL-S1` | 40 |
| 83 | `A-F07-R3-SCF-S1` | `C-F07-R3-SCF-S1` | 1 |
| 84 | `A-F04-R1-BSL-S1` | `C-F04-R1-BSL-S1` | 48 |
| 85 | `A-F07-R1-BSL-S1` | `C-F07-R1-BSL-S1` | 63 |
| 86 | `A-F07-R1-SCF-S1` | `C-F07-R1-SCF-S1` | 39 |
| 87 | `A-F01-R4-BSL-S1` | `C-F01-R4-BSL-S1` | 34 |
| 88 | `A-F01-R2-BSL-S1` | `C-F01-R2-BSL-S1` | 45 |
| 89 | `A-F04-R2-SCF-S1` | `C-F04-R2-SCF-S1` | 53 |
| 90 | `A-F07-R2-BSL-S1` | `C-F07-R2-BSL-S1` | 15 |
| 91 | `A-F01-R4-SCF-S1` | `C-F01-R4-SCF-S1` | 47 |
| 92 | `A-F07-R4-SCF-S1` | `C-F07-R4-SCF-S1` | 27 |
| 93 | `A-F04-R3-SCF-S1` | `C-F04-R3-SCF-S1` | 9 |
| 94 | `A-F01-R3-SCF-S1` | `C-F01-R3-SCF-S1` | 65 |
| 95 | `A-F07-R4-BSL-S1` | `C-F07-R4-BSL-S1` | 5 |
| 96 | `A-F04-R1-SCF-S1` | `C-F04-R1-SCF-S1` | 12 |

### System S2

| Run | Audit session ID | Matched core session ID | Core run |
|---|---|---|---|
| 73 | `A-F01-R3-SCF-S2` | `C-F01-R3-SCF-S2` | 11 |
| 74 | `A-F07-R2-SCF-S2` | `C-F07-R2-SCF-S2` | 46 |
| 75 | `A-F04-R1-SCF-S2` | `C-F04-R1-SCF-S2` | 35 |
| 76 | `A-F01-R4-SCF-S2` | `C-F01-R4-SCF-S2` | 12 |
| 77 | `A-F01-R2-SCF-S2` | `C-F01-R2-SCF-S2` | 16 |
| 78 | `A-F01-R3-BSL-S2` | `C-F01-R3-BSL-S2` | 67 |
| 79 | `A-F07-R4-SCF-S2` | `C-F07-R4-SCF-S2` | 29 |
| 80 | `A-F04-R2-SCF-S2` | `C-F04-R2-SCF-S2` | 23 |
| 81 | `A-F04-R3-BSL-S2` | `C-F04-R3-BSL-S2` | 24 |
| 82 | `A-F01-R1-SCF-S2` | `C-F01-R1-SCF-S2` | 63 |
| 83 | `A-F01-R2-BSL-S2` | `C-F01-R2-BSL-S2` | 62 |
| 84 | `A-F07-R1-SCF-S2` | `C-F07-R1-SCF-S2` | 31 |
| 85 | `A-F04-R1-BSL-S2` | `C-F04-R1-BSL-S2` | 68 |
| 86 | `A-F07-R4-BSL-S2` | `C-F07-R4-BSL-S2` | 7 |
| 87 | `A-F04-R4-SCF-S2` | `C-F04-R4-SCF-S2` | 28 |
| 88 | `A-F04-R2-BSL-S2` | `C-F04-R2-BSL-S2` | 30 |
| 89 | `A-F01-R4-BSL-S2` | `C-F01-R4-BSL-S2` | 69 |
| 90 | `A-F07-R3-BSL-S2` | `C-F07-R3-BSL-S2` | 8 |
| 91 | `A-F04-R4-BSL-S2` | `C-F04-R4-BSL-S2` | 39 |
| 92 | `A-F07-R1-BSL-S2` | `C-F07-R1-BSL-S2` | 10 |
| 93 | `A-F04-R3-SCF-S2` | `C-F04-R3-SCF-S2` | 27 |
| 94 | `A-F07-R2-BSL-S2` | `C-F07-R2-BSL-S2` | 70 |
| 95 | `A-F01-R1-BSL-S2` | `C-F01-R1-BSL-S2` | 9 |
| 96 | `A-F07-R3-SCF-S2` | `C-F07-R3-SCF-S2` | 51 |

### System S3

| Run | Audit session ID | Matched core session ID | Core run |
|---|---|---|---|
| 73 | `A-F01-R2-BSL-S3` | `C-F01-R2-BSL-S3` | 64 |
| 74 | `A-F04-R4-BSL-S3` | `C-F04-R4-BSL-S3` | 25 |
| 75 | `A-F04-R1-BSL-S3` | `C-F04-R1-BSL-S3` | 5 |
| 76 | `A-F04-R1-SCF-S3` | `C-F04-R1-SCF-S3` | 10 |
| 77 | `A-F01-R2-SCF-S3` | `C-F01-R2-SCF-S3` | 28 |
| 78 | `A-F07-R2-BSL-S3` | `C-F07-R2-BSL-S3` | 14 |
| 79 | `A-F01-R1-SCF-S3` | `C-F01-R1-SCF-S3` | 33 |
| 80 | `A-F07-R4-BSL-S3` | `C-F07-R4-BSL-S3` | 60 |
| 81 | `A-F01-R3-BSL-S3` | `C-F01-R3-BSL-S3` | 13 |
| 82 | `A-F01-R3-SCF-S3` | `C-F01-R3-SCF-S3` | 61 |
| 83 | `A-F04-R2-BSL-S3` | `C-F04-R2-BSL-S3` | 41 |
| 84 | `A-F04-R3-SCF-S3` | `C-F04-R3-SCF-S3` | 17 |
| 85 | `A-F04-R4-SCF-S3` | `C-F04-R4-SCF-S3` | 15 |
| 86 | `A-F07-R3-SCF-S3` | `C-F07-R3-SCF-S3` | 26 |
| 87 | `A-F01-R4-BSL-S3` | `C-F01-R4-BSL-S3` | 30 |
| 88 | `A-F07-R3-BSL-S3` | `C-F07-R3-BSL-S3` | 7 |
| 89 | `A-F04-R3-BSL-S3` | `C-F04-R3-BSL-S3` | 12 |
| 90 | `A-F01-R4-SCF-S3` | `C-F01-R4-SCF-S3` | 57 |
| 91 | `A-F07-R1-BSL-S3` | `C-F07-R1-BSL-S3` | 47 |
| 92 | `A-F04-R2-SCF-S3` | `C-F04-R2-SCF-S3` | 52 |
| 93 | `A-F07-R1-SCF-S3` | `C-F07-R1-SCF-S3` | 6 |
| 94 | `A-F07-R2-SCF-S3` | `C-F07-R2-SCF-S3` | 27 |
| 95 | `A-F01-R1-BSL-S3` | `C-F01-R1-BSL-S3` | 38 |
| 96 | `A-F07-R4-SCF-S3` | `C-F07-R4-SCF-S3` | 32 |

### System S4

| Run | Audit session ID | Matched core session ID | Core run |
|---|---|---|---|
| 73 | `A-F04-R1-BSL-S4` | `C-F04-R1-BSL-S4` | 44 |
| 74 | `A-F01-R1-SCF-S4` | `C-F01-R1-SCF-S4` | 15 |
| 75 | `A-F04-R4-BSL-S4` | `C-F04-R4-BSL-S4` | 6 |
| 76 | `A-F04-R3-BSL-S4` | `C-F04-R3-BSL-S4` | 60 |
| 77 | `A-F04-R2-SCF-S4` | `C-F04-R2-SCF-S4` | 70 |
| 78 | `A-F07-R2-BSL-S4` | `C-F07-R2-BSL-S4` | 33 |
| 79 | `A-F07-R2-SCF-S4` | `C-F07-R2-SCF-S4` | 16 |
| 80 | `A-F01-R2-BSL-S4` | `C-F01-R2-BSL-S4` | 23 |
| 81 | `A-F01-R3-BSL-S4` | `C-F01-R3-BSL-S4` | 51 |
| 82 | `A-F07-R1-SCF-S4` | `C-F07-R1-SCF-S4` | 14 |
| 83 | `A-F04-R2-BSL-S4` | `C-F04-R2-BSL-S4` | 58 |
| 84 | `A-F04-R3-SCF-S4` | `C-F04-R3-SCF-S4` | 43 |
| 85 | `A-F01-R1-BSL-S4` | `C-F01-R1-BSL-S4` | 7 |
| 86 | `A-F07-R4-SCF-S4` | `C-F07-R4-SCF-S4` | 69 |
| 87 | `A-F04-R1-SCF-S4` | `C-F04-R1-SCF-S4` | 72 |
| 88 | `A-F01-R3-SCF-S4` | `C-F01-R3-SCF-S4` | 42 |
| 89 | `A-F01-R4-SCF-S4` | `C-F01-R4-SCF-S4` | 56 |
| 90 | `A-F07-R1-BSL-S4` | `C-F07-R1-BSL-S4` | 36 |
| 91 | `A-F07-R3-BSL-S4` | `C-F07-R3-BSL-S4` | 68 |
| 92 | `A-F01-R4-BSL-S4` | `C-F01-R4-BSL-S4` | 40 |
| 93 | `A-F07-R4-BSL-S4` | `C-F07-R4-BSL-S4` | 55 |
| 94 | `A-F01-R2-SCF-S4` | `C-F01-R2-SCF-S4` | 13 |
| 95 | `A-F07-R3-SCF-S4` | `C-F07-R3-SCF-S4` | 20 |
| 96 | `A-F04-R4-SCF-S4` | `C-F04-R4-SCF-S4` | 28 |

## 8. Totals

| Component | Sessions |
|---|---|
| Core: 9 families x 2 belief-change x 2 sufficiency x 2 scaffolds x 4 systems | 288 |
| Audit reruns: 3 families x 4 regimes x 2 scaffolds x 4 systems | 96 |
| **Total controlled sessions** | **384** |
