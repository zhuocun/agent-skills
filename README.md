# Agent Skills

Portable skills for AI agents. Each skill is one directory with a `SKILL.md`
whose frontmatter says when to use it, and whose body is the procedure the agent follows.

Ordinary skills work on their own: none names another, depends on another, or hands work to
another. `ensemble` is the explicit skill-loading shortcut: it names its members, each of
which still works independently. Installed together, ordinary skills cover different
responsibilities, so an agent can load several for one task.

## Skills

**Planning and orchestration**

| Skill | What it does |
| --- | --- |
| `ensemble` | Explicit shortcut that loads every skill in its maintained member list as if each were explicitly invoked, again on every invocation, including members already loaded. Uses the host's skill-loading mechanism or supported instruction-file reading, and reports unavailable members and host limits. For an explicit request only, not automatic selection, model voting or work coordination. |
| `raise-ambition` | Applies a sustained high standard to framing, execution, review, delivery and resumption in any domain through Altitude (the outcome served), Depth (expert methods and raw evidence), Range (useful methods from other fields) and Speed (verified value sooner). Records concrete criteria and checks in a suitable existing surface, then applies the current definition through execution, delegation, review, follow-ups and resumption. Works with existing plans, specs and known fixes while preserving requirements, permissions and effort limits. Scales small tasks to direct action and relevant checks without ceremony. |
| `conductor` | Coordinates delegated agents for research, audits, design, implementation, documentation and review. The orchestrator plans parallel work, consults advisors on unresolved hard decisions and checks reviewed results before integration and acceptance. It uses Python 3.9 or later to maintain one JSON record for coordination and recovery. A standalone HTML page embeds that record and displays progress to the user. Requires an authorized way to delegate, such as a host tool or a headless CLI. Not for tiny single-step tasks. |
| `engineering-manager` | Manages an ongoing project for its owner through autonomous executors, whether agents or people. Gives executors autonomy over how they work, splits work by shared context, checks progress and quality from the work itself, removes approvals the owner does not need to give, and prepares decisions and messages. Not for doing the assigned work, launching and reviewing helper agents within one task, standalone status reports, or hiring, pay and performance reviews. |

**Writing**

| Skill | What it does |
| --- | --- |
| `communicate` | Governs how the agent writes to the user: message shape, register, and what each claim must rest on. Applies to every message to the user; not for code, commit messages, documents, specs or product copy. `scripts/sync_output_styles.py` compiles it, with its reference file, into the `Baseline` output style in `.claude/output-styles/baseline.md`. |
| `chinese-diction` | Writes natural Chinese in the target register (professional, casual or creative) at the level of word choice and phrasing. Applies to every chat reply in Chinese, and to any request to write, translate into or polish Chinese. Not for agent-instruction files such as SKILL.md or prompts. |
| `document-editor` | Creates, edits and reviews formal human-facing documents in any language, including short notices, formal wording and translation cleanup, inline documents and documents within larger tasks. Grounds claims, organizes for the reader, prunes by function and preserves meaning, contracts, records and useful repetition. Not for chat, casual or creative writing, routine status updates, prescribed mechanical work, code implementation or agent instructions. |
| `skill-optimize` | Creates, reviews and optimizes agent skills for reliable routing and execution, with independent instructions, deliberate behavior changes and evidence-based effect claims. Not for ordinary prose editing, application code review or unrelated runtime configuration. |
| `status-report` | Produces, edits or reviews a one-page project status report with fixed slots (Tasks, Changes since, Dispatch, Action required, Health, Unverified claims), explicit task hierarchy, outcome progress and execution evidence for a reader who was not watching the work; after delivering a current report, starts the work its Dispatch slot lists. |
| `visual-html` | Creates, edits and reviews HTML pages, in any language, whose inline SVG figures carry the explanation. Ranks the highest aesthetics, design taste and minimalism first, then maximum clarity, then illustration over text with minimal text, then maximum readability; applies an Anthropic illustration style reference on explicit request; and checks the rendered page at desktop and phone widths. Not for multi-route web apps, single-page applications or UI components, visual regression audits of a running app, data charts or dashboards, diagramming-tool files, slide decks, or prose-only documents. |

**Architecture and review**

| Skill | What it does |
| --- | --- |
| `ddd-hexagonal` | Designs, reviews, audits and plans the evolution of backend architecture against textbook Domain-Driven Design with hexagonal (ports and adapters) architecture as the default standard: bounded contexts and aggregates, use-case inbound ports and consumer-owned outbound ports, inward dependency direction, an explicit composition root, executable architecture guards, persistence and consistency, failure semantics, migration and compatibility, and unnecessary complexity. Not for line-by-line diff correctness or for frontend code. |
| `backend-cr` | Reviews backend code or a backend diff for correctness against its requirements and contracts: authorization and validation order, normal, boundary and failure behavior, transactions and external calls, concurrency, compatibility and regression, test effectiveness, and documentation drift, with every finding resting on a reachable trigger and a located contract, and each proposed fix kept within the system's established architecture. Not for designing a system's architecture or for frontend code. |
| `frontend-cr` | Reviews frontend code or a frontend diff for runtime safety, security and data integrity, error handling, hook and effect correctness, type honesty, code smell and folder layering. Reads source and reports findings. Not for visual design or page layout, or for backend code. |
| `govern-tests` | Assesses, strengthens and governs a system's automated tests by the defects they demonstrably catch, one risk item at a time. Grades each cell, one risk item × one test family, on a D0–D4 defect-detection ladder, and judges a risk item ready only when every required cell meets its tier's floor; the risk item's minimum grade is a summary. Requires falsification proof and independent verification for new tests, keeps production code read-only by default, and ratchets CI gates. Keeps project facts, waivers and human gate decisions under `.test-governance/` in the target repository. Starts in a mode that changes no tests, production code or CI, and writes only governance records, when the task permits repository writes. Not for test-first coding of a single feature, single-run browser automation, code-diff review or architecture design. |
| `ui-sweep` | Finds visual, UX and accessibility regressions in a web app from headless-browser screenshots across routes, viewports, themes and interaction states, and fixes them when asked. Needs an app that builds and runs locally. Not for building new features or pages. |

**Agent runtime**

| Skill | What it does |
| --- | --- |
| `privacy-protection` | Audits privacy on devices, remote hosts, AI agents, browsers and connected accounts. Checks who can read, receive or use data for training, including through third-party hooks and linked services. Applies only authorized changes and verifies that required workflows still work. |
| `agent-loop` | Works through a durable queue until its goal is met, within and across turns. It needs only a file and a shell with Python. An optional turn-end hook restarts a turn that ends too early; [the installer](.agents/skills/agent-loop/scripts/install_hook.py) registers it for Claude Code, Codex, Grok Build, Antigravity, Devin, Factory Droid and Amp. Not for one-turn tasks, scheduled unattended runs or delegated workers that do not own the queue. |
| `keep-going` | Invoked by the user with a message sent during unfinished work: the agent replies, continues that work in the same turn and repeats the reply at the end. Only on explicit invocation. |
| `reorient` | After a context compaction, or when it is unclear what is finished, checks the summary against git, PRs, CI and the files, then resumes the task. |
| `task-closeout` | Completes housekeeping for tasks that changed files, systems, records, or deliveries: verifies outcomes, reconciles records and documentation, preserves evidence, cleans resources, and hands off remaining work. |
| `govern-agent-docs` | Sets up, audits and reorganises a repository's agent-facing guidance: classifies each document or section into one of eleven types, keeps one authority order and one canonical source per rule, writes the entry file and its routes, runs the lifecycle from proposal to archive, and places memory. Not for routine capture of single memory entries, task progress or prose editing. |
| `write-memory` | Records durable owner decisions, approvals, authorisations, prohibitions, scope corrections, reusable findings and pitfalls in the repository, and personal preferences and machine facts in personal memory; verifies and corrects existing entries. Not for designing or reorganising repository guidance, task progress or credentials. |
| `measure-tps` | Measures LLM output tokens per second, time to first token, visible streaming speed and turn latency on Codex, Claude Code, Devin, Antigravity or a model API, for a live speed test, a one-turn check, a model or service-tier comparison, or analysis of a timed stream. Not for general model selection, quality evaluation or load tests. |

## Layout

```
.agents/skills/<name>/          canonical skill: SKILL.md, plus references/ when the skill needs them
.claude/skills                  symlink -> .agents/skills, so Claude Code finds the skills in this repo
.claude/output-styles/          Baseline output style, compiled from communicate
scripts/sync_output_styles.py   compiles baseline.md from communicate and its reference file
scripts/validate_skills.py      checks every skill; CI runs it on each pull request
docs/decisions.md               the owner's standing rulings for this repo
docs/knowledge/                 verified findings and evidence notes, indexed in its README
docs/archive/                   closed reviews, kept as history
```

## Local use

Clone the repo, then point your local skills folder at the canonical directory:

```bash
git clone https://github.com/zhuocun/agent-skills.git

# Link every skill at once (when ~/.claude/skills does not already exist):
mkdir -p ~/.claude
ln -s "$(pwd)/agent-skills/.agents/skills" ~/.claude/skills

# Or link skills one at a time (when ~/.claude/skills is a regular folder):
mkdir -p ~/.claude/skills
ln -s "$(pwd)/agent-skills/.agents/skills/frontend-cr" ~/.claude/skills/frontend-cr
```

Swap `~/.claude` for `~/.agents` in these commands if that is where your runtime loads skills.
If a skill or folder with the same name already exists, move it aside before creating the symlink.
A symlinked install picks up changes on the next `git pull`; when a skill is renamed, recreate any link made under its old name.

`clean-document` has been retired (decision D-0002 in `docs/decisions.md`). Its formal-document methods are part of `document-editor`;
casual or creative writing and agent-instruction editing are outside that skill's scope.
If you linked the entire skills directory, pulling this repository updates discovery automatically.
If you installed individual links, inspect the old `clean-document` link and remove only that
symlink, then link `.agents/skills/document-editor` using the individual-link pattern above.
Keep an existing correct `document-editor` link; move aside conflicting local files or directories
before linking. Update explicit skill references in your own configuration. The repository does
not modify private installations.

## Changing a skill

This repo is the canonical source; make skill changes here. After editing `communicate`,
regenerate the output style; before pushing, run the validator:

```bash
python3 scripts/sync_output_styles.py
python3 scripts/validate_skills.py
```

The checks the validator enforces are defined in `scripts/validate_skills.py`, and CI runs
them with the script tests as `.github/workflows/validate-skills.yml` sets out. The validator
needs PyYAML (`pip install pyyaml`). Run the same commands as CI locally before pushing.
Agents follow `AGENTS.md`, which routes skill work to the `skill-optimize` skill; its
rules are the authoring standard.

