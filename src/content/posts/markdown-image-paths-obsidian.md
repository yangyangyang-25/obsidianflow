---
title: "Markdown Image Paths in Obsidian Vaults"
description: "Why images that render in Obsidian break on the published site, the four path forms involved, and how to fix each one."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Markdown Workflow"
articleType: "troubleshooting"
tags: ["Markdown Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Markdown Image Paths in Obsidian Vaults"
seoDescription: "Why images that render in Obsidian break on the published site, the four path forms involved, and how to fix each one."
---

The symptom is specific and easy to recognise: every image renders in Obsidian, and after publishing the page shows alt text or a broken-image icon. Nothing in the build failed. The HTML exists and references an image that is not where the HTML says it is.

The cause is that Obsidian resolves image paths against the vault, and a website resolves them against a URL. Obsidian will find `![[photo.png]]` anywhere in the vault. A browser will not.

## Identify which of the four forms the note uses

Obsidian accepts four image syntaxes, and each fails differently when published.

```markdown
![[photo.png]]                          # wikilink embed
![[photo.png|A caption]]                # wikilink with size or alias
![](photo.png)                          # standard relative
![](/images/photo.png)                  # absolute from site root
```

Only the last two are portable Markdown. The first two are Obsidian-specific and are not converted by most static site generators, so they publish as literal text.

## Fix the wikilink embeds first

Wikilink embeds are the most common failure because they are the easiest to insert — typing `![[` and picking a file. They also lose the path information entirely, since the embed is resolved by filename across the whole vault.

The fix is to convert them to standard Markdown with a path:

```bash
# Convert ![[file.png]] to ![](path/file.png)
grep -rl '!\[\[' . --include=*.md | while read -r f; do
  sed -i '' -E 's/!\[\[([^]|]+)(\|[^]]*)?\]\]/![](\1)/g' "$f"
done
```

That conversion leaves the filename only, which is the next problem. A file called `photo.png` in a vault with five images named `photo.png` produces five identical paths and one working image.

## Decide where images live relative to the published page

The relative form `![](photo.png)` resolves against the URL of the page, not against the file. A post at `/blog/my-post/` therefore looks for `/blog/my-post/photo.png`, which is rarely where the build put it.

Three arrangements work, and each has a cost.

**Co-locate images with the post.** Put `photo.png` next to `my-post.md` and the relative path works. This is the cleanest arrangement for a static site generator with content collections, because the build copies the folder.

**Absolute path from the site root.** Put images in `public/images/` and reference `/images/photo.png`. This works for every page regardless of depth, and it breaks on a site deployed to a subpath such as a GitHub Pages project site, where the root is not the site root.

**Build-time import.** In Astro and similar frameworks, importing the image from the frontmatter or a component lets the build hash and optimise it. This is the most robust and the most work, because the Markdown has to reference a component rather than a path.

For a vault-to-site pipeline, co-location is usually the right default: it keeps the note self-contained, so moving a folder moves its images.

## Fix the case-sensitivity failure

A path that works on macOS and fails on the deployment host is almost always a case mismatch. `Photo.png` and `photo.png` are the same file on a case-insensitive filesystem and different files on the Linux runner that builds the site.

The check runs on the vault and compares each image reference to the actual filename:

```bash
grep -rho '!\[[^]]*\]([^)]*)' src/content/posts |
  sed -E 's/.*\(([^)]*)\)/\1/' | grep -v '^http' | sort -u |
while read -r p; do
  [ -f "public$p" ] || [ -f "src/content/posts$p" ] || echo "missing: $p"
done
```

A file that exists with different capitalisation shows as missing on Linux and as present locally, which is the signature of this failure.

## Handle spaces and non-ASCII filenames

A filename with a space produces a Markdown link that terminates at the space:

```markdown
![](my photo.png)        # broken: link ends at "my"
![](my%20photo.png)      # works but unreadable
![](<my photo.png>)      # works in some parsers only
```

The reliable answer is to rename the file. Spaces, parentheses, and non-ASCII characters in image filenames cause failures in URL encoding, in the build's asset hashing, and in the sitemap generator, each of which handles them differently.

```bash
# Rename files to lowercase, hyphenated, ASCII
for f in *.png *.jpg; do
  new=$(echo "$f" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9.]/-/g; s/--*/-/g')
  [ "$f" != "$new" ] && mv "$f" "$new" && echo "$f -> $new"
done
```

Then update the references. A rename without the update produces exactly the symptom you started with.

## Check what the build actually emitted

The fastest way to find the failure is to read the built HTML rather than the source. If the source looks right and the page is broken, the path survived the build but not the deployment.

```bash
grep -o 'src="[^"]*"' dist/blog/my-post/index.html | head -5
```

Then test each path against the built output:

```bash
grep -rho 'src="/[^"]*"' dist --include=*.html | sed 's/src="//;s/"//' | sort -u |
while read -r p; do
  [ -f "dist$p" ] || echo "broken in build: $p"
done
```

That list is the complete set of broken images across the site, which is more useful than checking pages one at a time.

## Decide whether to keep images in the vault at all

Two arrangements are defensible, and the choice determines the workflow.

Keep images in the vault when the note is the primary artifact and the site is one output. The note stays self-contained and the export copies the referenced files.

Keep images out of the vault when the site is the primary artifact. Store them in the site repository, reference them by absolute path, and the vault holds only text. The cost is that a note moved to a different site loses its images.

The signal is where you edit. If you fix images in the vault, keep them there. If you fix them in the site repository, they belong there.

## Decide what happens to images that are not in the vault

Screenshots pasted into a note are often stored in a single attachment folder, and the note's reference is a bare filename. That arrangement works in Obsidian and produces a flat pile of files whose names carry no information.

Two properties make the pile manageable. A subfolder per note, named after the note, so that a filename collision is impossible. And a naming convention that includes what the image shows rather than when it was pasted, so a later reader can tell `build-output-45-pages.png` from `image-2026-06-07-1.png`.

Neither property is enforceable by Obsidian's paste handler, which is why the fix belongs in the export script. A script that copies referenced images into a per-post folder and renames them from the alt text produces a site whose images are searchable and whose filenames survive a reorganisation of the vault.

```bash
# Copy referenced images into a per-post folder, named from alt text
mkdir -p "public/images/$slug"
grep -oE '!\[[^]]*\]\([^)]*\)' "$note" | while read -r ref; do
  alt=$(echo "$ref" | sed -E 's/!\[([^]]*)\].*/\1/')
  src=$(echo "$ref" | sed -E 's/.*\(([^)]*)\).*/\1/')
  base=$(echo "${alt:-image}" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9]/-/g; s/--*/-/g')
  cp "$src" "public/images/$slug/$base.${src##*.}"
done
```

The alt text becomes the filename, which has a useful side effect: an image with no alt text produces a file called `image.png`, and that name appearing in the output is a reminder to write the alt text.

<figure class="evidence-figure"><img src="/images/evidence/markdown-image-paths-obsidian/evidence.png" alt="Recorded evidence for markdown-image-paths-obsidian" width="1400" height="988" /><figcaption>Recorded vault for this site. Image references were converted to standard Markdown with paths that resolve in the built output, which is what makes the page render after publishing.</figcaption></figure>

## Verification

Publish one post with three images and confirm each renders. Then run the build-output check above over the whole site: the list of broken paths should be empty.

Finally, check the deployed page rather than the local build, because the deployment host is where case sensitivity and subpath handling differ. A request for a known image path should return 200, not 404.

## Limitations and recommendation

Path handling differs between static site generators, and the co-location approach depends on the generator copying a folder beside the content file. Astro does this for content collections; some older generators do not.

The recommendation is to use standard Markdown with relative paths, co-locate images with the post, rename files to lowercase ASCII, and verify against the built output rather than the source.

Continue with [publishing images](/blog/obsidian-image-publishing/) and [frontmatter basics](/blog/markdown-frontmatter-basics/).
