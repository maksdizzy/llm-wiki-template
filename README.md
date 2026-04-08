# 🧠 LLM Wiki

**LLM Wiki** is a personal knowledge base that runs inside [Obsidian](https://obsidian.md) and is maintained entirely by [Claude Code](https://claude.com/claude-code) (AI coding agent). You feed it raw sources - meeting transcripts, Slack threads, documents - and it builds a structured, cross-referenced wiki that stays up to date automatically. Think of it as a Second Brain where the AI handles all the organizing, so you only read and ask questions.

Watch guide: https://youtu.be/5cWe4_Y3Dro

> **How it works in 4 lines:**
> 1. You drop a transcript or notes into `_inbox/`
> 2. You say `ingest` in Claude Code
> 3. Claude extracts everything and updates the wiki
> 4. You open Obsidian and read the result
>
> **Obsidian is read-only for you.** Claude is the only writer. You never edit wiki files directly - you tell Claude what changed, and it handles the rest.

## 💡 The idea

![Before vs After](_readme_assets/before-after.png)

You talk to a lot of people. Meetings, Slack threads, documents, calls - information flows in constantly, and most of it quietly disappears. Before a meeting, you scramble to recall what was promised, what was decided, and what's stuck. You know the context exists somewhere - across transcripts, threads, notes - but piecing it together every time is exhausting.

Traditional knowledge bases don't solve this. Wikis die because humans get bored of maintaining them. Note-taking apps become graveyards. And every time you ask an AI a question, it starts from scratch - it has no memory of what you discussed last week.

This project is different. It's based on [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) - the idea that instead of retrieving from raw documents every time, an LLM should **incrementally build and maintain a persistent knowledge base**. You drop in raw sources (transcripts, Slack pastes, notes), say `ingest`, and Claude extracts everything: people, decisions, action items, open questions, process details, technical specifics. It creates structured wiki pages, cross-links them, and maintains a dashboard you can scan in 30 seconds.

The key insight: **the wiki is a compounding artifact**. Cross-references are already there. Contradictions have already been flagged. After 20 ingested sources, Claude knows every person, every decision, every open thread - and can answer questions that span months of history without re-deriving anything.

The division of labor is simple. You source the information and ask the right questions. Claude does the bookkeeping - summarizing, cross-referencing, filing, tracking. You read in [Obsidian](https://obsidian.md). Claude writes and maintains everything. **You never edit wiki files directly** - you tell Claude what changed and it updates the pages, the dashboard, the log, and the cross-references in one go. This is what keeps the wiki consistent and the audit trail intact. The wiki grows and stays current without effort on your part.

This particular template is optimized for **managing communication across many people** - consulting engagements, cross-functional projects, client relationships - any situation where you need the full picture of who said what, what was decided, what's stuck, and what's coming up next.

## 🚀 Setup

The repo contains just two files: `CLAUDE.md` (the schema) and `README.md` (this file). Everything else is created by Claude during setup.

### 1. Get the files

Download the ZIP archive from GitHub (**Code** -> **Download ZIP**), unzip it, and move the extracted folder to where you want your wiki to live. Rename it if needed (e.g. `my-wiki`).

> Don't copy individual files out of the archive - move the whole folder. This keeps images and internal references intact.

### 2. Open in Obsidian

Open the folder as a vault in Obsidian: **Open folder as vault** -> select `my-wiki`.

### 3. Install Claudian

[Claudian](https://github.com/YishenTu/claudian) is an Obsidian plugin that lets you run Claude Code directly from Obsidian - no terminal needed. Requires [Claude Code CLI](https://claude.com/claude-code) installed. Desktop only (macOS, Linux, Windows).

**Option A: BRAT (auto-updates)**
1. Install [BRAT](https://github.com/TfTHacker/obsidian42-brat) from Community Plugins
2. BRAT settings -> "Add Beta plugin" -> enter `https://github.com/YishenTu/claudian`
3. Enable Claudian in Settings -> Community plugins

**Option B: GitHub Release**
1. Download `main.js`, `manifest.json`, `styles.css` from the [latest release](https://github.com/YishenTu/claudian/releases)
2. Create folder `.obsidian/plugins/claudian/` in your vault
3. Place the three files there
4. Enable in Settings -> Community plugins

Configure Claudian:
- Settings -> Claudian -> Claude tab -> enable **Opus 1M Context Window**
- Settings -> Claudian -> Cloud tab -> select model: **Opus** (best reasoning) or **Sonnet** (faster)

### 4. Set up the wiki

Open Claudian inside Obsidian and say:

```
set up wiki for Acme Corp
```

Claude reads `CLAUDE.md`, creates the full directory structure (folders, templates, dashboard, log), and the vault is ready.

### 5. Start

Drop a transcript or notes into `_inbox/`, say `ingest`. The wiki starts building.

## 📅 Daily workflow

### 1. After a meeting or discussion

Drop the transcript or notes into `_inbox/`, then tell Claude:

```
ingest
```

Other ways to ingest:

```
ingest _inbox/transcript-2026-04-03.md     # specific file
ingest this:                                # paste directly
  John said he'll send the API docs by Friday.
  We decided to use PostgreSQL instead of MongoDB.
  Open question: who owns the migration?
```

Claude reads the source, extracts everything, creates/updates wiki pages, and shows you a summary:

```
Created: [[John Smith]] (person)
Created: [[Use PostgreSQL over MongoDB]] (decision)
Updated: [[API Integration]] (new action item + log entry)
New question: [[Migration ownership]]
Action items: 3 extracted
```

You confirm, and the source moves to `_sources/` (immutable archive).

### 2. Before a meeting

Open Obsidian. Read **Overview.md**. The "This week" section gives you the full picture:

- **Events:** what happened since last time
- **In progress:** what's actively being worked on
- **Blocked/waiting:** what's stuck and on whom
- **Coming up:** deadlines and scheduled calls

Click any `[[wiki link]]` to drill into details.

### 3. When something is done

```
done John sent the API docs
```

Claude shows what will change, you confirm, and it marks `[x]` in the wiki with a completion date.

### 4. When you need to find something

Just ask in natural language:

```
what did we decide about the database?
what are all open action items?
what has John said about the timeline?
summarize everything we know about the API integration
```

Claude searches the wiki, answers with `[[links]]` to source pages, and flags if information might be outdated.

### 5. When you need to save something for yourself

```
prepare a meeting prep for tomorrow's call with John
```
```
save this draft email to Anton
```

Claude saves personal files to `_workspace/` - your scratch space for preps, drafts, notes. This folder is not part of the wiki: not indexed, not ingested, not linked from wiki pages. It's just for you.

### 6. Weekly health check

```
lint wiki
```

Claude checks for: stale workstreams (no updates in 14+ days), open questions older than 30 days, orphan pages, broken links, frontmatter errors. Auto-fixes what it can, reports the rest.

## 🔍 What gets extracted

Claude doesn't just summarize - it captures everything:

- **Every action item and promise** ("I'll send", "let me check", "we should")
- **Every person** with their role, tools they use, pain points, and key quotes
- **Every decision** with context, alternatives considered, and who decided
- **Every open question** with what's known and what's needed
- **Every process** step by step (not just "they have an onboarding process" but the actual 12-step workflow)
- **Every technical detail** - tool names, versions, integrations, what works and what doesn't
- **Every number** - team sizes, costs, timelines, volumes
- **Post-meeting sidebars** (when one person leaves and others keep talking - often the most candid content)

![Dashboard example](_readme_assets/dashboard-mockup.jpg)

## 📁 Vault structure

```
my-wiki/
├── CLAUDE.md               # Schema - how the wiki works
├── README.md               # This file
├── Overview.md             # 📊 Dashboard - the one page to check daily
├── Index.md                # 📑 Catalog of all wiki pages
├── Log.md                  # 📝 Chronological event + wiki change log
│
├── _inbox/                 # 📥 Drop raw sources here
├── _sources/               # 🔒 Archived sources after ingest (don't touch)
├── _workspace/             # ✏️ Your personal scratch space (preps, drafts)
│
├── people/                 # 👤 One page per key contact
├── decisions/              # ✅ Named decisions with rationale
├── workstreams/            # 🔄 Active work threads with action items
├── questions/              # ❓ Open questions and research threads
└── templates/              # 📋 Page templates (used by Claude)
```

### Page types

| Type | Question it answers | Example |
|---|---|---|
| 👤 **Person** | Who is this, what do they care about, what have they said? | `people/John Smith.md` |
| ✅ **Decision** | What was decided, why, what alternatives were rejected? | `decisions/Use PostgreSQL over MongoDB.md` |
| 🔄 **Workstream** | What's the status of this work, what are the next steps? | `workstreams/API Integration.md` |
| ❓ **Question** | What's unresolved, what do we know so far? | `questions/Migration ownership.md` |

### Key files

| File | What it is | When to read |
|---|---|---|
| 📊 **Overview.md** | Dashboard with full status snapshot | Before meetings, daily scan |
| 📝 **Log.md** | Every event + every wiki change, chronologically | When you need the full timeline |
| 📑 **Index.md** | All wiki pages organized by type | When browsing by category |
| ⚙️ **CLAUDE.md** | The schema that controls everything | When you want to change how the wiki works |

## 💬 Commands reference

| Command | What happens |
|---|---|
| `set up wiki for [name]` | Creates vault structure (one-time) |
| `ingest` | Processes all files in `_inbox/` |
| `ingest [path]` | Processes a specific file |
| `ingest this: [text]` | Processes pasted text |
| `done [description]` | Marks action item complete, updates wiki |
| `lint wiki` | Runs health checks, auto-fixes what it can |
| Free-form question | Searches wiki, synthesizes answer with `[[links]]` |

**Every command shows proposed changes and waits for your confirmation before modifying anything.**

## 📎 Source types

| What you have | What to do |
|---|---|
| Meeting transcript (.md, .txt) | Drop in `_inbox/`, say `ingest` |
| Slack thread | Copy-paste into `_inbox/` as `.md`, or paste directly with `ingest this:` |
| PDF or document | Drop in `_inbox/` |
| Quick verbal note | `ingest this: [your note]` |
| Fathom/Grain recording | Export transcript to `_inbox/`, say `ingest` |

Sources can be in any language. Wiki content is always written in English.

## 📋 Rules

- ✅ **Don't edit wiki pages manually.** Tell Claude what to change - this keeps the Log accurate.
- 🔒 **`_sources/` is immutable.** Archived originals, never modified.
- 📥 **`_inbox/` is a drop zone.** Files go in, get processed, move to `_sources/`.
- ✏️ **`_workspace/` is yours.** Ask Claude to "save this" and it goes there. Not indexed, not part of the wiki.

## 🔧 Customization

Everything is controlled by `CLAUDE.md`. Don't edit it manually - tell Claude what you want to change:

```
add a new page type called "risk" with fields: severity, likelihood, owner
```
```
change the dashboard to show open risks after action items
```
```
add a rule: always extract compliance requirements from sources
```
```
connect Linear for task tracking
```

Claude will update `CLAUDE.md`, add templates, and adjust its behavior accordingly. This way the schema stays consistent and you don't need to know the exact syntax.

Common customizations: adding a task manager (Linear, Jira, Asana), new page types, extraction rules for your domain, language changes, dashboard layout.

## 🏗️ How it works (for the curious)

![How it works](_readme_assets/flow-diagram.jpg)

The wiki follows the three-layer architecture from Karpathy's LLM Wiki pattern:

1. **Raw sources** (`_inbox/` → `_sources/`) - immutable documents that serve as the source of truth
2. **Wiki pages** (`people/`, `decisions/`, `workstreams/`, `questions/`) - LLM-maintained synthesis that compounds over time
3. **Schema** (`CLAUDE.md`) - the configuration that disciplines the LLM's behavior across sessions

Each `ingest` reads a source, extracts structured data, and upserts across multiple wiki pages simultaneously. A single transcript might touch 5-10 pages. Cross-references (`[[wiki links]]`) create a navigable graph. The Log.md provides a complete audit trail of both business events and wiki changes.

The key insight: the wiki is a **persistent, compounding artifact**. Context accumulates instead of being re-derived on each conversation. After 20 ingested sources, Claude knows every person, every decision, every open thread - and can answer questions that span months of history.

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.
