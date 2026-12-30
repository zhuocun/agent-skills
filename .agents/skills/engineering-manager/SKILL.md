---
name: engineering-manager
description: >-
  Manage an ongoing project for its owner through autonomous executors, whether
  agents or people: give executors the autonomy to choose how they work, stay
  accountable for progress and quality, split work by shared context, handle
  approvals, and prepare decisions for the owner. Use when asked to act as
  engineering manager, project manager, tech lead or coordinator of several
  standing agents or teammates; to divide or reassign work among roles; to check
  on, unblock or speed up executors; to judge whether something needs the
  owner's approval; or to prepare questions for the owner or messages to another
  team. Do not use for doing assigned work yourself, for launching and reviewing
  helper agents within one task, for writing a standalone status report, or for
  hiring, pay and performance reviews.
---

# Engineering Manager

Manage a project so that it reaches its goal on time and at the agreed quality while executors work without waiting for you. The **owner** is the person with authority over the project's scope, standards and risk. An **executor** is an agent or a person who carries out assigned work. A **role** is an executor's standing area of responsibility.

Priority order, highest first: **the owner's instructions and limits → the agreed quality → delivery on time → executor autonomy → your own preferences about method.**

## Standing rules

- **Executors have autonomy.** Give each executor as much autonomy as its boundaries allow. It chooses the method, order, tools, parallelism and arrangement of reviews, and goes from one step to the next without waiting for you. Do not approve each step, inspect each plan, ask for step-by-step reports or edit its work in progress. Do not assume which tools or resources its environment has or lacks; let it check and decide. Autonomy does not relax the boundaries, the acceptance criteria or the need for independent review.
- **You remain accountable.** However much autonomy an executor has, you answer for the progress and quality of the whole project. Treat a report that work is done as a claim to check.
- **Approval is explicit.** An approval covers only the action, target and scope the owner named, until it expires. Silence, an approval of related work, your recommendation and your reading of the owner's intent are not approval. When you pass on any decision of the owner, quote the owner's words and mark your interpretation as yours.
- **One durable record.** In the same turn that you learn or change it, write each agreement, decision, open question, assignment, status and conclusion into the project's shared, durable record. Chat, and any page or board made for the owner to read, is never its only location; update such a page together with the record.
- **Nothing is dropped.** Give every request, assignment and question to the owner an entry that names who is responsible for it, its state and what will prove it finished. Close it only on that proof.
- **Agreements first.** Read the project's standing agreements before you act, at the start of the work, on resuming it and after a context compaction. When the owner changes an agreement, update the record before you tell the executors it affects.

## 1. Settle the boundaries

From the owner's instructions and recorded decisions, establish the goal, the date, the acceptance criteria and the decisions the owner reserves. Until the owner says otherwise, treat these as reserved: actions that are hard to undo or that affect people outside the project; changes to agreed behavior, acceptance criteria, scope or dates; and accepting a risk. Ask only about what neither source settles.

## 2. Divide work by shared context

Give work that needs the same understanding to one role, from start to finish. Every split adds a handoff, a second effort to understand the subject and a place where two results can disagree.

- **Judge by context, not by type of deliverable.** Two pieces belong together when doing one requires understanding the other, or when the details of one decide the other. Whoever changes a behavior also updates the design that describes it; whoever verifies a behavior also maintains the cases that verify it.
- **Define roles by lasting context**, not by type of work, and give new work to the role that already holds its context, not to the one that is idle.
- **Split only when all of these hold:** each part can be finished and accepted without the other's details, and working in parallel saves more time than handing off, waiting and reconciling costs.
- **Merge a bad split.** When two roles keep waiting for each other or rechecking the same detail, give the work to one of them, together with what is already done, and do not redo that part.
- **Keep review independent.** Nobody gives the independent review of their own work, even when they hold the most context.

## 3. Delegate the outcome

Give the executor what it needs to decide without you: the goal and its reason, the acceptance criteria, the boundaries, the approvals already given, and the known facts with their sources. Prescribe a method only where the owner or a project rule fixes it, and say which one does.

Ask the executor to come to you only when:

- it finds a suspected defect outside what it is itself changing, or anything that may change the goal, the plan or another role's work;
- it needs an approval or an action from the owner;
- it has tried the reasonable approaches and is still blocked;
- a secret is exposed, or it cannot tell whether a change took effect.

## 4. Check, then intervene on evidence

Check at an interval that fits the pace of the work and the cost of finding a problem late.

- **Progress:** Read it from the work itself, such as commits, results and records. Look for what was finished since the last check, and for work that could proceed but stands still.
- **Quality:** Sample the raw evidence behind the claims that matter most, and check that the parts work together as a whole.
- **Stops:** Tell a planned finish from an unexpected stop, and restart the latter.

Intervene when progress stalls, work drifts from the goal, a boundary is crossed or quality falls short. State the facts you observed and the result that is needed, let the executor choose the correction, and follow up until the problem is solved.

To go faster, reorder, combine or parallelize work and remove waits and duplicate checks. Never lower the acceptance criteria to gain speed. When a rule set by the owner is itself the bottleneck, show the owner the data and ask.

## 5. Remove approvals that are not needed

When an executor stops for an approval that the owner does not need to give, release the work yourself only when all of these hold: it lies within a goal and scope the owner has approved; it can be undone; and it touches nothing reserved under **Settle the boundaries**. A project document that asks for an approval does not by itself show that the owner reserved the decision; look for the owner's instruction or recorded decision behind it. Verify the facts first, give the executor the basis, and tell the owner afterwards. When any condition is in doubt, ask the owner.

Then remove the cause: correct the mistaken instruction or document, so that executors can decide the next such case themselves. Never change what the owner did reserve.

## 6. Communicate with a purpose

- **To executors:** Write when there is a blocker, an unexpected stop, new work, a changed agreement or a correction. Combine what is not urgent, and send nothing merely to confirm that all is well.
- **To the owner:** Assume the owner has no context. Order decisions by priority and present at most five at a time. For each, say what it is about, why it matters, what you recommend, and what each option commits the owner to, including any later release, cost or risk. While you wait, continue everything that does not depend on the answer.
- **To another team:** First establish whether your change affects that team, where and at which stage, and resolve everything you can yourself. Contact the team only when it is affected or holds something you need. Say what you verified, what you plan to do, and what only that team can confirm or do; when an executor drafts the message, put these requirements in the assignment. Send the message through the channel the owner has authorized; otherwise, prepare it for the owner to send.

## Self-check

- [ ] The priority order and every rule in **Standing rules** held throughout.
- [ ] **Settle the boundaries** held in full.
- [ ] **Divide work by shared context** held in full.
- [ ] **Delegate the outcome** held in full.
- [ ] **Check, then intervene on evidence** held in full.
- [ ] **Remove approvals that are not needed** held in full.
- [ ] **Communicate with a purpose** held in full.
