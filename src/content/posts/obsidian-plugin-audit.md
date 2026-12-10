---
title: "Auditing Community Plugins Before You Trust Them"
description: "A plugin runs with full access to the vault. How to check what one actually does, which signals are worth reading, and the three that matter more than the download count."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Obsidian Basics"
articleType: "tutorial"
tags: ["Obsidian Basics", "Knowledge Management"]
draft: false
seoTitle: "Auditing Community Plugins Before You Trust Them"
seoDescription: "A plugin runs with full access to the vault. How to check what one actually does, which signals are worth reading, and the three that matter more than the download count."
---

```bash
grep -rc "plugin" src/content/posts/*.md | awk -F: '$2>0' | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/obsidian-plugin-audit/evidence.png" alt="Terminal output counting notes that mention plugins" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. Plugin advice spreads through notes faster than it is verified, which is why an audit habit matters more than a recommendation list.</figcaption></figure>

A community plugin is JavaScript that runs inside the application with the same access as the application. It can read every note, write files, make network requests, and change the interface.

That is a large amount of trust for something installed in two clicks. The download count and the star count are popularity signals, not safety signals, and the gap between the two is where incidents come from.

## What to check before installing

Three things, in order of how much they tell you.

**The manifest** declares the plugin's ID, version, and minimum app version. It also declares whether the plugin is desktop-only. A plugin that claims to be mobile-compatible but uses Node APIs will fail on a phone rather than in review, which is a failure a desktop-only test never surfaces.

**The release history** shows whether the plugin is maintained. A last release two years ago is not disqualifying, but it means the code was written against an older API and may break without warning.

**The permissions it actually uses** are visible in the source. A plugin that formats tables does not need network access, and a `fetch` call in its code is a reason to look closer.

## Read the source, at least the entry point

Most plugins are small. The main file is often a few hundred lines, and the interesting part is at the top: what is imported and what runs on load.

Two patterns are worth recognising. An `onload` that immediately fetches a remote URL is either an update check or telemetry, and the distinction is in the URL. An import of Node's `fs` or `child_process` means the plugin can touch the filesystem beyond the vault.

Neither is automatically malicious. Both are reasons to know why the plugin needs them before it has your notes, and a plugin whose description does not explain the access is one to skip rather than investigate.

## Network calls are the line that matters

The vault is local. A plugin that reads notes and renders them differently is contained; a plugin that sends note content somewhere is not.

The check is a search of the bundled code for request functions, which in a minified bundle means looking for the string `fetch` or the name of a client library. A plugin that calls a translation API sends the text it translates; that may be acceptable, and it should be a decision rather than a surprise.

A plugin that sends data without saying so in its description is the case to avoid, regardless of what it does with the data.

## Version pinning and updates

An update can change behaviour, including the parts that touch the network. A plugin that was safe at version 1.2 may not be at 2.0.

Two habits help. Read the changelog before updating a plugin that has file or network access, and keep a list of the plugins that have that access, so an update to one is a deliberate action rather than a background change.

For a vault that feeds a published site, the stakes are higher: a plugin with write access can change the files that get deployed.

## Updates can change what a plugin touches

An update is a new version of code with the same permissions. The changelog is the only place the change is described, and it is often a list of fixes that says nothing about a new request.

The practical check is the manifest's minimum version and the release notes, read together. A plugin that starts requiring a newer app version has probably adopted a new API, and a plugin that adds a setting for an API key has started making network calls.

For the plugins with file or network access, reading the notes before updating is a minute of work that prevents a surprise. For the rest, updating without reading is fine.

## The plugins worth keeping

A vault accumulates plugins the way a browser accumulates extensions. Each one was useful once, and several are no longer doing anything.

A quarterly review with three questions is enough. Which plugins have I used in the last month? Which ones duplicate a feature the app now has natively? Which ones have file or network access that I cannot justify?

Removing the rest reduces the surface, shortens startup, and makes the remaining set easier to audit.

## Verification

Check four things after an audit pass.

Every installed plugin has a release within the last two years, or a reason to keep an old one. Every plugin with network access has a documented reason. No plugin is installed but unused for a month. And the list of plugins with write access is short enough to name from memory.

```bash
grep -rl "community-plugins.json" . 2>/dev/null | head -2
```

The plugin list is a file in the vault configuration. Reading it is faster than opening the settings panel and clicking through each entry.

## Limitations and recommendation

This guide covers a practical audit of community plugins. It does not cover sandboxing, which the application does not provide, or a formal code review of a large plugin.

The recommendation is to check the manifest, the release history, and the network calls before installing, and to review the installed set quarterly. A plugin is code with your notes; treat the decision accordingly.

Continue with [beginner setup](/blog/obsidian-beginner-setup/) and [vault backup](/blog/obsidian-vault-backup/).
