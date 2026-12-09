---
name: review-sweep-prs
description: >-
  Sweep one or more repositories and dispatch a review-pr review for
  each open pull request. Report the outcomes to the caller.
metadata:
  version: "1.5"
  author: Zinzan van der Merwe
---

# Sweep repositories and review every open pull request

This skill sweeps one or more repositories. It finds the open pull
requests. It dispatches one review for each pull request. It reports the
outcome to the caller.

This skill does not post to a chat platform. It holds no chat platform
code. It does not resolve a channel. The parent writes no chat platform
message. The parent starts no chat platform call. A report is a
separate skill. The user names a companion skill for the report.

## When to use this skill

Use this skill when the user asks for a sweep of one or more
repositories. Use it when the user asks for a review of every open pull
request on a repository.

Do not use this skill for a single pull request that the user names. Use
`review-pr` alone for that case.

Do not use this skill to post a report. Use a companion skill for that
case. See the companion skills section.

## Parameters

- `REPOS`: one repository or a list of repositories in `owner/name`
  form. Example: `klearium/mono-tomorrowland`. Example list:
  `klearium/mono-tomorrowland,klearium/pnp-portal`.
- `MAX_AGENTS`: the maximum number of review subagents that run at the
  same time. Default 3. The user can give a larger or a smaller value.
  This is bounded by `delegation.max_concurrent_children` in
  `config.yaml` (default 3). A larger `MAX_AGENTS` is silently capped at
  that value, so raise it too:
  `hermes config set delegation.max_concurrent_children <N>`.

## Prepare

1. Read `REPOS` and `MAX_AGENTS` from the user request. Use 3 for
   `MAX_AGENTS` when the user gives no value.
2. Detect the platform for each repository. Use the same rule as
   `review-pr`. A `github.com` repository loads the `review-pr-gh`
   bindings. Call `skill_view(name="review-pr-gh")` and read the
   bindings.
3. Check that the review tool is ready. Follow the requirements section
   of the platform bindings.

## The sweep

Run the steps in this order for one repository. Run the whole sequence
for one repository before you start the next repository.

1. List the open pull requests. Use the platform binding
   `List open PRs`.
2. Select the pull requests to review.
   - Skip a draft pull request. Review a draft only when the user asks
     for it.
   - Keep a stacked pull request. A stacked pull request bases on a
     feature branch, not the target branch. The checks may still
     run. Note the base branch in the outcome.
3. Dispatch one review subagent for each selected pull request. Use the
   prompt template below. Run at most `MAX_AGENTS` subagents at the same
   time. Queue the remaining reviews. Start the next review when an
   agent finishes.
4. Collect the outcome from each subagent.
5. Report the outcome of every review to the caller.

## Concurrency

The skill runs at most `MAX_AGENTS` review subagents at the same time.
A review agent serves one review. When the pull request count is larger
than `MAX_AGENTS`, the skill queues the remaining reviews. The skill
starts the next queued review when an agent finishes.

## Gates

This skill does not check gates. The `review-pr` skill owns every gate.
A review subagent runs the `review-pr` preflight checks. A subagent
aborts with a reason when a gate stops the review. The skill records the
abort reason in the outcome.

Do not pre-filter a pull request for a failed check. Do not pre-filter a
pull request for a merge conflict. Do not skip a pull request whose
commit already has a review. The review subagent handles every case and
reports the reason.

## Companion skills

The user can name one or more companion skills with the sweep. A
companion skill adds work to each review. A report skill is one
example.

When the user names a companion skill:

1. Load the skill. Read its companion section.
2. Append the declared subagent prompt fragment to the review agent
   prompt.
3. Pass the declared parameters to the review agent.
4. Run the steps the skill declares for the sweep.

The sweep holds no chat platform code. The companion skill holds the
platform knowledge. The sweep names no chat platform.

## Review agent prompt template

Give this prompt to each review subagent. Replace the pull request URL.
Append the subagent prompt fragment from each companion skill. Replace
each companion parameter.

```
Review this PR: {url to pr}

Do a deep analysis. Assume that the functionality is mission critical,
so everything must be perfect.

STRICTLY ADHERE to the following skills:
- `review-pr` as the guideline to review
- `write-tism` as a writing system for the review

If the skills indicate the PR is not ready for your review, then
terminate the review with the reason.

{companion subagent prompt fragment}
```

Pass the skill list `["review-pr", "write-tism"]` plus every companion
skill to the subagent. Pass the companion parameters.

The subagent reports these fields: the abort status, the readiness, the
finding counts, the comment URL, and a note for a human. A guard that
stops the review is a correct result. The subagent reports the guard
reason.

## Outcome

Report one outcome for each pull request. The outcome holds:

- The pull request URL.
- The review result: the readiness, or the abort reason.
- The comment URL for a posted review.

A review that a gate stopped is a correct result. Do not treat it as an
error. Report the gate reason.

## Commands

List the open pull requests with the `review-pr-gh` binding:

```bash
gh pr list --repo <owner/repo> --state open --limit 100 \
  --json number,title,url,headRefOid,baseRefName,isDraft
```

Replace `<owner/repo>` with a value from `REPOS`.

## Check the result

- Every repository in `REPOS` got a sweep.
- Every open, non-draft pull request got one review.
- The running subagent count never exceeded `MAX_AGENTS`.
- Every pull request has one outcome in the report.
- A pull request that a gate stopped has the gate reason in the outcome.
- The parent wrote no chat platform message.

## Pitfalls

| Issue | Cause | Fix |
|-------|-------|-----|
| A draft pull request got a review | the draft filter was skipped | skip an `isDraft` pull request |
| Too many agents ran | `MAX_AGENTS` was ignored | cap the running subagents at `MAX_AGENTS` |
| Fewer agents ran than `MAX_AGENTS` | `delegation.max_concurrent_children` is lower than `MAX_AGENTS` | raise it: `hermes config set delegation.max_concurrent_children <N>` |
| A review subagent dies mid-review | hit `delegation.child_timeout_seconds` (default 600) | raise it, or accept the abort and report it |
| A review subagent times out while it waits for checks | the `Wait for checks` binding polls for 30 minutes, above `delegation.child_timeout_seconds` (900s). A PR with failing checks never passes, so the child dies at the timeout | the gate outcome is still correct. The agent sets the blocked reaction and posts the abort note before the wait. Accept the timeout and report the gate reason `checks have not passed` |
| `delegate_task` itself times out and the sweep loops ("failed 3 times this turn") | `delegate_task` runs as a SEQUENTIAL tool, so its deadline is `timeouts.tools.sequential_call` (default 420s) — BELOW the 600s child timeout. Any review longer than the deadline makes the call fail, the sweep retries, and no result is ever collected | raise the deadline above the child timeout: `hermes config set timeouts.tools.sequential_call 660`, or lower `delegation.child_timeout_seconds` below it |
| A sweep runs far longer than its cadence | subagents retrying/hitting timeouts, and the job's fires are SKIPPED while a run is live ("already running") — so the effective cadence is back-to-back sweeps | fix the timeout mismatch above; expect runs of 6-40 min for a 13-PR repo |
| A sweep ends `failed` with `Response remained truncated after N continuation attempts` and writes no review | the review write-up exceeded the model's max output tokens; the client auto-continued and gave up after N attempts | keep the write-up tight (write-tism), or raise the model's output cap. A very large PR is the usual trigger. A no-op PR can also trigger it when the agent writes a long report. Fix: re-dispatch that one PR with an explicit cap in the prompt, for example `Keep your final report UNDER 150 words. This is a hard limit.` A capped re-dispatch finishes in about 12 seconds |
| A sweep ends `failed` with `Non-streaming API call timed out after 150s with no response (threshold: 150s)` | CRON turns route onto `direct_api_call` (NON-streaming). The non-stream stale watchdog uses an implicit 90s base, and at >50k context tokens only raises it to `max(base, 150)` = 150s. A reasoning-heavy response on a big PR needs longer, so Hermes kills the call, retries 3x, and the run dies. Interactive chat streams instead (180s base, 240-300s at large context) which is why only cron/delegated work hits this | set an EXPLICIT provider budget: `hermes config set providers.<provider>.stale_timeout_seconds 600`. Explicit config becomes the base AND is exempt from the run-budget cap. The runtime provider id for a user-defined provider is `custom` (read the `Provider:` line in the system prompt), so the key is often `providers.custom.stale_timeout_seconds`. Verify the resolver returns the value: `get_provider_stale_timeout('<id>', '<model>')` |
| A sweep looks catastrophic in the ledger but the reviews did publish | by design. The review subagent owns its own message, so the reviews publish even when the parent sweep dies later. The parent only owes the caller summary | check the review comment on each pull request before declaring the run a total loss |
| A stacked pull request looks broken | the base branch is not the target branch | expected. Review it and note the base branch. The checks may still run |
| A review stopped with no result | a `review-pr` gate aborted it | record the gate reason. Do not retry |
| A duplicate review | the sweep pre-filtered a reviewed commit | do not pre-filter. Let `review-pr` decide |
| A review agent runs past the dispatch timeout | the dispatch tool caps a call at 420s and runs subagents synchronously in a cron session | dispatch at most `MAX_AGENTS` agents per call. Keep each prompt tight. A no-op agent finishes in under a minute. A full review takes about four minutes |

## Skill changes

This skill lives in two places.

- The repo copy is the source of truth:
  `/root/skills-code-review/skills/code-review/review-sweep-prs/SKILL.md`
- The installed copy is the live copy:
  `/root/.hermes/skills/code-review/review-sweep-prs/SKILL.md`

Change the repo copy first. Then overwrite the installed copy with the
repo copy. Then check the two copies with `md5sum`. Then commit the repo
change and push it.

A change to the installed copy alone is lost. A later sync overwrites
it.

## Do not do

- Do not post to a chat platform. Use a companion skill.
- Do not resolve a chat channel or a channel name.
- Do not add a reaction to a message.
- Do not check gates or pre-filter a pull request.
- Do not review a single named pull request with this skill. Use
  `review-pr`.
- Do not exceed `MAX_AGENTS` running subagents.
