---
title: "Build a Content Pipeline with Obsidian"
description: "Turn a vault into a publishing pipeline: idea to brief to draft to published, with a script as the only bridge."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Publishing Workflow"
articleType: "pillar"
tags: ["Publishing Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Build a Content Pipeline with Obsidian"
seoDescription: "Turn a vault into a publishing pipeline: idea to brief to draft to published, with a script as the only bridge."
---

A vault becomes a pipeline when a file's location and properties determine what happens to it next. Without that, publishing is a manual act of remembering which notes are ready, which are stale, and which were already shipped.

This guide builds the pipeline in five stages, each with a property that marks completion and a query that lists what is waiting.

## Stage 0: the idea queue

Every piece starts as a candidate, and most candidates should not be written. A queue makes that explicit.

```yaml
---
title: Why canonicals do not fix duplicate content
stage: idea
intent: diagnosis
created: 2026-11-20
priority: 2
---
```

The queue is a query, not a folder:

```dataview
TABLE intent, created
FROM "02-ideas"
WHERE stage = "idea"
SORT priority ASC, created ASC
```

`priority` is worth having because a queue sorted by date produces whatever was captured most recently rather than whatever matters most. Two values — 1 for "will write this month", 2 for "worth writing someday" — are enough.

## Stage 1: the brief

A brief answers four questions before drafting: who is stuck, what changes for them, what evidence proves the claim, and what this says that the current results do not.

```yaml
---
stage: brief
reader: someone whose redirect chain has two hops
outcome: they can prove a redirect resolves in one hop
evidence: curl output for a chain and a direct redirect
distinct: most guides do not mention that Pages has no redirect engine
links: [base-path-problems, sitemap-setup]
---
```

The `links` field is the part most briefs omit and the part that makes an article navigable. Two intended targets, named before drafting, means the links appear inside the argument rather than in a list at the end.

A brief without an `evidence` value is not ready. If you cannot name the artifact that will prove the claim, the article will assert rather than demonstrate.

## Stage 2: the draft

Drafting produces prose, not structure. The brief already fixed the outcome and the evidence, so the draft's job is to say it well.

```yaml
---
stage: draft
words: 0
---
```

The `words` field is optional and useful: a draft that has been open for three weeks at 200 words is a signal that the idea is not ready, not that you are busy.

Keep drafts in one folder and let the query surface them:

```dataview
TABLE words, file.mtime
FROM "03-drafts"
WHERE stage = "draft"
SORT file.mtime DESC
```

## Stage 3: the review gate

Before publishing, an article passes a checklist that is mechanical enough to be boring. The value is that it catches the failures you would otherwise ship.

```markdown
- [ ] the claim in the title appears in the first two paragraphs
- [ ] at least one command or configuration is shown, and it runs
- [ ] the evidence image exists and has alt text
- [ ] two internal links, both to pages that exist
- [ ] the limitations section names a real trade-off
- [ ] no sentence could be moved to another article unchanged
```

The last item is the one that catches template residue, and it is the only one that requires reading rather than checking.

## Stage 4: publish and record

Publishing is a script that copies files marked ready into the site repository. The record is a property that says when.

```bash
for f in 04-ready/*.md; do
  grep -q "^stage: ready$" "$f" || continue
  slug=$(basename "$f" .md)
  cp "$f" ../site/src/content/posts/"$slug".md
  echo "$slug $(date -u +%Y-%m-%d)" >> 05-published/index.txt
done
```

The index file is worth keeping because it answers a question the site cannot: which articles came from this vault, and when were they written. That matters when a claim needs revalidating.

## Stage 5: the revalidation queue

Published articles decay. A property on the source note records when it was last checked, and a query lists what is due.

```dataview
TABLE published, reviewed
FROM "05-published"
WHERE date(today) - date(reviewed) > dur(180 days)
```

Six months is a reasonable interval for technical content and too long for anything about a platform that changes monthly. Adjust by topic rather than globally.

## Decide what a stage means before building it

A pipeline is only useful if each stage has a single exit condition. A stage that means "roughly ready" is a stage where files sit forever.

Three conditions are enough to start.

An idea becomes a brief when it has a stated reader and a named piece of evidence. Nothing else qualifies it.

A brief becomes a draft when the first two paragraphs exist. That is a low bar deliberately: the hardest part of drafting is starting, and a file with two paragraphs has been started.

A draft becomes ready when it passes the review gate. The gate is mechanical, so the transition is not a judgement call about quality.

Every stage without an exit condition accumulates. That is the failure mode this design prevents.

## Measure the pipeline, not the output

A pipeline that produces two articles a month from forty ideas has a bottleneck, and the bottleneck is rarely writing speed. It is usually the brief stage, where ideas wait for a decision about evidence.

Counting files per stage once a month makes the bottleneck visible.

```bash
for d in 02-ideas 03-drafts 04-ready; do
  echo "$d: $(ls $d/*.md 2>/dev/null | wc -l)"
done
```

A large first number and a small second means the brief stage is where things stop. That is worth fixing, because an idea queue that never drains is a list of intentions rather than a pipeline.

## Keep the pipeline in one vault, not several

A common mistake is a separate vault per stage: one for capture, one for writing, one for publishing. It feels tidy and it breaks the thing a vault is for, which is links between notes.

A brief that cannot link to the note it came from loses the reasoning. A draft that cannot link to the reference note loses the citation. Splitting by stage removes exactly the connections that make the system worth having.

Split by privacy instead. One vault for everything you would publish, and a separate one — or a separate folder excluded from export — for anything you would not.

## Handle the article that stalls

Some drafts stall for a reason worth recording. The brief was wrong, the evidence does not exist, or the claim turned out to be false.

A `stage: abandoned` value is more useful than deletion, because it preserves the reason. A query over abandoned notes is a record of ideas that did not survive contact with evidence, which is more informative than a list of successes.

```yaml
stage: abandoned
reason: could not produce evidence for the claim about build times
```

That entry prevents the same idea from being proposed again in six months, which is the actual cost of deleting it.

## Decide how much metadata the pipeline actually needs

The temptation is to model everything: word counts, target keyword, series, review assignee, publication channel. Every one of those fields is a field that must be filled on every note, and a field that is empty on half the notes makes every query unreliable.

Four fields carry the pipeline: `stage`, `intent`, `links`, `evidence`. The first says where the file is in the process. The second says what kind of article it will be, which determines which template applies. The third and fourth are the two decisions that cannot be made later without rewriting the article.

Everything else is optional and should stay that way until a query needs it. Add a field when you find yourself filtering on something that is not a field yet — that is evidence the field earns its place. Adding a field because it might be useful later produces columns nobody reads.

There is one exception worth making: `reviewed`. It is empty on every new note by definition, so its emptiness carries information rather than noise. A published note with no `reviewed` value has never been rechecked, which is exactly what the revalidation query needs to know.

## Handle the note that is both a draft and a reference

Technical articles often start as reference notes — the command you used, the output you got, the configuration that worked. The same note then becomes the draft.

Two options, and the choice matters. Either the reference note stays a reference and the draft links to it, or the draft absorbs it and the reference disappears.

Keep the reference separate when the content is reusable: a snippet, a command sequence, a set of measurements. That note will be linked from several articles and from future work. Keep them merged when the reference exists only to support this one article, because a note with a single inbound link is a note that should have been a section.

The signal is inbound links. A reference note with three or more inbound links is infrastructure and belongs in its own file. A note with one is a section waiting to be moved.

## Set the cadence by how fast the subject changes

A fixed interval for revalidation sounds disciplined and is usually wrong. The right interval depends on how quickly the article's claims can become false.

Platform behaviour — hosting configuration, DNS records, certificate issuance, action versions — changes on the order of months. Those articles need rechecking every quarter. A claim about a command's output is durable until the tool's major version changes, so a year is fine. An article about a stable Markdown convention might never need rechecking, and marking it due every six months wastes the time you would spend on the articles that decay.

Two properties make this manageable without a scheduling system. `decay: fast` or `decay: slow` on the source note, and one query per value with a different interval. That is enough structure to be honest about which articles are actually at risk.

## Keep the pipeline visible

The failure mode of a pipeline is invisibility: files sit in a stage and nobody knows how many. One dashboard note with four queries solves it.

```dataview
TABLE length(rows) AS count
FROM "02-ideas" OR "03-drafts" OR "04-ready"
GROUP BY stage
```

A dashboard that shows forty ideas and zero drafts is telling you something about the queue, not about your discipline.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-content-pipeline/evidence.png" alt="Obsidian vault with stage folders and pipeline queries"><figcaption>Recorded vault for this site. Stage properties plus folder location make the pipeline queryable, which is what turns a pile of notes into a queue with a next action.</figcaption></figure>

## Verification

Confirm the pipeline works by running it once end to end. An idea becomes a brief with an evidence value. The brief becomes a draft that passes the gate. The script publishes it and records the date. The revalidation query lists it after the interval.

If any stage requires a manual decision that is not recorded in a property, that stage will be skipped under deadline pressure.

## Limitations and recommendation

This pipeline is single-writer by design. Collaborative publishing needs review states, ownership, and comments that frontmatter does not model well.

The recommendation is to build the pipeline only as far as you will use it. A vault with ideas and drafts and no revalidation is fine; a vault with five stages and no entries is a system you built instead of writing.

Continue with [the frontmatter template](/blog/obsidian-frontmatter-template/) and [the article template](/blog/obsidian-article-template/).
