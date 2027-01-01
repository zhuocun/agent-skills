# Decision records

The owner's standing rulings for this repository, one numbered section each. A record is never edited after it takes effect, except for its status and supersession link; a change takes a new record. Read the applicable records before a judgement about this repository's scope, an exception to a skill-writing rule, a retired skill or how copies are distributed.

| ID | Decision | Status |
| --- | --- | --- |
| [D-0001](#d-0001-ensemble-may-name-its-member-skills) | `ensemble` may name its member skills | current |
| [D-0002](#d-0002-clean-document-is-retired-into-document-editor) | `clean-document` is retired into `document-editor` | current |
| [D-0003](#d-0003-consumer-copies-track-main-and-record-their-source-commit) | Consumer copies track `main` and record their source commit | superseded by [D-0009](#d-0009-repository-workflow-in-agentsmd) |
| [D-0004](#d-0004-cursor-harness-is-retired) | `cursor-harness` is retired | current |
| [D-0005](#d-0005-conductor-requires-always-proceed-for-headless-antigravity-dispatches) | `conductor` requires `always-proceed` for headless Antigravity dispatches | current |
| [D-0006](#d-0006-conductor-corrects-cli-setup-before-fallback) | `conductor` corrects CLI setup before fallback | current |
| [D-0007](#d-0007-conductor-retries-work-blocked-by-an-optional-sandbox) | `conductor` retries work blocked by an optional sandbox | current |
| [D-0008](#d-0008-codex-harness-is-retired) | `codex-harness` is retired | current |
| [D-0009](#d-0009-repository-workflow-in-agentsmd) | Repository workflow in `AGENTS.md`; consumer copies still track `main` and record their source commit | current |
| [D-0010](#d-0010-explicit-invocation-of-agent-loop-transfers-queue-ownership) | Explicit invocation of `agent-loop` transfers queue ownership | current |
| [D-0011](#d-0011-communicate-assumes-competence-never-task-context) | `communicate` assumes competence, never task context | current |

## D-0001. `ensemble` may name its member skills

```yaml
id: D-0001
title: ensemble may name and load its listed member skills on explicit request
status: current
date: 2026-11-08            # earliest date in the available history
decided_by: repository owner
scope: .agents/skills/ensemble/
effective_when: on approval
supersedes: none
applied_in: AGENTS.md, Project rules, E-1
```

**Approval basis.** Recorded from the rule the owner merged into `AGENTS.md` ("The only exception is `ensemble`, which loads its listed skills on explicit request"), present at `agent-skills@5683fde`. The original approval words are not in the available history.

**Decision.** `ensemble` is the one skill allowed to name other skills: it names its listed members and loads them on explicit request. Every other skill stands alone.

## D-0002. `clean-document` is retired into `document-editor`

```yaml
id: D-0002
title: clean-document is retired; its formal-document methods are part of document-editor
status: current
date: 2026-11-08            # earliest date in the available history
decided_by: repository owner
scope: the skill collection and its installation instructions
effective_when: on approval
supersedes: none
applied_in: README.md, Local use
```

**Approval basis.** Recorded from the retirement note the owner merged into `README.md`, present at `agent-skills@5683fde`. The original approval words are not in the available history.

**Decision.** `clean-document` no longer ships. Its formal-document methods are part of `document-editor`; casual or creative writing and agent-instruction editing are outside that skill's scope. Do not restore `clean-document` or add a skill under that name without a new record.

## D-0003. Consumer copies track `main` and record their source commit

```yaml
id: D-0003
title: agent and pulse copies track agent-skills main, and each sync commit records the canonical commit it copies
status: superseded by D-0009
date: 2026-11-29
decided_by: repository owner
scope: the copies of skills in the agent and pulse repositories, and the procedure that syncs them
effective_when: on approval
supersedes: none
applied_in: .agents/skills/skill-optimize/references/repository-workflow.md, Canonical files and distribution
```

Superseded by [D-0009](#d-0009-repository-workflow-in-agentsmd).

**Approval basis.**
> Optimize the agent-skills repo to meet all the standards

The owner said this on 2026-11-29 in reply to an audit. Its finding 9 proposed recording each copy's source commit in its sync change, or approving `main` tracking as an explicit decision. This record does both.

**Decision.** The `agent` and `pulse` copies follow `agent-skills` `main`, and their weekly `skills-drift` checks compare against `main`. Each sync commit names the canonical commit it copies, in the form `zhuocun/agent-skills@<full sha>`.

## D-0004. `cursor-harness` is retired

```yaml
id: D-0004
title: cursor-harness is retired without a successor
status: current
date: 2026-12-01
decided_by: repository owner
scope: the skill collection and its installation instructions
effective_when: on approval
supersedes: none
applied_in: README.md, skill table
```

**Approval basis.**
> 覆盖 conductor + agent-loop，不保留任何 cursor 相关内容。删除 cursor-harness。

The owner said this on 2026-12-01, after the product the skill served was renamed Grok Build and its terminal product replaced.

**Decision.** `cursor-harness` no longer ships, and no skill replaces it. Do not restore it or add a skill under that name without a new record. If you installed an individual link to it, remove only that symlink.

## D-0005. `conductor` requires `always-proceed` for headless Antigravity dispatches

```yaml
id: D-0005
title: conductor sets always-proceed explicitly for headless Antigravity dispatches
status: current
date: 2026-12-18
decided_by: repository owner
scope: conductor's headless Antigravity CLI dispatches
effective_when: on approval
supersedes: none
applied_in: .agents/skills/conductor/references/cli-dispatch.md, Antigravity
```

**Approval basis.**
> 在 conductor 里显式要求：always-proceed。 /skill-optimize

**Decision.** The owner chose an explicit [Antigravity session setting](../.agents/skills/conductor/references/cli-dispatch.md#antigravity-agy--p) over inheriting local defaults or requiring a command allowlist. This exception to the isolated-runner rule covers only that setting. It does not authorize changing persistent settings or overriding host controls.

## D-0006. `conductor` corrects CLI setup before fallback

```yaml
id: D-0006
title: conductor corrects CLI setup before fallback
status: current
date: 2026-12-18
decided_by: repository owner
scope: conductor's headless CLI dispatches, including advisors
effective_when: on approval
supersedes: none
applied_in: .agents/skills/conductor/references/cli-dispatch.md, Rules for every CLI
```

**Approval basis.**
> 好的。更新后推送，然后在本地使用 Grok Build 进行 CLI 真实调用测试，使用 Grok 4.7 Medium 测试。

**Decision.** The owner approved [common checks for unattended execution and completion](../.agents/skills/conductor/references/cli-dispatch.md#rules-for-every-cli) while retaining [D-0005](#d-0005-conductor-requires-always-proceed-for-headless-antigravity-dispatches). A tool denial alone does not establish model unavailability. Correct invocation errors within the authorized scope before applying the existing fallback rules.

## D-0007. `conductor` retries work blocked by an optional sandbox

```yaml
id: D-0007
title: conductor retries work blocked by an optional sandbox
status: current
date: 2026-12-18
decided_by: repository owner
scope: conductor's headless CLI dispatches
effective_when: on approval
supersedes: none
applied_in: .agents/skills/conductor/references/cli-dispatch.md, Rules for every CLI
```

**Approval basis.**
> 我们最在乎的是是否调用成功了而不阻塞任务，沙箱不重要。根据这个思路来评估。
>
> 好的，根据这个思路来优化 skill。 /ensemble /skill-optimize

**Decision.** The owner approved [recovering unfinished work without human intervention](../.agents/skills/conductor/references/cli-dispatch.md#rules-for-every-cli) under [D-0006](#d-0006-conductor-corrects-cli-setup-before-fallback). An optional sandbox is not a condition of success. A retry without it must already be authorized and preserve all required restrictions.

## D-0008. `codex-harness` is retired

```yaml
id: D-0008
title: codex-harness is retired without a successor
status: current
date: 2026-12-28
decided_by: repository owner
scope: the skill collection and its installation instructions
effective_when: on approval
supersedes: none
applied_in: README.md, skill table
```

**Approval basis.**
> 好的，一个小任务：删除 codex-harness 和 cursor-harness 在本机和 agent-skills 仓库，它们过时了。

The owner said this on 2026-12-28. `cursor-harness` had already been retired by [D-0004](#d-0004-cursor-harness-is-retired).

**Decision.** `codex-harness` no longer ships, and no skill replaces it. Do not restore it or add a skill under that name without a new record. If you installed an individual link to it, remove only that symlink.

## D-0009. Repository workflow in `AGENTS.md`

```yaml
id: D-0009
title: The repository workflow belongs in the root AGENTS.md of agent-skills
status: current
date: 2027-01-01
decided_by: repository owner
scope: skill maintenance in agent-skills and distribution to agent and pulse
effective_when: on approval
supersedes: D-0003
applied_in: AGENTS.md, Repository workflow
```

**Approval basis.**
> 删除 repository-workflow，将它移动到 agent-skills 的 Agents.md。

**Decision.** The root `AGENTS.md` in `agent-skills` holds the [repository workflow](../AGENTS.md#repository-workflow) outside the portable `skill-optimize` skill. This move preserves the [distribution rules](../AGENTS.md#canonical-files-and-distribution) approved in [D-0003](#d-0003-consumer-copies-track-main-and-record-their-source-commit): `agent` and `pulse` track canonical `main`, and each sync commit must record `zhuocun/agent-skills@<full sha>`.

## D-0010. Explicit invocation of `agent-loop` transfers queue ownership

```yaml
id: D-0010
title: Explicit invocation of agent-loop transfers queue ownership
status: current
date: 2027-01-01
decided_by: repository owner
scope: .agents/skills/agent-loop/
grantee: the session in which the user invokes the skill
allowed_actions: take ownership of the target queue
effective_when: on approval
supersedes: none
applied_in: .agents/skills/agent-loop/SKILL.md, Standing rules, Ownership
```

**Approval basis.**
> 用户主动引用 skill 则意味着接管队列。

**Decision.** The owner approved [queue takeover on explicit invocation](../.agents/skills/agent-loop/SKILL.md#standing-rules) without a separate confirmation. This authorizes the transfer of ownership only.

## D-0011. `communicate` assumes competence, never task context

```yaml
id: D-0011
title: Each message in communicate must stand on its own for a capable reader with no task context
status: current
date: 2027-01-01
decided_by: repository owner
scope: every message to the user under communicate
effective_when: on approval
supersedes: none
applied_in: .agents/skills/communicate/SKILL.md, Standing rules, and failure modes 3 and 4
```

**Approval basis.**
> Assuming the reader followed the work 这个进一步加强为 不应该假设读者 followed the work，更不应该假设读者有关于任务的任何上下文（记得任务是什么、进度如何等等）。在修改之前先聊一下你的理解。
>
> 理解正确，按这个思路修改

The owner approved this proposal: “Assume competence, never task context. Write for a capable reader who may remember nothing about the task, including having assigned it. Make each message independently understandable by supplying the context needed to understand its substance, significance and any action it requires.”

**Decision.** The [reader assumption](../.agents/skills/communicate/SKILL.md#standing-rules) applies to every message, including progress updates and requests for decisions. [Provide only the context needed for that message](../.agents/skills/communicate/SKILL.md#3-assuming-shared-task-context).
