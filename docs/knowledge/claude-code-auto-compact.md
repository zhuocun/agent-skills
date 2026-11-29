---
name: claude-code-auto-compact
description: How the autoCompactWindow and CLAUDE_AUTOCOMPACT_PCT_OVERRIDE keys in .claude/settings.json decide when Claude Code auto-compacts; read before changing them or when compaction fires at an unexpected size.
observed: 2026-11-08        # earliest date in the available history; verified on Claude Code 2.1.173
scope: Claude Code 2.1.173 and later; the .claude/settings.json of this repository
source: auto-compact events' preTokens in a session .jsonl transcript
verify: compute the expected threshold from the current .claude/settings.json as below, then read an auto-compact event's preTokens in the session .jsonl; a value near the expected threshold means the keys work, and a value near 195K on a 1M-context model means the override regressed
status: valid
---
Symptom: auto-compaction fires well below a 1M-context model's full window.

Cause: Claude Code compacts at `autoCompactWindow` × the percentage in `env.CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, both read from `.claude/settings.json`. The percentage override has no settings key and takes effect only from the `env` block. Claude Code clamps the percentage with `Math.min` to its default, so the override can pull compaction earlier but never later; to compact later, raise `autoCompactWindow`. Builds before 2.1.173 ignored the override on 1M-context Opus and compacted at a hardcoded ~195K.

Action: to change when compaction fires, set both keys together, then recheck with the `verify` method. The `agent` and `pulse` repositories set the same keys in their own `.claude/settings.json`.
