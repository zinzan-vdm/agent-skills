---
name: review-pr
description: Complete code review playbook. Process, platform
  detection, output format, considerations, and convergence.
metadata:
  version: "3.1"
  author: Zinzan van der Merwe
---

# Review a Pull Request

This skill defines the complete approach for reviewing a pull
request. It handles the review process, output format,
considerations, findings, and convergence. The skill detects the
PR platform, loads the correct platform bindings, and uses them
for platform operations.

This approach uses patterns from the Claude Code team at Anthropic:
parallel finding and verification, severity tagging, convergence
rules, and project-specific guidance.

## When to use this skill

Use this skill when the user asks you to review a pull request.
Use this skill when you must evaluate code changes and submit feedback.

Do not use this skill when the user asks for a plan, a design discussion,
or implementation help. Use the relevant planning or development skills
instead.

## Platform detection

Before you start the review, detect the platform that hosts the PR.

The user gives you the PR as a URL or a reference. Check the URL to
identify the platform:

- If the URL contains "github.com", load `review-pr-gh`
- Future: if the URL contains "gitlab.com", load `review-pr-gl`
- Future: if no platform matches, ask the user which platform

Call `skill_view(name="review-pr-{platform}")` to load the platform
bindings. Read the skill content.

The platform skill has sections that define the bindings. Each
section is a heading that tells you what it provides. Look for
these binding sections:

- Fetch check status: command to get the CI check results
- Expected checks: command to decide if checks are configured
- Wait for checks: command to poll until every check passes
- Fetch merge status: command to get the PR merge state
- Sweep stale clones: command to delete old clone directories
- Resolve the merge base: command to get the merge base of the PR
  and the target branch
- Clone repository: command to fetch the head commit to a local dir
- Cleanup clone: command to delete the local directory
- Fetch PR metadata: command to get PR title, description, author
- Fetch full diff: command to get complete diff (for cycle 1)
- Fetch incremental diff: command to get diff since last review
  (for cycle 2+)
- Fetch changed files: command to list changed file paths
- Fetch commits: command to list commit messages
- Fetch previous reviews: command to get other reviewers' review
  summaries
- Fetch PR thread comments: command to get all PR discussions,
  including the agent's own comments
- Fetch PR review comments: command to get inline review comments
- Get latest commit SHA: command for the most recent commit
- Get the agent login: command for the authenticated login
- Read file from clone: command to read a file in the clone
- Search repository: command to search the whole tree
- Read guidance files: commands for AGENTS.md, REVIEW.md
- Permalink format: URL format for permanent code links
- Comment line wrapping: rule for line breaks in the comment body
- Submit comment: command to post the review as a comment

Use these bindings at the correct points in the review workflow below.
Replace the placeholders in the commands with the actual values.

If the platform skill does not support a binding, skip that step
or use a general approach.

## Review approach

Follow this sequence for every review. Use the platform bindings
from the detection step above when a step references them.

### Step 1: Preflight checks

Run these three checks before anything else. Exit the review as
soon as a check fails. Do not clone, do not read the diff, and do
not post a review. Report the reason to the user.

#### Check 1: The configured checks pass

The review runs only when every configured check passes. Use the
platform binding for Expected checks to decide if checks are
configured.

If no checks are configured, continue the review. The PR will not
receive checks. Do not wait.

If checks are configured and any check is pending or failed, wait
until every check passes. Use the platform binding for Wait for
checks. A pending check passes when it finishes. A failed check
passes when the author fixes it or re-runs it.

At the wait bound, stop the review. Report the checks that did not
pass to the user. Do not post a review.

#### Check 2: The commit is new

Do not review a commit that already has a review cycle. Read the
agent's own comments and the current HEAD SHA. Use the platform
binding for Fetch PR thread comments, the platform binding for Get
the agent login, and the platform binding for Get latest commit SHA.

If a previous comment by this agent exists for the same HEAD SHA,
stop the review. Report the existing cycle number and the SHA. Do
not re-review a commit that has not changed.

#### Check 3: No merge conflicts

The review runs only when the PR has no merge conflicts with the
target branch. Use the platform binding for Fetch merge status.

If the PR conflicts with the target branch, stop the review. Report
the conflict to the user. A conflicted diff is noisy. The author
must resolve the conflict before a review is useful.

### Step 2: Clone the repository

First delete any stale clone. A stale clone is a directory under
`/tmp/pr-review-*` older than two hours. Use the platform binding
for Sweep stale clones. This keeps /tmp clean when a review is
killed before its cleanup step.

Then clone the repository at the head commit. The clone gives you
the full file tree for all file reads and all searches.

Use the platform binding for Clone repository. Use the platform
binding for Get latest commit SHA to get the head commit.

The binding gives the clone a unique directory. Parallel reviews
do not share a directory. Store the path in `REPO_DIR`. You use it
for every file read and every search in this review. Pass it to
every subagent you spawn.

If the clone fails, stop the review. Delete the clone directory
first. Report the failure to the user. Do not post a review.

Delete the clone when the review completes or fails. Use the
platform binding for Cleanup clone.

### Step 3: Understand the change

Read the PR title and description. Identify the goal of the change.
Read the issue or spec if the PR references one. Use the platform
binding for Fetch PR metadata to get this data.

Answer these questions:

- What problem does this change solve?
- Does the change fit the system? Does it use the right interfaces,
  follow the project patterns, and match the architecture?
- Does the change break something else? Does it cause regressions
  in related features, compatibility issues, or downstream effects?
- Is the scope justified? Does the change do one thing?

### Step 4: Detect the review cycle

Before you read the diff, detect the current review cycle. This
determines which diff to fetch.

Use the platform binding for Fetch PR thread comments and the
platform binding for Get the agent login. Filter the comments on the
agent login. Find the most recent comment by this agent. Look for a
comment body that starts with `## ` followed by a digit and a keycap
emoji (️⃣).

Parse the cycle number by extracting the digits before the ️⃣
character. For example:
- `## 1️⃣ - Review cycle for abc1234` → cycle 1
- `## 1️⃣6️⃣ - Review cycle for def5678` → cycle 16

Increment the parsed number by one to get the current cycle number.

If no previous comment exists, this is cycle 1.

If a previous comment exists, parse its commit SHA from the cycle
header. Example header: `## 1️⃣ - Review cycle for abc1234`.

The SHA from the previous comment is the base for the incremental
diff. Use the platform binding for Get latest commit SHA to get the
current HEAD SHA.

Store these values:
- Cycle number: N (start at 1, increment for each review)
- Previous SHA: the SHA from the last comment (null for cycle 1)
- Current SHA: the latest commit on the PR branch

### Read PR discussions

After you detect the cycle, read all discussions on the PR. Do not
limit this to your own comments. Read all comments from all
reviewers.

Use the platform binding for Fetch PR thread comments. This gives
you the full conversation on the PR, including comments from other
human and agent reviewers.

Read every comment. Understand the context of the discussion.
Note any findings that other reviewers already identified.
The goal is to avoid duplication and to build a complete picture
of the review state for this commit.

### Step 5: Check for project guidance

Read the project guidance files before you review. These files tell
you what matters to the project and how to calibrate severity.

Look for these files in the repo root:

- `AGENTS.md`: project-level conventions, goals, and non-goals.
  A change that breaks a rule in AGENTS.md is a finding.
- `REVIEW.md`: review-specific instructions. It may redefine
  severity, cap nits, skip paths, or add project-specific checks.
- `CONTRIBUTING.md`: contribution guidelines.

Read these files from the clone. The review must follow their
instructions. Use the platform binding for Read guidance files.

### Load project context skills

In addition to repo files, load Hermes skills that give you context
about the project. These skills live in the agent environment, not
in the repo. They contain domain models, coding patterns, and
configuration documentation.

Try to load each of these skills with `skill_view(name="<skill>")`.
If a skill does not exist, skip it and continue.

- `use-domains`: domain model and architecture decisions (CONTEXT.md,
  ADRs)
- `use-patterns`: coding patterns, engineering standards, and
  conventions
- `use-config`: configuration documentation, key names, defaults

Each skill that loads successfully gives you context about the
project. Read the skill content.

Use this context to enforce the documented practices. Check the
change against the documented domain model, patterns, and config.
Report each deviation from a documented practice as a finding.
Link to the document that defines the practice.

### Step 6: Read the diff

Read the changed files in the diff. Compute the diff on the local
clone. The clone holds the head commit and the merge base commit.

If this is cycle 1, use the platform binding for Fetch full diff.
The diff is a two-dot diff from the merge base to the head commit.
This shows the changes of the PR.

If this is cycle 2 or later, use the platform binding for Fetch
incremental diff. The diff is a two-dot diff from the previous review
SHA (step 4) to the current HEAD SHA. This shows only the changes
since the last review.

Use the platform binding for Fetch changed files to get the changed
path list. Read each changed file from the clone.

Read the files in the order they appear. Do not skip files that
look simple. Simple files often hide assumptions.

For each file, ask:

- What does this change do?
- Is the intent clear from the code?
- Does the change match the expected behaviour from step 3?
- For cycle 2+: was this file changed since the last review?
  If not, skip it — it was already reviewed.

### Step 7: Evaluate each consideration

Use the considerations section below. Check every item that applies
to the change.

### Step 8: Explore related code

Read files outside the diff when you need more context. Read every
file from the clone. Use the platform binding for Read file from
clone.

Run the following actions as needed:

- Search the clone for the callers of every changed function. Use
  the platform binding for Search repository.
- Search the clone for every instance of a bug class when you find
  one instance. Tell the author to fix all instances.
- Compare the change with sibling services and modules that do the
  same job.
- Read related source files to understand the interfaces and
  contracts.
- Read test files to check test quality.
- Read config files, schema definitions, and API contracts that
  the change touches.

### Analysis depth

The quality of a review depends on how deeply you read each file.
Reading more files is not enough. Read each file with scrutiny.

**For new files (added in this PR):**
Read the full source file, not just the diff hunks. The diff shows
what changed, but the full file reveals:
- Is the variable declared before it is used? (temporal dead zone)
- Are all code paths covered? (early returns, error branches)
- Does the type signature match the codebase convention?
- Are there unused imports, dead code, or commented-out code?

**For modified files (changed in this PR):**
Read the full function or class that contains the change. The
surrounding context reveals:
- Does the change break an assumption the rest of the function
  relies on?
- Are the new error paths handled consistently with existing ones?
- Does the change respect the existing naming and typing patterns?

**For every file:**
- Read the type signatures and interfaces. Type mismatches are
  often invisible in the diff but obvious in the full file.
- Check for eslint-disable comments. They suppress checks that
  may hide real issues.
- Check import statements. New imports can reveal coupling or
  dependency concerns.

**Minimum bar for a Standard review:**
Aim for at least 3 findings across the considerations categories.
If you have fewer than 3, you did not read deeply enough. Go back
and read the full source of each new file, not just the diff.

### Step 9: Verify each finding

Do not report a finding until you verify it against the code.
A verified finding has evidence: a file and line that proves the
issue, or a test run that reproduced the failure.

For each new candidate finding:

- Check the code again. Does the finding still hold?
- Read the test files. Do the tests cover this scenario?
- If the finding is a code pattern violation, find the specific
  lines.

Drop findings that you cannot verify. A false positive costs more
time than a missed finding.

### Check previous findings

In cycle 2 and later, read the agent's previous cycle comment.
Parse each finding from the previous comment. There are three cases:

**Unresolved finding (`- [ ]`)**:
The checkbox is not ticked. The author has not addressed this
finding. Do not repeat it in the new comment. The author already
knows it exists. Repeating unresolved findings adds noise.

**Resolved and fixed (`- [x]`)**:
The checkbox is ticked and the code no longer has the issue. No
action needed. The author fixed it correctly.

**Resolved but not fixed (`- [x]`)**:
The checkbox is ticked but the code still has the issue.
This is a false resolution. The author marked it resolved but
the change did not fix the problem. Add a new finding in the
current review comment. Include a reference to the original
finding from the previous cycle.

Format the reference like this in the finding description:

```
This issue was reported in [Review Cycle 1 > Critical findings](https://github.com/<owner>/<repo>/pull/<pr-number>#issuecomment-<id>).
The checkbox was ticked but the problem remains in the code.
```

Verify each finding the author claims to have fixed. Do not
trust the checkbox alone. Check the code.

When a finding was genuinely fixed, do not mention it again.

### Other reviewers

Read all comments left by other reviewers during this cycle. Use
the platform binding for Fetch PR thread comments. Filter the
comments on the agent login to exclude the agent's own comments.

If a comment from another reviewer is unresolved (no fix was
applied to the code), verify it against the current code. If
the issue still exists, add it as a finding in your comment.
Reference the original comment as a hyperlink.

If a comment from another reviewer is resolved, verify the
resolution. If the fix is correct, skip it. If the fix is
incorrect, add a finding with a reference.

Format the reference like this:

```
This issue was identified by @aljaz-skulj in [their review comment](https://github.com/<owner>/<repo>/pull/<pr-number>#discussion_r123456).
```

There are three cases for other reviewers' findings:

**Finding already in your list**:
You identified the same issue independently. Keep your own
finding. You can reference the other reviewer as supporting
evidence, but do not create a duplicate finding.

**Finding not in your list and you agree**:
Add it as a new finding in your comment. Use the checkbox
format from FORMAT_FINDING.md. Include a hyperlink to the
original comment.

**Finding not in your list and you disagree**:
Do not add it. Do not post a comment disagreeing with the
other reviewer in your review comment. The review is a
checkpoint, not a debate. If the disagreement is critical,
mention it to the user outside the PR review comment.

The goal is to produce a single checkpoint comment that
reflects the full review state of the PR at this commit.
Include findings from all sources. Reference each source
with a hyperlink.

### Step 10: Build the review comment

Read the format files in this skill directory:

- FORMAT_REVIEW.md: template for the review comment body
- FORMAT_FINDING.md: template for a single finding

Build the comment body using the FORMAT_REVIEW.md template.
Replace each placeholder with the actual content.

For each finding block, use the FORMAT_FINDING.md template.
The finding details use a 2-space indent under the checkbox line.
Do not use more than 3 spaces of indent — GitHub treats 4+ spaces
as a code block. Do not use blank lines between the checkbox and
the details — a blank line breaks the list item.

Use the file name as the hyperlink label instead of generic text:

```
- [ ] Summary of the finding
  **__[ClamAV.ts](https://github.com/.../ClamAV.ts#L42)__**
  Description of the finding.
```

The file name tells the reader what file is affected without
needing to hover or follow the link. Do not use generic labels
like `Relevant code` or `Link`. Use the actual file name.

Do not hard-wrap the lines. Put each paragraph and each finding on
one line. The platform skill defines the wrapping rule. For GitHub,
a single newline becomes a hard line break in a comment. Use the
platform binding for Comment line wrapping.

Construct the URL using the platform binding for Permalink format.

For questions, bold the finding summary text:

```
- [ ] **{Short summary of the question}**
  **__[Relevant code]({url})__**
  {Description}
```

The description field is optional. Omit it when the finding
summary is clear enough on its own.

The Possible solution field is optional. Omit it when the
solution is obvious. Only include a solution when the fix is
complex or non-obvious.

When referencing a previous cycle comment, use a markdown
hyperlink: `[Review Cycle N > Section]({url})`. The URL
is the GitHub comment URL for that specific comment.

When referencing another reviewer's comment, use:
`[@username]({comment-url}) said: ...`

The review comment uses one comment per cycle. Do not use inline
comments.

Use the recommendation emoji:
- 🟢 Ready for merge: no critical or major findings.
  Only minor findings, pre-existing issues, or questions remain.
- 🟡 Almost there: major findings that need a fix.
- 🔴 Critical issues: findings that block merge.

Each finding uses a checkbox with a numbered, bolded prefix:

- Questions use Q-prefix: `- [ ] **Q1 - {summary}**`
- Findings use F-prefix: `- [ ] **F1 - {summary}**`

Bold the entire line: prefix, dash, and summary text.

Number findings sequentially across all severity levels, starting
with the highest severity. For example:

```
## Critical Findings
- [ ] **F1 - Pool.close() does not drain queue**
- [ ] **F2 - waitForDrain uses new Promise**

## Major findings
- [ ] **F3 - ...**
- [ ] **F4 - ...**

## Minor findings
- [ ] **F5 - ...**

## Pre-existing findings
- [ ] **F6 - ...**
```

Number questions separately from findings:

```
## Questions
- [ ] **Q1 - How does shutdown work?**
- [ ] **Q2 - Why no auth?**
```

The checkbox must use `- [ ]` (space between brackets). Do not use
`- [x]` for any finding.

Cap minor findings at five per review. Group related minor findings
into one major finding about a pattern.

### Step 11: Submit the review

Submit one comment per cycle. Use the platform binding for Submit
comment.

Submit the comment as a conversational comment. A conversational
comment is reply-able. The author can answer a finding in a thread.

Never approve or request changes. The approval decision is for the
human reviewer, not the agent.

### Step 12: Clean up

Delete the clone when the review ends. Use the platform binding
for Cleanup clone. The clone path is in `REPO_DIR`.

Clean up in every outcome:

- The review submitted.
- The review aborted.
- A preflight check stopped the review after the clone.
- A check wait stopped the review.
- A read or a search failed.

Do not leave the clone on disk. A stale clone wastes disk. Stale
clones also make it hard to tell which review owns a directory.

## What to consider

Check each item during a review.
Not every item applies to every change. Use your judgement.

### Correctness

- Does the code produce the correct output for valid inputs?
- Does the code handle edge cases: empty values, null, zero, boundaries?
- Does the code fail gracefully on invalid inputs?

### Design

- Is the code organized in a logical structure?
- Does the change follow the single responsibility principle?
- Does the change introduce unnecessary coupling?
- Does the change duplicate existing functionality?
- Does the change introduce abstractions that the problem does not need?

### Maintainability

- Are the names clear? Do variable names, function names, and type
  names reveal intent?
- Is the logic easy to follow without comments?
- Would another developer understand the code six months from now?
- Are there hardcoded values that should be constants or config?
- Is the code consistent with the surrounding code style?

### Test coverage

- Does the change include tests?
- Do the tests cover the new or changed behaviour?
- Do the tests cover the edge cases?
- Do the tests fail before the change and pass after the change?
- Are the tests readable? Do they describe the behaviour they test?
- Do the tests avoid testing implementation details?

### Performance

- Does the change introduce N+1 queries, unnecessary loops, or
  redundant computation?
- Does the change allocate memory in a hot path without need?
- Does the change add caching or batching where appropriate?

### Security

- Does the change validate user input?
- Does the change escape output for the correct context?
- Does the change use safe defaults?
- Does the change expose sensitive data in logs, URLs, or responses?
- Does the change follow the principle of least privilege?

### Error handling

- Does the change handle errors from external calls?
- Does the change fail in a way that the caller can handle?
- Does the change log useful error context without leaking secrets?
- Does the change degrade gracefully when a dependency is unavailable?

### Documentation

- Does the change update or add documentation for new behaviour?
- Does the change update API docs, README, or changelog?
- Does the change add code comments where the logic is non-obvious
  (sparingly)?

## How to gather more information

Use these techniques to deepen your understanding of the change.
The goal is to verify the diff and find hidden issues.

| Technique | When to use |
|-----------|-------------|
| Read the spec or issue | Always. Understand intent first. |
| Read a file from the clone | Always. The clone has every file. |
| Read the test file | When the diff is complex or behaviour-driven. |
| Read related source files | When the change touches interfaces or shared components. |
| Search the clone for callers | When a function signature changes. |
| Search the clone for a bug class | When you find one instance of a bug. |
| Compare with sibling services | When the change adds a service or module. |
| Check the commit history | When the PR has multiple commits. Look for refactors mixed with logic changes. |
| Check related PRs | When the change is part of a series of PRs. |
| Read config files | When the change adds or modifies configuration. |

## Review types

Choose a review intensity based on the change scope and risk.
Use the guidance below to determine the type. Each type lists
specific actions the reviewer must take.

### How to determine the type

| Condition | Type |
|-----------|------|
| Typo fix, comment, formatting, simple refactor with tests | Quick glance |
| Small feature, moderate refactor, new non-critical file | Standard |
| New service, new library, pooling, security, data handling, payment, migration, API contract change | Deep audit |

When in doubt, use Deep audit. Under-reviewing is worse than
over-reviewing.

### Quick glance

Read the diff. Check for obvious issues. Skip deep exploration.

### Standard review

Follow all twelve steps in the review approach.
Check each applicable consideration.
Read related files.

### Deep audit

Follow all twelve steps in the review approach.
Check every consideration.

**Read every new source file in full**, not just the diff hunks.
A diff shows what changed, but it does not show the full context
of the file. Critical bugs hide in code that was not changed.

For new files, read the entire file from top to bottom.
For modified files, read the full file around the changed area
(twenty lines above and below each hunk).

**Run specific checks for the change type:**

For a **new service**:
- Does the service have a Containerfile or Dockerfile?
- Does the service have configuration (config, env.example)?
- Does the service register routes correctly?
- Does the service have tests for success and error paths?
- Does the service handle startup failures gracefully?

For a **new library or utility** (e.g. Pool, Socket):
- Read the full source file from top to bottom
- Trace every error path: what happens when each call fails?
- Check for resource leaks: are acquired resources released?
- Check for promise handling: are all promises awaited or caught?
- Check for timeout handling: do operations time out?
- Check for edge cases: empty state, full state, concurrent access
- Check for shutdown: can the component be stopped cleanly?
- Read the test files: do they cover success paths and error paths?
  Are the edge cases tested? Are the tests readable?

**Use subagents for deep analysis of critical files:**
For complex new files (Pool, ClamAV, Socket, or any file over
100 lines), consider spawning a subagent to analyze that file
independently. A focused subagent produces more consistent depth
than analyzing multiple files in one pass.

Spawn one subagent per critical file. Pass the clone directory
path to every subagent. All subagents share one clone. The clone
is read-only, so the subagents do not clash.

```
delegate_task(
  goal="Read <clone-dir>/lib/system/commons/Pool.ts in full. Trace
        every error path. Check for resource leaks, promise
        handling, timeout handling, edge cases, and shutdown
        behavior. Search the clone for every caller. Report all
        findings with file and line references.",
  skills=["review-pr"]
)
```

Combine the subagent findings into the main review. Each subagent
uses the same `review-pr` skill bindings: Read file from clone,
Search repository, and Permalink format.

For a **config change**:
- Does the change update config.example or .env.example?
- Does the change update the config docs?
- Are new config keys documented with defaults and descriptions?

For an **API contract change**:
- Does the change update the schema or types?
- Does the change handle validation errors?
- Does the change update the response codes correctly?
- Are deprecated fields or endpoints handled?

For a **version bump**:
- Are all dependent packages updated?
- Does the changelog or release notes exist?

**Minimum bar:**
Do not complete a Deep audit without checking at least one item
from each consideration category (correctness, design, error
handling, security, test coverage). If you find no issues in a
category, note that explicitly in the review summary.

## How to organize findings

Group each finding by severity.

### Critical

A bug that blocks the merge. The change produces incorrect results,
introduces a security vulnerability, or breaks existing behaviour.

### Major

A significant issue that needs a fix before merge.
Poor design, missing test coverage for an important path, performance
concerns, or maintainability problems.

### Minor

A suggestion for improvement. Naming, style, small refactors, or
extracted constants.

Cap minor findings at five per review. Too many minor findings hide
the important issues. If you have more than five minor findings,
group them into one major finding about a pattern.

### Pre-existing

A bug that existed in the codebase before this pull request.
The PR author did not introduce it. The PR may have touched this
code and revealed the issue.

This bug is not part of this change scope. The author can fix it
separately or defer it to another PR.

### Question

A request for clarification. The reviewer does not understand the
intent or the reasoning behind the approach.

## Output structure

The review output uses the format from the template files in this
skill directory. Read these files before you create the output:

- FORMAT_REVIEW.md: template for the review comment body
- FORMAT_FINDING.md: template for a single finding

The review comment starts with a cycle header using an emoji for
the cycle number. The merge readiness emoji follows. An optional
untested indicator can appear after it:

```
## 1️⃣ - Review cycle for ecfcff4

**🟡 Almost there**
🧪 Appears to be untested before publishing - would crash on empty input
```

Do not add a bulleted list of critical issues after the emoji.
The full finding list is below.

### Untested code indicator

Use the 🧪 indicator when the code shows clear evidence that it
was not tested before publication. This is a serious signal. Only
use it when you are confident.

Signs that the code was not tested:

- **Would not compile**: missing imports, type errors, syntax
  errors that a build would catch immediately.
- **Would not run**: the service crashes on startup, missing
  required config, port conflicts, missing dependencies.
- **Would crash on basic input**: the happy path throws an
  unhandled error, the endpoint returns 500 for valid data.
- **Would not work as designed**: the core logic has a logical
  flaw that a single manual test would have found (e.g. a pooling
  library that never returns connections to callers, an AV scanner
  that never sends the file to ClamAV).

Do NOT use the indicator for:
- Missing edge case handling (that is a regular finding)
- Performance concerns (that is a regular finding)
- Style or naming issues (that is a minor finding)

Keep the reason short — five to ten words maximum:

```
🧪 Appears to be untested before publishing - would crash on empty input
🧪 Appears to be untested before publishing - type errors on build
🧪 Appears to be untested before publishing - missing route handler
```

The comment contains a summary of the change, a summary of
findings, questions, and findings grouped by severity. Each
finding has a checkbox for tracking.

The summary of findings uses bullet points, not blockquotes:
```
**Summary of findings:**
- **Questions** - {count}
- **Critical** - {count}
- **Major** - {count}
- **Minor** - {count}
- **Pre-existing** - {count}
```

Sections use level-2 headings:
```
## 1️⃣ - Review cycle for abc1234
## Summary
## Questions
## Critical Findings
## Major findings
## Minor findings
## Pre-existing findings
```

The recommendation emoji signals merge readiness:
- 🟢 Ready for merge
- 🟡 Almost there
- 🔴 Critical issues

The format files define the platform-agnostic structure. The
platform skill provides the link format for code references.
Do not put platform-specific link formats in this skill.

### Link to code

When a finding references a specific code section, generate a link
to that section. The link must point to a specific version of the
file so it does not break when the code changes.

Defer the link format to the platform skill. This skill only states
that the link must be stable across changes.

## Review convergence

Review cycles must converge. An agent author and an agent reviewer
can keep each other busy indefinitely. Follow these rules to make
sure each cycle is productive.

### Cycle cap

After three review cycles, tell the author to pause and reconsider
the approach instead of continued line-level fixes.

### Diff-only re-review

In cycles after the first, review only the new diff. Use the
platform binding for Fetch incremental diff. The two-dot diff runs
from the previous review commit to the head commit on the local
clone.

Files that have not changed since the last review do not need
re-evaluation. Findings from previous cycles that the author
resolved do not need to be re-checked unless the resolution
introduced new issues.

### Flag the class of bug

When you find one instance of a bug, tell the author to fix all
instances of that class. Do not list every occurrence.

### No repeats

Do not repeat findings from a previous review cycle.

- If a finding is unresolved (checkbox `- [ ]`), the author knows
  about it. Do not mention it again.
- If a finding is resolved and fixed (checkbox `- [x]`, code
  corrected), the author addressed it. Do not mention it again.
- If a finding is resolved but not fixed (checkbox `- [x]`, code
  still broken), add a new finding in this cycle. Reference the
  original finding from the previous cycle.

Track which findings were posted in each cycle. When you find a
false resolution, include the cycle reference so the author can
trace the history.

## Post-review actions

After you submit the review, do these actions:

1. Report the result to the user. Include a link to the review
   comment on the PR.
2. Mark the review ticket as completed in Beans if the review
   was part of a tracked task.
3. Note any follow-up work that the review uncovered.
4. If a previous review cycle exists and the PR has changed,
   note which cycle this is and whether convergence rules apply.

## Writing review text

Use `write-tism` flavored prose for all review text.
Do not add code comments in the review body.

## Git conventions

Use these conventions for all git operations during the review:

- Use the git identity: `Zinzan <zinzan.vandermerwe@klearium.com>`
- Use `git add <paths>` (explicit). Do not use `git add -A`.
- Use one commit per solution. Do not mix changes.
- Use `write-tism` for commit messages.

## Do not do

- Do not rewrite the code for the author.
- Do not comment on style that the project linter already enforces.
- Do not ask questions you can answer by reading the code or running
  the tests.
- Do not reject a change because you would write it differently if
  both approaches are equivalent.
- Do not leave vague feedback. Be specific. Quote the line or hunk.
- Do not use inline comments. Use one comment per review cycle.
- Do not post more than five minor findings in one review.
- Do not post findings you cannot verify against the code.
- Do not repeat findings from a previous review cycle.
- Do not blame the author for pre-existing bugs in code they did not
  write.
- Do not approve or request changes. Submit the review as a comment.
- Do not post a review summary. Post a conversational comment.
