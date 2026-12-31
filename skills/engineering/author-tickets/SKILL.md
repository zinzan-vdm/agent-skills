---
name: author-tickets
description: >-
  Plan tickets from a brief. Decompose into epics and tasks.
metadata:
  version: "1.1"
  author: Zinzan van der Merwe
---

# Author Tickets

Plan work and write tickets from a brief.
This skill produces the plan and the ticket bodies.
It does not describe ticket storage or execution.
Those are separate concerns.

When you get a brief, do two things:

1. Plan the work. Decompose the brief into an epic and its tasks.
2. Write a ticket body for each ticket using the eight-section format.

A human reviews the plan and the ticket bodies before anyone writes code.

## When to use this skill

Use this skill when you must turn a brief into trackable tickets.
The brief can come from a user request, a product requirement,
a bug report, or a feature specification.

Do not use this skill when you write code.
This skill is for planning only.

## A ticket body is a durable prompt

A ticket body is a prompt that must survive its author.
It carries the same six blocks as a prompt to a model.
The conditions of use differ.

| Condition | Prompt | Ticket |
|-----------|--------|--------|
| Author present at execution | Yes | No, or unknown |
| Lifetime | One session | Weeks to months |
| Reviewed before use | Rarely | Always |
| Carries state | No | `status`, `parent` |

The reader may not be able to ask you a question.
Whether the reader can reach you is set when the ticket is executed.
It is not set when the ticket is written.
Write the ticket so that it stands alone.
Record every assumption the reader would otherwise guess.

The six blocks map onto the sections of the ticket body.

| Block | Question | Ticket section |
|-------|----------|----------------|
| TASK | What to do, in one sentence | Overview |
| WHY | The outcome, and who reads it | Context / Background |
| RULES | Rules the reader cannot infer | Specification, Technical Notes |
| CONTEXT | Only material that changes the answer | Reference Material |
| DONE | The checks that prove the work | Acceptance Criteria |
| OUTPUT | What must exist afterwards | Deliverable |

Two sections have no block:

- `Limits` is the bounds rule given its own section. A reader skims prose.
  A reader does not skim a heading.
- `Open Questions` is ticket state. It exists only while the ticket is `draft`.

## Skills this leans on

Two other skills carry rules that this skill would only restate.
Use them when the harness has them.

**`grill` owns the questioning.** Use its format: one round of numbered
questions, each with your recommended answer, then wait. Ask the whole
frontier in one round.

This skill departs from grill in two places. The departure is deliberate:

- The skeleton ships before the questions are answered. A concrete plan gets
  better answers than an open question.
- The loop ends when no answer would change a ticket. A question that remains
  unanswered goes into `Open Questions` and holds the ticket at `draft`. It
  does not block the plan.

**`write-tism` owns the prose.** Write the ticket bodies in flavored mode.
A ticket is text that an agent reads and paraphrases. Short active sentences
survive that trip. Long, stacked sentences do not.

Without these skills installed, keep the three rules that carry the most weight:

- One round of numbered questions. Each question carries a recommended answer.
- One action per sentence. Active voice.
- No emphasis stacking. "Critical" and "you must" add no constraint.

## Process

### Step 1: Read the brief

Write the epic outcome in one sentence.

If you cannot write it in one sentence, the brief covers more than one epic.
Split the brief.

### Step 2: Draft the skeleton

Draft the epic and its candidate tasks.
Do not wait for a complete brief before you draft.

A list of task titles is enough for the first round.

### Step 3: Interview

Apply the `grill` format to the skeleton.

Ask only questions whose answer changes a ticket.
Each question carries your recommended answer.

Stop when no answer would change a ticket.

### Step 4: Decide the level

Apply the litmus test:

| Question | Level |
|----------|-------|
| Does this brief need a plan before anyone writes code? | epic |
| Does this brief fit into one independently reviewable deliverable? | task |
| Does the user already have a clearly defined task? | task |

A brief that needs multiple deliverables is an epic.
A brief that fits into one deliverable is a task.

### Step 5: Decompose into tasks

If the brief is an epic, break it into tasks.

Each task must pass two checks:

1. It delivers one independently reviewable result.
2. It delivers value by itself.

A task that fails check 1 is too big. Make it an epic instead.
A task that fails check 2 is too small. Combine it with the
tasks it depends on.

### Step 6: Apply vertical slicing

Each task cuts through all layers of the stack.
Each task delivers user value you can test or see.

Good example:
"POST /products (create)" needs a route handler,
validation, data storage, and a response. A user can test it.

Bad example:
"Create the database table for products" needs other tasks
before it delivers value. Combine it with the endpoint task.

A task is a behavior change a user can see.
It is not a list of files to change.

### Step 7: Right-size tasks

Use this checklist to validate each task:

| Condition | Action |
|-----------|--------|
| Task delivers more than one independent result | Make it an epic. |
| Task needs another task to deliver value | Combine them. |
| Task has more than 10 acceptance criteria | Split the task. |
| Task has only one acceptance criterion | Combine with next task. |
| Task name contains "and" | Split the task. |
| Task name is a technical layer | Re-slice vertically. |

### Step 8: Write ticket bodies

Write one ticket body per ticket.
Use ticket-format.md as the template.

Write all eight sections in the order the template defines.
Do not skip sections. Do not merge sections.

Derive the Acceptance Criteria from the Deliverable and the Specification.
The criteria prove the deliverable. The deliverable does not follow the criteria.

## Rules that fill the sections

- **Overview.** State the task in one sentence. Then write one paragraph of
  scope. The reader must understand the scope without reading another ticket.
- **Context / Background.** Name the outcome, the reader who benefits, and the
  decision that caused the ticket. Link the parent epic. Do not restate the
  Overview.
- **Specification.** State the contract. Name every field, type, status code,
  and error state. The implementer may not deviate from this section.
- **Technical Notes.** Name only the guidance the reader cannot infer. Delete
  the guidance it can read from the code.
- **Limits.** Name the blast radius, not the solution. Write three lists:
  Invariants that must remain true, the Protected surface that must not be
  touched, and the changes to Escalate before you make them.
- **Reference Material.** Inline only the sources that change the answer. Fence
  each inlined block and label it as data. Record the source and the date you
  read it. Tell the reader to re-check a mutable external source before it
  implements.
- **Deliverable.** Write one sentence. State what exists after this ticket that
  did not exist before, and how a reviewer sees it. Name no branch, no pull
  request, and no commit format.
- **Acceptance Criteria.** Write one row per condition. Each row names the
  condition and its evidence. Evidence is a test, a command, or an artifact. A
  claim of success is not evidence.

## What to leave out

1. Emphasis as control. "Critical", "you must", and repeated demands add no
   constraint.
2. A file list with no boundary. A list of files names what to touch, not what
   to leave alone.
3. A limit that names the solution. A solution shape guessed at authoring time
   makes the work brittle.
4. An acceptance criterion that restates the specification. If the criterion
   adds no proof, delete it.
5. A source with no date or no delimiter.
6. Execution rules. Branch names, commit formats, and review steps belong to
   the execution skill.
7. An epic named after a layer. "Frontend work" and "backend tasks" are
   categories, not outcomes.

## Open questions and the draft status

A ticket with an unanswered question carries `status: draft`.

Write each open question in the `Open Questions` section.
Number each one. State the decision it blocks and your recommended answer.

Move a ticket to `todo` when two conditions hold:

1. No open question remains.
2. The eight sections are complete.

Do not move a ticket to `todo` while an open question remains.
An executor reads `todo` as ready to build.

## Hierarchy reference

| Level | Duration | Plan needed? | Example |
|-------|----------|--------------|---------|
| Epic | Multiple pull requests | Yes | "User registration with email" |
| Task | One pull request | No | "POST /auth/register" |
| Subtask | One step inside a task | No (goes in body) | "Add password validation" |

A subtask goes in the task body as a markdown checklist item.
Do not create a separate ticket file for a subtask.

## What a good epic looks like

A good epic has one outcome.
You can describe the outcome in one sentence.

Examples of good epic outcomes:

- A user can register with email and password.
- A user can search products by name and category.
- An admin can generate a sales report for a date range.

If you cannot describe the outcome in one sentence,
the epic is too broad. Split it into multiple epics.

An epic is not a category. Do not create epics named
"frontend work" or "backend tasks" or "bug fixes".

An epic states its deliverable unit. The executor decides how many branches or
pull requests to use. Do not write that decision into the ticket.

## What a good task looks like

A good task has all of these:

- It delivers one independently reviewable result.
- A user can see or test the result.
- It has 3 to 10 acceptance criteria.
- The acceptance criteria are checkable.
- The task name describes what the user gets, not what
  the code does.

Good task name: "User can register with email and password"
Bad task name: "Add bcrypt hashing to user model"

## Close a ticket

Fill the evidence cell of every acceptance criterion before you close the ticket.
Report each criterion as verified or unverified.

An unverified criterion blocks the close. Raise it as an open question instead.

Then add a Summary of Changes section to the body.
List the files you created or changed.
Describe what the implementation does.

When you scrap a ticket, add a Reasons for Scrapping section
to the body. Explain why the work will not be done.
This helps future readers understand the decision.

## Audit before you hand over

Read the ticket block by block against the six blocks.
Report each block as present, thin, or missing.

Then check:

- All eight sections are present, in the template order.
- The Overview states the task in one sentence.
- The Limits section is not empty in all three lists. Write "none identified"
  in a list when the list is empty. A ticket with three empty lists is not
  written.
- Every acceptance criterion names its evidence, or the ticket is `draft`.
- The Deliverable is one sentence and names no git mechanics.
- Every inlined source is fenced, labelled as data, and dated.
- No emphasis stacking, no role as a capability claim.
- Each sentence carries one action, in the active voice.
- A ticket with an open question is `status: draft`.

## Reference material

- ticket-format.md: template for one ticket body
- The eight sections: Overview, Context / Background, Specification,
  Technical Notes, Limits, Reference Material, Deliverable,
  Acceptance Criteria
- Open Questions is the ninth section. It exists only while the ticket is
  `draft`.
