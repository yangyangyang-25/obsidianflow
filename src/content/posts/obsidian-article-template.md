---
title: "Obsidian Article Template for SEO Drafts"
description: "A note template that produces a publishable article: the section skeleton, the properties it needs, and the prompts that stop thin drafts."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Templates"
articleType: "tutorial"
tags: ["Templates", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Article Template for SEO Drafts"
seoDescription: "A note template that produces a publishable article: the section skeleton, the properties it needs, and the prompts that stop thin drafts."
---

A template is a set of prompts, not a set of headings. Headings alone produce an article that has the right structure and nothing in it, because each heading is a place to put whatever comes to mind rather than a question to answer.

The template below pairs every section with the question it must answer. A section whose question cannot be answered is a section that should be removed, which is the mechanism that keeps articles from being padded to a length.

## Set the template up as a file

Obsidian's core Templates plugin inserts a file's content into a new note. Store the template outside the content folders so it does not appear in queries.

```markdown
---
title: ""
description: ""
created: {{date:YYYY-MM-DD}}
updated: {{date:YYYY-MM-DD}}
author: Jun Yang
category: 
tags: []
status: seedling
---

# {{title}}

<!-- Who is stuck, and what can they do after reading? One sentence. -->

## What you need before starting

<!-- Prerequisites as a checklist. If the list is empty, say so. -->

## The problem, stated precisely

<!-- The symptom, and why the obvious explanation is wrong. -->

## The steps

<!-- Numbered, each with the command or config that proves it worked. -->

<figure class="evidence-figure"><img src="/images/evidence/obsidian-article-template/evidence.png" alt="Recorded evidence for obsidian-article-template" width="1400" height="988" /><figcaption>Recorded template note for this site. The HTML comment prompts are visible while drafting and removed from the rendered page, which is the mechanism that stops sections from being filled rather than answered.</figcaption></figure>

## Verification

<!-- What to check, and what output means success. -->

## Limitations

<!-- What this does not solve, and when to use something else. -->

## Next

<!-- Two internal links, both to pages that exist. -->
```

The HTML comments are the prompts. They disappear from the rendered page and remain in the note while drafting, which is exactly the lifetime they should have.

## Make the description the first thing you write

The description is the article's promise in one sentence, and it is also the meta description. Writing it first forces the article to have a single claim, which is the property that separates a useful article from a survey.

A description that could apply to five other articles is a signal that the article has no distinct claim. Rewrite it before writing the body, because the body will otherwise be organised around nothing in particular.

Between about 50 and 160 characters is the useful range. Shorter is a label; longer is truncated in search results.

## Decide the article type before the outline

Three types, and each implies a different structure.

A **pillar** covers a subject end to end and is the page other articles link to. It needs a decision table or a complete checklist, and it is long by necessity rather than by choice.

A **tutorial** produces one reproducible outcome. It needs prerequisites, steps, and a verification section, and it should not include background that the reader does not need to complete the task.

A **troubleshooting** article starts from a symptom and works backwards. It needs the symptom described precisely enough to be recognised, the causes in order of likelihood, and a decision table mapping evidence to cause.

Writing the type into the frontmatter is not bureaucracy: it determines which sections exist, and a tutorial with a "background" section is usually a pillar that has not admitted it.

## Put the commands in as you write, not after

The most common failure of a technical draft is that the commands are added at the end, from memory, and never run. A command that has not been run in the last hour is a command that may not work.

The rule that prevents this: every code block is pasted from a terminal that produced the output shown. If the output is not shown, the block is a claim rather than a step.

```bash
# The command
npm run build

# The output, trimmed to the lines that matter
# 09:14:22 [build] 45 page(s) built in 4.21s
```

That pairing is what makes an article verifiable. A reader can run the command and compare the shape of the output, which is more useful than a claim that the build works.

## Write the limitations section while the trade-offs are fresh

The limitations section is the first one to be cut and the one that makes an article trustworthy. It is easiest to write immediately after the steps, when the failures you hit are still in memory.

Three questions produce it. What does this approach not handle? What breaks when the scale changes? When would a different tool be the better choice?

An article with no limitations is either about a trivial task or written by someone who did not test it.

## Keep the frontmatter minimal

The template's nine properties are the ones the publishing pipeline reads. Adding a field for word count, target keyword, or series is a field that must be maintained and rarely queried.

One exception is worth making: a `source` field holding the command or URL that produced the evidence, because that is the field you need when revalidating the article in six months.

## Check the draft against the template before marking it ready

The check is a read, not a script. For each section, confirm it answers its question rather than restating its heading.

A "Verification" section that says "check that everything works" answers nothing. A "Limitations" section that says "this may not suit every use case" answers nothing. Both are the same failure: the heading was filled rather than the question answered.

The one mechanical check worth running is the word count, because a draft that has been open for a month at 300 words is a draft that is not going to finish:

```bash
for f in 03-drafts/*.md; do
  w=$(sed '1,/^---$/d;1,/^---$/d' "$f" | wc -w)
  [ "$w" -lt 600 ] && echo "$w $f"
done
```

## Verification

Create a note from the template and complete it end to end. The description names one claim. Every code block has output beside it. The verification section lists a check a reader can run. The limitations section names a real trade-off. And two internal links point to pages that exist.

Then export it and confirm the page renders without the HTML comment prompts, which is the one thing that can leak from a template into a published page.

## Limitations and recommendation

This template suits technical articles with a reproducible outcome. It is a poor fit for opinion pieces, which need a different structure and would be padded by the section skeleton.

The recommendation is to keep the prompts, write the description first, and paste commands from a terminal rather than from memory. A template that asks questions produces articles that answer them.

Continue with [the frontmatter template](/blog/obsidian-frontmatter-template/) and [the content pipeline](/blog/obsidian-content-pipeline/).
