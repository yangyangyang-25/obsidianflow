---
title: "Drafting Long Articles from an Outline"
description: "An outline is not a list of headings. How to build one that survives the draft, the three levels that keep it usable, and the point where the outline should be abandoned."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Markdown Workflow"
articleType: "tutorial"
tags: ["Markdown Workflow", "Publishing Workflow"]
draft: false
seoTitle: "Drafting Long Articles from an Outline"
seoDescription: "An outline is not a list of headings. How to build one that survives the draft, the three levels that keep it usable, and the point where the outline should be abandoned."
---

```bash
grep -c "^## " src/content/posts/markdown-writing-workflow.md
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-outline-drafting/evidence.png" alt="Terminal output counting the sections in a writing workflow note" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The section count is the outline in its final form; a draft with many sections and no order is an outline that was never resolved.</figcaption></figure>

An outline that is a list of headings produces a draft that is a list of sections. Each one is written in isolation, the transitions are missing, and the argument arrives in the order the headings were typed rather than the order a reader needs.

A useful outline carries the argument, not the structure. It says what each section claims and how it connects to the next, which is information a heading alone cannot hold.

## Three levels are enough

An outline with five levels is a document that has been organised rather than thought through. It also does not survive contact with the draft, because the third level changes as soon as a paragraph is written.

Two levels work: the claim of the piece, and the claims of the sections. A third level, if used, should be a note to self rather than a heading.

The practical form is a list where each item is a sentence: "the proxy toggle decides which features apply, which is why two records on the same zone behave differently". That sentence becomes the section's topic sentence, and the section is done when the sentence is supported.

## Order by dependency, not by importance

The sections that feel most important usually belong in the middle, after the reader has the context to appreciate them.

Ordering by dependency means asking what the reader must believe before the next claim lands. A section about cache rules depends on a section about what the edge caches by default; reversing them produces a section that explains a mechanism before the reader knows why it matters.

The check is to read the outline's claims in order and look for the first place where a claim assumes something not yet established. That is the section that is in the wrong place.

## Write the transitions first

The sentences between sections are where most drafts fail. They are also the part that can be written before the sections exist.

For each pair of sections, write one sentence that connects them: what the previous section established, and why the next one follows. Those sentences are short, and they expose a weak outline immediately, because two sections that cannot be connected were probably one section.

A draft with good transitions reads as an argument. A draft without them reads as a collection, even when every section is correct.

## Keep the outline visible while drafting

A long article drafted in a single pane loses the structure after the first scroll. The outline has to stay visible, either in a side panel or as a comment block at the top of the file.

The second is more portable and survives a move between tools: a block of HTML comments at the top of the file, holding the claims and the order. It is invisible in the rendered page and present in the source.

That block is also the place to record what was cut, which is useful when the same subject comes up again.

## Length follows from the claims

A target word count set before the outline produces padding. The number of claims decides the length, and the claims are decided by what the subject actually requires.

A section that reaches its point in two hundred words is finished. A section that needs eight hundred has a claim that is doing more work, and that is fine as long as the outline says so.

The check at the end is not whether the piece hit a number but whether every claim in the outline is supported and every section earns its place. A piece that is shorter than planned and complete is better than one that hits the target by repeating itself.

## When to abandon the outline

An outline is a hypothesis about the argument. Sometimes the draft disproves it: a section turns out to be two, or a claim turns out to need a section that was not planned.

The signal is a section that keeps growing without reaching its point. That is usually a sign that the section is doing two jobs, and the outline was wrong about the structure rather than the draft being bad.

Rewriting the outline at that moment costs ten minutes and saves an hour of patching, and the result is usually a piece with fewer sections and a clearer argument than the one originally planned. Continuing to draft against a wrong outline produces a piece that has to be restructured anyway.

## Verification

Check four things before publishing.

Every section has a claim that could be stated in one sentence. The order has no forward dependencies. Every pair of adjacent sections has a transition. And the outline block at the top matches the sections that exist.

```bash
grep -c "^## " src/content/posts/markdown-writing-workflow.md
```

The count is a rough check against the outline: a draft with more sections than planned either split one deliberately or drifted.

## Limitations and recommendation

This guide covers outlining for long-form articles. It does not cover academic structure, which has conventions of its own, or the outlining tools built into a specific editor.

The recommendation is to outline in claims rather than headings, order by dependency, and write transitions before sections. An outline is a plan for an argument, and a plan that only names the rooms is not a plan.

Continue with the [Markdown writing workflow](/blog/markdown-writing-workflow/) and the [article template](/blog/obsidian-article-template/).
