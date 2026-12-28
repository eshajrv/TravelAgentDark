# Flighthawk AI

[![tests](https://github.com/eshajrv/TravelAgentDark/actions/workflows/tests.yml/badge.svg)](https://github.com/eshajrv/TravelAgentDark/actions/workflows/tests.yml)
![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue)

**An overnight AI travel desk for small teams.** Flighthawk reads trip requests from Slack and email, applies company travel policy, watches fares through the night, and decides when to buy, wait or escalate to a human. After each night it grades its own decisions against the night's real low fare and stores the lessons in a knowledge-graph memory, so Night 2 makes better decisions than Night 1.

Built in one night by a team of three at **Agents After Dark** (UC Berkeley Build Night, November 2026).

![Flighthawk dashboard](docs/images/dashboard.png)

## How it works

```mermaid
flowchart LR
    A[Slack + email<br/>workspace.json] --> M
    P[Travel policy<br/>policy.md] --> M
    M[Memory layer<br/>memory.py + Cognee] -- trips, policy, lessons --> R
    F[Fare simulator<br/>sim/fares.py] -- offers every 15 min --> R
    R[Night runner<br/>run_night.py + agent.py] -- BUY --> S[Payments<br/>Stripe Link / mock]
    R -- traces --> M
    R -- night_N.json --> D[Dashboard<br/>Streamlit]
    M -- end of night: hindsight + lessons --> M
```

1. **Extract trips.** The memory layer loads Slack messages, emails and the policy into Cognee and has an LLM extract structured `Trip` records (traveler, route, allowed and blocked dates, fare cap, trip tier). Later messages override earlier ones, for example a teammate who becomes unavailable on a given date.
2. **Run the night.** From 10:00 PM to 5:45 AM (32 ticks), the runner pulls fare offers, recalls the policy and past lessons for each trip, and decides `BUY`, `WAIT` or `ESCALATE`. Hard guardrails run in code, not in the prompt: dates, itinerary, fare cap, quote expiry, free cancellation and a $500 payment cap.
3. **Pay safely.** A purchase creates a Stripe Link spend request that a human approves. Approval, payment credential, payment and booking are tracked as separate states.
4. **Learn.** At the end of the night, each decision is graded against the eligible nightly low (regret). The resulting lessons are written back to memory and recalled the next night.
5. **Review in the morning.** The dashboard replays every decision tick by tick and produces a morning brief with bookings, escalations and team budget.

## Engineering highlights

- **Crash-safe runner.** SQLite state with a single-runner lock, durable decision intents, per-trip checkpoints and a trace outbox. If the process crashes right after a booking, it resumes without buying twice. Exports are written atomically.
- **Idempotent payments.** Durable idempotency keys, explicit reconciliation of pending, denied and expired requests, and no automatic resubmission when a create call's outcome is unknown. Card credentials are never logged or exported.
- **Memory that learns.** A synchronous wrapper around the async Cognee API, with run-scoped sessions, hindsight grading and deduplicated trace writes.
- **Contract-first teamwork.** Shared dataclasses in `models.py` let three people build independently against stubs and integrate at the end (see [team split](docs/team-split.md)).
- **Tested.** 35 unit and integration tests cover crash recovery, retries, payment lifecycle states, policy exclusions and the dashboard's data parsing. They run in CI on every push.

## My contribution

I'm Esha Verma. I owned the **memory layer** (`memory.py`): Cognee setup, LLM-based trip extraction from the workspace, context recall for each decision, trace logging, and end-of-night hindsight grading that produces the lessons used on the next night. I also set up the repository and coordinated the integration.

| Teammate | Area |
| --- | --- |
| Esha Verma | Memory and learning (`memory.py`, Cognee) |
| Rohan Jain | Night runner, decision agent, fare simulator, Stripe Link payments |
| Aman | Streamlit dashboard and demo data |

## Quick start

No API keys are needed for the dashboard or the offline engine run.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-ui.txt

# Dashboard with demo data
.venv/bin/streamlit run app.py

# Offline two-night run with a deterministic memory fixture and mock payments
.venv/bin/python run_night.py --demo --nights 1 2 --run-id demo --output-dir output/demo

# Tests
.venv/bin/python -m unittest discover -s tests -v
```

To view your own run in the dashboard, set `FLIGHTHAWK_OUTPUT_DIR=output/demo` and select **Runner output**.

In the offline run, Night 1 buys Esha's SFO→JFK flight at $412 while the night's eligible low is $287. Night 2 recalls that lesson, waits, and rebooks at $291 with a full simulated refund, saving $121. Rohan's cheaper fare on a blocked date is rejected, and Priya's over-cap trip is escalated to a human.

### Live mode (optional)

Live mode uses Cognee and an LLM, and optionally the Stripe Link CLI in test mode. Install `requirements.txt`, copy `.env.example` to `.env`, and set `LLM_API_KEY` and `LLM_MODEL`. See [docs/engine.md](docs/engine.md) for commands.

## Project status

This is a hackathon prototype. Fares, bookings and refunds are simulated, and no real flight is ever purchased. The live Cognee, LLM and Stripe Link paths have been tested against fakes but not end to end with live services. See [docs/engine-validation.md](docs/engine-validation.md).

## Repository layout

```
app.py, ui_data.py, ui_theme.py   Streamlit dashboard
run_night.py, agent.py            Night runner and decision logic
memory.py, demo_memory.py         Cognee memory layer and offline fixture
payments.py, execution_models.py  Mock and Stripe Link payment backends
state.py                          SQLite state, locking and recovery
sim/fares.py                      Deterministic fare simulator
models.py                         Shared data contract
data/                             Sample workspace (Slack, email) and policy
tests/                            Unit and integration tests
docs/                             Build plan, engine notes, integration contract
```

## Tech stack

Python 3.12 · Cognee (knowledge-graph memory) · OpenAI-compatible LLMs via LiteLLM · Stripe Link Agent Wallet · SQLite · Streamlit · Altair · pandas · GitHub Actions
