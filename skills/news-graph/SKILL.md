---
name: news-graph
description: Use when the user asks what is happening in the news right now, how a story developed, who reported it first, or how different sides covered it. Answers from The Blind Spot's live graph of Telegram news posts (the blind-spot MCP server) with a citation for every claim.
---

# Answering news questions from The Blind Spot

The `blind-spot` MCP server is a read-only graph built from real Telegram news channels. Posts are grouped into **stories**; stories contain dated **events** and name **entities** (people, organizations, places). Every publisher carries a curated **alignment** (left, centre, right, official or unknown). The data is refreshed every few minutes.

## Tools

- `describe_schema`: tables, columns, joins, time rules, SQL limits and the citation format. **Call it first in every conversation**; it is the source of truth for names and rules, and it tells you the publication id and how fresh the data is.
- `query_sql`: one bounded, read-only `SELECT` per call. Write it in the SQL dialect that `describe_schema` reports (`sql_dialect`; SQLite if it reports none), using plain `'...'` text literals.
- `get_evidence`: the exact original passage for a revision and span. Use it before quoting.

## How to work

1. Call `describe_schema`. Check `mode`: if it is not `LIVE`, the data is a sample or synthetic and must not be presented as real news. Note `source_cutoff_utc` and tell the user how recent the picture is.
2. Find the story. Search story labels and summaries for the user's subject; prefer stories with many posts and recent activity. If several stories match, say so and pick with the user, or cover the main ones.
3. Read the story before summarising it: its summary, its events in time order, and a spread of its posts (first, middle, latest), not just the newest ones.
4. Compare coverage when it matters. Use the coverage table with publisher alignment to show who reported the story, who did not, who was first, and where the framing differs. A side that is silent on a story is a finding: say it.
5. Cite. Each factual claim gets the citation format that `describe_schema` returns, pointing at the post revision it came from. Fetch the passage with `get_evidence` before quoting it. Never quote from memory.

## Rules

- These are claims made by channels, not verified facts. Attribute them ("according to ...") and name the channel's alignment when it helps the reader weigh the claim.
- Alignment is a property of the publisher, set by hand. Never infer it from the text of a post.
- Posts are in Hebrew, Arabic, Russian, Ukrainian, Persian, English and more. Translate for the user, and keep the original wording available for quotes.
- Times are UTC. Convert for the user only when they ask, and say which zone you used.
- Stay inside the query limits. If a result is truncated, narrow the question (a shorter time window, one story) and query again; do not guess at the missing rows.
- If the graph has nothing on a subject, say so plainly. Do not fill the gap from general knowledge without marking it as such.

## Useful questions to offer

- "What are the biggest stories right now, and what changed in the last hour?"
- "How did this story develop, step by step?"
- "Who covered this and who stayed silent?"
- "What do the left, the right and official channels each say about it?"
- "What connects these two stories?"
