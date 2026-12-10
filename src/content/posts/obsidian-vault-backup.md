---
title: "A Backup Plan for a Markdown Vault"
description: "Sync is not backup, and a repository is not a backup either. The three failures a vault can suffer, and the arrangement that survives each of them."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "tutorial"
tags: ["Obsidian Basics"]
draft: false
seoTitle: "A Backup Plan for a Markdown Vault"
seoDescription: "Sync is not backup, and a repository is not a backup either. The three failures a vault can suffer, and the arrangement that survives each of them."
---

```bash
git log --oneline | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-vault-backup/evidence.png" alt="Terminal output showing the commit history length for this repository" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. A commit history is one kind of backup; it covers edits and deletions, and it does not cover a corrupted working copy.</figcaption></figure>

A vault is a folder of plain files, which makes backup easy in principle and easy to neglect in practice. The files are readable, so nothing feels fragile, and the sync service gives a false sense of safety.

Three failures are worth planning for, and they need different mechanisms. A file deleted by mistake. A working copy corrupted or lost with a device. A vault edited on two devices with conflicting changes.

## Sync is not backup

A sync service propagates changes. If a note is deleted on one device, the deletion propagates to every device, and the file is gone everywhere within a minute.

Version history in a sync service helps, and it is not a backup: retention is short, restore is per-file, and the history lives inside the same account that might be the thing you lose access to.

The test is simple. If the vault disappeared from every device right now, could it be restored from something that is not the sync service? If the answer is no, there is no backup.

## A repository covers edits and deletions

A Git repository with a remote covers the first failure well. A deleted file is a revert; a bad edit is a diff; a note overwritten by a bad script is recoverable from the previous commit.

It does not cover the second failure on its own. A corrupted working copy can be re-cloned, which is the point, but only if the remote is intact and the last commit was pushed. A week of unpushed commits is a week of work with no backup.

The habit that makes the repository a backup is committing and pushing on a schedule rather than when convenient. A daily commit is a reasonable cadence for a vault that is edited most days, and a weekly one is the minimum for a vault that is edited occasionally.

## Off-device copies cover the account

The third mechanism is a copy that does not depend on the same account: an external drive, a second provider, or an export, taken on a schedule rather than when a device is replaced.

A monthly archive of the vault, compressed and stored somewhere else, covers the case where the account is lost, the sync service has an incident, or a repository is deleted. It is the least convenient mechanism and the one that covers the scenario the others do not.

The archive should include attachments. A backup of the Markdown files without the images restores a vault whose notes render with broken images, which is most of the value lost and the part that is hardest to reconstruct.

## Encrypt the copy that leaves the device

An archive on an external drive or a second provider is outside the protections of the first. A vault with private material should not sit unencrypted on a drive that can be lost.

Encryption adds a key to manage, which is the part people skip. The key belongs somewhere other than the archive: a password manager entry, not a text file beside the backup.

The trade is real. An encrypted archive that cannot be opened is not a backup either, so the key has to be recoverable without the vault. That is the one piece of the plan worth writing down.

## Test the restore, not the backup

A backup that has never been restored is a hypothesis. The test is to restore into a temporary directory and open it.

Three things to check. The files are present and readable. The attachments resolve, which means the relative paths survived. And the notes that matter most are in the state expected, not an older version.

Doing this once a quarter is enough to catch a backup job that has been failing silently, which is the most common way a backup plan turns out to be nothing.

## What not to back up

The application's cache and workspace state are not worth preserving. They are rebuilt on open, and including them makes the archive larger and the restore slower.

The plugin list is worth preserving, because it is configuration rather than cache. The community plugin folder can be reinstalled; the list of which plugins were installed cannot be reconstructed from memory.

A small text file listing the plugins, themes, and key settings is a better backup of the environment than a copy of the environment.

## Verification

Check four things after setting up the plan.

A deleted note can be restored from the repository. A corrupted working copy can be re-cloned and opened. The monthly archive exists somewhere that is not the sync account. And a restore into a temporary directory opens with images intact.

```bash
git status --porcelain | wc -l
```

A number that grows for days means commits are not happening, and the repository is not functioning as a backup regardless of what the remote contains.

## Limitations and recommendation

This guide covers backup for a Markdown vault. It does not cover encryption of the archive, which matters for a vault containing private material, or the retention policy of a specific sync service.

The recommendation is to use three mechanisms: a repository pushed daily, a sync service for convenience, and an off-account archive monthly. Then restore once a quarter, because an untested backup is a guess.

Continue with [sync options](/blog/obsidian-sync-options/) and [markdown sync](/blog/obsidian-markdown-sync/).
