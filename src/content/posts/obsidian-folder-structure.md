---
title: "Obsidian Folder Structure for Content Work"
description: "A folder layout that maps to the publishing pipeline, with the three mistakes that turn folders into a filing system nobody uses."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "tutorial"
tags: ["Obsidian Basics", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Folder Structure for Content Work"
seoDescription: "A folder layout that maps to the publishing pipeline, with the three mistakes that turn folders into a filing system nobody uses."
---

Folders in Obsidian answer one question: where does a file go. If the answer requires thought, the file goes nowhere and the vault fills with unsorted notes. The layout below makes the answer immediate by tying each folder to a stage in the publishing process, so the folder is the state.

## Five folders, each a stage

```
00-inbox/        capture, no decisions yet
01-notes/        reference notes, linked and stable
02-ideas/        candidate articles with an intent
03-drafts/       articles being written
04-ready/        articles that pass the review gate
05-published/    exported, with a date recorded
```

Six, technically, and the first one is the important one. The inbox is the only folder that accepts anything without a decision, and its purpose is to be emptied.

A note's folder is its stage, which means a note moves as it progresses. That movement is the pipeline, made visible in the sidebar rather than in a property nobody reads.

## Do not organise reference notes by topic

The instinct is a folder per subject: performance, deployment, Markdown. That works until a note belongs to two subjects, which happens immediately, and then either the note is duplicated or a "misc" folder appears.

Reference notes belong in one flat folder and are connected by links and maps of content. The map is the topic structure, and it can express a note being in two places because it is a link rather than a location.

The flat folder has a second benefit: it makes orphan notes visible. A note that no map links to is an orphan, and in a topic-folder layout that note hides inside a folder where it looks organised.

## Do not create a folder for a single note

A folder with one note is a category that has not earned itself. It looks like structure and behaves like a detour: one more click to reach one file, plus a decision about whether the next related note belongs there.

The threshold worth using is five. Below five notes, the subject is a tag or a section in a map. Above five, a folder becomes defensible, and above fifteen it is probably necessary.

```bash
# Folders with fewer than five files are candidates for merging
find . -type d -not -path './.obsidian*' | while read -r d; do
  n=$(find "$d" -maxdepth 1 -name '*.md' | wc -l)
  [ "$n" -lt 5 ] && [ "$n" -gt 0 ] && echo "$n $d"
done
```

That list is worth reading once a quarter. Most of the entries will be folders that should have been a tag.

## Keep attachments out of the note folders

An attachment folder inside `03-drafts` means that moving a draft to `04-ready` either moves the images or breaks them. Both outcomes are bad.

One attachment folder at the vault root, excluded from the graph and from search, keeps images in a stable location. The reference from a note is then a path that does not change when the note moves.

```yaml
# Settings > Files and links
Default location for new attachments: In the folder specified below
Attachment folder path: 99-assets
```

The cost is that images are not co-located with the note, which matters if the note is ever moved out of the vault on its own. For a publishing pipeline that exports through a script, the cost is acceptable and the stability is worth it.

## Name folders with a number prefix only if order matters

`00-inbox` through `05-published` are numbered because their order is meaningful: it is the sequence a note moves through. Numbering a topic folder implies an order that does not exist, and produces questions like whether `03-performance` should come before `04-deployment`.

The rule: number a folder when the order carries information, and leave it unnumbered otherwise.

## Decide where templates and the dashboard live

Templates belong in a folder the export script skips. If they sit in `03-drafts`, the export will publish a template as an article, which is a failure that happens exactly once and is memorable.

```bash
# Export skips anything with a status other than ready
for f in 04-ready/*.md; do
  grep -q '^status: ready$' "$f" || continue
  ...
done
```

A dashboard note — the one with the queries that count files per stage — belongs at the vault root so it is the first thing visible. It is a view, not content, and putting it in a folder hides the one note that tells you what needs attention.

## Check the structure by moving one note through it

The test of a folder layout is whether a note can travel from inbox to published without a decision that the layout does not answer.

Create a note in `00-inbox`, move it to `02-ideas` with an intent, to `03-drafts` with a body, to `04-ready` after the gate, and let the script move it to `05-published`. If any step requires a decision about where the file goes, the layout has a gap.

The most common gap is the note that is both reference and draft. The layout answers it: the reference stays in `01-notes` and the draft links to it. That answer only works if the draft's link survives the move, which is why paths should be vault-relative rather than relative to the folder.

## Keep the vault openable by another tool

A folder layout that depends on Obsidian-specific behaviour is a layout that cannot be read by a script, an editor, or a second person. The stage folders work because they are plain directories with plain names, and a script can iterate them without knowing anything about the app.

Two things break that property. Storing the stage only in a property means the folder is decorative and the real state is invisible to `ls`. Storing it only in the folder means moving a file by drag is the only way to change state, which is fine for a person and impossible for a script.

Keeping both, with the folder as the authoritative copy and the property as a mirror the script writes, gives a layout that is readable both ways. The script that moves a note updates both, so they cannot disagree for long.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-folder-structure/evidence.png" alt="Recorded evidence for obsidian-folder-structure" width="1400" height="988" /><figcaption>Recorded vault structure for this site. Each folder corresponds to a pipeline stage, so a note's location states where it is in the process.</figcaption></figure>

## Verification

Count the files per folder and confirm each is plausible. An inbox with forty notes is a capture system without a processing habit. An ideas folder with two notes and a drafts folder with none is a pipeline that stopped at the second stage.

Then check three things: no folder contains a single note, no attachment sits inside a content folder, and the export script's skip rules match the folder names in use.

## Limitations and recommendation

A stage-based layout assumes one writer and one output. Multiple writers need per-person inboxes, and multiple outputs — a newsletter alongside the site — need a stage the layout does not have.

The recommendation is five stage folders, one flat reference folder, one attachment folder, and no topic folders. The structure should answer where a file goes without a decision, and topics should live in maps rather than in directories.

Continue with [maps of content](/blog/map-of-content-obsidian/) and [tags versus folders](/blog/obsidian-tags-vs-folders/).
