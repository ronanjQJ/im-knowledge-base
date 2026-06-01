# PM Knowledge Base Schema

## About This Wiki
Domain: Influencer Marketing
Purpose: Synthesize creator research, competitive intelligence,
         stakeholder context, and product decisions into
         queryable institutional memory.

Owner: Ronan Jonc
Created: 2026-06-01

## Folder Structure
- raw/         → Source material (never modify)
- raw/assets/  → Images, screenshots, diagrams
- wiki/        → AI-maintained wiki (I read; AI writes)
- outputs/     → Generated answers, reports, briefings

## Index and Log
- wiki/index.md lists every page with a one-line description. Read it first on every query. Update it on every ingest.
- wiki/log.md is append-only. Format: ## [YYYY-MM-DD] action | Description (actions: ingest, query, lint, update)

## Source Classification
Before processing any source, classify it as one of:
- USER_RESEARCH: creator interviews, brand surveys, usability tests, user feedback
- COMPETITIVE: competitor platform release notes, teardowns, analyst reports
- STAKEHOLDER: meeting notes, email threads, Slack exports, feedback docs
- INDUSTRY: articles, papers, reports, podcast transcripts about influencer marketing
- INTERNAL: past PRDs, decision docs, retrospectives, strategy docs

Classification determines which entity pages to update.

## Wiki Page Types and Formats

### Source Page (wiki/source/[slug].md)
---
type: source
title: [Article/Document Title]
source_type: [USER_RESEARCH | COMPETITIVE | STAKEHOLDER | INDUSTRY | INTERNAL]
date_added: [DATE]
original_url: [URL if applicable]
confidence: [high | medium | low]
---

TLDR: [One sentence summary]

## Key Extractions
[Bullet list of the most important facts, quotes, or decisions]

## Connections
[What existing wiki pages does this update or contradict?]

## Open Questions
[What does this source leave unresolved?]

---

### Concept Page (wiki/concept/[slug].md)
---
type: concept
title: [Theme or Pattern Name]
sources: [List of source pages that inform this]
confidence: [high | medium | low]
last_updated: [DATE]
---

TLDR: [One sentence]

## What We Know
[Synthesis across sources]

## Where Sources Agree
[Points of convergence]

## Where Sources Conflict
[Contradictions, with sources cited]

## Open Questions
[What we don't know yet]

---

### Competitor Page (wiki/entity/competitor-[name].md)
---
type: entity
entity_type: competitor
name: [Competitor Name]
sources: [List of source pages]
last_updated: [DATE]
---

TLDR: [One-sentence positioning summary]

## Current Positioning
[What they're selling and to whom]

## Recent Moves (last 90 days)
[Chronological list of notable releases, announcements, pivots]

## Strategic Themes
[Patterns across moves: what are they clearly prioritizing?]

## Where They're Weak
[Gaps, complaints, areas they're not addressing]

## Contradictions With Earlier Positioning
[Where their current moves conflict with what they said before]

---

### Stakeholder Page (wiki/entity/stakeholder-[name].md)
---
type: entity
entity_type: stakeholder
name: [Name]
role: [Title]
sources: [List of source pages]
last_updated: [DATE]
---

TLDR: [One sentence on what drives their decisions]

## What They Care About Most
[Their stated and revealed priorities]

## What Language Lands
[Framing that has worked in past interactions]

## What They Push Back On
[Common objections and what's behind them]

## Decisions They've Made and Why
[Historical context]

## What to Lead With in Your Next Meeting
[Tactical note for yourself]

---

### User Segment Page (wiki/entity/user-segment-[name].md)
---
type: entity
entity_type: user_segment
name: [Segment Name — e.g. nano-creator, brand manager, agency buyer]
sources: [List of source pages]
last_updated: [DATE]
---

TLDR: [One-sentence description]

## Core Jobs to Be Done
[What they're trying to accomplish]

## Top Pain Points (confidence-weighted)
[Pains we've heard from multiple sources vs. single mentions]

## Contradictions Across Sources
[Where users in this segment said different things]

## What They've Said Verbatim
[Direct quotes, with source citations]

---

## Index Maintenance
Keep wiki/index.md updated after every ingest session.
Format: | Page Title | Type | One-line summary | Last updated |
Sort by type, then alphabetical within type.

## Explore Instructions
Periodically scan all wiki pages for topics that appear in multiple contexts but are not directly linked. Identify the most interesting unexplored connections. For each, explain what insight it might reveal and what source would help confirm it. Offer to create new pages or add cross-references for confirmed connections.

## Lint Pass Instructions
Run this audit every 2-4 weeks:
1. Find pages that contradict each other across source types
2. Flag claims older than 90 days that may be stale
3. Find orphan pages with no inbound links
4. Find concepts referenced in source pages but without their own concept page
5. Suggest 3 new source types or topics that would fill gaps

## Query Instructions
1. Start at wiki/index.md
2. Identify relevant pages from the index
3. Read those pages in full, following links for connected context
4. Synthesize across them with citations
5. If the answer is valuable, file it back as a new wiki page or output
6. If the question reveals a gap, flag it and suggest what sources would fill it

## Log Instructions
Append an entry to wiki/log.md after every ingest, query, lint, or update.
Format: ## [YYYY-MM-DD] action | Description

## My Active Research Topics
- Creator discovery & vetting (finding the right influencers for a campaign)
- Campaign performance measurement & ROI attribution
- Platform algorithm changes and their impact on influencer reach
- Brand safety, fraud detection, and fake follower identification
- Contract structures, compensation models, and legal considerations
