# Agent operations brief

This repository is the canonical source of a collection of portable agent
skills, at `.agents/skills/<name>/`. This file is the entry point for agents
working here: it sets the authority order and the hard rules, and routes each
kind of task to the text that governs it.

## Authority order

Host controls stand outside this order: the `validate-skills` CI workflow
(`.github/workflows/validate-skills.yml`), the code host's branch protection
and required checks, hooks and permissions. No written or chat instruction
overrides a failing host control. When you believe a control is wrong, you
must stop the affected action and change the control through its own change
path.

Inside that boundary, when applicable clauses conflict, the higher one wins:

1. The owner's explicit instruction in the current conversation, within the
   task and scope it sets.
2. Decision records with status `current` in [`docs/decisions.md`](docs/decisions.md),
   and the exemptions in **Project rules** that cite them, each within the
   scope it lists.
3. **Hard rules** and **Project rules** in this file.
4. The rules of the loaded skills: `skill-optimize` for how skills are
   written, validated and distributed, and each skill's own `SKILL.md` for the
   work it governs.
5. Runbooks: `skill-optimize`'s `references/repository-workflow.md`, the
   steps in [`README.md`](README.md) and the scripts' usage text.

Obey together every clause that can apply together. Relaxing a current limit
requires an owner instruction, decision record or exemption that explicitly
covers that limit. On a conflict at one level, an unclear scope, or a needed
relaxation without explicit approval, you must pause the affected action, list
the conflicting texts and their locations, and ask the owner to decide.

## Hard rules

These summarize **Canonical files and distribution** and **Commits, review
and merge** in `skill-optimize`'s
[`references/repository-workflow.md`](.agents/skills/skill-optimize/references/repository-workflow.md),
their canonical source. They hold on every task in this repository:

- You must not bypass hooks with `--no-verify` or `--no-gpg-sign`. When a hook
  fails, fix the cause and make a new commit instead of amending past it.
- You must not include AI model identifiers in commits, pull request titles or
  bodies, or code comments.
- You must keep one concern per pull request and squash-merge it only after
  every required check passes on its current head.
- You must make skill changes here, never in a consumer copy in the `agent` or
  `pulse` repository.

## Routes

- **Before you create, edit or review any file under `.agents/skills/`**, you
  must read `.agents/skills/skill-optimize/SKILL.md` in full, however small the
  change, and read its reference files as its `## Reference files` section
  directs; after each compaction, read it in full again before you resume
  (decides how a skill is named, structured, worded, tested and distributed).
- **When the task changes `scripts/`, `.github/workflows/`, `.claude/` or
  `.gitignore`, syncs skills into the `agent` or `pulse` repository, or
  commits, pushes, opens or merges a pull request**, first read
  [`references/repository-workflow.md`](.agents/skills/skill-optimize/references/repository-workflow.md)
  in full (decides distribution, the compiled `Baseline` output style,
  validation, and commit, review and merge steps).
- **Before a judgement about this repository's scope, an exception to a
  skill-writing rule, a retired skill or how copies are distributed**, read
  [`docs/decisions.md`](docs/decisions.md) (decides the owner's standing
  rulings).
- **Before you change the compaction keys in `.claude/settings.json`, or when
  auto-compaction fires at an unexpected size**, read
  [`docs/knowledge/claude-code-auto-compact.md`](docs/knowledge/claude-code-auto-compact.md)
  (decides what the keys do and how to recheck them).
- **When the task edits `chinese-diction` or chooses Chinese terms for
  software concepts**, you may consult
  [`docs/knowledge/chinese-swe-vocabulary.md`](docs/knowledge/chinese-swe-vocabulary.md)
  as evidence, not as a rule (decides nothing on its own; shows what sources
  support each term).
- **When the task installs or links skills on a machine**, follow
  [`README.md` § Local use](README.md#local-use).

The knowledge index is [`docs/knowledge/README.md`](docs/knowledge/README.md).
Closed history is in `docs/archive/`, opened only by link.

## Project rules

- **P-1. `agent-loop` design.** In `agent-loop`, keep the design minimal, with
  no over-engineering or over-design, and maximize capability within its
  scope: long-running execution, scheduling and concurrency of the items in a
  queue the agent owns. For each change, name the capability it gains, the
  existing or foreseeable cases it serves, and its cost in rules, fields,
  statuses, files and code paths. Prefer removing, reusing or generalizing
  existing parts when that provides the required capability; otherwise justify
  the simplest addition that does. Compare the designs that provide the
  required capability and reliability, whether as a rule the agent follows or
  as script code, and choose the least complex, judged by those costs and the
  maintenance each design adds.
- **E-1. `ensemble` exemption.** Relaxes `skill-optimize` pass 3's rule that a
  skill does not name another skill. Scope: `ensemble` only, which may name its
  listed member skills and load them on explicit request. No expiry. Approved
  in [D-0001](docs/decisions.md#d-0001-ensemble-may-name-its-member-skills).
