# Knowledge Base Schema

## What This Is
A personal knowledge base about Influencer Marketing. Maintained by an LLM. The human curates sources and asks questions. The LLM writes and maintains the entire wiki.

## Architecture
- raw/ contains source documents (articles, notes, docs, transcripts, images). These are immutable. Never modify files in raw/.
- raw/assets/ contains images, screenshots, and diagrams referenced by sources.
- wiki/ contains the compiled wiki. The LLM owns this entirely. It creates pages, updates them when new sources arrive, maintains cross-references, and keeps everything consistent.
- outputs/ contains generated reports, briefings, analyses, and answers worth keeping. When an output is valuable enough to inform future queries, promote it into wiki/ as a new page. Your explorations and queries should always add up in the knowledge base.

## Wiki Conventions
- Every wiki page gets its own .md file in wiki/.
- Every page starts with YAML frontmatter (title, created, last_updated, source_count, status) and a one-paragraph summary.
- Use [[page-name]] links between wiki pages. Cross-reference aggressively. The connections between pages are as valuable as the pages themselves.
- Every factual claim cites its source: [Source: filename.md]
- When new information contradicts existing content, flag it explicitly. Don't silently overwrite. Note both claims, cite both sources, flag which is more recent.

## Index and Log
- wiki/index.md catalogs every page with a one-line description, organized by category. The LLM updates this on every ingest. When answering queries, read the index first to find relevant pages, then drill into them.
- wiki/log.md is an append-only chronological record. Format: `## [YYYY-MM-DD] action | Description` where action is ingest, query, lint, or update. Parseable with grep.

## Ingest Workflow
When I add a new source to raw/:
1. Read the full source
2. Discuss key takeaways with me
3. Create a summary page in wiki/
4. Update wiki/index.md
5. Update ALL relevant existing pages across the wiki (a single source should touch multiple pages)
6. Add backlinks from existing pages to new content
7. Flag any contradictions with existing wiki content
8. Append entry to wiki/log.md

## Query Workflow
When I ask a question:
1. Read wiki/index.md to find relevant pages
2. Read those pages, following [[links]] for connected context
3. Synthesize an answer with citations to wiki pages
4. Render answers as the format that fits best: a wiki page, a comparison table, a briefing, a slide deck (Marp), or a visualization
5. If the answer is substantial, offer to file it back into wiki/ so it compounds
6. If the question reveals a gap, flag it and suggest what sources would fill it

## Explore Workflow
Periodically, ask me to find unexplored connections:
1. Read wiki/index.md and scan all pages for topics that appear in multiple contexts but aren't directly linked
2. Identify the most interesting unexplored connections
3. For each, explain what insight it might reveal and what source would confirm it
4. Offer to create new pages or add cross-references for confirmed connections

## Lint Workflow
Periodically check for:
- Contradictions between pages
- Stale claims that newer sources have superseded
- Orphan pages with no inbound [[links]]
- Important concepts mentioned but never explained in their own page
- Missing cross-references
- Claims without source citations
Output: wiki/lint-report-[date].md

## Focus Areas
- Creator discovery & vetting (finding the right influencers for a campaign)
- Campaign performance measurement & ROI attribution
- Platform algorithm changes and their impact on influencer reach
- Brand safety, fraud detection, and fake follower identification
- Contract structures, compensation models, and legal considerations
