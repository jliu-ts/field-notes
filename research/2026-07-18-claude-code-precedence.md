# Claude Code: precedence, load cost, and hook payloads

**Verified 18 Jul 2026 (PT)** against `code.claude.com/docs`.

**Method:** started from `code.claude.com/docs/llms.txt` (the full doc index) rather than guessing page URLs, then pulled raw `.md` via `curl` instead of a summarizing fetch. All pages returned HTTP 200 and were read complete (8,493 lines total). Every quote below is verbatim.

Why that matters: an earlier version of this material was assembled by guessing doc URLs, and several fetches came back truncated. **A truncated read that looks complete is how a dozen errors got in.** The method is the finding.

---

## Results

12 confirmed, 1 contradicted, 1 flagged.

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1 | Skills: personal overrides project | ✅ CONFIRMED | "enterprise overrides personal, and personal overrides project" |
| 2 | Subagents: project overrides personal | ✅ CONFIRMED | `.claude/agents/` is Priority 3, `~/.claude/agents/` is Priority 4 |
| 3 | Rules without `paths:` load at launch | ✅ CONFIRMED | "loaded at launch with the same priority as `.claude/CLAUDE.md`" |
| 4 | Skill descriptions always resident, body lazy | ✅ CONFIRMED | "skill descriptions are loaded into context... full skill content only loads when invoked" |
| 5a | `MEMORY.md` caps at 200 lines or 25KB | ✅ CONFIRMED | "whichever comes first... Content beyond that threshold is not loaded at session start" |
| 5b | ...and fails **silently** | ❌ **CONTRADICTED** | Since v2.1.210: "the write still succeeds, but Claude Code returns an error telling Claude to rewrite the index" |
| 6 | `~/.claude.json` sits in `~/`, not `~/.claude/` | ✅ CONFIRMED | Listed as a direct child of `~/`, alongside `.claude/` |
| 7 | `history.jsonl` is a file of every prompt | ✅ CONFIRMED | "Every prompt you've typed, with timestamp and project path" |
| 8 | `Stop` fires when Claude finishes responding | ✅ CONFIRMED | "Does not run if the stoppage occurred due to a user interrupt" |
| 9 | `Stop` payload carries `last_assistant_message` | ✅ CONFIRMED | "so hooks can access it without parsing the transcript file" |
| 10 | `Stop` payload carries `stop_hook_active` | ✅ CONFIRMED | Plus: "Claude Code overrides the hook and ends the turn after 8 consecutive blocks" |
| 11 | Hook `type` values | ✅ CONFIRMED | Exactly `command`, `http`, `mcp_tool`, `prompt`, `agent` |
| 12 | Settings precedence | ✅ CONFIRMED | Managed > CLI args > `settings.local.json` > `settings.json` > `~/.claude/settings.json` |
| 13 | `CLAUDE.md` files concatenate | ✅ CONFIRMED | "concatenated into context rather than overriding each other" |
| 14 | `~/.claude/` directory contents | ⚠️ **FLAGGED** | See below |

---

## The two surprises

### Skills and subagents resolve in opposite directions

Not a typo, and the single most useful fact here.

| Surface | Wins |
|---|---|
| Skills | **personal > project** |
| Subagents | **project > personal** |

### `hooks/` is a convention, not a scanned surface

Unlike `skills/` and `agents/`, **no `~/.claude/hooks/` directory is auto-discovered.** The docs mention `.claude/hooks/` only inside examples, as an arbitrary path for scripts a `command` string points at.

Hooks are wired by the `hooks` key in `settings.json` and nothing else. The scripts can live anywhere on disk. Putting them in `~/.claude/hooks/` is tidy, not magic.

`plugins/` is likewise documented only in a single prose warning, never in the directory tree or file tables. It exists; its structure is not described there.

---

## Gaps

| Item | Status |
|---|---|
| "`Stop` fires every turn" | The docs say "when the main Claude Code agent has finished responding" and exclude user interrupts, but never use the phrase "every turn". Per-turn semantics are a reasonable reading, **not a verbatim statement.** Session end is a separate `SessionEnd` event. |
| `code.claude.com/docs/en/llms.txt` | **404.** The working index is `code.claude.com/docs/llms.txt`, no `/en/`. |

---

## Load-cost notes

Consequences worth acting on, not separate claims:

- A rule without `paths:` costs exactly what a `CLAUDE.md` line costs, on every session, forever. Only `paths:` defers the load.
- Ten unused skills is ten resident descriptions. Budget a skill on tokens per actual use, not on whether it might be handy.
- `MEMORY.md` past the cap is dropped on the next load. As of v2.1.210 you now get told; before that you did not.
