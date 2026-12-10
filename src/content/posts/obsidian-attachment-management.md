---
title: "Managing Attachments in a Markdown Vault"
description: "Images, PDFs, and pasted screenshots pile up fast. A naming scheme, a folder rule, and the link format that survives a move to a static site build."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Markdown Workflow"
articleType: "tutorial"
tags: ["Markdown Workflow", "Obsidian Basics"]
draft: false
seoTitle: "Managing Attachments in a Markdown Vault"
seoDescription: "Images, PDFs, and pasted screenshots pile up fast. A naming scheme, a folder rule, and the link format that survives a move to a static site build."
---

```bash
find public/images -type f | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-attachment-management/evidence.png" alt="Terminal output counting the image files in the published vault" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The count grows with every pasted screenshot, which is why the naming rule has to be automatic rather than remembered.</figcaption></figure>

Attachments are the part of a vault that grows without anyone deciding to grow it. A screenshot pasted into a note becomes a file with a generated name, in a folder chosen by a setting someone configured once.

Six months later the folder contains 400 files named `Pasted image 20260412143312.png`, half of them unreferenced, and the vault is heavy enough that sync takes notice.

## Decide where attachments go once

The setting has three sensible options, and the choice matters less than applying it consistently.

**A single folder** at the vault root, which keeps notes and files separate and makes backup simple. **A folder beside each note**, which keeps related files together and makes deletion safe. **A subfolder per note**, which is the tidiest and the most work to maintain.

The failure mode is a mix. Half the notes reference `attachments/` and half reference a local folder, and a move breaks half the links, usually the ones in the notes that matter most.

For a vault that feeds a static site, the single folder is usually right: the build can copy one directory, and the published paths are predictable.

## Name files by what they show

A generated name carries no information. A name derived from the note and the content does.

The practical scheme is `{note-slug}-{short-description}.{ext}`, which sorts files next to the note they belong to and survives a search. `cache-rules-timeline.png` is findable; `Pasted image 20260412143312.png` is not.

The naming has to be automatic, because the moment it depends on remembering, it stops happening on the days that are busiest. A rule that requires renaming after every paste is a rule that stops being followed in a week, and the folder returns to generated names within a month. Most vaults can be configured to prompt for a name on paste, which is one keystroke more than the default and worth it.

## Use the link format the build understands

Obsidian supports two link syntaxes: wiki links with double brackets, and standard Markdown links with parentheses.

A static site build reads standard Markdown. Wiki links require a plugin or a conversion step, and a broken conversion produces a page with literal brackets in the text.

The safer choice for a vault that will be published is standard Markdown links, relative to the file, with the path written out. That is also what a Markdown preview outside the app renders correctly.

A vault that stays inside the app can use wiki links freely. A vault that is also a content source cannot.

## Delete unreferenced files on a schedule

The files that accumulate are the ones pasted, replaced, and forgotten. Each is small; together they are the majority of the vault's size.

A quarterly check is enough: list the attachments, search the notes for each filename, and delete the ones with no reference. For a few hundred files that is a script rather than an afternoon.

The check has to account for references in frontmatter, which a text search of the body misses entirely, and for references in other notes that link to the file directly. An image used as a cover is referenced in a property, not in a paragraph.

## Deleting a note leaves its files behind

Removing a note does not remove the images it referenced. The files stay in the attachment folder, unreferenced, and the next cleanup pass has to find them.

That is why the cleanup should run after a deletion session rather than on a fixed calendar. The two events are related, and doing them together makes the check meaningful: the list of unreferenced files is exactly the set the deletions orphaned.

A note deleted by accident makes this worse, because the attachment survives while the text that explained it does not. A repository with history is the recovery path; the attachment folder alone is not.

## Keep the source separate from the derivative

A screenshot of a chart and the chart's source file are different things. The vault needs the screenshot; the source belongs somewhere else, where it can be edited and re-exported without doubling the vault.

The same applies to images that will be resized for publication. Keeping a 4 MB original beside a 200 KB derivative doubles the storage for no benefit in the vault, and the build only needs one of them.

The arrangement that works is a source directory outside the vault, and optimised derivatives inside it. The vault stays light and the originals stay available.

## Verification

Check four things after a cleanup.

Every attachment is referenced by at least one note. Every reference resolves to a file that exists. The naming scheme is applied to files added in the last month. And the attachment folder size is stable rather than growing.

```bash
du -sh public/images
```

A number that grows every month without a corresponding growth in notes is the signal that pasted files are accumulating faster than they are used.

## Limitations and recommendation

This guide covers attachment handling in a Markdown vault. It does not cover image optimisation, which belongs in the build, or the sync behaviour of large binary files.

The recommendation is to pick one folder, name files by content, use standard Markdown links, and delete unreferenced files quarterly. Attachments are the part of a vault that nobody curates, which is exactly why the rules have to be automatic.

Continue with [image publishing](/blog/obsidian-image-publishing/) and [image paths](/blog/markdown-image-paths-obsidian/).
