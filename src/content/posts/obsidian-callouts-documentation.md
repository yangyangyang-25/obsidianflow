---
title: "Using Callouts in Documentation Notes"
description: "Callouts are a visual hierarchy tool, not decoration. The four types worth standardising, the ones that hide content, and how they survive a static site build."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Markdown Workflow"
articleType: "tutorial"
tags: ["Markdown Workflow"]
draft: false
seoTitle: "Using Callouts in Documentation Notes"
seoDescription: "Callouts are a visual hierarchy tool, not decoration. The four types worth standardising, the ones that hide content, and how they survive a static site build."
---

```bash
grep -c "^>" src/content/posts/markdown-writing-workflow.md
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-callouts-documentation/evidence.png" alt="Terminal output counting blockquote lines in a workflow note" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. Callouts are blockquotes with a type, which is why they render differently in Obsidian and in a plain Markdown build.</figcaption></figure>

A callout is a blockquote with a type: note, warning, tip, or one of a dozen others. It renders as a coloured box in Obsidian, which makes it tempting to use for emphasis.

Used that way it becomes decoration. Every other paragraph gets a box, the page looks like a dashboard, and the reader stops distinguishing between a warning and a remark.

## Four types are enough

A documentation set needs four, and each answers a different reader question.

**Note** adds context that is useful but not required. The reader who skips it still succeeds.

**Tip** offers a faster path. It is optional by definition, and it should be short.

**Warning** describes a failure the reader can cause. It is the only type that justifies interrupting the flow, and it should be rare enough that it is noticed.

**Danger** describes data loss or an irreversible action. Used more than once or twice in a document, it loses its meaning.

Everything else — abstract, example, quote, success — is a variant that adds visual variety without adding information.

## A callout should not hide required content

The most common misuse is putting a required step inside a callout because it is important. Importance is expressed by position in the document, not by a coloured box.

A reader who skims reads headings and paragraphs, and skips boxes on the assumption that they are asides. A required step in a tip is a step that gets missed.

The test: if removing the callout would make the instructions incomplete, the content belongs in the body. If removing it would only make the page less helpful, the callout is correct.

## Keep one idea per callout

A callout with three paragraphs and a list is a section that has been styled as an aside. It reads as a digression and is skipped as one, even when its content is central.

One idea, two or three sentences, and a link if more is needed. That shape survives skimming and stays useful when the page is updated.

The exception is a warning that needs a short reproduction: the condition, the symptom, and the fix. Three sentences, still one idea.

A list inside a callout is the clearest sign that the content outgrew the format. Lists are read as steps, steps are followed in order, and a step inside a box is a step the reader may not see.

## Titles carry the meaning

A callout without a title shows only the type: "Warning". The reader has to read the body to know what is being warned about, which defeats the purpose of a visual marker.

A title that names the specific failure — "This deletes the cache" rather than "Warning" — lets a skimming reader decide whether to stop.

The rule: if the title could apply to any warning in the document, it is not specific enough to be a title. A good title names the action and the consequence, which is exactly what a reader needs to decide whether to keep reading.

## What happens when the note is published

Obsidian renders callouts natively. A static site build usually does not, unless the Markdown processor is configured for it.

Three outcomes are possible. The callout renders as a styled block, which requires a plugin or a custom syntax extension. It renders as a plain blockquote, which loses the type but keeps the content. Or it renders as literal text with the `[!warning]` marker visible, which is the worst case and the most common.

The fix is to check one published page after adding callouts, and to configure the processor if the marker is showing. A documentation set that looks right in the editor and broken on the site is a build problem, not a writing problem.

## A standard worth writing down

Four types, one idea each, specific titles, and no required content inside a box.

That standard is short enough to remember and specific enough to apply. It also makes review possible: a page with eight callouts is visibly off-standard rather than a matter of taste.

For a team, the standard belongs in the contribution guide. For a solo publisher, it belongs in the note template, so the default is the correct shape.

A standard that lives only in a conversation is a preference. Written down, it becomes something a review can point at, which is the difference between a page that drifts and one that stays consistent as the set grows.

## Verification

Check four things after a documentation pass.

No page has more than a handful of callouts, and each one is a type from the standard set. No required step lives only inside a callout. Every callout has a specific title. And the published page renders the callout as a block rather than as literal marker text.

```bash
grep -rc "\[!" src/content/posts/*.md | awk -F: '$2>0' | head
```

The list shows which notes use callouts at all, which is the starting point for checking how they render after a build.

## Limitations and recommendation

This guide covers callout usage in documentation notes. It does not cover custom CSS for callout types, or the specific plugin configuration needed by each static site generator.

The recommendation is to standardise four types, keep one idea per box, and verify the rendered output rather than the editor. A callout is a signal, and a signal used everywhere stops being one.

Continue with the [Markdown writing workflow](/blog/markdown-writing-workflow/) and [frontmatter basics](/blog/markdown-frontmatter-basics/).
