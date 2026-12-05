---
title: "A Daily Notes Workflow That Feeds Publishing"
description: "Daily notes fail when they become a diary. How to structure one so the day's capture turns into article material instead of an archive nobody rereads."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "tutorial"
tags: ["Obsidian Basics", "Knowledge Management"]
draft: false
seoTitle: "A Daily Notes Workflow That Feeds Publishing"
seoDescription: "Daily notes fail when they become a diary. How to structure one so the day's capture turns into article material instead of an archive nobody rereads."
---

```bash
ls src/content/posts/*.md | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-daily-notes-workflow/evidence.png" alt="Terminal output counting the published notes in this vault" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The published set is the output of the workflow; the daily notes are the input, and the gap between the two counts is what the process has to close.</figcaption></figure>

A daily note is the lowest-friction place to write something down. That is also why it becomes a diary: the path of least resistance is to record what happened rather than what was learned.

For a publishing workflow the note needs one property a diary does not have: every entry has to be a candidate for reuse. That changes what gets written and how it is shaped.

## Separate capture from composition

The mistake is treating the daily note as a draft. A draft has a structure, an audience, and an argument; a daily note has a timestamp and whatever was on your mind.

Two sections do the separation. A **log** section records what happened, in whatever form is fastest. A **claim** section records statements that could survive outside the note: an observation with a reason, a decision with a trade-off, a measurement with a number.

Only the claim section is reusable. The log is context for the day and can stay unpolished, because nothing downstream reads it.

## Write claims as sentences, not topics

A topic title such as "caching" cannot be cited. A claim such as "a one-year cache on HTML makes a deploy invisible for a day" can be quoted, argued with, and linked.

The difference decides whether the note is useful in six months. A topic requires remembering why it mattered; a claim carries its own reason.

The practical rule for the claim section: each bullet is a full sentence with a subject and a verb, and it would still make sense to someone who did not have the conversation that produced it.

## Link on the day, not later

A link created while writing costs a few seconds. A link created during a review costs a search, a decision, and usually does not happen.

Two links per claim is enough: one to the note that gave rise to it, and one to a note it contradicts or extends. That is the minimum for the claim to be reachable from somewhere other than the daily note.

The daily note itself should not be the only inbound link. If every claim lives only in a dated file, the graph shows a long chain of isolated days rather than a body of connected ideas.

## Promote, do not accumulate

A daily note has a lifespan measured in weeks. Once a claim has been reused twice, it belongs in a permanent note with its own title.

Promotion is a move, not a copy. The claim leaves the daily note and becomes a note of its own, with the link back to the day it came from. Keeping both produces two versions that diverge.

A monthly pass is enough: read the last thirty daily notes, promote the claims that were reused, and delete the ones that were not. The deletion is the part that keeps the system from turning into an archive.

Deleting feels wasteful the first time. It is the opposite: a note that was never reused was a thought that did not survive contact with the next month, and keeping it makes the vault larger without making it more useful.

## Keep the template small

A daily note template with twelve sections produces twelve empty headings. The structure should be the smallest thing that supports the two sections above.

Three fields are enough: a date in the filename, a `status` property, and the two headings. Everything else is optional and can be added on the days it is needed.

```markdown
---
date: 2026-12-05
status: open
---

## Log

## Claims
```

The `status` property is what makes the monthly pass possible: a query for `status: open` returns the notes that have not been reviewed, which is a much shorter list than every note ever created.

## What the workflow produces

The output is not the daily notes. It is the claims that survived promotion and eventually became sections of published articles.

That means the success metric is not the number of daily notes. It is the number of claims that were reused, which is visible in the graph as notes with more than one inbound link.

A vault with 400 daily notes and 12 permanent notes has a capture habit and no publishing pipeline. A vault with 80 daily notes and 60 permanent notes has a pipeline.

The ratio is the diagnostic. It does not need to be exact; the point is that a growing pile of dated files with a flat count of permanent notes means the promotion step is not happening, and no amount of new capture will change that.

## Verification

Check four things after a month of use.

Every daily note has at least one claim, or was deleted. Promoted claims have their own notes and link back to the day. The open-status query returns a list small enough to review in an hour. And at least a few claims appear in published articles, which is the only outcome that matters.

```bash
grep -rl "status: open" src/content/posts 2>/dev/null | wc -l
```

A count that grows every month means the review pass is not happening, and the daily notes are accumulating rather than feeding anything.

## Limitations and recommendation

This guide covers daily notes as an input to publishing. It does not cover task management, time tracking, or journaling, each of which has different requirements and different failure modes.

The recommendation is to keep two sections, write claims as full sentences, link on the day, and promote rather than accumulate. A daily note is a staging area, and a staging area that never drains is a backlog.

Continue with [evergreen notes](/blog/evergreen-notes-obsidian/) and the [review workflow](/blog/obsidian-review-workflow/).
