---
title: "Markdown Link Audit for Obsidian Notes"
description: "A repeatable audit that finds broken internal links, wikilinks that will not convert, and anchors that no longer exist."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Markdown Workflow"
articleType: "troubleshooting"
tags: ["Markdown Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Markdown Link Audit for Obsidian Notes"
seoDescription: "A repeatable audit that finds broken internal links, wikilinks that will not convert, and anchors that no longer exist."
---

Obsidian is forgiving about links. A wikilink to a note that does not exist is created silently as soon as you type it, and it stays in the vault looking exactly like a working link. That forgiveness is useful while writing and destructive when publishing, because nothing distinguishes a real link from an aspirational one until a reader clicks it.

The audit below runs in four passes and produces a list of links to fix, rather than a count of links that exist.

## Pass 1: list every link form in use

Four forms appear in a vault, and each needs different handling.

```bash
# Count each form across the vault
echo "wikilinks:      $(grep -rho '\[\[[^]]*\]\]' . --include=*.md | wc -l)"
echo "md links:       $(grep -rhoE '\]\([^)]*\)' . --include=*.md | wc -l)"
echo "bare urls:      $(grep -rhoE 'https?://[^ )>]+' . --include=*.md | wc -l)"
echo "reference defs: $(grep -rhcE '^\[[^]]+\]:' . --include=*.md | paste -sd+ | bc)"
```

Wikilinks will not survive a publish to most static site generators. If the count is high, the conversion step is the first fix, and it should happen before the audit rather than after, because converting changes the paths the audit needs to check.

## Pass 2: resolve every internal link against the file tree

The check is mechanical: extract the target, strip the anchor, and confirm the file exists.

```bash
#!/usr/bin/env bash
# check-links.sh — run from the vault root
fail=0
while IFS= read -r line; do
  file="${line%%:*}"
  target=$(echo "$line" | sed -E 's/.*\]\(([^)#]*)[^)]*\).*/\1/')
  [ -z "$target" ] && continue
  case "$target" in
    http*|mailto:*) continue ;;
  esac
  resolved=$(cd "$(dirname "$file")" && realpath -m "$target" 2>/dev/null)
  if [ ! -e "$resolved" ]; then
    echo "BROKEN  $file -> $target"
    fail=1
  fi
done < <(grep -rnoE '\]\([^)]*\)' . --include=*.md)
exit $fail
```

The `realpath -m` call resolves `../` and `./` without requiring the file to exist, which is what makes the comparison meaningful. On macOS, `realpath` is available from coreutils; without it, `cd` plus `pwd -P` is the substitute.

## Pass 3: check anchors separately from paths

A link can resolve to an existing file and still be broken, because the anchor may no longer match a heading. This is the failure that survives every path check.

```bash
grep -rnoE '\]\([^)]*#[^)]+\)' . --include=*.md | while IFS=: read -r file line link; do
  target=$(echo "$link" | sed -E 's/.*\]\(([^)]*)\).*/\1/')
  anchor="${target#*#}"
  path="${target%%#*}"
  [ -z "$path" ] && path="$file"
  [ -e "$path" ] || continue
  # GitHub-style slug: lowercase, spaces to hyphens, drop punctuation
  slug=$(echo "$anchor" | tr '[:upper:]' '[:lower:]')
  grep -qiE "^#+ *$(echo "$slug" | sed 's/-/ /g') *$" "$path" ||
    echo "MISSING ANCHOR  $file -> $target"
done
```

The slug comparison is approximate because GitHub and other renderers differ in how they handle punctuation. A reported miss is a prompt to look, not proof of a break.

## Pass 4: find the links that point at nothing at all

A wikilink to a nonexistent note is the failure Obsidian hides best, because the note is auto-created on click and the link looks normal until then. The check compares wikilink targets against the file list:

```bash
# Every note name in the vault
ls **/*.md 2>/dev/null | sed 's|.*/||;s|\.md$||' | sort -u > /tmp/notes.txt

# Every wikilink target
grep -rho '\[\[[^]|#]*' . --include=*.md | sed 's/\[\[//' | sort -u > /tmp/links.txt

comm -23 /tmp/links.txt /tmp/notes.txt | sed 's/^/DANGLING  /'
```

The output is the set of wikilinks whose target does not exist. Those are either notes worth writing or links that should be removed, and the decision belongs to the author rather than the script.

## Decide what to do with each failure class

Four classes of failure, and each has a different correct response.

A **link to a file that was renamed** should be updated to the new path. This is the majority, and it is mechanical.

A **link to a note that was never written** should be removed or turned into plain text. Leaving it in the vault is fine; publishing it as a broken link is not.

A **link to an external page that now returns 404** should be replaced with an archived URL or removed. External links rot at roughly one in five per year for technical subjects.

A **link to a heading that was renamed** should be updated to the new anchor, and the rename should be checked for other inbound links before it happens again.

## Run the audit before the export, not after

The order matters. An audit run after publishing tells you what readers already saw. An audit run before the export blocks the bad links from reaching the site.

In a pipeline, that means the check is a step in the export script:

```bash
./check-links.sh || { echo "fix links before publishing"; exit 1; }
```

A non-zero exit stops the export. That is the point: the check has to be able to fail, or it is documentation rather than a gate.

## Keep the audit fast enough to run every time

A naive check that opens every file for every link is slow on a vault of a thousand notes. Two changes keep it under a second.

Build the file list once, as above, and compare against it rather than calling `test -e` per link. And skip external URLs entirely, since checking them requires network access and turns a local check into a slow one.

External links deserve their own audit, run monthly rather than on every commit, because their failure rate is low per run and their check is expensive.

That external audit has its own shape. A `curl` per URL with a short timeout, a status code, and a list of anything that is not 200:

```bash
grep -rhoE 'https?://[^ )>"]+' . --include=*.md | sort -u | while read -r u; do
  code=$(curl -s -o /dev/null -w '%{http_code}' -L --max-time 8 "$u")
  case "$code" in 200|301|302) ;; *) echo "$code $u" ;; esac
done
```

Some sites return 403 to a scripted request and serve fine to a browser, so a 403 is a prompt to check by hand rather than a failure. A 404 or a 410 is a real break.

## Decide who owns the failures the audit finds

An audit produces a list, and a list with no owner is a list that stays unchanged. Two decisions make it actionable.

The first is a threshold. A single broken internal link in a batch of ten new articles should stop the export, because it is new damage. A vault with forty pre-existing broken wikilinks cannot stop every export, or nothing ships. Treat the pre-existing set as a backlog with a count that must not grow, and the new set as a hard failure.

The second is a cadence for the external set. Monthly is usually right for a site with a few dozen external links, because the expected number of new failures per month is small enough to fix in one sitting and large enough to matter.

```bash
# Track the backlog count over time
./check-links.sh 2>&1 | wc -l
```

Recording that number in the pipeline log turns link rot into a trend rather than a surprise. A count that has been stable at twelve for a year is a decision; a count that went from twelve to forty is a problem nobody noticed.

<figure class="evidence-figure"><img src="/images/evidence/markdown-link-audit/evidence.png" alt="Recorded evidence for markdown-link-audit" width="1400" height="988" /><figcaption>Recorded audit run for this site. The check resolves every internal link against the file tree and reports the ones that point at nothing, before the export copies anything.</figcaption></figure>

## Verification

Introduce three failures deliberately and confirm the audit catches each: rename a linked file, delete a heading that a link points to, and add a wikilink to a note that does not exist. All three should appear in the output.

Then run it on the real vault and confirm the count of reported failures is zero, or that every reported failure is one you decided to accept.

## Limitations and recommendation

These checks cover local files and anchors. They do not validate that an external link still returns the content it did, and they do not detect a link that resolves to the wrong page because a slug was reused.

The recommendation is to run the local audit on every export and the external audit monthly. A broken internal link is a reader dead end and a quality signal to search engines, and both are cheap to prevent.

Continue with [image paths](/blog/markdown-image-paths-obsidian/) and [the publishing pipeline](/blog/obsidian-to-astro-publishing/).
