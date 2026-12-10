---
title: "Literature Notes That Feed Articles"
description: "A reading note that summarizes a book is a record. A literature note that extracts claims is material. How to write the second kind, and where it goes afterwards."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Knowledge Management"
articleType: "tutorial"
tags: ["Knowledge Management", "Publishing Workflow"]
draft: false
seoTitle: "Literature Notes That Feed Articles"
seoDescription: "A reading note that summarizes a book is a record. A literature note that extracts claims is material. How to write the second kind, and where it goes afterwards."
---

```bash
ls src/content/posts | grep -c "literature\|reading" || echo 0
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-literature-notes/evidence.png" alt="Terminal output counting notes about literature and reading" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The count is a diagnostic: a vault with many sources and no notes of this kind is a vault that reads without extracting.</figcaption></figure>

A literature note is a note about something you read. The useful version is not a summary of the source; it is a record of what the source claims, in a form that can be quoted and contested later.

The difference decides whether the note is a reading log or raw material. A summary is written once and rarely reopened. A claim is reopened every time the subject comes up.

## Summaries decay, claims do not

A summary describes the whole source at the resolution of the source's own structure: chapter one, chapter two, conclusion. Reusing it requires re-reading the summary and deciding which part is relevant.

A claim is a single sentence with a source attached: "the author argues that caching HTML for a year makes a deploy invisible". It can be dropped into an article, linked from another note, or contradicted by a later source.

The second survives because it is already the size of a unit of thought. The first has to be decomposed before it is useful.

## One note per source, one section per claim

The structure that works is a note per source, with a section for each claim worth keeping.

Each section has three parts: the claim in your own words, a locator (page, chapter, timestamp), and a line about why it matters or what it contradicts.

The locator is what makes the note verifiable. Without it, a claim six months later is an assertion you cannot check, and an assertion you cannot check is one you will not use in published work.

## Do not copy the source

Quoting is useful and should be rare. A note made of quotes is a note you cannot search, because the words are the author's rather than yours.

The rule: paraphrase first, quote only when the exact wording is the point. A paraphrase forces comprehension; a quote defers it.

When a quote is kept, it should be short, marked as a quote, and paired with the paraphrase that says what you take it to mean. That pairing is what makes the quote usable later.

## Link claims, not sources

A note that links only to other source notes produces a bibliography. A note that links claims to the notes they support produces an argument.

Two links per claim are enough: one to a note that agrees or provides an example, and one to a note that complicates it. The second is the one that makes an article worth reading.

A vault with 200 source notes and no claim-level links is a library. A vault with 40 source notes and dense claim links is a body of work.

## Capturing while reading without breaking the read

A note taken during reading interrupts the reading. A note taken afterwards loses the locators.

The compromise that works is a marker rather than a note: a small mark in the margin or a timestamp in a file, recorded without writing the claim. The claim is written after the session, from the markers, while the source is still at hand.

That produces fewer, better claims. A reader who writes a claim per paragraph produces a summary; a reader who marks six places and writes six claims afterwards produces material.

The cost is that the session has to be followed by a writing session. Without it, the markers accumulate and the claims are never written.

## Promotion into an article

A claim becomes a section of an article when three of them point at the same question. That is the signal that the subject is large enough to write about and that the material is already assembled.

The draft then starts from the claims rather than from a blank page: each claim is a paragraph, each link is a reference, and the argument is the order they are placed in.

That is the practical payoff of the whole system. Writing becomes arrangement rather than recall.

## What to do with sources that produce no claims

Some sources yield nothing usable. That is a normal outcome and should be recorded as one: a line in the note saying the source was read and produced no claims, with a reason.

Keeping an empty note is better than deleting it, because the next time the source is recommended you will know it was already read. A note with a date and a verdict is a decision that does not have to be repeated.

## Verification

Check four things after a month of reading.

Every source note has at least one claim section, or a verdict explaining why not. Every claim has a locator. At least a few claims appear in published drafts. And the claim notes link to each other rather than only to their sources.

```bash
grep -c "^## " src/content/posts/markdown-writing-workflow.md
```

The section count in a working note is a rough proxy for how many claims it holds. A note with one section is a summary; one with eight is material.

## Limitations and recommendation

This guide covers literature notes as input to writing. It does not cover citation management, which is a separate tool, or the reading workflow for academic papers, which has different conventions.

The recommendation is to write claims rather than summaries, attach a locator to each, and link claims rather than sources. A reading note is only useful if it can be quoted later.

Continue with [evergreen notes](/blog/evergreen-notes-obsidian/) and the [content pipeline](/blog/obsidian-content-pipeline/).
