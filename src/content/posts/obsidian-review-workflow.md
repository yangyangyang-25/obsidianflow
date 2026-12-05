---
title: "Review Workflow for Obsidian Knowledge Bases"
description: "A weekly and monthly review that keeps a vault from decaying: what to check, what to delete, and what to leave alone."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Knowledge Management"
articleType: "tutorial"
tags: ["Knowledge Management", "ObsidianFlow"]
draft: false
seoTitle: "Review Workflow for Obsidian Knowledge Bases"
seoDescription: "A weekly and monthly review that keeps a vault from decaying: what to check, what to delete, and what to leave alone."
---

A vault decays in three ways, and each has a different remedy. Notes accumulate in the inbox and are never processed. Reference notes go stale without anyone noticing. Links rot as notes are renamed and deleted.

A review that tries to fix all three at once is a review that happens once. Three short reviews on different cadences work better, because each has a single question to answer.

## The weekly review: empty the inbox

Ten minutes, one question: what in the inbox needs a decision.

Four decisions cover every note. It becomes a reference note in `01-notes`, an idea in `02-ideas`, part of an existing note, or it is deleted. A note that needs none of those decisions because you do not know yet is a note that should be deleted anyway, because a second week will not resolve it.

The temptation is to keep a note because it might be useful. The test is whether you can name the situation in which you would look for it. If you cannot, the note is a record of something read rather than something known.

## The monthly review: find the stale and the orphaned

Thirty minutes, two queries.

The first lists published articles whose `reviewed` date is older than the interval for their decay class:

```dataview
TABLE reviewed, decay
FROM "05-published"
WHERE reviewed AND date(today) - date(reviewed) > dur(180 days)
SORT reviewed ASC
```

The second lists reference notes with no inbound links:

```dataview
TABLE file.ctime
FROM "01-notes"
WHERE length(file.inlinks) = 0
SORT file.ctime ASC
```

An orphan is either new or unreachable. Check the creation date: a note from this month is new and fine, a note from last year is unreachable and needs a link from a map of content or a decision to delete it.

## The quarterly review: check the structure

An hour, and the question is whether the vault's organisation still matches how it is used.

Three checks. Folders with fewer than five notes are candidates for merging. Maps of content whose group headings have become folder names have stopped doing their job. And tags with a single note are candidates for removal, because a single-use tag is a category with one member.

```bash
# Tags used exactly once
grep -rh '^tags:' . --include=*.md | tr -d '[]' | tr ',' '\n' |
  sed 's/^ *//;s/ *$//' | grep -v '^tags:$' | sort | uniq -c | awk '$1==1'
```

That list is usually longer than expected, and shortening it is the single highest-value structural change in most vaults.

## Decide what to delete and what to keep

Deletion is the hardest part of a review, and the reluctance is usually about effort rather than value: the note took time to write, so deleting it feels like discarding the time.

Three categories are safe to delete without deliberation. Notes that duplicate another note, where the duplicate has no unique content. Notes whose only content is a link to something else, which the link alone would serve better. And notes about a decision that has been superseded, where the current decision is recorded elsewhere.

One category is worth keeping even when it looks useless: notes recording a failure and its cause. Those are the notes that prevent a repeat, and their value is invisible until the same problem appears.

## Record the review, not the intention

A review that is not recorded cannot be shown to have happened, and the interval since the last one is the main input to the next. One line in a log note:

```markdown
- 2026-12-04 weekly: inbox 3 -> 0, 2 deleted, 1 promoted
- 2026-12-04 monthly: 4 articles due, 2 revalidated, 2 deferred
```

The deferral is the interesting entry. An article deferred twice is either fine as it is or should be retired, and the log makes that visible in a way that memory does not.

## Keep the review short enough to survive

The failure mode of review systems is scope. A review that takes two hours is skipped in a busy week, then skipped again, and the backlog makes the next one longer.

The weekly review should never take more than ten minutes, which means it cannot include revalidating an article. Its job is to route notes, not to improve them.

When the backlog is large, do not try to clear it in one session. Clear the ten oldest and leave the rest, and record the count. A backlog that shrinks by ten a week is a backlog that will be gone; one that is attacked in a single afternoon is one that will be recreated.

## Decide what a revalidation actually changes

Revalidating an article is not rewriting it. Three outcomes are possible and only one of them involves editing prose.

The claim still holds and the evidence still reproduces: update the `reviewed` date and change nothing else. That is the common case and it should be fast, which is why the evidence has to be a command rather than a paragraph.

The claim holds but the details moved: a version number, a dashboard label, a command flag. Edit the specifics, leave the argument, and update the date.

The claim no longer holds: the article needs rewriting or retiring, and that is a new article rather than a review. Recording it as a new brief is more honest than editing in place, because the reader of the old URL deserves a redirect rather than a silent change of subject.

The distinction matters because treating every revalidation as a rewrite makes the review too expensive to run. Most revalidations should be a date and a confirmation.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-review-workflow/evidence.png" alt="Recorded evidence for obsidian-review-workflow" width="1400" height="988" /><figcaption>Recorded review log for this site. Each line records a review and its outcome, which is the only record of how long an article has gone without rechecking.</figcaption></figure>

## Verification

After a weekly review, the inbox is empty and every note in it has a destination or a deletion. After a monthly review, the stale list has either been actioned or explicitly deferred with a date. After a quarterly review, the folder and tag counts have been recorded, and any that grew have an explanation.

The real check is the trend across three reviews. An inbox that returns to the same size every week is a capture habit without a processing one, and no amount of review time fixes that.

## Limitations and recommendation

This workflow assumes a single writer and a vault small enough to review by query. At several thousand notes, the monthly review needs sampling rather than full coverage.

The recommendation is three reviews on three cadences, each with one question, and a log line per review. The structure matters less than the cadence, because a modest review done weekly beats a thorough one done never.

Continue with [tags versus folders](/blog/obsidian-tags-vs-folders/) and [the content pipeline](/blog/obsidian-content-pipeline/).
