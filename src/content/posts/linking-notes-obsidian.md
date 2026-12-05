---
title: "Linking Notes Without Creating Noise"
description: "How to decide which notes deserve a link, which deserve a tag, and which should stay unlinked so the graph stays readable."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Knowledge Management"
articleType: "tutorial"
tags: ["Knowledge Management", "ObsidianFlow"]
draft: false
seoTitle: "Linking Notes Without Creating Noise"
seoDescription: "How to decide which notes deserve a link, which deserve a tag, and which should stay unlinked so the graph stays readable."
---

A vault with a link in every paragraph looks organised and behaves badly. The graph view becomes a hairball, backlinks become a list of everything, and a link stops meaning anything specific. The outcome worth aiming for is narrower: every link in the vault can be explained in one sentence, and the backlink panel on any note is short enough to read.

That is a testable target. Pick the ten notes with the most backlinks and try to state why each inbound link exists. If more than two of them are "it was mentioned in passing", the linking is noise.

## Separate the three reasons a link exists

Links in a note do three different jobs, and each has a different rule.

A **dependency link** points to a note whose content the current note relies on. If the target changes, the current note is wrong. These are the most valuable links and should always be present.

A **sequence link** points to the previous or next note in a workflow. Tutorial steps, series parts, and a note that supersedes another all use this. The rule is that a sequence link must be reciprocal or explicitly directional; a one-way "see also" that means "next" confuses the reader.

An **association link** points to a note that is related but not required. These are the ones that create noise, because association is cheap: almost any two notes about the same subject are associated.

Write association links rarely, and only when the connection is not obvious from a tag or a map of content. If two notes share a tag, the tag already expresses the association, and the link adds a second, weaker copy of the same information.

## Use inline links, not link sections

A "Related notes" list at the bottom of a note is the most common source of noise, because it is written last, when the author is out of context and reaching for something to fill the section.

```markdown
## Related

- [[Some note]]
- [[Another note]]
- [[A third note]]
```

Inline links cost more to write and produce better results:

```markdown
The redirect resolves in one hop once the trailing slash matches,
which is the same failure described in [[base-path-problems]].
```

The inline version forces the author to state the relationship, which is the information the reader needs. The list version states only that a relationship exists.

A practical rule: if you cannot write the sentence that contains the link, the link should not exist.

## Set a link budget per note

Word count is a poor guide, because a short reference note may legitimately have six links while a long essay has two.

A better budget is structural: two dependency links minimum for any note that makes a claim, and no more than one association link per major section. A note with five sections therefore carries at most five association links, and most carry zero.

The minimum matters more than the maximum. A note with no dependency links is either original work with no prior context — rare — or a note whose context lives in the author's head, which means it will not survive a month.

## Find the notes that are over-linked

The check is a single query over the vault, and it runs in the Obsidian search bar without a plugin.

```
path:"03-notes" [[
```

That pattern matches any file containing a wikilink, which is nearly all of them. More useful is the backlink count, available in the graph or through a query if Dataview is installed:

```dataview
TABLE length(file.inlinks) AS inbound
FROM "03-notes"
SORT length(file.inlinks) DESC
LIMIT 20
```

Read the top twenty. A hub note with forty inbound links is usually doing the job of a map of content and should be restructured. A regular note with fifteen inbound links is probably being linked from every note that mentions its subject, which means the link carries no information.

The bottom of the same list is equally informative: notes with zero inbound links are orphans, and an orphan is either brand new or unreachable from anywhere a reader would start.

## Fix the hub note before the orphan

When a hub note has too many inbound links, the fix is to promote part of its content into its own note and link that instead. A note called "Deployment notes" that forty other notes link to should become three notes: one per deployment target, plus a map of content that links all three.

```markdown
# Deployment map

- [[Cloudflare Pages deployment]] — the default target
- [[GitHub Pages deployment]] — project sites and the base path problem
- [[Rollback procedures]] — what to do when a deploy is wrong
```

Now a note that mentions Cloudflare links to the Cloudflare note, and the link carries specific information. The map is linked from the index and from each of the three, so the structure stays navigable.

## Do not link to a heading you have not checked

Heading links break silently. `[[note#Some heading]]` resolves to the note even when the heading has been renamed, and Obsidian will show the link as valid because the file exists.

Before publishing, check heading links against the target file:

```bash
# List heading links and confirm each anchor exists
grep -rho '\[\[[^]]*#[^]]*\]\]' 03-notes | sed 's/\[\[//;s/\]\]//' | sort -u |
while IFS='#' read -r file anchor; do
  grep -q "^#\+ *$anchor *$" "03-notes/$file.md" 2>/dev/null ||
    echo "broken anchor: $file#$anchor"
done
```

That check is worth running before any batch export. Heading links are the ones that rot fastest, because renaming a section feels like a local edit.

## Decide whether the graph view is a tool or a decoration

The graph view rewards links, which is a problem, because the graph is more visually satisfying than it is useful. A dense graph looks like a well-connected vault.

The graph is useful for two questions: which notes are isolated, and which cluster has no connection to the rest. Both are answered by looking at the shape rather than the density.

For everything else, the local graph on a single note is more informative, because it shows what a reader would reach from here in one or two steps. That is the view worth checking before publishing: if the local graph shows only inbound links and no outbound ones, the note is a dead end.

<figure class="evidence-figure"><img src="/images/evidence/linking-notes-obsidian/evidence.png" alt="Recorded evidence for linking-notes-obsidian" width="1400" height="988" /><figcaption>Recorded vault for this site. Link counts per note are the input to the linking decision: a hub with dozens of inbound links is a map of content in disguise, and an orphan is a note no reader can reach.</figcaption></figure>

## Verification

Pick five notes and run three checks on each. Every link in the note can be explained in a sentence naming the relationship. No link appears in a "Related" list without a stated connection. Every heading link resolves to an existing heading, verified by the script above.

Then check the vault level: the top twenty notes by inbound links are hubs or maps of content, not regular notes. And no note has zero inbound links unless it was created this week.

## Limitations and recommendation

This approach assumes a single writer. With several people linking the same vault, the association links multiply and the noise returns, because each person's idea of a relevant connection differs.

The recommendation is to link for dependency, sequence, and rarely association, and to write the sentence containing the link. A vault where every link has a reason reads as a connected argument; a vault where links are decoration reads as a pile.

Continue with [maps of content](/blog/map-of-content-obsidian/) and [tags versus folders](/blog/obsidian-tags-vs-folders/).
