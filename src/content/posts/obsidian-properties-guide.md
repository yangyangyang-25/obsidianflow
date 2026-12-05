---
title: "Obsidian Properties Guide for Markdown Notes"
description: "How Obsidian's property panel stores types, why it disagrees with your YAML, and what to do when a query returns nothing."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "troubleshooting"
tags: ["Obsidian Basics", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Properties Guide for Markdown Notes"
seoDescription: "How Obsidian's property panel stores types, why it disagrees with your YAML, and what to do when a query returns nothing."
---

The symptom that brings most people here is a query that returns nothing. The property is visibly present in the note, the query filters on it, and the result set is empty — no error, no warning, just an absent row.

Three causes account for almost every case, and they are distinguishable in under a minute. A quoted value where the query expects a date. A property created with the wrong type and never corrected. A property present on some notes and absent on others, which makes the comparison false rather than null.

The rest of this guide is the diagnosis and the fix, in that order.

## The four types Obsidian infers

The panel shows a type for each property: text, list, number, checkbox, date, or datetime. It infers the type from the value when the property is first created, then remembers it.

```yaml
---
tags: [markdown, yaml]      # list
draft: false                # checkbox
priority: 2                 # number
created: 2026-06-07         # date
---
```

The inference is the source of the problem. `created: 2026-06-07` is a date because it looks like one. `created: "2026-06-07"` is text, because quoting made it a string. Both display similarly in the panel, and only one is comparable to another date in a query.

## Decide the type for each property and keep it

A property's type is not a cosmetic detail; it determines which operations work. A date property can be compared with `date(today)`; a text property cannot. A number property can be sorted numerically; a text property sorts `10` before `9`.

The rule is to write every value in the form that produces the intended type, and to check the type in the panel once rather than per note.

| Property | Intended type | Write it as |
|---|---|---|
| `created` | date | `2026-06-07` (unquoted) |
| `title` | text | `"A title"` (quoted) |
| `tags` | list | `[a, b]` or block list |
| `priority` | number | `2` (unquoted) |
| `draft` | checkbox | `false` (unquoted) |

Quoting a date is the mistake that costs the most time, because the note looks right and the query silently returns nothing.

## Diagnose the query that returns nothing

A Dataview query over a date property fails quietly when one note has a text value. The comparison is false rather than an error, so the note is omitted and nothing reports why.

The diagnostic is to list the values and their types rather than filter on them:

```dataview
TABLE created, typeof(created) AS type
FROM "05-published"
SORT file.name ASC
```

`typeof` is the part that matters. A row showing `string` where the column should show `date` identifies the note that is breaking the query, and the fix is to remove the quotes in that file's frontmatter.

## Handle the property that exists on some notes only

A property added halfway through a vault's life exists on the newer notes and not the older ones. Queries then return null for the older notes, which is correct and often unnoticed.

Two responses, and the choice depends on whether the property is required. A required property means migrating the older notes, which is a script over the frontmatter. An optional property means the query handles null explicitly:

```dataview
TABLE length(file.inlinks) AS inbound
FROM "03-notes"
WHERE !reviewed OR date(today) - date(reviewed) > dur(180 days)
```

The `!reviewed` clause catches the notes that were never reviewed, which is exactly the set a revalidation query should include.

## Use the panel for editing and the file for reading

The panel is better than the source view for editing, because it enforces the type and inserts correct YAML. It is worse for reading, because it hides the raw form and the raw form is what the publishing script sees.

The habit worth forming: edit in the panel, then look at the source once when a property behaves unexpectedly. The panel will have written something valid and not necessarily what you expected.

## Check a property across the whole vault

The panel is per note. The vault-level check is a search over the source:

```bash
# Find notes where a date property is quoted
grep -rn '^created: "' . --include=*.md | head -20

# Count notes missing a property entirely
for f in 03-notes/*.md; do grep -q '^category:' "$f" || echo "$f"; done
```

Both are worth running before a batch export, because both produce failures that do not announce themselves: a quoted date drops out of a query, and a missing category either defaults silently or fails the schema depending on the framework.

## Decide what to do with properties you no longer use

Removing a property from the template does not remove it from existing notes. The result is a field that exists everywhere and is read by nothing, which is worse than either keeping or removing it.

A one-off cleanup is a script that deletes the key from every file:

```bash
# Remove an obsolete property from every note
perl -ni -e 'print unless /^mood:/' *.md
```

Run it on a branch, check the diff, and confirm nothing reads the field. The confirmation matters: a property with no query can still be read by a script in the export, and the failure appears at build time rather than at cleanup time.

## Decide whether a property should be a link

A property can hold a wikilink, which makes it possible to model relationships — `author: [[Jun Yang]]`, `series: [[Deployment]]` — and to query them. That is useful and it has a cost: a link property participates in the graph, so backlinks now include structural references as well as content references.

The distinction worth making is between a relationship a reader would follow and a relationship only a query needs. An author link is worth having in the graph. A series reference is a grouping, and a tag expresses it without adding edges that make the graph denser.

The practical rule: link properties for entities that have their own note and their own content, and plain text for groupings. A note called "Deployment series" with no content other than a list of articles is a tag with extra steps.

## Handle the property that has two legitimate values

Some properties genuinely have two values — a note that is both a reference and a draft, an article that fits two categories. Frontmatter handles that with a list, and a list breaks any query that expects a scalar.

```yaml
# Two categories: breaks `category = "Templates"`
category: [Templates, Publishing Workflow]

# One category, one secondary: keeps the scalar query working
category: Templates
secondaryCategory: Publishing Workflow
```

The second form is uglier and it keeps every existing query working. The first is cleaner and requires every consumer to handle a list.

Choose based on how many notes need two values. If it is under ten percent, the secondary field costs less than changing every query. If it is most notes, the schema is wrong and the category should be split differently.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-properties-guide/evidence.png" alt="Recorded evidence for obsidian-properties-guide" width="1400" height="988" /><figcaption>Recorded note for this site. The property panel types match the YAML forms in the source, which is what makes date comparisons in queries return results.</figcaption></figure>

## Verification

Pick five notes and confirm four things in each. The property panel shows the intended type for every property. The source shows the value in the form that produces that type. A query filtering on the property returns the note. And the publishing script reads the value without a schema error.

Then run the vault-level check for quoted dates and confirm it returns nothing.

## Limitations and recommendation

Obsidian's type inference is version-dependent and the panel does not expose the type directly in every version, so the check is sometimes indirect: a date column sorting as text reveals the problem.

The recommendation is to fix the type per property, write dates unquoted, edit in the panel, and run the quoted-date check before every export. A property whose type is wrong fails silently, which is the worst kind of failure.

Continue with [frontmatter basics](/blog/markdown-frontmatter-basics/) and [the frontmatter template](/blog/obsidian-frontmatter-template/).
