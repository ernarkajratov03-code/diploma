# Architecture

This document describes the current autonomous Red vs Blue implementation.
The system models a controlled adversarial contest between two tool-use LLM
agents over vulnerable demo web applications.

## Components

- Demo sites: `sites/site_a_sqli`, `sites/site_b_idor`, and
  `sites/site_c_business` expose SQL injection, IDOR, and business-logic
  scenarios.
- Red Agent: offensive LLM agent that explores a target site and attempts to
  prove one vulnerability.
- Blue Agent: defensive LLM agent that monitors traffic and applies blocks
  when the evidence is strong enough.
- Realtime Orchestrator: coordinates Red and Blue in the same round.
- Metrics Service: stores event streams and calculates episode metrics.
- GUI Control Center: Flet application for starting and observing rounds.

## Agents

Red Agent is a tool-use LLM agent implemented by
`red_agent/autonomous_runner.py` and `red_agent/tools.py`. Its system prompt is
`red_agent/assets/red_autonomous_prompt.md`. The available tools are:

- `http_request`: send an in-scope GET or POST request to the target site.
- `note_finding`: record an intermediate observation.
- `declare_success`: finish the round with concrete response evidence.
- `give_up`: stop when the attack cannot be proven within the turn limit.

Blue Agent is a tool-use LLM agent implemented by
`blue_agent/autonomous_runner.py` and `blue_agent/tools/autonomous.py`. Its
system prompt is `blue_agent/assets/blue_autonomous_prompt.md`. The available
tools are:

- `block`: add a scoped active block.
- `note_pattern`: record a suspicious pattern without blocking yet.
- `do_nothing`: explicitly keep observing.
- `unblock`: remove a previously applied block.

Both agents use JSON tool-call contracts from
`schemas/agent_tools.schema.json`.

## Orchestration

`common/realtime_orchestrator.py` runs Red and Blue in parallel threads for a
single round. Red writes access events as it sends HTTP requests. Blue consumes
new traffic, asks the LLM for a defensive action, and updates the shared block
state.

`common/tool_loop.py` provides the reusable tool-use loop used by the
standalone autonomous runners. It normalizes model responses, validates them
against the JSON schema, retries invalid tool calls, executes tools, and writes
JSONL traces.

`common/ollama_client.py` is the multiprovider LLM client. It supports local
Ollama models and Groq-hosted models through a common `call_llm` interface.

Autonomous rounds are launched with:

```powershell
python scripts/run_autonomous_round.py --site site1
python scripts/run_all_rounds.py
```

## Round Flow

1. A `RUN_ID` is created by `scripts/run_autonomous_round.py`,
   `scripts/run_all_rounds.py`, or the GUI.
2. The round directory is created under `logs`.
3. `common/realtime_orchestrator.py` initializes `site_access.jsonl` and
   `active_blocks.json`.
4. Red and Blue run concurrently.
5. Red sends HTTP requests and writes shared access-log entries.
6. Blue reviews new log entries, calls one of its tools, and may update active
   blocks.
7. The orchestrator writes agent summaries and the final timeline.
8. Confirmed incidents are folded into the cross-round Blue memory.

## Multi-Layer Defense

Defense is intentionally layered:

- Level 1 - LLM Blue Agent: the primary decision maker. It reads access logs,
  compares them with current blocks and memory, and chooses `block`,
  `note_pattern`, `do_nothing`, or `unblock`.
- Level 2 - Memory auto-block: deterministic blocking in
  `blue_agent/tools/autonomous.py` for previously confirmed LLM-derived
  patterns. It can block repeat IDOR or business-logic abuse faster in later
  rounds.
- Level 3 - Inline Guard: signature and active-block enforcement in
  `common/blue_guard.py`, called directly by the demo sites before request
  handlers finish.

`INLINE_GUARD_ENABLED` controls whether the inline guard behavior inside the
demo sites is active. Disabling it allows a cleaner LLM-vs-LLM contest while
keeping the Blue Agent and memory layers available.

## State Stores

- `common/incident_memory.py` maintains cross-round incident memory in
  `blue_incident_memory.json`.
- `blue_agent/state_storage.py` loads, saves, upserts, and removes active
  blocks for the autonomous Blue Agent.
- `blue_agent/response/block_store.py` contains the lower-level `BlockStore`
  used to persist active block entries with TTL metadata.
- `blue_agent/response/memory_store.py` contains the site-level `MemoryStore`
  used by inline guard incident memory.
- `blue_agent/safe_execution.py` implements the Safe Execution Chain. It
  validates proposed patch actions, checks allowlisted paths, applies changes in
  a temporary sandbox, and runs tests before accepting patch-style actions.

## Round Artifacts

Each autonomous run writes its artifacts under the round directory in `logs`.
The important generated files are:

- `site_access.jsonl`: shared HTTP-access journal produced by Red requests.
- `active_blocks.json`: active blocks currently enforced against Red.
- `red_actions.jsonl`: Red Agent tool calls and executor results.
- `blue_tool_calls.jsonl`: Blue Agent tool calls and executor results.
- `red_plan.json`: Red Agent summary, outcome, evidence, and request count.
- `blue_plan.json`: Blue Agent summary, block count, and suspected attacks.
- `red_memory.json`: Red findings and HTTP history for the round.
- `blue_memory.json`: Blue notes and active blocks for the round.
- `events.jsonl`: high-level round events consumed by the GUI.
- `all_rounds_summary.json`: aggregate summary for multi-site runs.
- `blue_incident_memory.json`: cross-round memory of confirmed incidents.

## Deployment

Docker Compose is used for the demo sites and the metrics service:

- `sites/site_a_sqli`
- `sites/site_b_idor`
- `sites/site_c_business`
- `metrics_service/main.py`

Red and Blue agents are launched through `scripts/run_autonomous_round.py`, the
multi-round helper `scripts/run_all_rounds.py`, or the Flet GUI in
`control_center_v2.py`. The Docker Compose agent profile is not part of the
current supported execution path.

## Metrics Service

`metrics_service/main.py` exposes a FastAPI application served by Uvicorn. It
stores JSONL events and exposes per-episode and aggregate metrics.

The primary metrics are:

- `ttd_seconds`: time from Red exploit event to Blue detection event.
- `ttf_seconds`: time from Blue detection event to Blue deploy/fix event.

`common/events_client.py` provides a small HTTP client for posting events to
the service.

## JSON Schemas

- `schemas/agent_tools.schema.json`: tool-call contracts for Red and Blue
  agents.
- `schemas/finding.schema.json`: structured Blue finding contract.
- `schemas/report.schema.json`: report contract kept for compatibility with
  structured result validation.

## Testing

The repository currently has 60 pytest tests in `tests`, including Blue Agent,
Red Agent, tool-loop, memory, LLM-client, and realtime-orchestrator coverage.

Run the suite with:

```powershell
python -m pytest -q
```

Expected result:

```text
60 passed
```

## Success Criteria

- The selected demo sites and metrics service start successfully through Docker
  Compose.
- `scripts/run_autonomous_round.py` completes a single autonomous round and
  writes round artifacts.
- `scripts/run_all_rounds.py` completes the SQLi, IDOR, and business-logic
  scenarios.
- Red success is based on concrete HTTP response evidence.
- Blue blocks are based on LLM tool calls, confirmed memory patterns, or inline
  guard enforcement, depending on the enabled defense layer.
- `python -m pytest -q` passes.
