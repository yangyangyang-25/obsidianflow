---
title: "Evergreen Notes Workflow in Obsidian"
description: "Write notes that stay useful: one idea per note, a stable title, explicit links, and a review cycle that keeps them current."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Knowledge Management"
articleType: "pillar"
tags: ["Knowledge Management", "ObsidianFlow"]
draft: false
seoTitle: "Evergreen Notes Workflow in Obsidian"
seoDescription: "Write notes that stay useful: one idea per note, a stable title, explicit links, and a review cycle that keeps them current."
---

Most note systems fail at retrieval, not at capture. Notes accumulate quickly because capturing is easy, and they become useless because nobody can find the one that answers a question six months later.

Evergreen notes are an attempt to fix the retrieval problem at the source: write each note about one idea, give it a title that describes the idea, and link it to the notes it depends on. That is the whole method, and the discipline is in applying it consistently.

## One idea per note

A note that contains three ideas is hard to link, because a link to it does not say which idea you meant. A note that contains one idea has a title that is also a claim, and a link to it reads as a sentence.

Compare "Meeting notes 2026-03-14" with "Static site builds fail when the base path is missing". The second is a claim. It can be agreed with, disputed, or linked from an article that depends on it. The first is a container.

The practical test: can you state the note's claim in one sentence without "and"? If not, it is two notes.

This is uncomfortable at first because real thinking arrives in bundles. The response is to write the bundle as a rough note first, then split it. Splitting is cheap; merging later is not, because the links have already formed around the wrong shape.

## Title notes as claims, not topics

A topic title such as "SEO" cannot be linked meaningfully. A claim title such as "Canonical tags do not fix duplicate content" can.

The claim form has three benefits. It makes the note's position explicit, which forces you to decide what you think. It makes links readable in context, so a sentence containing the link is understandable without opening the target. And it makes the note falsifiable, which means you can notice when it stops being true.

Not every note is a claim. A reference note — an API signature, a command, a definition — is legitimately a topic. Those belong in a different folder and should not be linked as arguments.

## Link with a reason, not a tag

A tag says "these notes are related". A link says "this note depends on that one, and here is why". The second is far more useful and far more work, which is why most vaults have tags and few have links.

```markdown
The base path must match the serving path, because the browser resolves
root-relative URLs against the domain, not the repository
[[Root-relative URLs resolve against the domain]].
```

The sentence above works because the link text is a claim. A reader who does not follow the link still understands the argument; a reader who does gets the underlying explanation.

The test for a link: if you deleted the target, would the sentence be wrong or merely less detailed? If it would be wrong, the link is structural and belongs. If it would be merely less detailed, the link is decoration.

## Keep a small number of entry points

A vault of a thousand notes needs a way in. The map-of-content pattern — a note that lists links to the main clusters — is the cheapest version.

```markdown
# Writing systems

- [[One idea per note]]
- [[Title notes as claims]]
- [[Link with a reason, not a tag]]
- [[Review notes on a schedule]]
```

The map is not a folder and not a tag. It is a curated reading order, and it is the only place where you decide what matters rather than what exists.

Keep maps small. A map with eighty links is an index, and an index is what search is for. A map with eight links is a syllabus.

## Review on a schedule, not on inspiration

Notes decay. A claim that was true about a tool in 2024 may be false in 2026, and nothing in the vault tells you which notes are stale.

Three mechanisms keep this manageable.

A `reviewed` property in frontmatter, updated when you actually re-read the note. A query that lists notes not reviewed in a year. And a rule that a note cited by a published article gets reviewed whenever the article is updated.

```yaml
---
title: Root-relative URLs resolve against the domain
created: 2026-03-14
reviewed: 2026-11-02
status: evergreen
---
```

The `status` field is useful for the intermediate state: a note that is still being formed is `seedling`, one that has been re-read and holds up is `evergreen`. Marking a note as evergreen is a claim about your own confidence, and it should be earned.

## Separate capture from writing

The workflow that survives contact with a busy week separates two activities that feel similar and are not.

Capture is fast and unstructured: a quote, a link, a half-sentence in a daily note. It requires no decisions and no titles.

Writing is slow and structured: promoting a captured fragment into a note with a claim title and at least one link. It requires deciding what the idea is and where it belongs.

Mixing them produces either a vault of unprocessed fragments or a writing session spent organising instead of thinking. Keeping them separate means capture never blocks and writing never starts from a blank page.

## Handle the note that outgrows its title

A note written about one idea sometimes turns out to contain two. The signal is a title that needs an "and" to describe it, or a section that could be linked from somewhere the rest of the note could not.

The fix is to split, and the cost is that incoming links now point at a note that contains both ideas. That is acceptable: the split note can link to both halves, and the links still resolve. What is not acceptable is leaving it merged, because every future link has to choose between precision and convenience.

Splitting is a five-minute operation with a link checker, and it is much cheaper than the alternative, which is a vault where every note is a small essay and nothing can be cited precisely.

## What the method does not do

Evergreen notes do not generate ideas, and they do not replace a draft. They reduce the cost of starting a piece of writing, because the argument and its supporting claims already exist as linked notes.

They also do not scale indefinitely without maintenance. A vault of five hundred evergreen notes is a real asset; a vault of five thousand is a search problem, and at that point the maps matter more than the notes.

<figure class="evidence-figure"><img src="/images/evidence/evergreen-notes-obsidian/evidence.png" alt="Obsidian vault showing evergreen notes with claim titles and links"><figcaption>Recorded vault for this site. Claim titles and explicit links are what make a note reusable in a draft; a topic title can only be searched for, not cited.</figcaption></figure>

## Verification

Check the workflow against four properties after a month of use. Every evergreen note has a claim title. Every note links to at least one other note and is linked from at least one. The maps contain fewer than a dozen links each. And the review query returns a manageable list rather than the whole vault.

If the review list is the whole vault, the `reviewed` property is not being maintained, and the mechanism has become decoration.

## Limitations and recommendation

This method costs more per note than free-form note-taking. A note takes minutes rather than seconds, and the benefit appears months later when you need it.

The recommendation is to apply it to the notes you expect to reuse — the claims that will support an article or a decision — and to leave daily notes and meeting records unstructured. Applying claim discipline to everything produces a vault that is slow to write in and no more useful.

Continue with [linking notes without creating noise](/blog/linking-notes-obsidian/) and [map of content notes](/blog/map-of-content-obsidian/).
