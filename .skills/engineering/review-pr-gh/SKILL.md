---
name: review-pr-gh
description: >-
  GitHub bindings for review-pr. Provides CLI commands and
  platform-specific formats.
metadata:
  version: "3.4"
  author: Zinzan van der Merwe
---

# GitHub bindings for PR review

This skill provides GitHub-specific commands and formats for the
base `review-pr` skill. The base skill loads this skill when it
detects a GitHub PR.

## Platform detection

The base skill loads this skill when the PR URL contains
"github.com". The base skill handles all review process, output
format, and convergence logic. This skill only provides the tool
bindings.

## Requirements

Make sure the `gh` CLI is authenticated. Run `gh auth status` to
check. If the CLI is not authenticated, ask the user to authenticate
first.

## Bindings

Replace the placeholders in these commands with the actual values.
The base skill tells you when to use each binding.

### List open PRs

List the open pull requests on a repository. A sweep uses this
binding. The result feeds the review dispatch.

```bash
gh pr list --repo <owner/repo> --state open --limit 100 \
  --json number,title,url,headRefOid,baseRefName,isDraft
```

Skip a draft pull request (`isDraft` is true) unless the user asks
for it. Keep a stacked pull request. A stacked pull request bases on
a feature branch. It receives the checks its workflows trigger.

### Sweep stale clones

Delete stale review clones before you create a new one. A stale
clone is a directory under `/tmp/pr-review-*` older than two hours.
A killed review leaves a stale clone.

```bash
find /tmp -maxdepth 1 -name 'pr-review-*' -type d -mmin +120 -exec rm -rf {} + 2>/dev/null || true
```

The age limit of 120 minutes protects an active parallel review. A
running review holds a fresh directory.

### Resolve the merge base

Resolve the merge base of the pull request and the target branch. The
merge base anchors every local diff.

The base branch tip is not the merge base. The branch tip moves. The
merge base stays at the fork point.

```bash
gh api /repos/<owner>/<repo>/compare/<base-ref>...<head-sha> --jq '.merge_base_commit.sha'
```

`<base-ref>` is the target branch name from `baseRefName`. `<head-sha>`
is the head commit of the pull request.

The `--jq` filter returns one SHA. The call moves no patch text. Store
the SHA as `MERGE_BASE`.

### Clone the repository

Clone the repository at the head commit. The clone gives the
reviewer the full file tree. The reviewer reads files and searches
the tree from the clone.

Give the clone a unique directory. Two reviews must never share a
directory. Parallel reviews of the same PR must not clash. Use
`mktemp -d` to create a unique directory. The command appends a
random suffix to the prefix.

```bash
export REPO_DIR="$(mktemp -d "/tmp/pr-review-<owner>-<repo>-<pr-number>.XXXXXXXX")"
git -C "$REPO_DIR" init -q
git -C "$REPO_DIR" remote add origin https://github.com/<owner>/<repo>.git
git -C "$REPO_DIR" fetch --depth 1 origin <head-sha>
git -C "$REPO_DIR" fetch --depth 1 origin <merge-base-sha>
git -C "$REPO_DIR" checkout -q <head-sha>
```

For cycle 2 and later, also fetch the previous review commit:

```bash
git -C "$REPO_DIR" fetch --depth 1 origin <previous-review-sha>
```

Export `REPO_DIR`. The variable holds the unique path. Every later
binding uses it, and the subagents you spawn use it too.

The clone holds the head commit, the merge base, and the previous
review commit. Each fetch gets one commit at a depth of one. The fetch
is fast. A shallow clone holds no ancestry, so `git merge-base` fails.
Fetch the merge base SHA directly.

If any command fails, stop the review. Report the failure to the
user. Do not post a review.

### Cleanup the clone

Delete the clone when the review completes or when the review
fails. The clone path is in `REPO_DIR`.

```bash
rm -rf "$REPO_DIR"
```

### Fetch PR metadata

```bash
gh pr view <pr-number> --repo <owner/repo> --json title,body,author,headRefName,baseRefName,additions,deletions,files,commits,reviews,state,mergeable
```

### Fetch check status

Get the status of every check on the PR.

```bash
gh pr view <pr-number> --repo <owner/repo> --json statusCheckRollup \
  --jq '[.statusCheckRollup[] | {name: (.name // .context), status: (.status // ""), conclusion: (.conclusion // .state // "")}]'
```

A check passes with a conclusion of SUCCESS, SKIPPED, or NEUTRAL.
A check waits with a status of QUEUED or IN_PROGRESS. A check fails
with a conclusion of FAILURE, ERROR, CANCELLED, or TIMED_OUT.

### Expected checks

Decide whether checks are configured to run. Checks are configured
when one condition is true:

- The statusCheckRollup is not empty.
- A workflow in `.github/workflows` has a `pull_request` trigger.

```bash
echo -n "rollup count: "
gh pr view <pr-number> --repo <owner/repo> --json statusCheckRollup --jq '.statusCheckRollup | length'
echo "pull_request workflows:"
grep -l -E "pull_request" .github/workflows/*.y*ml 2>/dev/null || echo "  none"
```

Run the workflow check inside the clone. Do not use branch
protection for this test. A repository can run checks without
branch protection.

### Wait for checks

Wait until every configured check passes. Poll the check status.
The loop polls every 30 seconds. The loop stops after 30 minutes.

```bash
export CHECKS_PASSED=no
for i in $(seq 1 60); do
  BLOCKING=$(gh pr view <pr-number> --repo <owner/repo> --json statusCheckRollup \
    --jq '[.statusCheckRollup[] | {status: (.status // ""), conclusion: (.conclusion // .state // "")} | select((.status == "QUEUED" or .status == "IN_PROGRESS") or (.conclusion != "SUCCESS" and .conclusion != "SKIPPED" and .conclusion != "NEUTRAL"))] | length')
  if [ "$BLOCKING" = "0" ]; then CHECKS_PASSED=yes; break; fi
  sleep 30
done
echo "checks passed: $CHECKS_PASSED"
```

A pending check passes when it finishes. A failed check passes when
the author pushes a fix or re-runs the check.

At the bound, stop the review. Report the checks that did not pass.
Do not post a review.

### Fetch merge status

Get the merge status of the PR. The review runs only when the PR
has no merge conflicts with the target branch.

```bash
gh pr view <pr-number> --repo <owner/repo> --json mergeable,mergeStateStatus
```

A `mergeable` value of `CONFLICTING` means the PR conflicts with
the target branch. A `mergeStateStatus` of `DIRTY` matches.

GitHub computes mergeability on demand. The first call may return
`UNKNOWN`. Retry until the value is known:

```bash
for i in 1 2 3 4 5; do
  MERGEABLE=$(gh pr view <pr-number> --repo <owner/repo> --json mergeable --jq '.mergeable')
  [ "$MERGEABLE" != "UNKNOWN" ] && break
  sleep 2
done
echo "$MERGEABLE"
```

A `mergeable` value of `MERGEABLE` means the PR has no conflicts.

A `mergeStateStatus` of `BLOCKED` is not a conflict. `BLOCKED` means
a branch protection rule blocks the merge. The review still runs.

### Fetch full diff (cycle 1)

Compute the cycle 1 diff on the local clone. The diff is the two-dot
diff from the merge base to the head commit.

A two-dot diff compares two trees. It needs both commit objects. It
does not need an ancestor path in the clone.

```bash
git -C "$REPO_DIR" diff --name-status <merge-base-sha> <head-sha>
```

Read each changed file from the clone.

The platform diff is a fallback. Use it only when the clone is
unusable.

```bash
gh pr diff <pr-number> --repo <owner/repo>
```

### Fetch changed files

List the changed paths on the local clone.

```bash
git -C "$REPO_DIR" diff --name-only <merge-base-sha> <head-sha>
```

For cycle 2 and later, pass `<previous-review-sha>` as the base.

The platform list is a fallback.

```bash
gh pr view <pr-number> --repo <owner/repo> --json files --jq '.files[].path'
```

### Fetch commits

```bash
gh pr view <pr-number> --repo <owner/repo> --json commits --jq '.commits[] | "\(.oid[:7]) \(.messageHeadline)"'
```

### Fetch previous reviews

Get the review summaries on the PR. Use this for other reviewers'
review summaries only. The agent posts conversational comments, not
review summaries. Cycle detection reads the thread comments.

```bash
gh pr view <pr-number> --repo <owner/repo> --json reviews --jq '.reviews[] | {author: .author.login, body, submittedAt, state}'
```

### Get latest commit SHA

```bash
gh pr view <pr-number> --repo <owner/repo> --json commits --jq '.commits[-1].oid'
```

### Get the agent login

Get the login of the authenticated agent. Use it to filter the
thread comments for the agent's own cycles.

```bash
gh api /user --jq '.login'
```

### Fetch PR thread comments

Get all conversational comments on the PR. This includes the agent's
own comments and threaded discussions between the author and other
reviewers. The agent posts its review as a conversational comment.
Cycle detection reads this endpoint.

```bash
gh api /repos/<owner>/<repo>/issues/<pr-number>/comments --jq '.[] | {author: .user.login, body, url: .html_url, id: .id, createdAt: .created_at}'
```

Filter the comments on the agent login to find the agent's own
cycles.

### Fetch one comment

Get one issue comment by ID. Use this binding to verify a posted
review comment, and to read a review result from a comment.

```bash
gh api /repos/<owner>/<repo>/issues/comments/<comment-id> \
  --jq '{author: .user.login, body, url: .html_url, id: .id, created_at: .created_at}'
```

### Fetch PR review comments

Get all inline review comments on the PR. These are comments left
on specific lines of the diff during a review.

```bash
gh api /repos/<owner>/<repo>/pulls/<pr-number>/comments --jq '.[] | {author: .user.login, body, url: .html_url, path: .path, line: .line, createdAt: .created_at}'
```

### Fetch incremental diff (cycle 2+)

Compute the cycle 2 and later diff on the local clone. The diff is the
two-dot diff from the previous review commit to the head commit.

```bash
git -C "$REPO_DIR" diff --name-status <previous-review-sha> <head-sha>
```

The previous review SHA comes from the previous cycle comment.

The platform compare call is a fallback. Use it only when the clone
is unusable.

```bash
gh api /repos/<owner>/<repo>/compare/<prev-sha>...<head-sha> --jq '.files[] | select(.patch != null) | {filename: .filename, status: .status, patch: .patch}'
```

### Read a file from the clone

Read a file from the clone. Use the clone directory from the clone
binding. Set `REPO_DIR` to that path.

Read a line range:

```bash
sed -n '<start>,<end>p' "$REPO_DIR/<file-path>"
```

Read a whole file when the file is small:

```bash
cat "$REPO_DIR/<file-path>"
```

Read every file from the clone. Do not read files through the
GitHub API. The clone has every file.

### Search the repository

Search the whole tree from the clone. Use this to find related
code, the callers of a function, and every instance of a bug class.

```bash
grep -rn "<pattern>" "$REPO_DIR" --include="<glob>"
```

Replace `<glob>` with the file type, for example `*.ts`. Omit
`--include` to search every file.

### Read guidance files

Read the guidance files from the clone when they exist:

```bash
cat "$REPO_DIR/AGENTS.md" 2>/dev/null || echo "no AGENTS.md"
cat "$REPO_DIR/REVIEW.md" 2>/dev/null || echo "no REVIEW.md"
cat "$REPO_DIR/CONTRIBUTING.md" 2>/dev/null || echo "no CONTRIBUTING.md"
```

### Permalink format

Generate a permanent link to a specific code section at a specific
commit:

```
https://github.com/<owner>/<repo>/blob/<commit-sha>/<file-path>#L<start>-L<end>
```

For example:

```
https://github.com/my-org/my-repo/blob/abc1234def5678/src/api/handler.ts#L42-L56
```

Use the full commit SHA. A link to a branch breaks when the branch
changes. A link to a commit SHA is permanent. The link uses the
commit SHA from GitHub, not the local clone path.

### Comment line wrapping

Do not hard-wrap the comment body. GitHub renders a single newline
as a hard line break inside a comment. A hard-wrapped paragraph
shows ragged breaks mid-sentence. The text compresses against the
left margin.

Write each paragraph and each description on one line. Let GitHub
reflow the text to the full width. A long line is correct. Do not
split it.

The line breaks in the finding template are intentional. Keep the
break between the checkbox line, the link line, and the description
line.

Verify the render before you submit:

```bash
gh api /markdown --method POST -f mode=gfm -f text="<body>"
```

Check the output. A `<br>` inside a paragraph means a wrapped line.
Remove the wrap and check again. The `<br>` between a finding line
and its description is expected.

### Submit comment

Post the review as a conversational comment. Use the issue comments
endpoint. A conversational comment is reply-able. The author can
answer a finding in a thread. A conversational comment counts in
the pull request list. A review summary is not reply-able and does
not count.

Write the body to a file first. This avoids shell quoting problems
with the markdown body.

```bash
gh pr comment <pr-number> --repo <owner/repo> --body-file <body-file>
```

Or post with the API:

```bash
gh api /repos/<owner>/<repo>/issues/<pr-number>/comments -f body="$(cat <body-file>)"
```

Do not use `gh pr review`. That command posts a review summary.
Never use `--approve` or `--request-changes`. The base skill defines
the comment body format.

### Save raw diff

```bash
git -C "$REPO_DIR" diff <merge-base-sha> <head-sha> > /tmp/pr-<pr-number>-diff.txt
```

The platform diff is a fallback.

```bash
gh pr diff <pr-number> --repo <owner/repo> > /tmp/pr-<pr-number>-diff.txt
```
