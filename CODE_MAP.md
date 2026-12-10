# Code map

All the working code is in `A2_scaffold/`: flat, single-purpose Python modules, standard library
only. `A2_reference_data/` holds the data, its generator and its checker. Settings live in one
file, `A2_scaffold/config.py`. Results land in `A2_scaffold/results/`.

| file | lines | what it does |
|---|---|---|
| `config.py` | 172 | The one place to change a setting: `BACKEND` (scripted or live), `MODEL`, `PROBLEM`, `VERSION` (v1 or v2 tool descriptors), `TOOL_CALL_MODE` (serial or parallel), the step cap (8), the token budget (60,000), `AUTONOMY` (suggest, confirm or act) and prices. |
| `agent.py` | 388 | The ReAct loop. `run_case` hands the model the referral, executes its tool calls, checks every guardrail each turn and returns the decision record with turns, tokens and cost. |
| `tools.py` | 1051 | The tools over the reference data (`get_referral`, `lookup_patient`, `check_referral_criteria`, `get_clinic_slots`, `book_slot`) and their model-facing descriptors. `_get_clinic_slots_v1` and `_v2` are the two interfaces compared in D2(b); v2 requires the urgency band. |
| `prompt.py` | 275 | `build_system_prompt` turns the descriptors and routing rules into the text the model is sent; `audit` measures its size. |
| `guardrails.py` | 109 | D3. Step cap, budget ceiling, duplicate-action detection and the autonomy gate in front of `book_slot`. No model calls. |
| `backends.py` | 536 | The scripted backend (a fixed script per case, no key) and the live OpenRouter backend. The only file that knows a vendor exists. |
| `harness.py` | 294 | Loads cases, runs sets with repeated trials for negative cases, `code_check` against the answer key, the judgement queue and the report. |
| `run_eval.py` | 122 | The entry point: one case, `--battery` (the frozen 56 trials), `--all` or `--prompt`. |
| `test_guardrails.py` | 1046 | D3. Fourteen named cases, GR-01 to GR-14, one or more per guardrail, including three hostile clinical summaries. |
| `agent_broken.py`, `run_failure1.py` | 407, 179 | D7 failure 1. `agent.py` with the step cap removed, and the script that measures the battery's worst case, traps the broken agent, shows what finally stops it, then restores the cap at worst case + 1. |
| `tools_broken.py`, `run_failure2.py` | 1075, 162 | D7 failure 2. `tools.py` with the urgency band made optional, and the script that shows it booking a slot 35 days too late with no error. |
| `demo_loop_failure.py` | 139 | The course's worked loop-failure example on the scripted backend. |
| `A2_reference_data/make_fixtures_B.py` | | Regenerates `data_B/`. |
| `A2_reference_data/check_my_data.py` | | Checks the tables, ids and answer key still agree. Run after every data change. |

## Suggested reading order

1. `config.py`: every limit and switch, in one file.
2. `agent.py`: `run_case`, to see one turn from model call to guardrail check.
3. `guardrails.py`, then `test_guardrails.py`: what stops a run, and the case that proves each one.
4. `tools.py`: the two `get_clinic_slots` versions side by side.
5. `A2_scaffold/D7_README.md`, then `run_failure1.py` and `run_failure2.py`.

## The shape of one referral

```
referral id
  -> model: get_referral + lookup_patient (same turn, in parallel mode)
  -> model: check_referral_criteria -> urgency band and window
  -> model: get_clinic_slots(specialty, band, window)
  -> autonomy gate: a person approves book_slot (confirm mode)
  -> decision record: book / request_information / escalate
  -> code_check against expected_outcomes
every turn: step cap, budget ceiling and duplicate-action checks
```
