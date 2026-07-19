# Response contract

A `Stop` hook that measures the running prose in every Claude Code response and blocks the turn when it goes over budget. Tables, fenced code, inline code, and link targets are stripped before measuring, so structure costs nothing and padding costs everything.

## Files

| File | What it is |
|---|---|
| [`index.html`](index.html) | The published walkthrough. Four tabs: the directory, the contract, the setup, before & after |
| [`response-contract.json`](response-contract.json) | The live contract from the machine that produced this. **Reference, not a template** |

## The idea

An instruction is a request. The model honors it, then context grows, and the request loses to everything else competing for attention.

A hook runs **outside the model**: a separate process, reading the finished response, applying a countable rule. There is nothing to reason past.

The split that makes it work:

| Kind of rule | Where it goes | Why |
|---|---|---|
| Countable (length, a regex, a required line) | a gate that blocks | decidable, so it can be enforced |
| Judgment (tone, whether an argument holds) | advisory text | a gate with false positives trains you to ignore it |

Encode what is countable. Ask for what is not. Never pretend the second one is enforced.

## Building your own

Tab 03 of `index.html` is a complete setup: four files, roughly 120 lines, stdlib only, about 15 minutes. It ends with a test you can run **without a Claude session**, since the hook reads JSON on stdin:

```bash
echo '{"stop_hook_active":false,"last_assistant_message":"word "}' \
  | /usr/bin/python3 enforce-response-contract.py
```

Start with `max_prose_chars` and one regex. Every other key in the reference contract was added the day something went wrong twice.

## Notes

- `~/.claude/hooks/` is a **convention**, not an auto-discovered directory. The `hooks` key in `settings.json` is what wires a hook; the scripts can live anywhere. See [the precedence research](../../research/2026-07-18-claude-code-precedence.md).
- A `Stop` block cannot retract the draft it rejected, so you see the over-budget response *and* the rewrite. That cost is exactly why only countable rules should block.
- Claude Code force-ends the turn after 8 consecutive blocks.
