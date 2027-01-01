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
4. The rules of the loaded skills: `skill-optimize` for skill authoring and
   behavior testing, and each skill's own `SKILL.md` for the work it governs.
5. Runbooks: [Repository workflow](#repository-workflow) in this file, the
   steps in [`README.md`](README.md) and the scripts' usage text.

Obey together every clause that can apply together. Relaxing a current limit
requires an owner instruction, decision record or exemption that explicitly
covers that limit. On a conflict at one level, an unclear scope, or a needed
relaxation without explicit approval, you must pause the affected action, list
the conflicting texts and their locations, and ask the owner to decide.

## Hard rules

These rules hold on every task in this repository:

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
  (decides how a skill is named, structured, worded and tested).
- **Before creating, editing or validating skills, syncing or verifying
  copies, changing `scripts/`, `.github/workflows/`, `.claude/` or `.gitignore`,
  committing, pushing, publishing, or opening, monitoring or merging a pull
  request**, read [Repository workflow](#repository-workflow) in full. Read it
  again after compaction if that work is unfinished. It covers distribution,
  the compiled `Baseline` output style, validation, commits, review and merge.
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

## Repository workflow

These procedures apply only to maintenance and distribution in `agent-skills`,
`agent` and `pulse`. Follow each checkout's applicable `AGENTS.md` and the
user's scope. This workflow does not authorize commits, pull requests or
publication. Take those steps only when the task authorizes them.

### Canonical files and distribution

- Edit `.agents/skills/<name>/SKILL.md` and its supporting files in
  `agent-skills`. Keep `.claude/skills` as a symlink resolving to `.agents/skills`.
  For local links, follow [Local use](README.md#local-use). Linked installs
  pick up changes when the canonical checkout is updated.
- `agent/.agents/skills/` and `pulse/.agents/skills/` are copies. Merging
  `agent-skills` does not update them. When synchronization is in scope,
  copy from canonical `main` and record `zhuocun/agent-skills@<full sha>` in
  each sync commit message. Weekly `skills-drift` checks compare shared skills
  against `main` ([D-0009](docs/decisions.md#d-0009-repository-workflow-in-agentsmd)).
- `.claude/settings.json` selects the `Baseline` output style. Never edit the
  body of `.claude/output-styles/baseline.md` by hand. After any change under
  `.agents/skills/communicate/`, run `python3 scripts/sync_output_styles.py`
  from `agent-skills`. It preserves the style's frontmatter and `# Baseline`
  heading, removes the skill-only `Reload after truncation` rule, and compiles
  `communicate/SKILL.md` with the rules and check from
  `communicate/references/asd-ste100.md` inline.
- When syncing to `agent` or `pulse`, copy the whole `communicate/` directory,
  then copy the compiled `baseline.md` or run
  `python3 scripts/sync_output_styles.py --root <checkout>` from `agent-skills`.
  Verify each copy with `python3 scripts/sync_output_styles.py --root <checkout> --check`.
  The `--check` option reports drift without writing and exits nonzero for a
  stale file. `skills-drift` does not check the output style.

### Validation

- Before pushing, run `python3 scripts/validate_skills.py` from `agent-skills`
  with PyYAML installed. [The validator](scripts/validate_skills.py) defines
  what CI enforces. Its checks are summarized below.
- Run `python3 -m unittest discover -s scripts -p "test_*.py"` at the root
  and `python3 -m unittest discover` in each `.agents/skills/*/scripts/`
  directory containing `test_*.py` files.
- On pull requests and pushes to `main`, [validate-skills](.github/workflows/validate-skills.yml)
  runs the skill tests and repository tests with the standard library only,
  installs PyYAML, reruns the repository tests and runs the validator. A test
  run with zero tests fails CI. A branch push without an open pull request
  does not trigger this workflow. Check each repository's instructions and
  workflows for additional requirements.
- Separately, measure each edited `SKILL.md` body below the frontmatter with
  `tiktoken`'s `o200k_base` encoding. Review routing, instruction quality and
  behavior preservation. The validator does not cover these checks.
- For distributed copies, compare file inventories, contents and modes with
  the intended canonical revision and verify the compiled `baseline.md`.

The validator checks the following:

- Each skill directory contains a `SKILL.md` of at most 500 lines. Its YAML
  frontmatter is a mapping with nonempty string values for `name` and
  `description`. The name matches the directory and uses 1–64 lowercase ASCII
  letters, digits and single hyphens, with no leading or trailing hyphen.
  The description has at most 1,024 characters and no `<` or `>`.
  `compatibility`, if present, is a string of 1–500 characters.
- The body opens with an H1 and its last `## ` heading outside fenced code is
  `## Self-check`. Each file under `references/` has a direct link or an
  inline `references/` path in `SKILL.md`. A reference Markdown file over
  100 lines lists links to all its `## ` headings before the first one.
- Relative paths in recognized inline links and link definitions in skill
  Markdown files exist. The check skips recognized code fences and inline
  code spans. It does not fully parse Markdown or check file types or link
  fragments. Review the remaining links and targets by hand.
- `.claude/skills` resolves to `.agents/skills`, and `output-style-mirror`
  passes the checks below.

The `output-style-mirror` check requires all of the following:

- If `.claude/settings.json` exists, it parses as a JSON object. Any
  `outputStyle` value is a nonempty string without surrounding whitespace.
- Both `communicate` source files are valid UTF-8 and contain the anchors
  that `scripts/sync_output_styles.py` needs. The single bold label in the
  `Reload after truncation` rule matches the bold label of the skill's last
  `## Self-check` item.
- The YAML frontmatter in `baseline.md` is a mapping with a nonempty `name`
  without surrounding whitespace, a nonempty `description` and boolean
  `keep-coding-instructions: true`. The name matches `outputStyle` when set.
- The body starts with `# <name>`. After that heading and one optional blank
  line, the body matches the compiled text. Outside fenced code the file has
  no `references/` path or `SKILL.md` mention. Outside fenced code and inline
  code spans it has no relative Markdown links.

### Commits, review and merge

- Follow the [hard rules](#hard-rules). Group multiple commits in one pull
  request only when they serve the same change, with one logical commit per
  concern. Use an imperative subject and a concise body explaining why.
- Monitor checks after opening a pull request. Fix failing CI and verify the
  current head's required checks directly before squash-merging. Silence from
  the notification service does not establish success.
- Merging into `main` in `agent-skills` publishes the change. Complete and
  verify any distribution the task requires under
  [Canonical files and distribution](#canonical-files-and-distribution)
  and [Validation](#validation).
