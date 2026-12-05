---
title: "Markdown Writing Workflow in Obsidian"
description: "A repeatable drafting process: capture, structure, write, and export without letting the tool shape the article."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Markdown Workflow"
articleType: "pillar"
tags: ["Markdown Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Markdown Writing Workflow in Obsidian"
seoDescription: "A repeatable drafting process: capture, structure, write, and export without letting the tool shape the article."
---

Obsidian is a good writing environment for one reason: it keeps the text as plain Markdown, so the file outlives the tool. Everything else — the graph, the plugins, the themes — is optional and mostly a distraction during drafting.

This guide describes a workflow that uses Obsidian for what it is good at and stays portable. It is organised by stage, because the failure mode is doing all four stages at once.

## Stage 1: capture without structure

Capture happens when you are not writing: reading, working, thinking. The only requirement is that it costs nothing.

A single daily note per day is enough. Append fragments with a timestamp, no titles, no links, no formatting beyond a dash.

```markdown
## 2026-12-04

- build failed because base was "/" but served from /repo — check config
- quote from the docs: "canonical is a hint, not a directive"
- idea: article about why redirects beat canonicals for consolidation
```

The point is not the note. The point is that the thought is out of your head and does not require a decision about where it belongs. Deciding where it belongs is the next stage, and doing it now would interrupt the thing you were actually doing.

## Stage 2: promote fragments into drafts

Once a week, read the fragments and promote the ones that have a future. Promotion means moving the fragment into a file of its own with a working title.

```bash
# Find fragments that mention a topic across daily notes
grep -rn "canonical" 01-daily/ | head
```

The promotion decision is binary: this fragment will become something, or it will not. Fragments that will not are left in the daily note and eventually deleted with it. That is fine; most captures do not become anything, and treating them as a backlog makes the system feel like debt.

A promoted fragment gets a file in `02-drafts/` with a title that states the intended claim. At this point it may be one sentence long, which is correct.

## Stage 3: write in one sitting, structure in another

Drafting and structuring are different cognitive tasks and doing them alternately produces text that reads like it was assembled.

The writing pass fills the draft with everything you know about the claim: examples, counterexamples, commands, the part that surprised you. It does not worry about order or length.

The structuring pass then cuts and reorders. It usually deletes a third of the text, which is why doing it separately matters — nobody deletes a third of what they just wrote in the same session.

A workable split is one session per pass, with the structuring pass starting from a printed or exported copy so the text is not editable while being read.

## Stage 4: prepare for the destination

Obsidian's syntax is a superset of CommonMark, and the extras do not survive most exports.

```markdown
![[embedded note]]        -> not portable
[[wikilink]]              -> not portable
> [!note] callout         -> renders as plain blockquote elsewhere
```

If the destination is a static site generator, three conversions are needed: wikilinks to standard links, embeds to inline content or image references, and callouts to blockquotes or HTML.

Doing this by hand at export time is the point where most workflows break, because it is tedious and the failure is silent. A small script is worth writing once.

```js
// Convert [[Note]] to [Note](/notes/note/)
const converted = markdown.replace(/\[\[([^\]]+)\]\]/g, (_, name) => {
  const slug = name.toLowerCase().replace(/[^a-z0-9]+/g, "-");
  return `[${name}](/notes/${slug}/)`;
});
```

That script handles the common case. It does not handle aliases, embeds with heading references, or block references, each of which needs its own pattern.

## Keep the vault portable

Three habits make the vault survive a change of tool.

Use plain Markdown files with no plugin-specific syntax in the content itself. Plugins that store data in frontmatter are fine; plugins that store data in a separate database are a trap.

Keep attachments in a single folder with relative links, so the vault moves as a directory.

Avoid features that only exist in one application: canvas files, database views, and query blocks are all readable only by the tool that produced them.

## Write the ending before the middle

An article that stops rather than ends is the most common structural defect in drafts. The cause is writing the ending last, when the energy is gone and the argument has already been made.

Drafting the last paragraph early — even badly — gives the middle something to aim at. It also surfaces a problem that is expensive to fix late: if you cannot state the conclusion in two sentences, the article may not have one.

The ending should not summarise. A summary repeats what the reader just read. A useful ending states the recommendation, the trade-off, or the condition under which the advice stops applying.

## Cut the throat-clearing

Most drafts open with two paragraphs of context that the reader does not need: what the topic is, why it matters, who it is for. That is the writer warming up, not the article starting.

The fix is mechanical: delete the first paragraph and read from the second. If the article still makes sense, the deletion was correct. Repeat until the first sentence states the problem.

A useful test: the first sentence should be something a reader could disagree with or act on. "Obsidian is a note-taking application" is neither.

## Keep formatting out of the draft

Bold, callouts, and headings applied during drafting are decisions about presentation made before the argument is settled. They also make revision harder, because the text looks finished.

Draft in plain paragraphs separated by blank lines. Add structure in the structuring pass, when you can see what the sections actually are rather than what you planned.

The exception is headings that mark a genuine change of subject. Those help navigation during drafting and survive revision.

## Keep a scratch file for the parts that do not fit

Every draft produces material that is good and does not belong: a tangent, a better example for a different article, a sentence that is too sharp for the tone.

Deleting it is a waste and leaving it in the draft is worse, because it dilutes the argument. A single scratch file per article — `draft-title.scratch.md` — collects those fragments without polluting the draft.

The scratch file is deleted at publication. Its value is entirely during writing, which is exactly when the temptation to keep a tangent in the draft is strongest.

## Separate the writing vault from the publishing repo

A vault contains private notes, drafts, and things you would not publish. A repository contains only what is meant to be public.

Keeping them separate means the export step is explicit and reviewable, rather than a `.gitignore` that someone will eventually get wrong.

```bash
# Export only files marked for publication
for f in 04-ready/*.md; do
  grep -q "^status: ready$" "$f" || continue
  cp "$f" ../site/src/content/posts/
done
```

The filter is the safety mechanism. A vault that publishes everything it contains will eventually publish something it should not.

<figure class="evidence-figure"><img src="/images/evidence/markdown-writing-workflow/evidence.png" alt="Obsidian vault structure showing capture, drafts, and ready folders"><figcaption>Recorded vault for this site. The folder names encode the stage a file is in, which makes the export filter a path rather than a judgement call.</figcaption></figure>

## Verification

Check the workflow after a month. Every published article traces back to a promoted fragment. The daily notes contain fragments that were never promoted, which is normal. And the export script runs without manual edits.

If the export requires hand-fixing, the conversion script is incomplete, and it will stay incomplete until the fixing is automated.

## Limitations and recommendation

This workflow is slower than writing directly in the publishing tool. The cost buys portability and a record of how a piece developed, which matters for anything you will revise.

The recommendation is to keep capture unstructured, promotion weekly, and export scripted. The three together mean the vault is a workspace rather than a museum, and nothing depends on the tool you happen to be using this year.

Continue with [frontmatter basics for writers](/blog/markdown-frontmatter-basics/) and [the frontmatter template](/blog/obsidian-frontmatter-template/).
