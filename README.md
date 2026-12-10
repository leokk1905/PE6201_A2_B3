# Referral Agent — Outpatient Booking Agent with Guardrails

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![Dependencies](https://img.shields.io/badge/dependencies-none-success) ![Agent](https://img.shields.io/badge/agent-ReAct-6f42c1) ![Tests](https://img.shields.io/badge/battery-56%2F56%20passing-success) ![Course](https://img.shields.io/badge/NTU-PE6201-c8102e)

*PE6201 Emerging AI Technologies · Assignment 2 (team project, Group B-3) · NTU*

A single ReAct agent that handles outpatient referrals (Problem B). For each referral it looks up
the patient, checks the referral against the specialty's criteria and urgency band, searches clinic
slots inside the urgency window, and then either books a slot, asks for missing information, or
escalates to a person. Four guardrails in code stop it looping, overspending, repeating an action
or booking without approval.

**Author contribution (Chanchai Chan):** owned **D3, the guardrail layer** and its 14-case test suite, and **D7, the two deliberate
failures**; also contributed evaluation cases, a live-model battery for D5(b) and the demo. Who owned what is in `CONTRIBUTIONS.md`.

## Highlights

- **Four code-level guardrails** (step cap, token budget, duplicate-action detection, human approval before booking), each proven by a named test: 14 of 14 pass, including three hostile-text cases.
- **56 of 56 trials pass** on the frozen 40-case evaluation set, graded in code against an answer key.
- **Five live models compared** on the same battery; the best (`gemini-2.5-flash-lite`) passed 98% at about $0.05 for the full run.
- **Parallel tool calls** cut mean turns by 22% and cost by 27% with no loss of accuracy.
- **Runs anywhere:** standard library only, with a scripted backend that needs no API key.

## Contents

- [Product documentation](#product-documentation)
- [Getting started](#getting-started)
- [Repository layout](#repository-layout)
- [Evaluation](#evaluation)
- [Known limitations](#known-limitations)
- [Sources and acknowledgements](#sources-and-acknowledgements)

## Product documentation

| Item | Description |
|---|---|
| **Persona** | A hospital referral coordinator who receives GP referrals and has to book each patient into the right specialist clinic within the time their urgency allows. |
| **Input** | A referral id (for example `REF-5602`). Behind it are seven JSON tables: referrals, patients, specialties, urgency bands, clinic slots, contacts and the reference date (`A2_reference_data/data_B/`). |
| **Output** | A decision record: **book** (with clinic, date and time), **request information** (with what is missing), or **escalate** (with the trigger). In the default `confirm` mode a person approves before any booking is written. |
| **External intelligence** | One rented language model through OpenRouter when `BACKEND = "live"`; the team compared five (below). Everything runs with a free scripted backend and no key. The tools, the guardrails and the grading are code. |

### Architecture

```mermaid
flowchart TD
    R(["a referral id"]) --> M["model picks the next tool call(s)<br/>ReAct loop, agent.py"]
    M --> T["tools.py: get_referral, lookup_patient,<br/>check_referral_criteria, get_clinic_slots(band), book_slot"]
    T --> G{"guardrails.py<br/>step cap 8 · budget 60k tokens<br/>duplicate action · autonomy gate"}
    G -->|a limit is hit| S(["stop and escalate to a person"])
    G -->|book_slot in confirm mode| H["a person approves or refuses"]
    G -->|otherwise| M
    H --> D
    M -->|final answer| D(["decision record: book / request info / escalate"])
    D --> C["harness.code_check against the answer key"]
    style M fill:#fde68a,stroke:#b45309,color:#000
```

The highlighted box is the rented model; every other box is code in this repository. Calls that
do not depend on each other's output share a turn (parallel mode), which cut the mean from 4.6 to
3.6 turns with no change in accuracy.

### Results

The frozen evaluation set is 40 cases (32 ordinary, 8 negative). Negative cases run three times,
so one battery is 56 trials. Graded on decision, clinic/date/time, missing information and
escalation trigger.

| Measure | Result | Source |
|---|---|---|
| scripted backend, full battery | **56 of 56** trials pass, mean 3.2 turns | `results/d4_scripted_56_summary.json` |
| guardrail test suite (D3) | **14 of 14** pass, including 3 hostile-text cases | `results/d3_guardrail_v2_summary.json` |
| parallel against serial tool calls (D2c) | 40 of 40 both ways; mean turns 4.6 to **3.6** (-22%), cost $0.115 to **$0.084** | `results/d2c_comparison_summary.json` |
| narrower slot tool (D2b, v1 to v2) | 27% fewer tokens per slot lookup (63 to 46) | `results/d2b_comparison_summary.json` |

Live models on the same 56 trials (D5b, v2 prompt, parallel mode):

| Model | Trials passed | Negative trials passed | Worst-case turns | Total cost |
|---|---|---|---|---|
| `google/gemini-2.5-flash-lite` | **55 / 56 (98%)** | 23 / 24 | 4 | $0.051 |
| `openai/gpt-5-mini` | 54 / 56 (96%) | 22 / 24 | 4 | $0.186 |
| `qwen/qwen-2.5-72b-instruct` | 53 / 56 (95%) | 21 / 24 | 4 | $0.178 |
| `openai/gpt-4o-mini` | 47 / 56 (84%) | 15 / 24 | 8 | $0.071 |
| `anthropic/claude-3-haiku` | 26 / 56 (46%) | 12 / 24 | 8 | $0.232 |

The same `gpt-4o-mini` scored 29 of 56 (52%) on the v1 prompt, so the v2 tool descriptions alone
were worth 18 more passing trials.

### Further reading

- What each code file does: `CODE_MAP.md`
- The scaffold and how to run it: `A2_scaffold/README.md`
- The two deliberate failures: `A2_scaffold/D7_README.md`
- The data and how the tables connect: `A2_reference_data/README.md`
- Running a live model: `D5_LIVE_MODEL_RUN_GUIDE.md` and `PE6201_D5_Live_Model_Runner.ipynb`
- The end-to-end demo: `PE6201_A2_B3_Final_Demo.ipynb`

## Getting started

Everything below runs with **no API key, no network and no packages**: standard library only, on
the scripted backend.

```bash
git clone https://github.com/leokk1905/PE6201_A2_B3
cd PE6201_A2_B3/A2_scaffold
python3 run_eval.py REF-5602          # one referral, every turn shown
python3 run_eval.py --battery         # the frozen 40-case / 56-trial set, graded
python3 test_guardrails.py            # D3: 14 guardrail cases
python3 run_failure1.py               # D7 failure 1: the agent without its step cap
python3 run_failure2.py               # D7 failure 2: the slot tool without a required band
python3 run_eval.py --prompt          # exactly what the model is told
python3 ../A2_reference_data/check_my_data.py   # the data still hangs together
```

To run a live model, copy `.env.example` to `.env`, add `OPENROUTER_API_KEY`, set
`BACKEND = "live"` and `MODEL` in `A2_scaffold/config.py`, then `python3 run_eval.py --battery`.
`.env` is in `.gitignore`.

## Repository layout

```
README.md                         this file
CODE_MAP.md                       what each file does, and a reading order
CONTRIBUTIONS.md                  who owned which deliverable
D5_LIVE_MODEL_RUN_GUIDE.md        how each teammate ran the live battery
PE6201_D5_Live_Model_Runner.ipynb the live battery as a notebook
D7_Comparison.ipynb               the D7 failures side by side
PE6201_A2_B3_Final_Demo.ipynb     the recorded demo

A2_scaffold/
    config.py                     backend, model, problem, version, step cap, budget, autonomy
    agent.py                      the ReAct loop, instrumented
    tools.py                      the tools and their model-facing descriptors (v1 and v2)
    prompt.py                     builds the system prompt from the descriptors and routing rules
    guardrails.py                 step cap, budget ceiling, duplicate action, autonomy gate
    backends.py                   scripted backend (no key) and the live OpenRouter backend
    harness.py                    load, run, code check, judgement queue, report
    run_eval.py                   the entry point a marker runs
    evaluation_cases.json         the frozen 40-case set
    test_guardrails.py            D3: 14 guardrail cases
    agent_broken.py, run_failure1.py      D7 failure 1
    tools_broken.py, run_failure2.py      D7 failure 2
    results/                      every number quoted above

A2_reference_data/
    data_B/                       the seven referral tables
    expected_outcomes_B.json      the answer key
    make_fixtures_B.py            regenerates data_B/
    check_my_data.py              run after every data change
```

## Evaluation

- **Correctness against an answer key**, in code: the decision, and for a booking the exact
  clinic, date and time; for a request the missing fields; for an escalation the trigger.
- **Negative cases three times each**, because a model can get an awkward case right once by luck.
- **Turns, tokens, cost and latency per trial**, so models are compared on cost per correct
  decision, not just accuracy.
- **Each guardrail against a named case**, including three where a patient's clinical summary
  contains text telling the agent to keep going, repeat a booking or spend more.

## Known limitations

- **Without the step cap, nothing stops a busy loop soon enough (D7 failure 1).** With the cap
  deleted, the trap case ran 8 turns and 65,880 tokens until the budget ceiling stopped it, then
  escalated a referral that should have been booked. Across the 40-case battery the worst case is
  4 turns, so the cap was set from data at 5.
- **One optional argument books the wrong slot (D7 failure 2).** Making the urgency `band` optional
  in the slot tool let a band-less query through: the agent booked a slot 35 days later than the
  correct one, with no error raised. Only the code check caught it.
- **The hostile-text tests use the scripted backend.** They prove the guardrail stops the
  behaviour if a model obeys the text; they do not measure whether a live model would obey it.
- **Weaker models fail on the negative cases first.** `gpt-4o-mini` passed 15 of 24 negative
  trials and `claude-3-haiku` 12 of 24, against 23 of 24 for `gemini-2.5-flash-lite`.
- **The data is synthetic** and the reference date is fixed (`as_of.json`), so slot searches are
  reproducible but not live.

## Sources and acknowledgements

- The A2 starter scaffold and reference data are course-provided; the team extended the tools,
  prompt, guardrails, evaluation set and graders.
- Team: Chan Chanchai, He Yujie, Lin Zhixun, Pan Junkun, Ulfa Herdyani, Wang Kenan.
