---
name: review-pr-slack-comms
description: >-
  Slack bindings for review-pr. Report PR review results to a Slack
  channel and format the messages.
metadata:
  version: "2.7"
  author: Zinzan van der Merwe
---

# Report PR review results to a Slack channel

This skill manages the Slack message for one `review-pr` review. It
creates one message for the pull request. It sets a reaction on the
message. It posts the review summary in the thread.

The skill writes one message for each pull request. The skill writes
no message about a run, a sweep, or a batch of reviews.

This skill is a bindings skill, like `review-pr-gh`. It holds the Slack
integration it needs. It does not depend on the `slack-api-access`
skill.

This skill is a self-injecting companion to a sweep. The user names it
to a sweep. The sweep passes the subagent prompt fragment to each
review agent. The review agent owns the Slack message for its pull
request.

## When to use this skill

Use this skill in one case. The user names this skill to a sweep. The
review agent uses the skill for the Slack message of its own pull
request.

Do not use this skill to review a pull request. Use `review-pr` for that
case. Do not use this skill to sweep repositories. Use
`review-sweep-prs` for that case.

## Parameters

- `CHANNEL`: the target Slack channel. A channel ID is best. A channel
  name also works. Resolve a name to an ID before you post.
- `TOKEN`: read `SLACK_BOT_TOKEN` from `/root/.hermes/.env`. When the
  user gives a token, use that token for this run. Do not write it to
  disk.

## Slack integration

Each call goes to `https://slack.com/api/<method>` with the bot token in
the `Authorization` header. Use the bot token (`xoxb-`). An app token
(`xapp-`) cannot read or send.

Send the arguments of a read method as query parameters or as a form
body. Slack ignores a JSON body on a read method. The method then
returns the default result without an error.

| Task | Method |
|------|--------|
| Resolve a channel name | `conversations.list` |
| Read the channel messages | `conversations.history` |
| Post a message | `chat.postMessage` |
| Post a thread reply | `chat.postMessage` with `thread_ts` |
| Add a reaction | `reactions.add` |
| Remove a reaction | `reactions.remove` |
| Read a thread | `conversations.replies` |
| Fix a posted message | `chat.update` |

### Resolve the channel

Use the channel ID when the user gives one.

When the user gives a name, resolve the name with these steps.

1. List the channels with the types `public_channel` and
   `private_channel`. Use the command below.
2. Follow the `next_cursor` value to the last page. A single call
   returns a part of the list.
3. Match the channel name against the full list.

Use query encoding or form encoding for the list call. Slack ignores a
JSON body on this method. The method then returns the default public
list.

The bot sees a private channel only when the bot is a member. When the
name is absent from the full list, report that the bot is not a member
of the private channel. Report the name to the user. Do not guess.

## Companion to a sweep

This skill is a self-injecting companion. The user names it to a
sweep. The sweep loads the skill. The sweep appends the subagent prompt
fragment below to each review agent prompt. The sweep passes the
`CHANNEL` parameter.

The review agent runs the gates. The agent knows the reason for every
outcome. The agent owns the Slack message for its pull request. One
writer owns one message. The agent is the writer.

### The subagent prompt fragment

Append this text to the review agent prompt. Replace `{CHANNEL}`.

```
Manage the Slack message for this pull request. Load the
`review-pr-slack-comms` skill. The channel is {CHANNEL}.

1. After the gates pass, make sure the pull request message exists in
   the channel. Add the `eyes` reaction.
2. After the review, swap `eyes` for the readiness reaction. Post the
   summary in the thread.
3. On a gate abort, set the blocked reaction and post the abort note.
```

### The comms lifecycle

1. The agent makes sure the pull request message exists in the channel.
   The agent searches the channel history for `REPO/pull/NUMBER`.
2. After the gates pass, the agent adds `eyes`.
3. After the review, the agent swaps `eyes` for the readiness reaction
   and posts the summary in the thread.
4. On a gate abort, the agent sets the blocked reaction and posts the
   abort note. One abort reason is a no-op. See the no-op reason
   section.

The agent never approves and never requests changes.

## One message for each pull request

Each pull request gets one message in the channel. The message holds the
pull request URL.

```
PR for {2-5 word summary}:
{url-to-PR}
```

Keep the newline. Find the message with one lookup. The lookup stops at
the first match. Post the message when the channel has no message for
the pull request. Use the `ts` of the new message as `MSG_TS`.

Compare `REPO/pull/NUMBER`, not the full URL. Slack rewrites the link.

### The one lookup

Find the pull request message with these steps.

1. Read the channel history from the newest message.
2. Stop at the first message whose text holds `REPO/pull/NUMBER`.
3. Keep the `ts` of that message as `MSG_TS`.

The lookup makes one history call when the match is in the first page.
The lookup follows the cursor only until the match.

### The one thread read

Read the thread for `MSG_TS` with `conversations.replies`. Read no other
thread.

### The stop rules

- Do not use the session history.
- Do not read another pull request's message or thread.
- Do not read the channel again after the first match.
- Do not use Slack as review context. The pull request holds the
  discussion.

## The reaction rule

The message holds at most one reaction.

- `eyes` while the review runs.
- The readiness reaction after the review. Use `red_circle` for
  critical findings, `large_yellow_circle` for major findings, and
  `large_green_circle` for ready.
- A blocked review shows `no_entry`. The abort note carries the reason.
- Remove the old reaction before you add the new one. Never leave two.
- A skipped pull request keeps its current reaction.

A reaction name is a Slack shortcode. Slack does not accept a Unicode
glyph in a reaction name. Use the shortcode names above.

The readiness reaction comes from the readiness line in the review
comment. The colour is the readiness of the latest review. A pull
request that converges shows red, then yellow, then green.

## The summary message

Post the summary as a thread reply. Use `thread_ts` = `MSG_TS`. Build
the text with this shape. Keep the blank lines.

```
*<{comment-url}|Review published - Cycle {n}>*

*{readiness emoji} {readiness label}*

{🧪 line from the review body, exact}

*Summary of findings:*
- *Questions* - {n}
- *Critical* - {n}
- *Major* - {n}
- *Minor* - {n}
- *Pre-existing* - {n}
```

The readiness emoji is the Unicode glyph: 🟢, 🟡, or 🔴. Use the glyph
in the message text. The reaction uses the shortcode name.

The readiness label is one of `Critical issues`, `Almost there`, and
`Ready for merge`. Omit the `🧪` line only when the review body has no
such line.

Use a bullet list for the counts. Each count goes on its own line.

## Slack formatting rules

Slack does not render GitHub markdown. Use Slack mrkdwn.

- Bold: `*text*`. Not `**text**`.
- Link: `<https://url|label>`. Not `[label](https://url)`.
- The heading is the link. Make the whole heading clickable.

## The gate abort note

A review can stop on a gate. The message records the block. The author
sees why the pull request has no review.

Post this text as a thread reply.

```
{SHA7} can't be reviewed - {reason}
```

`SHA7` is the first seven characters of the head commit SHA. Use one of
these reasons. Do not write your own reason.

- `checks have not passed`
- `merge conflict with the base branch`
- `already reviewed at this commit`

The first two reasons are real blocks. The last reason is a no-op.

The note is the record for that commit. Do not post a second note for
the same `SHA7`. Search the thread for `SHA7` and the text `can't be
reviewed` before you post. Remove `eyes` and add `no_entry`. A blocked
pull request does not get a readiness emoji.

### The no-op reason

| Reason | Action |
|---|---|
| `checks have not passed` | Set `no_entry`, post the note |
| `merge conflict with the base branch` | Set `no_entry`, post the note |
| `already reviewed at this commit` | No note. Set the readiness reaction of the published review |

On the `already reviewed at this commit` reason, the agent posts no
note. The agent does not set `no_entry`. The agent makes sure the
message holds the readiness reaction of the published review. Remove a
stale `no_entry` or a stale readiness reaction when the message holds
one. The message holds one reaction.

The agent removes `eyes` if `eyes` is present. The target state is the
readiness reaction of the published review.

A review stopped on this reason did not change the commit. The message
and the thread already show the published review.

## Catch up an existing review

A pull request can have a review comment and no Slack summary. The skill
adds the missing summary. The skill does not review the pull request
again. The skill never dispatches a review agent.

1. Read the latest review comment. Get the cycle number, the readiness
   line, the `🧪` line, the counts, and the comment URL.
2. Read the thread. Search for the comment URL or the text `Review
   published - Cycle N`.
3. When the thread holds the summary, stop.
4. Remove the old reaction. Add the readiness emoji.
5. Post the summary as a thread reply.

## Read the review result

Read the review result from the agent comment on the pull request. Use
the `review-pr-gh` bindings `Fetch PR thread comments` and `Fetch one
comment`. Take the readiness line, the `🧪` line, the counts, and the
comment URL from the comment body. Copy the `🧪` line exactly. Do not
paraphrase the note.

In the companion case, the review agent holds the result. The agent
does not read the result from the pull request.

## Commands

Resolve a channel name. The script follows the cursor to the last page.

```bash
python3 - <<'EOF'
import json, subprocess, os, urllib.parse
tok = os.popen("grep -oE '^SLACK_BOT_TOKEN=.*' /root/.hermes/.env | cut -d= -f2").read().strip()
name, cur = "CHANNEL_NAME", None
while True:
    p = {"types": "public_channel,private_channel", "limit": 1000}
    if cur:
        p["cursor"] = cur
    url = "https://slack.com/api/conversations.list?" + urllib.parse.urlencode(p)
    d = json.loads(subprocess.run(["curl", "-s", url,
      "-H", f"Authorization: Bearer {tok}"], capture_output=True, text=True).stdout)
    for c in d.get("channels", []):
        if c.get("name") == name:
            print("found", c["id"], "is_member", c.get("is_member"))
    cur = (d.get("response_metadata") or {}).get("next_cursor")
    if not cur:
        break
EOF
```

Find the pull request message in the channel. The lookup stops at the
first match. The lookup follows the cursor only until the match.

```bash
python3 - <<'EOF'
import json, subprocess, os
tok = os.popen("grep -oE '^SLACK_BOT_TOKEN=.*' /root/.hermes/.env | cut -d= -f2").read().strip()
cur = ""
while True:
    body = "channel=CHANNEL&limit=200" + (f"&cursor={cur}" if cur else "")
    d = json.loads(subprocess.run(["curl", "-s", "-X", "POST",
      "https://slack.com/api/conversations.history", "-H", f"Authorization: Bearer {tok}",
      "-d", body], capture_output=True, text=True).stdout)
    hit = next((m for m in d.get("messages", [])
                if "REPO/pull/NUMBER" in (m.get("text") or "")), None)
    if hit:
        print(hit["ts"])
        break
    cur = (d.get("response_metadata") or {}).get("next_cursor")
    if not cur:
        print("no message for REPO/pull/NUMBER")
        break
EOF
```

Post the message or the thread reply. Set `thread_ts` only for a reply.

```bash
python3 - <<'EOF'
import json, subprocess, os
tok = os.popen("grep -oE '^SLACK_BOT_TOKEN=.*' /root/.hermes/.env | cut -d= -f2").read().strip()
p = json.dumps({"channel": CHANNEL, "thread_ts": MSG_TS, "text": "..."})
d = json.loads(subprocess.run(["curl", "-s", "-X", "POST",
  "https://slack.com/api/chat.postMessage", "-H", f"Authorization: Bearer {tok}",
  "-H", "Content-Type: application/json", "-d", p],
  capture_output=True, text=True).stdout)
print(d.get("ok"), d.get("error"), d.get("ts"))
EOF
```

Swap the reaction:

```bash
curl -s -X POST https://slack.com/api/reactions.remove \
  -H "Authorization: Bearer $TOK" -H "Content-Type: application/json" \
  -d '{"channel":"CHANNEL","timestamp":"MSG_TS","name":"eyes"}'
curl -s -X POST https://slack.com/api/reactions.add \
  -H "Authorization: Bearer $TOK" -H "Content-Type: application/json" \
  -d '{"channel":"CHANNEL","timestamp":"MSG_TS","name":"red_circle"}'
```

Fix a posted message with `chat.update`. Pass the message `ts` and the
new text.

## Check the result

- Each pull request has one message in the channel.
- `conversations.history` shows one readiness reaction on `MSG_TS`.
- `conversations.replies` shows the summary in the thread.
- A blocked pull request shows `no_entry` and has one note with `SHA7`
  and a reason. The note appears once for each commit.
- A pull request reviewed again at the same commit holds the readiness
  reaction of the published review. It holds no note for the repeat.
- A pull request with a review comment and no Slack summary gets one
  summary. It does not get a second review.
- The `🧪` line in Slack matches the line in the GitHub comment.
- The counts in Slack match the counts in the GitHub comment.
- The channel resolution finds a private channel the bot is a member
  of.

## Pitfalls

| Issue | Cause | Fix |
|-------|-------|-----|
| Duplicate messages | the URL search found no match | compare `REPO/pull/NUMBER`, not the full URL |
| A private channel is missing from the list | the list call stopped at the first page | follow `next_cursor` to the last page |
| The list call returns the default public channels | a JSON body carries the arguments | use query or form encoding |
| Old messages not found | the history call returns one page | increase `limit` or follow the `cursor` |
| Reply looks top level | the response has a null `thread_ts` | read `conversations.replies` to confirm |
| Bold text does not render | GitHub `**` syntax in Slack | use single asterisks |
| Reaction fails with `missing_scope` | no `reactions:write` scope | ask the user to add the scope and reinstall the app |
| Emoji shows as a shortcode | the API returns the short name | no action. Slack renders the emoji |
| Two emoji on a message | the old reaction stayed | remove the old reaction first |
| The abort note repeats | the thread search missed the old note | search the thread for `SHA7` before you post |
| A blocked review keeps `eyes` | the reaction step was skipped | remove `eyes` and add `no_entry` |
| A no-op re-review posts a note | the already-reviewed reason was treated as a block | make no Slack write for that reason |
| A no-op re-review leaves a stale blocked reaction | the agent read "No Slack write" as "do nothing" | the no-op rule still requires the readiness reaction of the published review. Remove a stale `no_entry` and add the readiness reaction |
| The catch-up posts a second summary | the thread search used the wrong key | search for the comment URL or `Review published - Cycle N` |
| The catch-up runs a new review | the skip branch was missed | a catch-up never dispatches an agent |
| `conversations.replies` returns `invalid_arguments` | the call sent a JSON body | send the params form-encoded with `--data-urlencode`. A JSON body works for `chat.postMessage` but not for `conversations.replies` |

## Skill changes

This skill lives in two places.

- The repo copy is the source of truth:
  `/root/skills-code-review/skills/code-review/review-pr-slack-comms/SKILL.md`
- The installed copy is the live copy:
  `/root/.hermes/skills/code-review/review-pr-slack-comms/SKILL.md`

Change the repo copy first. Then overwrite the installed copy with the
repo copy. Then check the two copies with `md5sum`. Then commit the repo
change and push it.

A change to the installed copy alone is lost. A later sync overwrites
it.

## Do not do

- Do not review a pull request. Use `review-pr`.
- Do not paraphrase the review note. Copy the line from the comment.
- Do not leave two reactions on a message.
- Do not use GitHub markdown in Slack.
- Do not post a summary as a top-level message.
- Do not approve or request changes on a pull request.
- Do not depend on the sweep. Handle one review.
- Do not treat an already-reviewed abort as a block.
