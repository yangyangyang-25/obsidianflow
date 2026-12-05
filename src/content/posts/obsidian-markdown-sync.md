---
title: "Sync Obsidian Markdown to a Static Site"
description: "A one-way export that copies ready notes into the site repository, rewrites what has to change, and records what it did."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Publishing Workflow"
articleType: "troubleshooting"
tags: ["Publishing Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Sync Obsidian Markdown to a Static Site"
seoDescription: "A one-way export that copies ready notes into the site repository, rewrites what has to change, and records what it did."
---

The symptom that starts this investigation is a page that renders with literal `[[note]]` in the body, or with an image that works locally and shows a broken icon in production. Both mean the export copied a file without transforming it, and both are invisible until the page is live.

Four transformations account for the difference between a vault note and a publishable entry: links, images, frontmatter field names, and the slug. Each has a specific failure, and the export below performs all four before writing anything.

The sync from a vault to a site repository is one-way by design. A two-way sync sounds convenient and produces conflicts in files that are edited on both sides, which for Markdown means merge markers in prose.

A one-way export that only copies forward has one failure mode — the site is out of date — and that failure is visible. A two-way sync has several, and most of them are silent.

## Define the direction and the unit

The unit is one note. The direction is vault to repository. The condition is a property.

```bash
#!/usr/bin/env bash
set -euo pipefail
VAULT="$HOME/vault"
SITE="../site/src/content/posts"

for f in "$VAULT"/04-ready/*.md; do
  grep -q '^status: ready$' "$f" || continue
  slug=$(basename "$f" .md)
  cp "$f" "$SITE/$slug.md"
  echo "synced $slug"
done
```

That is the whole sync. Everything else in this article is about the transformations the copy needs, because raw vault Markdown is not publishable Markdown.

## Rewrite the links

Vault wikilinks do not render on a static site. The conversion is mechanical and should happen in the export rather than in the vault, because wikilinks are what makes editing in Obsidian pleasant.

```bash
# [[note]] -> [note](/blog/note/)
perl -pi -e 's/\[\[([^\]|#]+)(?:\|[^\]]*)?\]\]/[$1](\/blog\/$1\/)/g' "$SITE/$slug.md"
```

Two edge cases break the naive version. A wikilink with an alias — `[[note|display text]]` — needs the display text kept and the target resolved. A wikilink to a heading — `[[note#section]]` — needs the anchor converted to the site's slug format.

```bash
# Handle alias and heading forms before the simple case
perl -pi -e 's/\[\[([^\]|#]+)#([^\]|]+)\|([^\]]+)\]\]/[$3](\/blog\/$1\/#$2)/g' "$SITE/$slug.md"
perl -pi -e 's/\[\[([^\]|#]+)\|([^\]]+)\]\]/[$2](\/blog\/$1\/)/g' "$SITE/$slug.md"
```

Order matters: the most specific pattern first, or the general one consumes the match.

## Rewrite the images

An image reference in the vault is a filename; on the site it is a path. The export copies the file and rewrites the reference in one step, as covered in the image workflow.

```bash
grep -oE '!\[\[[^]]+\]\]' "$SITE/$slug.md" | sed -E 's/!\[\[([^]]+)\]\]/\1/' |
while read -r img; do
  src=$(find "$VAULT/99-assets" -name "$img" -print -quit)
  [ -n "$src" ] || { echo "missing image: $img"; continue; }
  cp "$src" "public/images/$slug/"
  perl -pi -e "s/!\[\[$img\]\]/![](\/images\/$slug\/$img)/g" "$SITE/$slug.md"
done
```

A missing image should fail the export rather than warn. A published page with a broken image is worse than a delayed deploy.

## Normalise the frontmatter

The vault's properties and the site's schema are different shapes. The export maps one to the other rather than asking the author to maintain both.

```yaml
# Vault
created: 2026-06-07
updated: 2026-12-04
status: ready

# Site
pubDate: 2026-06-07
modDate: 2026-12-04
draft: false
```

Doing that in `sed` is fragile. A small Node script that parses the frontmatter, renames the fields, and writes the YAML back is more code and less maintenance, because YAML has enough edge cases that string substitution will eventually corrupt a value.

```js
import matter from "gray-matter";

const { data, content } = matter(readFileSync(src, "utf8"));
const out = {
  title: data.title,
  description: data.description,
  pubDate: data.created,
  modDate: data.updated,
  author: data.author,
  category: data.category,
  tags: data.tags,
  draft: data.status !== "ready",
};
writeFileSync(dest, matter.stringify(content, out));
```

The `draft` mapping is worth noting: it derives the site's flag from the vault's status rather than duplicating it. One source of truth, two representations.

## Record what was synced and when

The export should write a manifest. It answers the question the site cannot: which note produced this page, and when was it last copied.

```bash
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) $slug" >> .sync-manifest
```

The manifest is also what makes a safe re-sync possible: a note whose content hash matches the last sync does not need to be copied again, and a note that was deleted from the vault can be identified as a candidate for removal from the site.

## Handle deletion deliberately

A note removed from `04-ready` should not silently vanish from the site, because the URL may be indexed and linked. The export should report it and let the author decide.

```bash
# Notes previously synced that no longer exist in the vault
awk '{print $2}' .sync-manifest | sort -u | while read -r slug; do
  [ -f "$VAULT/04-ready/$slug.md" ] || echo "removed from vault: $slug"
done
```

The right response is usually a redirect from the old URL to the nearest replacement, not a deletion. That decision belongs in a human's hands, which is why the script reports rather than acts.

## Decide whether the site repository is a mirror or a source

If the repository is a mirror, every file in it came from the vault and edits there will be overwritten on the next sync. That is the simplest model and it requires discipline: never edit a post in the repository.

If the repository is a source, it contains files the vault does not, and the sync must not touch them. That is a mixed model, and it needs the manifest to distinguish the two sets.

Most projects are mirrors and should stay mirrors. A mixed model is worth it only when some posts are generated rather than written.

## Make the sync fail loudly on the things that break pages

The script above copies and converts. What makes it safe is the checks it runs before writing, and the reason they belong here rather than in a separate audit is that a check after the write has already damaged the repository.

Three checks cover the failures seen in practice. The body must contain no remaining `[[` or `![[` sequences, because an unconverted link publishes as literal brackets. The frontmatter must contain every field the site schema requires, because a missing description produces an empty meta tag rather than a build error in some frameworks. And the slug must not already exist with different content, because a silent overwrite loses whatever was there.

```bash
if grep -q '\[\[' "$SITE/$slug.md"; then
  echo "unconverted wikilink in $slug"; rm "$SITE/$slug.md"; exit 1
fi
for f in title description pubDate; do
  grep -q "^$f:" "$SITE/$slug.md" || { echo "missing $f in $slug"; exit 1; }
done
```

The `rm` in the first check is deliberate: a half-converted file left in the repository is worse than no file, because the next build will publish it.

## Decide how the sync runs

Three options, and the choice is about how much delay is acceptable rather than about tooling.

**By hand, before a commit.** The author runs the script, reviews `git diff`, and commits. The review step is the benefit: the diff shows exactly what changed on the site, which catches a bad frontmatter mapping before it deploys.

**As a pre-commit hook.** The script runs automatically when the site repository is committed. Faster and less visible; a failure blocks the commit, which is the right behaviour but arrives as a surprise if the author was not expecting it.

**In CI on a schedule.** The vault is synced to a private repository, and the site's CI pulls from it. This works when the vault is not on the machine doing the deploy, and it introduces a delay plus a second place where credentials live.

The first option is right for a single writer with a fast review loop. The third is right when the vault lives somewhere the deploy cannot reach. The second is a compromise that is worth it only if the author is already comfortable with hooks.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-markdown-sync/evidence.png" alt="Recorded evidence for obsidian-markdown-sync" width="1400" height="988" /><figcaption>Recorded sync run for this site. The manifest records what was copied and when, which is what makes a re-sync safe and a deletion visible.</figcaption></figure>

## Verification

Run the export on one note and check five things. The frontmatter has the site's field names and no vault-only fields. Every wikilink became a Markdown link with an absolute path. Every image reference resolves to a file in `public/images`. The body renders without raw `[[` or `![[` sequences. And the manifest has one new line.

Then build the site and confirm the page appears with the expected title and date.

```bash
grep -c '\[\[' "dist/blog/$slug/index.html"   # must be 0
```

## Limitations and recommendation

This export does not handle content that is generated rather than written, and it does not merge edits made on both sides. Both are out of scope for a one-way sync and both are reasons not to attempt a two-way one.

The recommendation is a one-way export with link and image rewriting, a frontmatter mapping script, and a manifest. The sync should be boring, repeatable, and able to fail loudly.

Continue with [the publishing pipeline](/blog/obsidian-to-astro-publishing/) and [the content pipeline](/blog/obsidian-content-pipeline/).
