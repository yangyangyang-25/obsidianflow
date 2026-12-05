---
title: "Obsidian Beginner Setup for Writers"
description: "A minimal vault configuration for people who write rather than build systems: four folders, two plugins, and one rule."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "pillar"
tags: ["Obsidian Basics", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Beginner Setup for Writers"
seoDescription: "A minimal vault configuration for people who write rather than build systems: four folders, two plugins, and one rule."
---

Most Obsidian setup guides are written by people who enjoy configuring tools. If you want to write, that advice is actively harmful: every plugin is a decision, every decision is a delay, and the vault becomes a project instead of a workspace.

This guide is the minimum configuration that supports writing. Four folders, two plugins, one rule.

## Create the vault with four folders

A new vault asks for a name and a location. After that, create four folders and stop.

```text
00-inbox/     captures that have not been processed
01-notes/     evergreen notes, one idea each
02-drafts/    work in progress
03-ready/     finished pieces waiting to publish
```

Four is enough because the stage a file is in determines the folder, and the stage is the only thing you need to know about a file. A vault organised by topic needs a decision every time you create a file; a vault organised by stage needs none.

Attachments go in `00-inbox/attachments/` by default. One folder for every image, PDF, and audio file means a vault can be moved as a directory without broken links.

## Set two preferences and ignore the rest

Settings, Files and links. Two options matter.

"New link format" should be "Relative path to file" if the vault will ever be exported to another tool. The default wikilink form is not portable.

"Use [[Wikilinks]]" can stay on for internal use, as long as the export step converts them. Turning it off makes links standard Markdown immediately, at the cost of slightly worse autocomplete.

Everything else — themes, font size, line width — is preference. Set them once and stop looking.

## Install one plugin: Templates

The core Templates plugin is enough. It inserts a file's content at the cursor, which is all a template needs to do.

Configure the template folder to `99-templates/` and create one template: a note with frontmatter.

```yaml
---
title:
created: {{date:YYYY-MM-DD}}
reviewed:
status: seedling
tags: []
---
```

`{{date:YYYY-MM-DD}}` is the one template variable worth learning. It inserts the current date in ISO form, which sorts correctly and is unambiguous.

The `status` field is the mechanism that makes the vault work: a note starts as `seedling` and becomes `evergreen` when it has been re-read and still holds up. That single field separates notes you trust from notes you are still forming.

## Install a second plugin only if you need it: Dataview

Dataview turns frontmatter into queries. It is the one plugin that earns its complexity, because it answers the question a growing vault raises: what needs attention.

```dataview
LIST
FROM "01-notes"
WHERE status = "seedling"
SORT created ASC
LIMIT 20
```

That query lists the twenty oldest unprocessed notes. It is the only view most writers need, and it replaces a weekly manual review with a page you can open.

Do not install Dataview before you have notes. A query over an empty vault teaches nothing and adds a syntax to learn.

## Name files the way you will search for them

A filename is a search key. `Untitled 3.md` is not one, and neither is a date-prefixed daily note for anything you intend to find again.

Three naming patterns cover most notes. Claim notes use the claim: `canonicals-do-not-fix-duplication.md`. Reference notes use the subject: `obsidian-properties-syntax.md`. Daily notes use the date: `2026-12-04.md`.

The pattern matters less than consistency. A vault with three naming conventions has three search strategies, and you will try the wrong one first.

Avoid renaming files after linking them. Obsidian updates links automatically, which is convenient and means a rename can silently change the meaning of a sentence that quoted the old title.

## Keep a single attachments folder

Images, PDFs, and audio files should live in one directory. Two reasons.

A vault with attachments scattered next to their notes is impossible to back up selectively and impossible to move without breaking links. One folder makes the vault a directory that can be copied.

And a single folder makes the size visible. A vault that has grown to two gigabytes is usually one folder of screenshots, and seeing that is the first step to compressing them.

```text
00-inbox/attachments/
```

Set it once in Settings, Files and links, Default location for new attachments. Then stop thinking about it.

## Set the editor to stay out of the way

Three settings reduce the friction of drafting, and all three are about not noticing the editor.

Turn off spellcheck-as-you-type if the red underlines distract you; run a check at the end instead. Set a readable line length so the text does not span a wide monitor. And disable inline title if the filename already states the claim, since a duplicate heading above every note is noise.

None of these affect the vault's structure. They affect whether you write in it, which matters more.

## Decide how you will back up before you need it

A vault is a directory of plain files, which means any backup tool works and none is automatic.

Two options are worth considering. A versioned backup to a cloud drive, which handles accidental deletion and file corruption. And a git repository, which gives history and diffs but requires a commit habit.

For a writing vault, the cloud drive is usually the better fit: it requires no discipline and it handles the case that matters, which is a deleted or corrupted file.

Test the backup by restoring one file. An untested backup is a belief.

## The one rule: process the inbox weekly

Every system fails at the same point: unprocessed input accumulates until the inbox is a second, worse vault.

The rule is one appointment per week, twenty minutes, empty the inbox. Each item gets one of three outcomes: promote to a note, merge into an existing note, or delete.

Deleting is the important one. Most captures do not deserve to become anything, and keeping them makes the inbox feel like a backlog rather than a queue.

```markdown
# Weekly processing, 20 minutes

- [ ] read each item in 00-inbox
- [ ] promote, merge, or delete
- [ ] update reviewed date on anything re-read
```

## What to ignore

The plugin ecosystem is large and mostly irrelevant to writing. Three categories in particular.

Graph view is beautiful and almost useless for a vault under a few hundred notes. It shows connections you already know about.

Themes and CSS snippets are a way to spend an evening on typography instead of writing. The default theme is fine.

Sync services are worth considering only after the vault matters. A local folder plus a backup is enough to start.

## When the vault is ready

The setup is done when you can do four things without thinking: capture a fragment in the inbox, create a note from the template, link two notes, and find a note by search.

That is a five-minute configuration and it supports years of writing. Everything beyond it should be added in response to a specific problem, not in anticipation of one.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-beginner-setup/evidence.png" alt="Obsidian vault with four stage folders and a note template"><figcaption>Recorded vault for this site. Four folders organised by stage remove the decision that stops most people from creating a note: where does this belong.</figcaption></figure>

## Verification

Confirm the setup by using it for a week. Every capture lands in the inbox without a decision. At least one note was created from the template. The weekly processing session happened once. And search found a note you could not remember the title of.

If the inbox was never processed, the rule is the part that needs attention, not the configuration.

## Limitations and recommendation

This setup does not support project management, task tracking, or team collaboration. Those need structure this guide deliberately omits.

The recommendation is to start with four folders, one template, and a weekly appointment. Add a plugin only when a specific task becomes painful, and remove it if you stop using it within a month.

Continue with [folder structure for content work](/blog/obsidian-folder-structure/) and [the properties guide](/blog/obsidian-properties-guide/).
