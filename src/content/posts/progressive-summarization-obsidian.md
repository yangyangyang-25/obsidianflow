---
title: "Progressive Summarization in Obsidian"
description: "Layered highlighting that stops at the point of use, with the four layers and the rule for when each one is worth adding."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Knowledge Management"
articleType: "tutorial"
tags: ["Knowledge Management", "ObsidianFlow"]
draft: false
seoTitle: "Progressive Summarization in Obsidian"
seoDescription: "Layered highlighting that stops at the point of use, with the four layers and the rule for when each one is worth adding."
---

Progressive summarization is a method for compressing a note over time: bold the important sentences, highlight the important parts of those, and write a summary of the highlights. The point is that each layer is added when the note is used, not when it is created.

The method fails when the layers are added at capture time, because that is work done for a future use that may never arrive. Four layers of summarisation on a note nobody rereads is four times the effort for no benefit.

## The four layers and what each costs

**Layer 0** is the captured text, unchanged. Cost: the capture.

**Layer 1** is bold on the passages worth rereading. Cost: a pass over the note, roughly a minute per five hundred words.

**Layer 2** is highlight on the bolded passages that matter most. Cost: seconds, because there are far fewer.

**Layer 3** is a summary written at the top, in the author's words. Cost: five minutes, and it is the only layer that produces something new.

**Layer 4** is a rewrite as an original note, which is no longer summarisation. Most notes never need it, and the ones that do are the ones that become articles.

## Add a layer only when the note is reread

The rule that makes the method work is that a layer is added on a reread, not on the first read. The first read produces layer 0 and nothing else.

The second time you open the note, you are reading it for a reason, and that reason tells you what matters. Bold exactly that. The third time, highlight the bolded parts that still matter, which is usually a third of them.

That sequence means the effort is proportional to the note's actual use. A note read once stays at layer 0 and costs nothing more. A note read five times ends up at layer 3, because it earned it.

## Do the layers in one note, not across a folder

A separate note for the summary is the failure that makes the method expensive. It doubles the file count, breaks the link between source and summary, and creates two places to search.

Keep all layers in one file, with the summary at the top:

```markdown
> **Summary:** Redirect chains cost a full round trip per hop, and
> Cloudflare Pages does not collapse them. Fix at the source.

## Source

Original text with **bold** and ==highlighted== passages.
```

The blockquote at the top is layer 3, written last and placed first. A reader who opens the note sees the conclusion before the evidence, which is the right order for a note that has been processed.

## Do not summarise what you cannot cite

A summary that drops the source is a summary that cannot be checked. Keep the URL, the date, and the author's name in the frontmatter, even when the note is only for personal use.

```yaml
---
title: "Redirect chain cost"
source: https://example.com/article
author: "Some Author"
captured: 2026-11-20
---
```

That is three fields and it converts a note from an opinion into a citation. The cost is a few seconds at capture; the benefit appears when a claim in an article needs verifying and the source is still there.

## Decide what to do when the note outgrows the source

A note that has been summarised to layer 3 has usually grown beyond what the source said. The summary contains a conclusion the source did not draw, which means the note is now original work.

At that point the note should stop being a summary. Retitle it to the claim rather than the subject, move the source to a reference at the bottom, and treat it as an original note. The change is small and it prevents a note that is cited as a source while actually being an interpretation.

## Use the search layer before adding a summary layer

Before writing a summary, check whether a search would find the note. A note whose title and first paragraph contain the right words does not need a summary for retrieval, only for reading.

The check is to search for the phrase you would use to look for it. If the note appears in the top three, retrieval works and a summary is optional. If it does not, the title is the problem, not the absence of a summary.

That order of fixes matters: title first, summary second. A summary cannot compensate for a title nobody searches for.

<figure class="evidence-figure"><img src="/images/evidence/progressive-summarization-obsidian/evidence.png" alt="Recorded evidence for progressive-summarization-obsidian" width="1400" height="988" /><figcaption>Recorded note for this site. The summary sits above the source text, so the conclusion is readable before the evidence.</figcaption></figure>

## Decide when a note is finished being summarised

A note reaches its final layer when rereading it produces nothing to bold, nothing to highlight, and nothing to add to the summary. That is a stable state and it should be left alone.

The failure on the other side is a note that keeps getting summarised because it keeps being reopened. That pattern means the note is being used as a working document rather than a reference, and a working document should be restructured rather than compressed. If you open it weekly, it wants to be a checklist or a template, not a summary.

The signal is the interval between rereads. A note read twice in a year is reference material and summarisation suits it. A note read every week is a tool, and tools are better served by being shorter and more structured than by being summarised.

## Verification

Open three notes and check their layer. A note read once should be at layer 0 or 1. A note read several times should have a summary at the top. A note with a summary but no source in the frontmatter should be fixed or downgraded.

Then check that no note has a summary that contradicts its own highlights. That failure appears when a summary is written from memory rather than from the text, and it is the one that makes a note untrustworthy.

## Limitations and recommendation

Progressive summarization suits reference material that will be reread. It is wasted on meeting notes and daily logs, which are read once and archived, and it is a poor fit for notes that are already original work.

The recommendation is to capture at layer 0, add a layer per reread, keep everything in one file with the summary at the top, and cite the source. A note that has been read five times deserves a summary; a note read once does not.

Continue with [evergreen notes](/blog/evergreen-notes-obsidian/) and [the review workflow](/blog/obsidian-review-workflow/).
