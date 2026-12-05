---
title: "Obsidian Tags vs Folders for Organization"
description: "Folders hold one place per note, tags hold many. The rule for choosing between them, and the tag count where archives go thin."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "tutorial"
tags: ["Obsidian Basics", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Tags vs Folders for Organization"
seoDescription: "Folders hold one place per note, tags hold many. The rule for choosing between them, and the tag count where archives go thin."
---

The difference is structural, not stylistic. A folder holds a note in exactly one place, so a folder answers "where does this live". A tag attaches to a note any number of times, so a tag answers "what is this about".

Most organisation problems come from using one where the other is needed. A note filed in a folder per topic is a note that cannot be in two topics. A note tagged with a dozen tags is a note that has not decided what it is.

## Use folders for state, tags for subject

The clearest split is between where a note is in a process and what it is about.

Folders handle state: inbox, notes, ideas, drafts, ready, published. A note is in exactly one of those at a time, which is exactly what a folder expresses. State changes, and moving the file is the change.

Tags handle subject: performance, deployment, markdown, templates. A note can be about two subjects, which is exactly what tags express. Subjects do not change as often, and when they do, editing a property is cheaper than moving a file.

That split resolves the argument. A vault organised by topic folders has confused subject with location, and it pays for the confusion the first time a note spans two topics.

## Decide the tag count from the archive pages

If the vault publishes, every tag becomes a page. A tag with one article produces a page with one link, which is a thin page: it has no content of its own and it dilutes the site's quality signal.

The threshold is not aesthetic. A tag page needs at least three articles to be worth indexing, and five is a better floor. Below that, the tag is a note in the author's head rather than a category for readers.

```bash
# Tag frequency across a vault
grep -rh '^tags:' . --include=*.md | sed 's/^tags: *//;s/[][]//g' |
  tr ',' '\n' | sed 's/^ *//;s/ *$//' | grep -v '^$' |
  sort | uniq -c | sort -n
```

Read the bottom of that list. Every tag with a count of one is a candidate for removal or for merging into a broader tag. In a vault of twenty-two articles, eight to twelve tags is the useful range; above that, the tags are describing notes rather than grouping them.

## Cap the tags per note

An uncapped tag list drifts toward five or six per note, and each one is defensible in isolation. The result is a tag graph where almost every pair of notes shares something, which means the tags carry no information.

Two tags per note, with a third only for a note that genuinely sits between subjects, is a constraint that forces a choice. The choice is the value.

```yaml
# Two primary subjects
tags: [Performance, Images]

# Three when the note is genuinely a bridge
tags: [Performance, Images, Publishing Workflow]
```

When the third tag appears on more than a fifth of the notes, the tag set needs restructuring rather than the notes needing discipline.

## Use a tag for a status the folder cannot express

Some states do not fit the folder model because a note can be in two at once. A note that is published and due for revalidation is in both.

```
#status/review-due
#status/needs-example
#status/superseded
```

A nested tag prefix — `status/` — keeps these separate from subject tags in the tag pane, and it makes the query trivial:

```dataview
LIST
FROM #status/review-due
SORT file.mtime ASC
```

That is the case where a tag beats a property, because the tag appears in the pane and can be clicked, while a property requires a query to surface. Properties are better for values a script reads; tags are better for states a person browses.

## Do not build a tag hierarchy deeper than two levels

`#performance/images/compression/quality` is a folder path written with slashes. It has all the drawbacks of a hierarchy and none of the benefits, because a note still needs to be found by browsing a list that is now three levels deep.

Two levels cover the useful cases: a namespace and a value. `#status/review-due` and `#type/tutorial` are both readable and filterable. A third level is a sign that the second level should be split into two separate tags.

## Migrate the tags that stopped earning their place

A tag set grows by addition and almost never shrinks, because removing a tag means editing every note that carries it. The migration is a script, and it is worth running once a year.

```bash
# Rename a tag across the vault
for f in $(grep -rl '#old-tag\b' . --include=*.md); do
  perl -pi -e 's/#old-tag\b/#new-tag/g' "$f"
done
```

Run it on a branch and read the diff before merging. A rename that catches a tag inside a URL fragment or a code sample is the failure that makes people avoid migrations.

## Decide what a tag page is for

On a published site, a tag page has one job: to show a reader the other articles on a subject they just finished. That job determines its content, and most tag pages do it badly by listing titles only.

A tag page worth indexing has three parts. A sentence saying what the subject covers. A list of articles with their descriptions, so a reader can choose without opening each one. And, if the tag is a real subject rather than a status, a link to the map of content that covers it properly.

The sentence is the part that makes the page unique. Without it, ten tag pages differ only in their list of links, which is a template with a variable — and that is the pattern search engines treat as low value.

If a tag cannot produce a sentence describing what the subject covers, the tag is not a subject and should not be a page. That test is faster than counting articles and it catches the same cases.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-tags-vs-folders/evidence.png" alt="Recorded evidence for obsidian-tags-vs-folders" width="1400" height="988" /><figcaption>Recorded vault for this site. Tag frequencies show which tags carry enough articles to justify a page and which are single-use labels.</figcaption></figure>

## Verification

Count the tags and their frequencies. Every tag has at least three notes, or it has been merged. No note has more than three tags. No tag has more than two levels of nesting. And the tag set has not grown by more than two since the last review.

Then check the published site: the number of tag pages equals the number of tags, and each tag page lists the expected articles.

## Limitations and recommendation

Tags are the right tool for subjects and states, and they are the wrong tool for anything a query needs to sort or compare. A date, a priority, or a word count belongs in a property, because a tag cannot be ordered.

The recommendation is folders for state, tags for subject, two tags per note, and a tag floor of three articles. A tag set that fits on one screen is one a reader can use.

Continue with [the folder structure](/blog/obsidian-folder-structure/) and [maps of content](/blog/map-of-content-obsidian/).
