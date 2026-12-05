---
title: "Querying Notes with Dataview Tables"
description: "Turn properties into a working index: the three queries that replace manual lists, why a table is better than a folder, and the property discipline they require."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Knowledge Management"
articleType: "tutorial"
tags: ["Knowledge Management"]
draft: false
seoTitle: "Querying Notes with Dataview Tables"
seoDescription: "Turn properties into a working index: the three queries that replace manual lists, why a table is better than a folder, and the property discipline they require."
---

```bash
grep -rh "^## " src/content/posts/obsidian-properties-guide.md | head -5
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-dataview-tables/evidence.png" alt="Terminal output showing the section structure of the properties guide" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. Queries read properties, so the guide that defines the property names is the schema a table depends on.</figcaption></figure>

A folder answers one question: where did I put it. A query answers the questions that actually come up: what is unfinished, what is stale, what belongs together.

Dataview is the plugin that makes Obsidian notes queryable. It reads the frontmatter properties and inline fields, and renders a table from them. The value is not the plugin; it is the property discipline a query forces.

## The properties a table needs

A table is only as good as the fields it sorts by. Four cover most publishing work.

`status` marks where a note sits: draft, review, published. `updated` records the last meaningful change. `type` separates an article from a note from a source. And `tags` groups by subject.

Without these, a query returns every note and sorts by filename, which is a folder listing with extra syntax and none of the benefits of a query.

The properties do not need to be many. They need to be consistent: the same spelling, the same casing, the same value vocabulary. `status: Draft` and `status: draft` produce two groups in a table and one confusing result.

## Query one: what is unfinished

The most useful table is the one that shows work in progress, sorted by how long it has been in progress.

```dataview
TABLE status, updated, type
FROM "notes"
WHERE status != "published"
SORT updated ASC
```

The `SORT updated ASC` is deliberate. The note that has been unfinished longest appears first, which is the one most likely to be abandoned or obsolete. Sorting by status instead would group the table by a field whose values rarely change, which produces a list that looks organised and says nothing about what to do next.

This replaces a manual "in progress" list, which is always out of date because updating it is a separate task from doing the work.

## Query two: what has not been touched

A second table finds notes that were published and then forgotten. For a content site, that is the list worth reviewing each quarter.

```dataview
TABLE updated, length(file.inlinks) AS links
FROM "notes"
WHERE status = "published" AND updated < date(today) - dur(180 days)
SORT updated ASC
```

The `length(file.inlinks)` column is the part that makes the table useful. A stale note with many inbound links is a page that still receives attention and may need updating; a stale note with none is a candidate for merging or deletion.

## Query three: what belongs together

A third table groups notes by a property rather than by location, which is how a category emerges from the content instead of being imposed on it.

```dataview
TABLE rows.file.link AS notes
FROM "notes"
GROUP BY type
SORT length(rows) DESC
```

The output is a map of the vault by kind. A type with one note is either a new area or a note that was filed wrongly, and both are worth a look. A type with forty notes is a section of the site that has never been written as a section, and the table makes that visible without opening a single note.

Grouping by a property rather than by folder also exposes a category that has grown without anyone deciding to create it. Ten notes of the same type in three different folders is a section waiting to be written, and the table is the argument for writing it.

## What a table cannot do

A query reads properties; it cannot read intent. A note that is finished but still marked draft will appear in the unfinished list forever, and no query fixes that.

It also cannot replace a curated map. A table sorted by date answers "what is recent", not "what should I read first". The map of content is still the place where judgement lives.

The practical division: tables for maintenance, maps for reading order. A site that uses tables for both produces a list that is accurate and useless.

There is a second limit worth knowing. A query reflects the properties at the moment it renders, so a note with a missing field disappears from a filtered table without any warning. That silence is why the property discipline matters more than the query syntax.

## Keep the query in the note it describes

A query stored in a separate dashboard is easy to forget and easy to break, because the properties it depends on are edited elsewhere.

A better arrangement is to put the query where it is read. A project note contains the query for its own tasks; an index note contains the query for its own section. The query moves with the context.

The dashboard still has a place, for the two or three queries that are genuinely global. Everything else belongs closer to the work.

## Verification

Check four things after building the first tables.

Every note that should appear in a table does, which confirms the property is spelled consistently. No table shows a group with a single stray value, which is the signature of a casing mismatch. The unfinished table shrinks over a month rather than growing. And each query is stored in a note someone actually opens.

```bash
grep -rl "status:" src/content/posts | wc -l
```

A count lower than the number of notes means some notes have no status, and they are invisible to every query that filters on it.

## Limitations and recommendation

This guide covers Dataview tables for a publishing vault. It does not cover inline queries, JavaScript queries, or the performance of a query across a very large vault.

The recommendation is to settle four properties, write three queries, and put each query in the note that needs it. A table is a maintenance tool; the reading order still belongs in a map.

Continue with [properties](/blog/obsidian-properties-guide/) and [tags versus folders](/blog/obsidian-tags-vs-folders/).
