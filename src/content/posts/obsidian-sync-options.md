---
title: "Choosing How to Sync an Obsidian Vault"
description: "Sync, Git, and a cloud folder solve different problems. A comparison by failure mode rather than by price, and the conflict case that decides the choice."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "tutorial"
tags: ["Obsidian Basics", "Markdown Workflow"]
draft: false
seoTitle: "Choosing How to Sync an Obsidian Vault"
seoDescription: "Sync, Git, and a cloud folder solve different problems. A comparison by failure mode rather than by price, and the conflict case that decides the choice."
---

```bash
find . -maxdepth 1 -type d -not -name ".*" | sort | head
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-sync-options/evidence.png" alt="Terminal output listing the top level directories of this repository" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. A vault is a directory of plain files, which is what makes every sync option possible and every conflict visible.</figcaption></figure>

A vault is a folder of Markdown files, so every sync method works in principle. They differ in what happens when two devices edit the same file, and that case is the one worth choosing on.

Price is the easy comparison and the least useful. The failure modes decide whether a system is safe to use for a year.

## Cloud folder: the default that mostly works

Dropbox, iCloud Drive, and OneDrive all sync a folder of files. Put the vault in one and every device sees the changes.

The advantage is that it requires no configuration and no understanding of the tool. The disadvantage is the conflict behaviour: when two devices edit the same file offline, the sync service creates a copy with a suffix, and the user is left to merge by hand.

For a single writer with one device at a time, that is fine. For a vault edited on a phone in the morning and a laptop in the evening, conflicts are rare but not impossible, and the merged copy is not obvious.

A second issue is partial sync. A cloud folder that streams files on demand can leave a note unreadable when the network is unavailable, which for a notes app is a real failure.

## Git: the auditable option

A vault in a Git repository has history, branches, and a merge model that reports conflicts rather than hiding them.

The advantage is that every change is a commit with a message, and a bad edit can be reverted precisely. For a publishing workflow, that is the same discipline the site itself uses.

The disadvantage is operational. A phone client for Git is workable but not seamless, and a merge conflict in Markdown is a diff with markers that has to be resolved by hand. For a vault edited mostly on one machine, that is acceptable; for one edited on three, it is friction.

Git also makes the vault portable. The same files that feed Obsidian can feed a static site build, which is what this site does.

## Obsidian Sync: the purpose-built option

Sync is the paid service that understands the file format: it syncs attachments, handles conflict files with a clear naming scheme, and offers version history per note.

The advantage is that the conflict behaviour is designed rather than incidental. A conflict produces a second note with a device name, and the original is preserved, which is a better outcome than a silent overwrite.

The disadvantage is that it is a subscription and that it does not give you a repository. If the vault also feeds a site, a second mechanism is still needed.

## Decide by the conflict case

Three questions, and the answers point at the choice.

How many devices edit the same note within the same hour? One, and any option works. Two or more, and the conflict model matters.

Does the vault need history that survives a deleted note? If yes, Git or Sync; a cloud folder's version history is short and per-file.

Does the vault feed a build? If yes, Git, because the build already reads from a repository and a second copy is a second source of truth.

For a publishing vault the third question usually decides it. The site build reads files; those files should be the ones being edited.

## Mixing methods is the failure mode

The worst arrangement is a vault synced by two mechanisms at once: a cloud folder that contains a Git repository that is also pushed to a remote.

The symptoms are duplicated notes with suffixes, commits that revert each other, and a `.git` directory that syncs badly because it is many small files changing constantly.

Recovering from that state is harder than avoiding it. The two mechanisms have different notions of which copy is current, and neither can be trusted to say which note was the last real edit.

Pick one transport. Git can live inside a cloud folder for backup purposes if the folder is not syncing the working copy to other devices, but that distinction is easy to lose and the failure is quiet.

The test is whether two devices can write to the same file without either of them knowing about the other. If they can, the second mechanism is not a backup; it is a second writer.

## Verification

Check four things after choosing a method.

A note edited on one device appears on another within the expected delay. A conflict produces a recoverable file rather than an overwrite. History can restore a note deleted a week ago. And the vault path is the same one the build reads, if there is a build.

```bash
git -C . status --porcelain | head -3
```

In a Git-synced vault, a dirty working tree after a sync is a sign that two devices are writing without committing, which is the state that produces conflicts.

## Limitations and recommendation

This guide compares three sync approaches for a Markdown vault. It does not cover self-hosted sync servers or the mobile clients in detail, each of which has its own constraints.

The recommendation is to choose by the conflict case and by whether the vault feeds a build, then use one transport. A vault synced two ways is a vault that will eventually lose a note.

Continue with [markdown sync](/blog/obsidian-markdown-sync/) and [beginner setup](/blog/obsidian-beginner-setup/).
