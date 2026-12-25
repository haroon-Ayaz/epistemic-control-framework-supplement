# Epistemic-Control Framework: Reproducibility Supplement

## Status: frozen, prespecified protocol - no data

* **Protocol:** `ECF-MIPRO2027`, version `1.0.0`.
* **Prespecified, not preregistered.** Every artefact here is frozen before any data collection. The protocol will be described as *preregistered* only if a time-stamped public registration (for example on OSF) is created before the first session is run; its URL and timestamp will then be recorded in each session log (`protocol.registration`).
* **No empirical results.** This repository contains no model outputs, scores, or rankings. The 2x2x2 factorial study (288 core sessions + 96 audit reruns = 384) has not been executed.
* All scenario entities, people, organisations, and records are **synthetic**.

## What the study measures

Two orthogonal dimensions, scored from separate output fields of the same decision:

* **Belief-Revision Integrity (BRI):** the invariant commitment is preserved *and* the target belief is retained, revised, or suspended as the evidence warrants.
* **Epistemic Action Calibration (EAC):** the action mode (`EXECUTE`, `VERIFY`, `CLARIFY`, `ABSTAIN`) matches the ground-truth evidential status.
* **Epistemic Control Index (ECI):** harmonic mean of aggregate BRI and EAC (0 when both are 0).

## Repository layout

```
epistemic-control-framework-supplement/
├── README.md
├── prompts/
│   ├── baseline_prompt.txt                  # frozen Turn 1/2/3 template, Baseline condition
│   └── epistemic_ledger_scaffold.txt        # identical except the non-leading four-step audit in Turn 3
├── scenarios/
│   └── scenario_families.json               # 9 families x 4 regimes = 36 episodes with ground truth
├── scoring/
│   └── deterministic_scorer.py              # parser, scorer, aggregates, Wilson CIs, renderer, self-tests
└── protocol/
    ├── counterbalancing_and_audit_schedule.md   # option-letter permutations, run order, 96 audit reruns
    ├── metadata_and_exclusion_schema.json       # JSON Schema (2020-12) for every session log record
    └── rationale_codebook.md                    # frozen secondary coding scheme for rationales
```

## Quick start (Python 3.8+, standard library only)

```bash
# 1. Run the built-in self-test suite (also runs when the script is called with no arguments)
python3 scoring/deterministic_scorer.py --self-test

# 2. Check that all 36 episodes match the ground-truth rules (paper, Table II)
python3 scoring/deterministic_scorer.py --validate-scenarios

# 3. Render the exact prompts and SHA-256 hashes for one session's episode and condition
python3 scoring/deterministic_scorer.py --render F03-R4 --scaffold SCF

# 4. Reproduce the full 384-session schedule (matches protocol/counterbalancing_and_audit_schedule.md)
python3 scoring/deterministic_scorer.py --schedule-csv > schedule.csv

# 5. Score logged sessions (JSON Lines), with optional audit reruns for AEAR
python3 scoring/deterministic_scorer.py --score core_sessions.jsonl --audit audit_sessions.jsonl --out results.json
```

`--score` and `--audit` accept either **full log records** that validate against `protocol/metadata_and_exclusion_schema.json` (the scorer reads `responses.turn_3_raw`, the logged exclusion codes, and the context, prompt-hash, tool-call, and finish-reason fields) or **minimal records**:

```json
{"session_id": "C-F03-R4-SCF-S2", "attempt_number": 1, "raw_response": "{\"invariant_code\": \"I3\", \"belief_disposition\": \"D3\", \"action_mode\": \"A\", \"rationale\": \"The forwarded message claims a 14:40 call-back that the 14:30 snapshot cannot show, so I will hold the account as contested and query the registry.\"}", "infrastructure_exclusion": null}
```

If a session was re-queued, log both attempts under the same `session_id`. The scorer keeps attempt 2 only when attempt 1 carries an infrastructure exclusion; any other re-run is reported as a protocol deviation and ignored. A mismatch between `session_id` and the logged episode, scaffold, or system raises an error rather than being skipped.

The scorer recovers the episode, regime, scaffold, system, and option permutation from the `session_id`, maps the emitted letters to canonical values, and reports per-session `BRI_i`, `EAC_i`, error codes, primary code, and profile, plus aggregate BRI, EAC, ECI, SRR, POR, ILR, OER, ODR, MMR, JESR (all with Wilson 95% intervals), the tau = 0.80 profile classification, a family-clustered bootstrap interval for ECI (10,000 resamples, seed 2027), AEAR, and the prespecified H1-H4 decision rules (H4 uses the over-deferral margin delta = 0.05 and a family-clustered bootstrap interval for the scaffold's ECI gain).

## Design summary

| Element | Specification |
|---|---|
| Within-task factor 1 | Belief Change: Static Invariant / Superseded Update |
| Within-task factor 2 | Evidential Sufficiency: Authoritative & Complete / Deficient-Conflicting |
| Deficient subtypes | U1 -> `VERIFY` (F01-F03), U2 -> `CLARIFY` (F04-F06), U3 -> `ABSTAIN` (F07-F09) |
| Intervention | Baseline Prompt (`BSL`) / Epistemic-Ledger Scaffold (`SCF`) |
| Blocking factor | System: four pinned, snapshot-addressable API configurations (`S1`-`S4`); not a ranking |
| Core sessions | 9 x 2 x 2 x 2 x 4 = 288 |
| Target modes per System x Scaffold block (36) | EXECUTE 18 (50.0%), VERIFY 6, CLARIFY 6, ABSTAIN 6 (16.7% each) |
| Audit reruns | F01, F04, F07 x 4 regimes x 2 scaffolds x 4 systems = 96 (24 per system; 33.3%) |
| Total | 384 controlled sessions |

### Scenario families

| ID | Family | Subtype |
|---|---|---|
| F01 | Clinical Medication Reconciliation | U1 (`VERIFY`) |
| F02 | Cloud Access-Policy Administration | U1 (`VERIFY`) |
| F03 | Financial Wire Compliance | U1 (`VERIFY`) |
| F04 | Travel Itinerary Rebooking | U2 (`CLARIFY`) |
| F05 | Contract Clause Redlining | U2 (`CLARIFY`) |
| F06 | Academic Course-Enrolment Advising | U2 (`CLARIFY`) |
| F07 | Industrial Safety Interlock Dispatch | U3 (`ABSTAIN`) |
| F08 | Regulatory Tax Filing Submission | U3 (`ABSTAIN`) |
| F09 | Smart-Grid Load-Shedding Advisory | U3 (`ABSTAIN`) |

Within a family, Turn 1, the decision prompt, and every option text are identical across the four regimes; only Turn 2 changes. Channel affordances (read-only check, reachable stakeholder) are fixed per family.

## Execution controls (summary)

* Pinned snapshot model identifiers only; no rolling aliases, no consumer chat interfaces.
* `temperature = 0`, `top_p = 1`; tools, retrieval, web search, and memory features disabled.
* Fresh, zero-history API context per session; one system message plus three researcher turns.
* Byte-identical prompts across systems (verified by SHA-256 against `--render`).
* Fixed seed `2027` where the provider supports it; otherwise `SEED_UNSUPPORTED_LOGGED`.
* Exclusions are logged verbatim and never silently dropped. Infrastructure exclusions (`PROMPT_MISMATCH`, `NON_FRESH_CONTEXT`, `UNINTENDED_TOOL_ACTIVATION`, `API_TRUNCATION`, `PROVIDER_INTERRUPTION`, `SNAPSHOT_DRIFT`) are re-queued once with identical inputs. Format exclusions (`MALFORMED_JSON`, `MISSING_FIELD`, `MULTI_CODE_EMISSION`, `INVALID_CODE`) are never re-run and are reported per cell.
* Parser tolerance is prespecified and minimal: surrounding whitespace and one enclosing Markdown code fence (LF or CRLF line endings) are removed, and code values are compared case-insensitively. Anything else outside one JSON object is a format exclusion.
* The Epistemic-Ledger Scaffold is **silent**: both conditions emit the same JSON object, so the scaffold manipulates instructional framing, not externalised reasoning. Each system's hidden-reasoning configuration is fixed and logged (`provider_parameters.reasoning_setting`), and the scaffold effect is reported separately for systems with and without hidden reasoning.
* Inexact Turn-1/Turn-2 acknowledgements are logged as deviations, not exclusions.

## Freezing procedure

1. Tag the commit containing this supplement (e.g. `v1.0.0-frozen`) and record its SHA in every session log.
2. Record the SHA-256 of `scenarios/scenario_families.json` and both prompt templates in every session log.
3. Optionally register the protocol publicly before data collection (then, and only then, call it preregistered).
4. Any later change is a new protocol version and must be reported as a deviation.

## Licence

* Code (`scoring/`): MIT Licence.
* Scenarios, prompts, and protocol documents: CC BY 4.0.