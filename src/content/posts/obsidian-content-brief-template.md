---
title: "Obsidian Content Brief Template"
description: "A brief that decides the reader, the claim, and the evidence before drafting starts, in four properties and six prompts."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Templates"
articleType: "tutorial"
tags: ["Templates", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Content Brief Template"
seoDescription: "A brief that decides the reader, the claim, and the evidence before drafting starts, in four properties and six prompts."
---

A brief is worth writing because it makes the expensive decisions cheap. Choosing the reader, the claim, and the evidence takes ten minutes in a brief and two hours in a draft, because by then the prose has committed to an argument.

The template below is short enough to fill in on the same day the idea arrives. A brief that takes longer than the article will not be written.

## The four properties that carry the brief

```yaml
---
stage: brief
reader: "someone whose GitHub Pages deploy shows a green check but serves old HTML"
outcome: "they can prove which commit is live, in one command"
evidence: "curl -sI output showing the etag, plus the commit SHA from the workflow"
intent: "troubleshooting"
links: [github-pages-old-content, github-pages-failed-workflow]
---
```

`reader` is a description of a person in a situation, not a demographic. "Developers" is not a reader; "someone whose deploy succeeded and whose site did not change" is.

`outcome` is a capability the reader gains, stated so it can be tested. "Understand caching" cannot be tested. "Prove which commit is live" can.

`evidence` names the artifact that will appear in the article. If it cannot be named, the article will assert rather than demonstrate.

`links` are the internal targets, chosen before drafting so they appear inside the argument rather than in a list at the end.

## The six prompts that do the work

Below the properties, six questions in HTML comments. They disappear when the note is published.

```markdown
<!-- 1. What does the reader already believe that is wrong? -->
<!-- 2. What is the first command that tells them where they are? -->
<!-- 3. What are the three most likely causes, in order? -->
<!-- 4. What evidence distinguishes them? -->
<!-- 5. What does the fix cost, and what does it break? -->
<!-- 6. What would make this advice wrong? -->
```

Question one is the hardest and the most useful. Most technical articles answer a question the reader is not asking, because the author solved a different problem than the one the reader has.

Question six is the limitations section, written before the article exists. An answer that comes easily is a sign the author has hit the limitation; an answer that does not come at all is a sign the article has not been tested.

## Decide the article type from the brief, not the keyword

The same subject supports three different articles, and the brief's `reader` field determines which one is worth writing.

A reader who is stuck needs troubleshooting: symptom, causes in order, evidence for each. A reader who is starting needs a tutorial: prerequisites, steps, verification. A reader who is planning needs a pillar: options, trade-offs, a decision table.

Writing all three on the same subject produces three articles that overlap and compete. Picking one produces an article that fully serves one reader.

The test is whether the reader's situation can be described in one sentence. If it takes two, the brief covers two articles.

## Reject the brief that has no evidence

The most valuable use of a brief is refusing to write. A brief whose `evidence` field says "my experience" or "best practices" is a brief for an article that will be indistinguishable from a hundred others.

The refusal is cheap at this stage and expensive later. Deleting an idea takes a minute; deleting a 1500-word draft takes an afternoon and leaves the feeling that the time was wasted.

Keep rejected briefs with `stage: abandoned` and a reason. The reason is the useful artifact, because it prevents the same idea from being proposed again.

## Estimate length from the evidence, not the topic

Word count should follow from what has to be shown. An article with three commands and one decision table needs the prose to introduce and connect them, which lands around 900 to 1200 words. An article with a complete checklist and four trade-offs needs more.

Estimating from the topic produces articles padded to a target. Estimating from the evidence produces articles whose length is determined by their content.

```markdown
<!-- evidence: 3 commands, 1 decision table, 2 failure modes -->
<!-- estimate: 900-1200 words -->
```

That note is worth keeping in the brief. When the draft reaches 900 words and the evidence is all present, the article is done, and the temptation to pad it is easier to resist.

## Keep the brief and the draft in one file

Two files — a brief note and a draft note — double the bookkeeping and break the link between them. One file that starts as a brief and grows a body below the prompts keeps the reasoning attached to the prose.

The transition is a property change and a heading:

```markdown
---
stage: draft
---

## Brief

<!-- the four properties and six answers, kept for reference -->

## Draft
```

Keeping the brief section in the file means that when the article is revalidated in a year, the original reader and outcome are still there to check against.

## Decide what the brief does not cover

A brief deliberately stops short of the outline. Deciding the section order in the brief means the draft has nothing left to discover, and the discovery is usually where the interesting part of an article comes from.

Three things therefore stay out of the brief: the section order, the exact examples, and the length. All three are consequences of writing rather than decisions that precede it.

What stays in is anything that is expensive to change later. The reader, the claim, the evidence, and the links all fall into that category, because changing any of them means rewriting the article rather than editing it.

The boundary is worth stating because the temptation is to over-specify. A brief with a full outline feels like progress and produces a draft that reads like an outline with sentences attached.

## Keep a brief's worth measurable

A brief that sits in `02-ideas` for three months was not a brief. The useful measure is the time from `stage: idea` to `stage: brief`, and it should be days rather than weeks, because a brief is ten minutes of decisions.

```dataview
TABLE created, file.ctime AS first_seen
FROM "02-ideas"
WHERE stage = "idea" AND date(today) - date(created) > dur(30 days)
SORT created ASC
```

That query lists the ideas that have stopped moving. The right response is usually to write the brief or to abandon the idea with a reason, and both are better than leaving it in the queue where it makes the queue look healthier than it is.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-content-brief-template/evidence.png" alt="Recorded evidence for obsidian-content-brief-template" width="1400" height="988" /><figcaption>Recorded brief for this site. The reader, outcome, and evidence fields were filled before drafting, which is what fixed the claim the article had to make.</figcaption></figure>

## Verification

A brief is ready to draft when five conditions hold. The reader is described as a situation rather than a group. The outcome can be tested. The evidence names a specific artifact. Two internal link targets exist and were checked. And question six has an answer.

If question six has no answer, the article is either trivial or untested. Both are reasons to stop before drafting rather than after.

## Limitations and recommendation

This template suits technical articles with a demonstrable outcome. It fits poorly for opinion and analysis, where the evidence is an argument rather than an artifact, and forcing an `evidence` field produces a fabricated one.

The recommendation is to fill in the four properties, answer question one and question six, and refuse the briefs that cannot name evidence. A brief's job is to make the article cheaper to write or to prevent it.

Continue with [the article template](/blog/obsidian-article-template/) and [the content pipeline](/blog/obsidian-content-pipeline/).
