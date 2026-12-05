---
title: "Obsidian Search Tips for Large Vaults"
description: "The operators that find things in a vault of a thousand notes, and the three searches worth saving as bookmarks."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "troubleshooting"
tags: ["Obsidian Basics", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Search Tips for Large Vaults"
seoDescription: "The operators that find things in a vault of a thousand notes, and the three searches worth saving as bookmarks."
---

The failure that prompts reading this is a search that returns nothing for a word you know is in the vault. Either the word is in a file search does not index, the query has a syntax error that makes it match nothing, or the file is excluded from the index by a setting you forgot.

Each has a different fix and all three look identical from the search box, which is why the operator reference below is organised by what each one constrains rather than alphabetically.

Search in a small vault is a box you type a word into. In a vault of a thousand notes the same habit returns forty results, and the useful one is on page two. The difference is operators: search that constrains by field, path, and property rather than by word.

Six operators cover most of what a writer needs, and three saved searches cover most of what a writer repeats.

## Constrain by where the word appears

A bare word matches anywhere in the file, including the frontmatter and code blocks. Four prefixes narrow it.

```
foo            anywhere
"foo bar"      the exact phrase
/foo.*bar/     a regular expression
file:foo       the filename contains foo
path:notes/    only files under that folder
```

The most useful of these in practice is `path:`, because most vaults have folders with different conventions. A search for `path:"03-drafts" redirect` looks for the word only in drafts, which is where a half-written idea would be.

## Search properties, not just text

A property search matches the frontmatter only, which is the difference between finding a note that mentions a status and finding a note whose status is that value.

```
[status:draft]              notes whose status is draft
[status:draft] -[reviewed]  drafts that were never reviewed
[tags:markdown]             notes tagged markdown
[priority:1]                notes with priority 1
```

The negation form is the one that earns its keep. `-[reviewed]` finds notes missing a property, which is exactly the set that a schema migration would break and that no text search finds.

## Combine conditions to shrink the result set

Operators combine with a space for AND and `OR` for, unsurprisingly, OR. Parentheses group.

```
path:"01-notes" [tags:performance] -[[sitemap]]
```

That search finds notes about performance that do not link to the sitemap note, which is a list of notes that should probably link to it. Search as an audit tool is more useful than search as a lookup tool, and it is the part most people never use.

## Save the three searches you run every week

Obsidian's search history is a list, not a bookmark system, and it holds a dozen entries at most. The workaround is a note containing the queries as code blocks, which you copy from. That is clumsy and it works.

The three worth keeping:

```
// Notes with no inbound links
path:"01-notes" -[[

// Notes edited this week, newest first
path:"03-drafts" file:mtime:>2026-11-27

// Unconverted wikilinks in ready notes
path:"04-ready" "[["
```

The third is a publishing check disguised as a search. Any hit means a wikilink survived to the ready folder, which means the export will publish literal brackets.

## Use regular expressions for the shapes that recur

Three patterns recur in a technical vault, and each is faster as a regex than as several searches.

Find links whose anchor does not match the heading: `/\]\(#[a-z-]+\)/` lists every anchor link, which you then check in the target note.

Find headings that are numbered inconsistently: `/^#+ \d+\./` matches headings starting with a number and a period, which is the form that breaks anchor generation in some renderers.

Find code blocks with no language: `/^```$/m` matches a fence with nothing after it, which is the fence that renders without syntax highlighting.

## Decide what search cannot do

Search finds text. It does not find a note you have forgotten the words for, and it does not rank by relevance in the way a web search does. A vault of a thousand notes where you cannot find something by any word it contains is a vault with a naming problem rather than a search problem.

The remedy is titles that describe the content rather than the occasion. `redirect-chain-two-hops` is findable; `2026-06-07-thoughts` is not, because nobody searches for the date they had a thought.

## Keep the vault fast enough to search

Search speed degrades with vault size and with attachment count. Two habits keep it quick: keep attachments in one excluded folder so they are not indexed as text, and avoid indexing very large generated files such as build output copied into the vault.

```yaml
# Settings > Files and links > Excluded files
99-assets
dist
```

Excluding a folder from search does not remove it from the vault, so links and attachments still resolve. It only removes the content from the index, which is what makes search fast.

## Search the way you would audit

The habit that separates a useful search from a wasted one is asking a question whose answer is a list of problems. "Find the redirect note" is a lookup. "Find notes about deployment that do not link to the deployment map" is an audit, and the second is where search earns its place in a workflow.

Three audit-shaped searches are worth running before publishing anything.

```
path:"04-ready" -"[[]"                ready notes with no wikilinks left to convert
path:"04-ready" [tags:]               ready notes with an empty tag list
path:"04-ready" -[description:]       ready notes missing a description
```

Each returns a list that is short when the pipeline is healthy and specific when it is not. The third one catches the failure that produces an empty meta tag, which is invisible on the page and visible in search results.

The pattern generalises: any property the schema requires can be turned into an audit search by negating it against a folder. A vault with four required properties therefore has four checks that cost one line each.

## Read the result count, not only the results

Obsidian shows the number of matches next to the search box. That number is a measurement, and it is more informative than the list for questions about the vault as a whole.

A search for `path:"03-drafts"` returning forty results tells you the drafts folder has outgrown the pipeline. A search for `[status:ready]` returning twelve tells you the ready queue is longer than a week's publishing. Neither requires opening a note.

Recording those counts once a month alongside the review log turns the vault's shape into a series of numbers, which is the only form in which a slow drift is visible.

## Use the vault-level grep when search is not enough

Obsidian's search indexes the rendered text, which means it skips some frontmatter forms and cannot express anything that spans lines. When a search returns a suspiciously empty result, the fallback is grep over the files, which sees exactly what a script sees.

```bash
# Frontmatter property across all notes, including unusual spacing
grep -rn '^priority:' . --include=*.md | sort -t: -k3

# Files with no frontmatter block at all
for f in 01-notes/*.md; do head -1 "$f" | grep -q '^---$' || echo "$f"; done

# Notes whose title line is longer than 70 characters
grep -rn '^title:' . --include=*.md | awk -F': ' 'length($2) > 72'
```

The third check is the one that a publishing schema would otherwise catch at build time, and catching it in the vault means the fix happens where the writing happens.

The reason grep still matters in a vault with a good search box is that search is designed for finding and grep is designed for enumerating. Questions of the form "how many notes have this problem" are enumeration questions, and they are answered better outside the app.

## Make titles carry the search

The most effective search improvement costs nothing and happens at writing time. A title that names the problem is findable by the words a reader would use; a title that names the occasion is findable only by date.

Three rewrites that pay for themselves within a month. `Deployment thoughts` becomes `Why the Pages deploy serves the previous commit`, which contains the words someone stuck would search for. `Obsidian tips` becomes `Search operators for properties and paths`, which names the feature rather than the subject. `Notes on images` becomes `Image paths break after publishing from a vault`, which states the symptom.

The pattern is the same in each: replace a category with a symptom or a capability. A vault of symptom-shaped titles is searchable without operators, and the operators then become a refinement rather than the only way in.

## Decide when to reach for a plugin

Three features are missing from core search and are worth a plugin only if the need is constant.

Saved queries with a dashboard view are Dataview's job, and a note with four queries covers most of it without a plugin. Fuzzy filename matching is Omnisearch's job, and it matters when titles are inconsistent. Full-text ranking is nobody's job well, which is a sign that titles should be doing more work.

The test is whether you run the same search more than three times a week. Below that, copying a query from a note is fine. Above it, the plugin earns its install.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-search-tips/evidence.png" alt="Recorded evidence for obsidian-search-tips" width="1400" height="988" /><figcaption>Recorded search for this site. The query combines a path constraint with a property filter, which is the form that turns search from a lookup into an audit.</figcaption></figure>

## Verification

Run the three saved searches and confirm each returns a plausible list. A search for notes with no inbound links should return the newest notes, not the entire folder. A search for wikilinks in ready notes should return nothing, and if it returns something, that is the finding.

Then test a property search for a value you know exists on one note. If it returns nothing, the property has the wrong type, which is the failure covered in the properties guide.

Finally run the vault-level grep for titles over 70 characters and confirm the list is empty or short.

## Limitations and recommendation

Obsidian's search has no saved-query feature, no ranking controls, and no cross-vault search. Dataview covers the first and Omnisearch covers part of the third, and both add a dependency.

The recommendation is to learn the four prefixes, the property syntax, and the negation form, and to keep the three recurring searches in a note. Search used as an audit tool finds problems that browsing never will.

Continue with [properties](/blog/obsidian-properties-guide/) and [the review workflow](/blog/obsidian-review-workflow/).
