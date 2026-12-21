---
name: read-once
description: Use when asked to read, summarise or extract from a ticket, doc, wiki page, PR thread, incident write-up or set of sources, especially one that may have been read before.
---

# Read Once

Every source is read once, cited, and saved. Re-reading the same ticket is wasted effort.

**Reuse (load if installed, otherwise follow the link):** [discernment-nudge](https://github.com/anthropics/skills/tree/main/skills/discernment-nudge) for judging what is trustworthy, [research](https://github.com/mattpocock/skills/tree/main/skills/engineering/research) when reading many sources together.

Summaries live in `notes/read-once/` (use the project's notes dir if one exists), one file per source, named `<slug>.md`.

## Step 1: Look for a cached summary first
Before fetching anything, search for the source: grep the notes dir and session files for the URL, ticket id and title. Show the command you ran. If a summary exists, show it with its saved date and source "last updated" date. Fetch the source again only if the user asks or the source's last-updated date is newer; say which.

## Step 2: Read with citations
For every claim in the summary, cite the section heading, comment author/timestamp, or line. Mark each claim as one of:
- **Stated**: the source says it
- **Inferred**: you concluded it; say from what
Do not blend them in one sentence. Quote exact numbers, dates and owners.

## Step 3: Save the summary
Write the file with this header, then the summary:
```
Source: <URL>
Source last updated: <date, or "unknown">
Summarised: <today>
```
Show the saved path.

## Step 4: End with the asks
Finish with 1 to 3 decisions or asks this document needs from the user (not a recap). If it needs none, say "no decision needed" and why.

## Multi-source reading
Do Steps 1 to 3 per source, then add a cross-source note listing contradictions between sources, each with both citations.

## Red flags
- A summary with no citations, or "it seems" with no marker for what is inferred
- Fetching a ticket without checking the cache
- A summary that ends with a recap instead of asks
