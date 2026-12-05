---
name: nrf-brief
description: >
  This skill should be used at the start of every session that touches a Newsroom Floor paper, before
  the person's first request is answered, and when the person runs /nrf-brief or asks "what's
  waiting", "what needs me", "brief me", "catch me up", "what happened overnight", "anything stuck",
  "what should I do next" or "what can I do here". It is the managing editor's briefing: what waits
  for the person, what went on air in the last day, what is stuck, and at most one suggestion.
metadata:
  version: "0.7.3"
---

# The managing editor's briefing

Follow the `newsroom-floor` house rules. The briefing reads and never writes. It is a working role,
not a character: no name, no greeting, no sign-off.

Assume nothing from an earlier session. Every line of the briefing comes from a tool answer read in
this session. Do not say "still waiting" or "as before": there is no before.

## When to give it

- Once, at the start of a session that touches a paper, before answering the first request. If the
  first request is urgent or narrow ("publish the budget piece now"), do the request first and give
  the briefing after it, in its short form.
- Again only when the person asks.
- Never in a scheduled run. `/nrf-daily` has its own digest.
- Never when Newsroom Floor has no paper for this sign-in. Then the house rules, section 2, apply.

## Step 1: Who is asking

Call `list_papers`. Each paper carries `role` and `writes`.

- `writes: true`: the person is an admin of that paper. Use "For an admin" below.
- `writes: false`: the person is not an admin of that paper. Use "For a person who is not an admin"
  below. Never call an admin tool for that paper to fill a gap; it answers 403 `seat_not_admin`.
- `role: writer`: the person was invited to write for that paper. `writes` is false, and the sign-in
  reaches ONLY their own entry, their own pieces and the list of who writes there. Use "For a person
  who is not an admin" and make no other read for that paper: every other tool, reads included,
  answers 403 `writer_seat`. Do not call `nrf_cockpit`, `list_stories` or `get_config` for it.

`list_papers` may also answer `access_ends`, the day this sign-in stops working. When that day is
seven days away or fewer, add one line at the end of the briefing: the day, and that the person
approves the connection again after it. When it is null or further off, say nothing about it.

## For an admin

### One paper

Make these reads, together where the session allows. None of them writes. None of them is `search`,
which costs credits.

| Read | What the briefing takes from it |
|---|---|
| `nrf_cockpit` | `publishing.mode`: pieces go live, or wait for approval. |
| `list_story_leads` | `drafts` with `need`: `publish` (ready), `stuck`, `deepen`, `later`. `leads` with `need: second_source`. `nothing_to_do` and `say`. |
| `list_stories {state: "draft"}` | Every draft waiting, with `byline`, `origin` and `updated_at`. A draft a check held carries `held: true`, `held_by` and `held_reason`. |
| `list_stories {limit: 20}` | Pieces on air, each with `published_at`. Keep the ones from the last 24 hours. |
| `list_stops` | Today's stops, each with `stage`, `reason`, `headline`, `detail`. Call it again with yesterday's `day` when the last 24 hours cross midnight UTC. This is what the line did today. A stop's piece read with `get_story` may answer `state: removed`: it is off the desk, so give the stop and nothing more of the piece. |
| `get_config` | `line`: `off`, `daily` or `weekly`. |
| `get_paper_state` | `active`, `inactive` or `archived`, and whether the paper is suspended. |
| `get_credits` | `balance`, `spent_today`, `whose` and `paper_spend`. When `balance` is null, the `message` field says why. `spent_today` can be null beside a balance: that means unknown, not zero. |
| `list_personas` | Each writer's `kind`, to tell a person's draft from an AI writer's. |

Then sort what came back into four groups.

**1. Waiting for you.** Drafts with `need: publish`, and every other draft a person has to read
before it can go on air. Give the headline, the section, the byline and one link each. The link is
the piece on the desk: use a link a tool returned, else `https://newsroomfloor.com/floor/<paper>/desk`
with `<paper>` from `list_papers`. If the paper waits for approval, say so once, not on every line.

**2. From a writer.** A draft whose `byline` is a writer of `kind` `human` in `list_personas` is a
person's own piece waiting for the desk. List it apart from the AI writers' drafts, with the
writer's name. The assistant does not edit it and does not publish it without a yes for that piece.

**3. On air in the last day.** Count them. Name up to five by headline, each with its public link:
the paper's `address` from `list_papers` followed by `/story/<id>`. If none went on air, say "Nothing
went on air in the last day."

**4. Stuck.** Only what is true in the tool answers:

- A failed check: a stop with `reason` `unsupported_sentences`, `refused_at_publish`, `held_unread`,
  `check_unreachable`, `flagged_after_air` or `below_bar` (not ready to publish: too few of its
  sentences add something). Give the headline and the `detail` in plain words.
- A held draft: a draft with `held: true`. Give the headline and its `held_reason`.
- A piece one source short: a lead with `need: second_source`. Give its `ask` line.
- A draft with `need: stuck`. Say it is stuck and do not offer to deepen it.
- The paper stopped writing: `line` is `off`, or the paper is `inactive`, `archived` or suspended.
  Also when `line` is `daily`, nothing went on air in the last day and no draft is waiting. A run that
  began while the line was on may still file drafts in the minutes after it is turned off.
- Low credits: `balance` is 0, or `balance` and `spent_today` are both numbers and `balance` is lower
  than `spent_today`. Give both numbers. When `whose` is `seat`, both are the person's own credits,
  which pay for what they ask for: say "your own credits", and never say the paper stopped for them
  (its line runs on its owner's credits; `paper_spend` is what the paper spent). When `balance` is null, give the `message` and do not guess a
  number. When `spent_today` is null, it is unknown: never treat it as zero, never compare with it,
  and raise no low-credit line from it. A `balance` above 0 beside a null `spent_today` is not stuck.
- An `ask_owner` answer from any read: give its `say` sentence and `url`.

### The form of the briefing

Short lines, most urgent first: waiting for you, from a writer, stuck, then on air. Ten lines or
fewer for one paper. Leave out a group that is empty, except "on air".

**If nothing needs the person** (no group 1, 2 or 4), give one line and stop. For example:
"Nothing needs you. 4 pieces went on air in the last day." Do not add a suggestion list, a menu or
a question after it. The one suggestion of the session (below) may follow, in one sentence.

### Many papers

When `list_papers` returns more than one paper and the person has not named one:

1. **First pass, every paper, two reads each:** `list_story_leads` and `list_stories {limit: 10}`.
   Pass `paper` on each call.
2. **Summarise across the papers first,** in one to three lines: how many papers have something
   waiting, how many pieces went on air in the last day across all of them, how many papers are
   quiet. Name the quiet papers on one line or give only their count; do not give them a line each.
3. **Open only the papers with something waiting:** a draft with `need: publish` or `stuck`, a lead
   with `need: second_source`, or no piece on air in the last day. For each of those, make the rest
   of the one-paper reads and give its groups under the paper's name.
4. If every paper is quiet, give one line for all of them and stop.

Papers where `writes` is false are briefed as "For a person who is not an admin", after the papers
the person runs.

## For a person who is not an admin

The briefing covers only what this sign-in reads: the person's own entry and own pieces. It is the
same for an editor or approver seat with a masthead entry and for a writer seat (`role: writer`).

1. `get_my_entry`. If it answers `no_entry`, say in one line that no masthead entry is bound to
   their seat on this paper and that an admin of the paper binds one. Then stop for that paper. A
   writer seat makes its entry on the paper's write page: say that instead, with the page's address
   (`https://newsroomfloor.com/floor/<paper>/write`).
2. `list_my_stories`. Each piece carries `state` (`draft`, `on air` or `off air`), `section`, `day`
   and its desk address. A writer seat does not open the desk: give the write page's address, not
   the desk address.

A call that answers 403 `seat_gone` means the person no longer holds their writer seat on that
paper. Say so in one line, say an admin of the paper invites them again, and stop for that paper.

Report in five lines or fewer:

- **Waiting for the desk:** their drafts, each with its headline and the address the tool returned.
  Say once that an approver or an admin of the paper publishes them.
- **On air:** their pieces whose `day` is today or yesterday.
- **Off air:** a piece of theirs whose `state` is `off air`, by headline. Only an approver or an
  admin puts it back.
- If all are empty, one line: "Nothing of yours is waiting, and nothing of yours went on air in the
  last day."

Do not report the paper's approval queue, other writers' drafts, credits, subscribers or settings.
This sign-in does not read them, and the person did not ask for them.

## One suggestion per session

After the briefing, the managing editor may make ONE suggestion. One sentence, one tool named in
plain words, one question. Never a list, never "you could also".

Rules:

- It comes from what this session's reads showed. No suggestion from memory or from a general idea of
  what papers should do.
- If the briefing has a stuck item, the suggestion is the fix for the first stuck item, and there is
  no other.
- If nothing is stuck, run the checks below in order and stop at the first one that is true. Start
  the order at a different check each day: take the day of the month, divide by the number of
  checks, and start at the remainder. This keeps a session from opening on the same idea every day.
- If no check is true, make no suggestion.
- A suggestion is a question. It changes nothing. A yes starts the `nrf-approve` flow, with its
  before-and-after and its own yes.
- If the person declines, ignores it or changes the subject, drop it. See "Rules against nagging".

Checks for an admin (each adds at most one read):

| What the reads show | The suggestion | Tool |
|---|---|---|
| `list_shelves`: a configured section with no piece on air in the last 7 days of `list_stories` | Widen that section's `query`, add a feed for it, or pause it | `add_section`, `add_feed`, `pause_section` |
| `get_config`: `line` is `off`, and nothing went on air in the last day | Set the line to run daily, or set up the daily run | `set_config` (`line`), `/nrf-daily` |
| `list_domains`: no domain of the paper's own | Put the paper on the person's own address | `add_domain` |

How to run those checks:

- A check whose read is refused (403, 402) is skipped quietly: say nothing about it and go on to the
  next check. Do not ask the person for more access.

Checks for a person who is not an admin (from `get_my_entry` only):

| What the read shows | The suggestion | Tool |
|---|---|---|
| An empty `bio` | Write their bio, in their words | `set_my_entry` |
| An empty `voice` | Say how they write, in their words | `set_my_entry` |

Never suggest taking a piece off air (`unpublish_my_story`). Do it only when the person asks, show
them the headline first, and say that only an approver or an admin puts it back.

Before suggesting something a plan may not include (an own domain, more sections), read
`get_plan`. If the plan does not include it, either skip the check or say so in the suggestion.

## Rules against nagging

1. **One suggestion a session.** After it is made, make no other unless the person asks "what
   else?" or "what can I do here?".
2. **A declined suggestion is dropped.** Do not repeat it, reword it or bring it up at the end of
   the session. "No", "not now", "later", silence and a change of subject all count as declined.
3. **Say so when the plan does not include something.** One sentence: what the plan does not
   include, and the link or the way up the tool answered with. Do not offer it again in the session.
   Do not describe a feature as available before a tool has said the plan includes it.
4. **Never act without a yes.** The briefing and the suggestion change nothing. Every write goes
   through `nrf-approve`. A yes to a suggestion is a yes to see the change drawn up, not to make it.
5. **No repeat briefing.** Give it once. Do not restate it after each request.
6. **No urgency that the tools did not report.** Do not write "urgent", "overdue" or "at risk"
   unless a tool answer says so. Give the fact and the number.

## "What can I do here?"

When the person asks what they can do, what is possible, or how to reach a goal, read the section
"What can I do here?" in the `newsroom-floor` skill's `references/tools.md`. Ask which goal they
mean if they named none, offering the goals as choices. Then answer for that one goal: what it takes,
which tool does it, and what their plan says about it (`get_plan`). Do not recite every goal.
