---
name: nrf-dashboard
description: >
  This skill should be used when the person asks for a "dashboard", "desk page", "status page",
  "overview page", "one page for the paper", "show me everything on one page", or wants to see what is
  on air, what waits for approval and what changed on their Newsroom Floor paper in one place. It builds
  one page with links into the paper's own console.
metadata:
  version: "0.7.10"
---

# Dashboard page

Follow the `newsroom-floor` house rules. The page is a view, not a queue: Newsroom Floor's approval
queue is the queue of record. The page never approves anything itself; it links to the paper's
console, and the person can also ask in chat.

## 1. Gather (reads only)

Find the paper(s) and call `nrf_cockpit`. Then: `list_stories` (all and `state: "draft"`),
`list_story_leads`, `list_shelves`, `list_personas`, and `get_metrics {days: 7}`. With several papers (`list_papers` present), gather each the person wants on the
page.

## 2. Sections of the page

1. **Header:** nameplate, public or private, publishing mode (publishes directly / waits for
   approval), the time the page was built, and a link to `/floor/<paper>`.
2. **On air:** recent published pieces: headline, section, byline (marked AI persona or person), time, link to
   the public piece.
3. **Waiting for approval:** held and ready drafts with headline, section, why it waits (`need`,
   `blocked_by`), and one link to the paper's approval page (the `ask_owner.url` the tools gave, else
   `/floor/<paper>/desk`, and `/floor/<paper>/settings/agents` for the publishing setting).
4. **Needs attention:** stuck drafts and reasons, pieces waiting for a second source, paused sections,
   any ask_owner sentence with its link.
5. **What changed:** pieces published, edited, held or taken down in the window (default last 24
   hours; the person can ask for 7 days), from the stories' own timestamps. Do not keep a saved
   snapshot to compare against.
6. **Numbers (optional):** a few figures from metrics, if present.

Use only data from the tools. Build console links from the paper slug the tools return and the paths
in the house rules; prefer links the tools return.

## 3. Build and publish

Write one self-contained HTML page (markup, styles and script in one file, no external data calls,
data embedded at build time) that reads cleanly in light and dark. Publish it as a page when the
session can (in Claude, an artifact page), titled "[Nameplate] desk"; when refreshing, publish a new version of the
same page rather than a new one. If the session cannot publish pages, send the HTML file. Tell the
person in one line what the page shows and that it reflects the moment it was built; ask the assistant
to refresh it any time.
