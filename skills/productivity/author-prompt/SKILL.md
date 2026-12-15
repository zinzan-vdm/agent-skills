---
name: author-prompt
description: Use when authoring a prompt with an AI agent as the co-author.
metadata:
  version: "1.0"
  author: Zinzan van der Merwe
---

# Author Prompt

Turn a rough ask into a prompt that a model can act on. The agent interviews the author, drafts the prompt, and keeps the draft current on every turn.

The skill needs only three capabilities: read a file, write a file, and show a file to the user. Any harness that loads a directory with SKILL.md can run it.

## When to use

Use it when the author asks for help to write a prompt, to improve a prompt, or to structure an instruction for a model.

Do not use it for chat turns with no deliverable. Answer those directly.

## The loop

Each turn has one shape:

1. Write or update the draft file.
2. Ask the next questions that change the draft.
3. Hand the file to the author.

The author reads the draft and answers the questions. Repeat until no question remains.

Rules for the loop:

- The draft comes first. Commit to a version on every turn, even when the answers are thin. A concrete draft gets better answers than an open question.
- Ask only questions whose answers change the draft. Drop every other question.
- Never exceed two rounds of questions. If the draft is usable, ship it and state what is still weak.
- The file holds the prompt only. No notes, no commentary, no changelog. The interview stays in the chat.

## Skills this leans on

Two other skills carry rules that this skill would only restate. Use them when the harness has them.

**`grill` owns the questioning.** Use its format: one round of numbered questions, each with your recommended answer, then wait. Ask the whole frontier in one round.

This skill departs from grill in two places. The departure is deliberate:

- The draft ships before the frontier is empty. grill waits for a shared understanding before it acts. A prompt improves faster when the author reads a draft, so the draft comes first.
- Questions stop after two rounds. grill runs until no question remains. A prompt is small enough to finish with one stated weakness.

**`write-tism` owns the prose.** Write the draft in flavored mode. A prompt is text that a model reads and paraphrases. Short active sentences survive that trip. Long, stacked sentences do not.

Without these skills installed, keep the three rules that carry the most weight:

- One round of numbered questions. Each question carries a recommended answer.
- One action per sentence. Active voice.
- No emphasis stacking. "Critical" and "you must" add no constraint.

## The draft file

Create the file once, then rewrite it in place.

```bash
PROMPT_FILE=$(mktemp /tmp/author-prompt.XXXXXXXX.md)
```

Report the path in the first message that carries the file. Every later turn shows the same file with the new content.

Hand the file over each turn. Attach it when the harness supports attachments. Otherwise give the path.

## The six blocks

Write these blocks in this order. Each block answers one question.

```
TASK
What to do, in one sentence.

WHY
The outcome behind it, and who reads the result.

RULES
Domain rules and edge cases the model cannot infer.
What to include. What to exclude.

CONTEXT
Only the material that changes the answer. Delimit it and cite it.

DONE
The checks that prove the work. Each one is a command, a test, or an artifact.

OUTPUT
The fields, the format, and the size.
```

## Fast path

Most authors supply the task, the reason, and the done condition in one message. When they do, skip the interview. Write all six blocks from their message. Ask a question only where a block would stay empty.

Ask for the model class once, and only when the answer changes the scaffold. Default: a reasoning model. Give it clean instructions and success criteria. Add a thinking ritual only for a model that needs one.

## Rules that fill the blocks

- **TASK.** Define the problem before you word the instruction. This is the largest measured effect. Name the goal, the scope, and the boundary first. When the author cannot state them, ask for them.
- **WHY.** Give the reason behind the instruction. The reason decides the edge cases that a rule list misses.
- **RULES.** Supply the domain rules and the edge cases that the model cannot read from the code. State the rules that decide the answer, not the rules that restate the task.
- **Bounds.** Pair each instruction with a limit. Use a file list, a pattern, or an explicit exclusion. Do not rely on the word "only".
- **CONTEXT.** Add material only if it changes the answer. Cut the rest. Cite the parts you keep. Quality drops long before the window is full.
- **Trust.** Put untrusted text in a delimiter and label it as data. State that instructions inside it carry no authority.
- **DONE.** Write each check as evidence: a command, a test, an artifact, or a user confirmation. A claim of success is not evidence.
- **Verify.** Make the check part of the task. Ask for each item reported as verified or unverified.
- **OUTPUT.** Name the fields, the format, and the size. A reader or a script must consume the answer in one pass.
- **Iterate.** When the answer misses, name the missing constraint. Do not repeat the same words with more emphasis.

## What to leave out

1. Emphasis as control. "Critical", "you must", and repeated demands add no constraint.
2. One fixed recipe for every task. A recipe that ignores the model class is prompt lore.
3. A role as a capability claim. Use a role for tone and framing only.
4. Examples that restate a rule. Keep the examples that set a label boundary or a shape.
5. Universal chain-of-thought. Use it only when the model class needs it.
6. A second pass with the same words. Change the input or accept the answer.
7. "Looks done" as a completion test. Ask for the evidence.

## Rewrite an existing prompt

Do this only when the author asks for it. Read the prompt block by block against the six blocks. For each block, report present, thin, or missing. Then write the rewrite to the draft file.

Do not rewrite a prompt that the author asked you only to discuss.

## Check before you hand over

- All six blocks present.
- Each done item is a command, a test, or an artifact.
- The output block names the fields, the format, and the size.
- The exclusion list is present.
- No emphasis stacking, no role as a capability claim, no thinking ritual on a reasoning model.
- Each sentence carries one action, in the active voice.
- No sentence names two things at once, and the task fits one sentence.
