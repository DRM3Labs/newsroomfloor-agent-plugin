---
name: nrf-daily
description: >
  This skill should be used when the person runs /nrf-daily, or asks to "run the paper every day",
  "schedule a daily check", "set up the daily run", "send me a daily digest", or "run today's check
  now". It sets up (or runs once) a scheduled daily check that uses six Newsroom Floor tools and
  sends a short digest.
metadata:
  version: "0.7.10"
---

# Daily run

Follow the `newsroom-floor` house rules.

## The daily tools

The run uses six tools of the Newsroom Floor connector and no other: `nrf_cockpit`,
`list_story_leads`, `write_story`, `deepen_story`, `publish_story`, `file_ticket`. It uses the same
sign-in as every other Newsroom Floor session.

## Set up (when the person runs /nrf-daily)

1. Find the paper and call `nrf_cockpit`. Read `publishing.mode`.
2. Ask, in one question, only what the run needs:
   - **Time of day** (in the person's time zone).
   - **Ready pieces:** if the paper holds agent pieces for approval (the default "Wait for my
     approval"), the run files ready pieces into the paper's approval queue and the person approves
     them there. If the paper is set to "Publish directly", ask whether the run may put ready pieces
     on air, or should only report them as ready (default: only report). Record the answer in the
     task's prompt, nowhere else.
3. Offer to run today's check once now so the person sees a digest.
4. Create a scheduled task with the session's scheduling tool, daily at the chosen time, with the
   prompt below, filling in only the paper's name (from `nrf_cockpit`) and the ready-pieces choice.
   If several papers are administered and the tools support `paper`, create one task per paper the
   person picks, or one task that loops over the papers they name.
5. If no scheduling tool is available, say so in one line and give the person the prompt to paste
   into a scheduled task themselves, and the console page for daily setup:
   `https://newsroomfloor.com/agents#daily`.
6. Tell the person: the run uses the Newsroom Floor sign-in; if it ever lapses the digest will say so.

## The scheduled prompt

Use this text (fill the brackets):

```
Daily check for the Newsroom Floor paper "[paper name]". Use only these Newsroom Floor tools:
nrf_cockpit, list_story_leads, write_story, deepen_story, publish_story, file_ticket, on the
Newsroom Floor connector, and call no other tool.

1. Call nrf_cockpit. If it does not return this paper, stop and report why in one line.
   [If tools take a `paper` argument, pass "[paper slug]".]
2. Call list_story_leads. If nothing_to_do is true, report its `say` line and stop.
3. Write at most write_limit subjects (need: write) with write_story, and deepen at most deepen_limit
   drafts (need: deepen) with deepen_story. Never call a tool again for something that answered
   "working". Do not deepen a draft that is stuck; report it.
4. Ready pieces (need: publish): [Paper holds agent pieces: call publish_story; an answer of
   held: true is success: the piece waits in the approval queue.] [Paper publishes directly and
   the person said report only: call publish_story with dry_run: true and report them as ready; do
   not publish.] [Paper publishes directly and the person allowed it: call publish_story.]
5. Do not search the web, do not write long pieces, and never write facts that are not in the
   paper's record.
6. If any answer carries ask_owner, include its `say` sentence and `url` and do not retry.
7. If a tool fails twice for a reason that is not "working" or "held", file_ticket once with the
   error and continue.

Send the digest in five short lines or fewer: what went live; what waits for approval (with the
approval link); stuck drafts with their reasons; anything that needs the owner (ask_owner sentence
and link); one line on anything that failed. If nothing happened, send the quiet-day line only.
Send it as the run's final message, and as a notification if a notification tool is available.
```

## Run once now

When the person asks to run today's check now, follow the same steps in this conversation and give
the same five-line digest.
