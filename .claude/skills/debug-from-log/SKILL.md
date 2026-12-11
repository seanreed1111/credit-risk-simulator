---
name: debug-from-log
description: Use when debugging a credsim failure that starts from a structlog line (an ERROR or CRITICAL entry in logs/credsim.jsonl, or one pasted by the developer with error.code, trace_id and replay_cmd), or when a run, replay or eval case behaves differently than expected. Replays the run from the RunArchive with no API calls, diffs it against the recording, finds the failing graph node and turns it into a failing test before fixing.
---

# Debug from a log line

Every ERROR line is designed to say what failed, where, on which input, whether it's safe to retry, and
how to reproduce it (intent.md §10.4). Use it. Don't start by reading code at random.

## 1. Get the line and pull out the keys

If the developer didn't paste one, find it:

```bash
jq -c 'select(.level=="error" or .level=="critical")' logs/credsim.jsonl | tail -n 5
jq -c 'select(.run_id=="<run_id>" and .item_id=="<item_id>")' logs/credsim.jsonl   # everything for that item
```

Note these keys: `run_id`, `run_mode`, `item_id`, `node`, `attempt`, `obligor_id`, `tool`,
`error.code`, `error.category`, `error.retryable`, `error.remediation`, `error.validation_errors`,
`model`, `prompt_version`, `trace_id`, `replay_cmd`. Read `remediation` first; it often names the fix.

## 2. Triage by category (§10.3)

| Category | Usually means | Go to |
|---|---|---|
| `config`, `data` | Bad config key or seed row; the line names file, row, field | Fix the file; no replay needed |
| `source` | Feed or replay file problem | Check the file or URL; the item was skipped |
| `llm_provider` | Rate limit, timeout, auth | Not a code bug. Check the key or back off; stop here |
| `llm_output` | Model output failed schema or grounding in `validate` | Step 3; the cause is usually in `assess` or `extract` |
| `tool` | Unknown entity from a tool | Usually a resolver or entity-graph bug; step 3, then look at `resolve`/`expand` |
| `replay` (`REPLAY_MISS`, `REPLAY_INPUT_CHANGED`) | The graph took a different path, or a call's input changed since recording | Step 4 |
| `persistence` | DB path or lock | Check `runs.db` / store path; retryable |
| `eval` | A case or evaluator failed | Step 3 with the eval run id; the line names the case and evaluator |
| `internal` | Bug | Step 3 |

## 3. Reproduce with no API calls

Check the run's manifest against your working tree first:

```bash
uv run credsim runs show <run_id>        # git_sha, config_hash, seed, model ids, prompt versions
git rev-parse HEAD
```

If `git_sha` differs from HEAD, reproduce on the recorded commit in a worktree
(`git worktree add ../credsim-<sha> <git_sha>`), so code drift doesn't hide the original failure.

Then replay strictly:

```bash
env -u ANTHROPIC_API_KEY uv run credsim replay <run_id> --item <item_id> --strict
```

The `replay_cmd` in the log line is the starting point, but add `--strict` and drop `--live` for this
step: a `--from-node ... --live` fork calls the paid model.

What the result tells you:

- **Same error again:** deterministic. The bug is in our code or in how it handles that recorded model
  output. Go to step 5.
- **No error:** something nondeterministic leaked in (wall-clock time instead of the injected `Clock`,
  unseeded randomness, dict or set ordering, an un-recorded external call). Look for it in the node named
  in the log and upstream of it.
- **`REPLAY_MISS` or `REPLAY_INPUT_CHANGED`:** go to step 4.

## 4. Replay errors: find the drift

Recordings are looked up by position, `CallKey` (run, item, node, obligor, call index); the input
fingerprints are compared after that.

- **`REPLAY_MISS`:** no recording at that position, so the graph took a different path: a new or dropped
  call, or different candidates from `resolve`/`expand`. Diff the node outputs before that position
  (step 5) to find where the path split.
- **`REPLAY_INPUT_CHANGED`:** the recording exists but its input differs. The error names the parts that
  changed with old and new hashes (prompt version, system prompt, messages, tool schemas, model and params).

```bash
uv run credsim replay <run_id> --item <item_id> --strict 2>&1 | tail -n 20
uv run credsim replay <run_id> --item <item_id> --show-diff       # text diff of the changed input
git diff <manifest git_sha> -- src/credsim/agents/prompts.py src/credsim/agents/tools.py src/credsim/agents/nodes/ src/credsim/domain/taxonomy.py
```

Compare the recorded request for that call with what the code now builds. Common causes: an edited
prompt without a `prompt_version` bump, a changed tool result shape, a new field in the extraction
schema, changed seed data feeding a tool. If the change was intended, the fix is to bump the version and
re-record (live calls, so ask the developer first). If not, you've found the regression.

## 5. Find the failing node

1. **Diff the replay against the original run:**
   ```bash
   uv run credsim diff <run_id> <replay_run_id>
   ```
   The first node (in graph order: extract, resolve, expand, apply_rules, assess, aggregate, validate,
   persist) whose output differs, or the first that errors, is where to look. A node can be named in the
   log (`validate`) while the cause is upstream (`assess` wrote the wrong number).
2. **Walk the checkpoints.** The checkpoint thread is `run_id:item_id` (§11.2). In a scratch script
   (outside `src/credsim/`), load the analyst graph with the run's checkpointer and print
   `get_state_history({"configurable": {"thread_id": "<run_id>:<item_id>"}})` step by step: `events`,
   `candidates`, `impacts`, `validation_errors`, `attempts`.
3. **Read the recorded calls** for that node: `RunArchive.calls(run_id, item_id)`, filtered on `node`
   and `obligor_id`. Check the tool results the model actually saw against what it wrote. For
   `ANALYST_UNGROUNDED_NUMBER`, the number in the output should appear in a tool result; if it doesn't,
   it's a prompt or grounding problem; if it does and `validate` still rejects it, it's a validation bug.
4. **Look at the trace** if the run was sent to Logfire and the `logfire` MCP server is connected: call
   `query_schema_reference`, then `query_run` for all spans with that `trace_id`, ordered by start time.
   Look for retries, a missing `assess` span for a candidate, or a tool call that errored. For runs not
   sent to Logfire, the JSON log filtered on `trace_id` gives the same order of events.

Typical locations by symptom:

| Symptom | Likely node |
|---|---|
| Obligor that should be hit is missing from `candidates` | `expand` (entity graph), not the model |
| Wrong entity id or `TOOL_UNKNOWN_ENTITY` | `resolve` (aliases, tickers) |
| Wrong direction on a rule-decided impact | `apply_rules` (the rule) or `extract` (wrong attribute) |
| Wrong number or ungrounded claim in a rationale | `assess` |
| Wrong overall label with right impacts | `aggregate` (arithmetic or neutral band) |

## 6. Fix, test first

1. Write a failing test that pins the bug, using fakes from `tests/fakes.py` and the recorded model output
   as a LangChain fake chat model response. Deterministic nodes (`expand`, `apply_rules`, `aggregate`,
   `validate`) get a plain unit test; no graph needed.
2. Fix the code. If the fix is a prompt change, bump its `prompt_version`.
3. Re-run the strict replay. A code fix should now pass; a prompt fix will raise `REPLAY_INPUT_CHANGED`
   for that node, which is expected.
4. Only if the developer agrees to live calls, check a prompt fix with a fork:
   `uv run credsim replay <run_id> --item <item_id> --from-node <node> --live`, then `credsim diff` the
   fork against the original.
5. Run the full checks (`ruff`, `pyright`, `pytest`) and the eval from the shipped demo recording:
   `env -u ANTHROPIC_API_KEY uv run credsim eval --dataset analyst_golden_v1 --from-run demo-v0-seed42`.

## Report

Say: the error code, the failing node and the root cause (which may be upstream of the node in the log),
the test you added, the fix, and whether recordings need re-recording.
