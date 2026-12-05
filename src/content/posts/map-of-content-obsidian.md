---
title: "Map of Content Notes in Obsidian"
description: "A map of content is an index with an argument. How to build one that stays useful past twenty notes instead of decaying into a list."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Knowledge Management"
articleType: "tutorial"
tags: ["Knowledge Management", "ObsidianFlow"]
draft: false
seoTitle: "Map of Content Notes in Obsidian"
seoDescription: "A map of content is an index with an argument. How to build one that stays useful past twenty notes instead of decaying into a list."
---

A map of content is an index note that links the notes on one subject. Most of them fail at around twenty entries, for a specific reason: they are built as a list, and a list has no structure to reorganise. Adding the twenty-first entry means deciding where it goes among twenty others with no grouping to guide the decision.

The version that survives is an index with an argument. It states what the subject is, divides it into a handful of parts, and places each note in exactly one part. Then adding a note is a decision about which part it belongs to, which is a much easier decision than where it goes in a list.

## Decide the subject boundary before writing the map

A map of content needs a boundary that excludes things. "Web performance" is too wide, because it includes everything from image formats to database indexes. "Static site performance for content sites" is workable, because it excludes applications with server rendering and excludes databases.

Write the boundary as one sentence at the top of the map. It is the part readers skip and the part that keeps the map coherent.

```markdown
# Performance map

Everything about making a static content site load quickly: images,
fonts, JavaScript weight, and how to measure each. Excludes server
rendering, databases, and CDN configuration.
```

The exclusion clause is the useful half. Without it, every note tangentially about speed looks like it belongs, and the map grows until it is a folder.

## Group by decision, not by topic

The usual grouping is by topic — images, fonts, JavaScript — and it works until a note spans two topics. A note about font loading is also about layout shift, and a note about image sizing is also about responsive markup.

Group by the decision a reader is trying to make instead. For a performance map, four decisions cover most visits:

```markdown
## Is the page slow, or does it only feel slow
- [[field-data-performance]] — what real users experience
- [[pagespeed-insights-workflow]] — reading the lab report

## What is the largest thing on the page
- [[improve-lcp-static-site]]
- [[image-compression-workflow]]

## What moves after load
- [[fix-cls-blog-layout]]
- [[font-loading-performance]]

## What costs more than it returns
- [[reduce-third-party-scripts]]
- [[javascript-budget-static-site]]
```

Each note now sits under exactly one decision, even when it touches two topics. The placement is justified by the reader's question rather than by the note's subject matter, which is a rule that resolves ambiguity instead of creating it.

## Keep the entry descriptions to one line

Every entry in the map needs a phrase that says what the note answers. Without it, the reader has to open each note to find out what it contains, and the map becomes a table of contents with no information.

One line, written as a question or a result:

```markdown
- [[improve-lcp-static-site]] — how to find and fix the element that delays the largest paint
```

Not a summary of the note's structure. The line's job is to let a reader skip the note confidently, which requires saying what the note is for rather than what it covers.

## Order entries by the sequence a reader would follow

Within a group, order matters. The useful order is the one a reader would actually proceed through: measure first, then the largest fix, then the smaller ones.

That is usually not alphabetical, and it is usually not the order the notes were written in. Writing order reflects the author's learning; the reader needs the order of the task.

When no sequence is obvious, put the note that answers the group's question most directly first, and let the rest follow in decreasing relevance. A group of four notes with no clear order is a sign that the group should be split.

## Build the map from a query, then freeze it

The temptation is to generate the map with Dataview, so it stays current automatically. That works for a folder index and fails for a map of content, because automatic generation cannot group by decision.

A hybrid works better: query to find notes that are not yet in any map, then add them by hand.

```dataview
LIST
FROM "03-notes"
WHERE !contains(file.outlinks, [[Performance map]]) AND !contains(file.inlinks, [[Performance map]])
```

That query lists notes outside the map, which is a much shorter list than all notes. Review it monthly and either add the note to a group or decide it belongs to a different map.

## Give each map a status line

A map needs to say how current it is, or readers will assume it is complete. One line at the bottom, updated when the map is reviewed:

```markdown
_Reviewed 2026-12-04. 14 notes. Missing: anything on caching headers._
```

The "missing" part is the valuable half. It tells a reader that the absence of a note on caching is known rather than an oversight, and it gives the author a to-do list that is written at the moment of highest context.

## Link maps to each other, sparingly

A vault with five maps needs a top-level index that links them. That index is itself a map, and it should stay at the level of one line per map.

```markdown
# Vault index

- [[Performance map]] — measuring and fixing load speed
- [[Publishing map]] — vault to site, export and validation
- [[Markdown map]] — syntax, frontmatter, and portability
```

Do not link every map to every other map. Two maps that overlap should be resolved by moving notes, not by cross-linking, because cross-links between overlapping maps leave the overlap in place.

## Detect the map that has become a folder

A map has failed when its entries are grouped by folder name. That means the structure came from the filesystem rather than from the reader's questions, and the map adds nothing over browsing the sidebar.

The check is to read the group headings only. If they are nouns that match folder names — "Tutorials", "Reference", "Notes" — the map is a folder listing. If they are questions or decisions, the map is doing work.

<figure class="evidence-figure"><img src="/images/evidence/map-of-content-obsidian/evidence.png" alt="Recorded evidence for map-of-content-obsidian" width="1400" height="988" /><figcaption>Recorded map note for this site. Group headings are reader questions rather than folder names, which is the property that keeps a map from decaying into a directory listing.</figcaption></figure>

## Verification

Read the map as a reader would. Every group heading names a decision or a question. Every entry has a one-line description that lets you decide whether to open it. Every note in the subject is present, verified against the query for unlinked notes. And the status line names what is missing.

Then check the reverse: open three random notes in the subject and confirm each links back to the map. A map that is not linked from its notes is reachable only from the index, which means most readers never find it.

## Limitations and recommendation

Maps of content work for a subject with fifteen to sixty notes. Below fifteen, a tag or a folder is enough. Above sixty, one map becomes unreadable and the subject needs splitting into several maps with a parent index.

The recommendation is to write the boundary sentence first, group by decision, and keep one line per entry. A map that answers "where do I start" is worth maintaining; a map that lists everything is a folder with extra steps.

Continue with [linking notes](/blog/linking-notes-obsidian/) and [tags versus folders](/blog/obsidian-tags-vs-folders/).
