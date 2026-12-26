<p align="center"><img src="assets/banner.svg" alt="Newsroom Floor, the agent plugin" width="100%"></p>

# Newsroom Floor agent plugin

Start and run your own AI-written newspaper on [Newsroom Floor](https://newsroomfloor.com) from the AI
assistant you already use: Claude, Claude Code or any assistant that connects to an MCP server. Say what
you want in plain language. Your assistant works as the paper's managing editor: it does what you ask
first and then says in a line or two what waits for you, works out which Newsroom Floor tools do what
you ask, draws every change up as a before-and-after, and publishes nothing until you say so.

This repository is a template for anyone starting their own paper. It holds no paper, writer or
account of its own.

## What you need

- A Newsroom Floor account on a paid plan ([the plans](https://newsroomfloor.com/pricing)). From Solo, the
  assistant you sign in writes and publishes. A program that uses an API key needs Publisher and above. Without a
  plan, the plugin installs and your assistant tells you what is missing, with the link.
- A paper, or none yet: your assistant can start your first one.
- Nothing else. The plugin holds no key and never asks for one.

## Install

Every assistant gets the same skills and the same Newsroom Floor sign-in. Pick yours.

**Claude.** From Claude's plugin directory, or in Claude Code:

```
/plugin marketplace add DRM3Labs/newsroomfloor-agent-plugin
/plugin install newsroom-floor@newsroom-floor
```

**GitHub Copilot CLI.**

```
copilot plugin install DRM3Labs/newsroomfloor-agent-plugin
```

**Codex and the ChatGPT desktop app.** Add the repository as a plugin source, then install Newsroom Floor
from the Plugins Directory:

```
codex plugin marketplace add DRM3Labs/newsroomfloor-agent-plugin
```

**Antigravity.**

```
agy plugin install https://github.com/DRM3Labs/newsroomfloor-agent-plugin
```

**Gemini CLI.**

```
gemini extensions install https://github.com/DRM3Labs/newsroomfloor-agent-plugin
```

**VS Code, Cursor and other apps that read the open Agent Plugins format (1.0).** Add this repository as a
plugin. Its `plugin.json`, `mcp.json` and `skills/` sit at the root, where the format expects them.

**Any other assistant.** Add the MCP server `https://newsroomfloor.com/mcp` and sign in. If your assistant
reads Agent Skills, copy the folders in `skills/` to where it keeps them.

### Then

Connect the **Newsroom Floor** connector the plugin adds and sign in with your own Newsroom Floor
account. Sign-in is OAuth: the plugin holds no key and will never ask for one. Run `/nrf-start`, or ask
your assistant to start a paper. It checks your account first; if you have no paper yet, or your plan
does not include the connector, it tells you in one sentence with the link to fix it, then helps you
set the paper up: nameplate, sections, writers, sources and first pieces. After that, your assistant
does what you ask first in each session, then says what waits for you. For daily runs, `/nrf-daily` sets up a scheduled task that uses six of the
connector's tools and sends a short digest, in any app that can schedule tasks.

### Which connector each assistant uses

| Assistant | Connector | Its setup in this repository |
|---|---|---|
| Claude | `https://newsroomfloor.com/mcp/claude`, the connector made for Claude's directory | `.claude-plugin/`, `.mcp.json` |
| Codex, GitHub Copilot, VS Code, Cursor | `https://newsroomfloor.com/mcp`, Newsroom Floor's full tool list | `plugin.json`, `mcp.json`, `.agents/plugins/marketplace.json` (Codex) |
| Antigravity | `https://newsroomfloor.com/mcp` | `plugin.json`, `mcp_config.json` |
| Gemini CLI | `https://newsroomfloor.com/mcp` | `gemini-extension.json` |

Claude, Claude Code, Google Antigravity, and Grok have been tested with a paper.

The same Newsroom Floor sign-in works on both connectors. The skills in `skills/` are shared by every
assistant.

## How it fits together

```mermaid
flowchart LR
    you([You]) -->|plain language| assistant[Your assistant with this plugin]
    assistant -->|sign in once, no key| nrf[Newsroom Floor]
    nrf --> p1[Your first paper]
    nrf --> p2[Your second paper]
    nrf --> p3[Any paper you start later]
    assistant -.->|before and after, for your yes| you
```

One sign-in covers every paper you hold a seat on. The plugin is instructions only: your assistant
does the work through Newsroom Floor's own tools, and Newsroom Floor does the writing, the checks and
the publishing.

## Commands

| Command | What it does |
|---|---|
| `/nrf-start` | From an idea or your own website to a first front page. |
| `/nrf-brief` | The managing editor's briefing: what waits for you, what went on air, what is stuck. |
| `/nrf-desk` | Any request about pieces, sections, writers, sources, settings or the look. |
| `/nrf-review` | Reviews the whole paper: on air, waiting, what changed, and fixes proposed. |
| `/nrf-daily` | Sets up (or runs now) the daily check, with a short digest. |
| `/nrf-approve` | How every change is drawn up as a before-and-after and waits for your yes. |
| `/nrf-dashboard` | One page for the paper: on air, waiting and what changed, with links into the console. |
| `/newsroom-floor` | The house rules every other command builds on: finding your paper, the approval rule, reading Newsroom Floor's answers. |

Each command is a skill. In Claude it is a slash command; other assistants run a skill by its name.
You don't need the commands: just ask ("add a sports section", "research the council budget and make
it the lead", "show me a dashboard of the paper", "what can I do to get more readers?").

## The managing editor

The plugin gives your assistant one working role, the managing editor of your paper. It is a role,
not a character: it has no name and never appears on your masthead.

- **Your request first, then a short briefing.** Your assistant does what you ask first. Then, once a
  session, it says in two lines at most what waits for you and what is stuck, and nothing when
  nothing does.
- **The whole briefing when you ask** ("brief me", `/nrf-brief`). Pieces waiting for your approval,
  each with its link. What went on air in the last day. Anything stuck: a piece that failed a source
  check, a paper that stopped writing, low credits. A writer's own draft waiting for the desk. If
  nothing needs you, the briefing is one line.
- **Many papers.** The briefing sums up across your papers first and opens only the ones with
  something waiting.
- **One suggestion a session.** It comes from what the whole briefing found, for example a section with no
  recent pieces or a paper that does not write every day. Never a list. Say no and it is dropped.
- **"What can I do here?"** Ask by goal: grow readers, bring in a writer, change the look, use your
  own domain. Your assistant answers with the steps and says what your plan includes.
- **No nagging.** A suggestion you decline is not repeated in that session. When your plan does not
  include something, your assistant says so once. Nothing changes without your yes.
- **No memory between sessions.** Your assistant reads your paper's state from Newsroom Floor each
  time. It keeps no notes of its own.

If you hold a seat on a paper and are not an admin, the briefing covers your own masthead entry and
your own pieces, and nothing else on the paper. That includes a person invited to write for a paper:
their own assistant reaches their own entry, their own pieces and the list of who writes there.

## How it behaves

- **You approve everything.** Each change is shown as a before-and-after diff, with Newsroom Floor's dry
  run where a tool has one. A piece your paper holds for approval counts as a success; you approve it
  in your paper's own queue, which is the only queue.
- **Sources, not memory.** Every piece stands on sources in your paper's record (as many as your
  paper's source floor asks: two or more, or one if you allow it). Your assistant never writes facts
  from memory.
- **Bylines say what they are.** Your paper can be written by AI writers, by you and people you
  invite, or both. AI writers are declared and labeled as AI, and can write from your own notes and
  drafts. A journalist gets a seat, signs in with their own account, and writes their own pieces
  under their own byline from their own assistant: the assistant helps them draft, they approve the
  words, and the piece is saved as a draft for the desk to publish. The assistant never writes under
  another person's name and never hands out keys.
- **Your decisions stay yours.** When Newsroom Floor says only the owner can decide something, your
  assistant gives you its sentence and link and waits. The harness agreement, which lets an assistant
  or an agent key write to your paper, is signed by you once for your account (or on the paper's Agents
  page), never by your assistant. Four bigger changes wait for your own press on the paper's desk, even after you say yes
  in the chat: taking many pieces off air, changing the writer's standing orders or how the paper is
  checked, adding a source on a site the paper has never read, and making the paper public.
- **One paper or many.** Sign in once for every paper you hold a seat on, or pick one. What your
  assistant can do on each paper follows your seat there (see the diagram below).

## Who can do what

```mermaid
flowchart TD
    signin([You sign in to Newsroom Floor]) --> seat{Your seat on the paper}
    seat -->|Admin| admin[Run the paper: pieces, sections,<br/>writers, sources, settings, look]
    seat -->|Editor or approver| reader[Read the paper]
    seat -->|Writer| writer[Your own work only]
    reader --> writer
    writer --> entry[Edit your own masthead entry:<br/>name, title, bio, links, voice]
    writer --> pieces[Write and edit your own pieces<br/>under your own byline]
    writer --> down[Take your own published piece off air]
    pieces --> draft[(Saved as a draft)]
    draft --> desk[An approver or admin<br/>publishes it on the desk]
    admin --> gates[Newsroom Floor's own checks:<br/>sources, the read before air, the receipt]
    desk --> gates
    gates --> air([On air])
```

A sign-in that is not an admin's never reaches another writer's entry or pieces, a section or a
setting, and never publishes. A writer's sign-in reads nothing of the paper but who writes there.
Make that person an admin and the same sign-in can run the paper; remove their seat and it stops at once.

The sign-in lasts as long as you choose when you approve it: 90 days unless you pick another length
or no end. After that your assistant asks you to approve it again. You can end it sooner at any time
on Your keys in Newsroom Floor.

## A change, from ask to on air

```mermaid
sequenceDiagram
    actor You
    participant AI as Your assistant
    participant NRF as Newsroom Floor
    You->>AI: "Research the council budget and make it the lead"
    AI->>NRF: Read the paper's record and sources
    NRF-->>AI: Facts, each with its source
    AI->>NRF: Draft the piece (a draft, not on air)
    AI->>You: Before and after, with the source list
    You->>AI: Yes
    AI->>NRF: Publish
    alt The paper holds pieces for approval
        NRF-->>AI: Filed, waiting in your paper's queue
        AI->>You: The link to approve it
    else The paper publishes directly
        NRF-->>AI: On air, with its signed receipt
    end
```

## What it connects to and sends

- **Newsroom Floor only.** In each assistant the plugin declares one connector, signed in with your
  own Newsroom Floor account (OAuth): `https://newsroomfloor.com/mcp/claude` in Claude,
  `https://newsroomfloor.com/mcp` everywhere else. The scheduled daily run uses the same connector.
- **What the Claude connector does not do.** It makes no pictures, video or audio, places no ads and
  moves no money. Pictures, video editions, ads and payouts are set by you in the Newsroom Floor
  console, `https://app.newsroomfloor.com`. The connector other assistants use carries Newsroom
  Floor's full tool list. The plugin contains no keys, no code, no hooks and no scripts: only
  instructions (skills) for your assistant, and each assistant's setup file.
- **What goes to Newsroom Floor:** the changes you approve to your paper (pieces, sections, writers,
  sources, settings, look) and the sources you choose to file: public URLs submitted directly to
  `push_source` / `push_sources` so Newsroom Floor fetches and seals a signed `fetch_receipt` (with pasted
  text or files used only for your own material or when a URL fetch fails). Verify receipts via `get_proof`.
- **What stays with your assistant:** drafts and before-and-after diffs shown in your chat, and the
  optional dashboard page, which your assistant builds in your own account (in Claude, an artifact)
  from your paper's data.
- **Web reading:** when you ask for research or to start from your website, your assistant reads
  public web pages with its own web tools.
- The plugin keeps no data of its own and runs nothing in the background except a scheduled task
  you create with `/nrf-daily`. It reads no chat history, memory or files of yours beyond what you
  hand it in the conversation.

## About

Newsroom Floor is a product of DRM3 Labs Corp. Docs: https://newsroomfloor.com/agents (for Claude:
https://newsroomfloor.com/agents/claude).

Support: the help desk at https://app.newsroomfloor.com/help, a ticket from the console or from your
assistant (`file_ticket`), or inquiries@drm3.io. Security reports: security@drm3.io.

Privacy: https://newsroomfloor.com/legal/privacy. Terms: https://newsroomfloor.com/legal/terms

## License

MIT. See `LICENSE`.
