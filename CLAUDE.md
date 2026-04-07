# Wiki Schema

> This file instructs Claude Code on how to maintain this Obsidian vault.
> Humans read in Obsidian. Claude writes and maintains everything.
> Single-client engagement vault.

## Setup command

Trigger: user says "set up wiki for [client name]" or just "setup"

1. Ask for client name if not provided
2. Create directories: `_inbox/`, `_sources/`, `_workspace/`, `people/`, `decisions/`, `workstreams/`, `questions/`, `templates/`
3. Generate `Overview.md` with client name filled in
4. Generate empty `Index.md` and `Log.md`
5. Copy page templates into `templates/`
6. Confirm setup is complete
7. Remove this setup instruction block from CLAUDE.md (everything between `## Setup command` and `## Architecture`)

After setup, the vault is ready. User drops sources into `_inbox/` and says `ingest`.

---

## Architecture

Three layers:
1. **Raw sources** (`_inbox/`, `_sources/`) - immutable after archival
2. **Wiki pages** (`people/`, `decisions/`, `workstreams/`, `questions/`) - LLM-maintained
3. **Singletons** (`Overview.md`, `Index.md`, `Log.md`) - LLM-maintained

## File naming

- Wiki pages: title case with spaces, Obsidian-native. `Jane Smith.md`, `Agent evaluation.md`
- No client-name prefixes - single-client vault
- Source files: `{type}-{YYYY-MM-DD}-{slug}.md` in kebab-case
- No special characters in filenames beyond spaces

## Page types and folders

| Folder | Type | Required frontmatter |
|---|---|---|
| `people/` | person | type, name, role, contact, tags |
| `decisions/` | decision | type, date, status, owner, tags |
| `workstreams/` | workstream | type, status, started, owner, tags |
| `questions/` | question | type, raised, raised_by, status, tags |

### Status values

- decision: `proposed` · `decided` · `revisited` · `superseded`
- workstream: `planned` · `in-progress` · `blocked` · `done`
- question: `open` · `answered` · `parked`

## Frontmatter rules

- Every wiki page MUST have `type:` matching its folder
- Every wiki page MUST have `tags:` array
- Dates: ISO 8601 (`2026-04-03`)
- Status fields use exact allowed values above
- Wiki links in frontmatter: `"[[Jane Smith]]"` (quoted)

## Language rules

- **Wiki (all .md files):** always English. Even when source is in another language - extract and write in English.
- **Conversation with user:** respond in whichever language the user writes in.

## Writing style

- Use dashes (`-`) instead of em dashes (`—`) everywhere in the vault.
- Factual, concise, no filler. Internal notes, not a blog.
- Use `[[wiki links]]` for all cross-references to wiki pages.
- Never link into `_sources/`. Cite sources by name and date in prose.
- Attribute claims: "Per the 2026-04-03 kickoff transcript, Jane proposed..."
- Mark uncertainty: use `> [!warning]` callout for contradictions or low-confidence claims.

## Commands

### ingest

Trigger: user says "ingest" or "ingest {path}"

1. Scan `_inbox/` (or read specified file)
2. Extract (see extraction depth rules below)
3. Upsert pages in order: people → decisions → workstreams → questions
4. Update singletons: Index.md, Log.md, Overview.md
5. Move source to `_sources/YYYY-MM/`
6. Print summary of changes

Rules:
- Never silently overwrite existing wiki content
- Append to existing sections, or flag contradictions
- Before creating a new decision/question page, check for existing match

### Extraction depth (CRITICAL)

The wiki is only as good as the extraction. Extract EVERYTHING, not just themes.

**Action items and promises - capture ALL of them:**
- Every "I will", "let me", "I'll send", "I'll show", "we should", "next step is"
- Every request from one person to another ("can you share", "send me")
- Every commitment with or without a deadline
- Format: what, who promised, who it's for, deadline if any, source date

**People details - capture specifics:**
- Tools they use and how (not just "uses ChatGPT" but "uses ChatGPT for investor report preamble drafting")
- Specific pain points they described in their own words
- Team size, who reports to whom, who works with whom
- Personal context that affects work (timezone, travel, capacity)
- Quotes that reveal priorities or concerns

**Technical details - capture precisely:**
- Tool names, versions, configurations mentioned
- Integration specifics (which MCP, which connector, which API)
- Workarounds and their reasons
- What works, what doesn't, what was tried and failed
- Architecture decisions with rationale

**Process details - capture step by step:**
- When someone describes how they do something, capture the full workflow
- Data sources, where data flows, what's manual vs automated
- Specific numbers (how many clients, how long it takes, what it costs)
- Edge cases and exceptions mentioned

**Conversations after the "main" meeting:**
- When a meeting has a post-meeting section (e.g., one participant leaves, others continue talking), extract this section with EQUAL thoroughness.

**What NOT to skip:**
- "Small" promises ("I'll show you X next time") - these are action items
- Tool recommendations shared between participants
- Links, articles, resources shared
- Frustrations, concerns, blockers mentioned in passing
- Organizational politics and dynamics hinted at
- Budget, pricing, invoicing details
- Scheduling decisions ("let's meet Tuesdays", "next call Wednesday")

### Log.md format (variant B - event timeline)

Each ingest appends a block with two sections:

```markdown
## [YYYY-MM-DD] ingest | Source title

### Events
- **YYYY-MM-DD** Event description. [[Link to relevant page]] if applicable.
- **YYYY-MM-DD** Another event.

### Wiki changes
- Created: [[Page name]] (type)
- Updated: [[Page name]] (what changed)
- New question: [[Question title]]
- Action items: N extracted
```

The **Events** section captures what actually happened (business events, decisions, statements) with dates. The **Wiki changes** section captures what Claude did to the wiki. Together they form a complete chronological record.

### lint wiki

Run all checks:
- Orphan pages (no incoming links except from Index.md)
- Stale pages (14 days for in-progress workstreams, 30 for open questions)
- Broken `[[links]]`
- Frontmatter validation (missing fields, invalid status values, bad dates)
- Cross-reference consistency (Overview ↔ workstreams, decisions ↔ workstreams, people ↔ workstreams)
- Index.md sync (every wiki page listed, no dead entries)

Auto-fix: index sync, missing cross-references.
Report: everything else.
Append results to Log.md.

### When user says "done X"

1. **Show what will change** (wiki checkbox, affected pages)
2. **Wait for user confirmation**
3. Update wiki: mark `[x]`, add completion date
4. Append to Log.md

### Confirmation rule (applies to ALL commands)

NEVER modify wiki pages without showing the proposed changes first and receiving explicit user approval. This applies to `ingest` (page creation/updates), `lint wiki` (auto-fixes), and `done X`.

## Overview.md structure

The dashboard. Scannable in 30 seconds.

Sections in order:
1. **Engagement** - scope, start date, status
2. **Key people** - table with name, role, contact
3. **This week** - full status snapshot (see below)
4. **Active workstreams** - table with status, owner, last update
5. **Open action items** - from workstreams, with owner
6. **Open questions** - with age in days and who raised them
7. **Stale items** - from lint. Empty = healthy.
8. **Timeline** - reverse-chronological key events, one line each

### "This week" rules

**Regenerated on EVERY wiki-changing command** (`ingest`, `lint wiki`, `done X`).

Content is a full status snapshot, not just events. Include:
- **Events:** what happened this week (meetings, decisions, deliveries)
- **Completed:** tasks completed since last update
- **In progress:** what's actively being worked on right now
- **Blocked/waiting:** what's stuck and on whom
- **Coming up:** next scheduled calls, deadlines approaching

Calculate dates dynamically: "this week" = last 7 days from today.

## `_workspace/` folder

Personal workspace. Meeting preps, ad-hoc documents, scratch notes, drafts.

- When user asks to "save this" or "write this down" - save to `_workspace/` by default
- This folder is NOT indexed, NOT ingested, NOT part of the wiki graph
- Wiki pages never link into `_workspace/`
- Claude can read from `_workspace/` when asked

## Date handling

Always verify dates by checking system time (`date` command) before writing them into wiki. Never assume the day of the week - calculate it.

## What NOT to do

- Don't create meeting pages. Meetings are sources, not wiki content.
- Don't create concept/topic pages unless explicitly asked. Use tags.
- Don't nest folders deeper than one level.
- Don't modify files in `_sources/`.
- Don't remove content without flagging it in Log.md.
