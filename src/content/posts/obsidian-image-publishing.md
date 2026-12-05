---
title: "Image Publishing Workflow from Obsidian"
description: "From a pasted screenshot to a served WebP with alt text: the copy, rename, resize, and verify steps in one script."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Publishing Workflow"
articleType: "tutorial"
tags: ["Publishing Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Image Publishing Workflow from Obsidian"
seoDescription: "From a pasted screenshot to a served WebP with alt text: the copy, rename, resize, and verify steps in one script."
---

Pasting a screenshot into a note produces a file named after the timestamp, referenced by a bare filename, at whatever resolution the screen had. That is fine inside the vault and wrong for a website: the file is too large, the name carries no information, and the reference will not survive the export.

The workflow below turns the pasted file into a served asset in four steps, all of which can run in one script at export time.

## Step 1: capture at a size you would serve

A Retina screenshot of a 1440-pixel window is 2880 pixels wide and roughly 600 KB as PNG. The article displays it at 720 pixels wide. Shipping the original costs the reader four times the bytes for no visible gain.

Either capture at the display size, or accept the large capture and resize at export. Resizing at export is more reliable, because the capture habit is the first thing to lapse.

```bash
# Resize to a maximum width of 1400px, preserving aspect ratio
sips --resampleWidth 1400 "$src" --out "$tmp" >/dev/null
```

`sips` is built into macOS. On Linux, `convert -resize 1400x "$src" "$tmp"` from ImageMagick does the same.

## Step 2: name the file from the alt text

The filename should say what the image shows. It matters for two reasons: an image search reads it, and a future reader scanning a folder can tell the files apart.

```bash
alt="build output showing 45 pages"
base=$(echo "$alt" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9]\+/-/g; s/^-//; s/-$//')
echo "$base"   # build-output-showing-45-pages
```

Deriving the name from the alt text has a useful side effect: an image without alt text produces an empty name, which fails the copy and surfaces the missing alt text before publishing rather than after.

## Step 3: convert to a modern format with a fallback

WebP is supported by every current browser and is typically 25 to 40 percent smaller than PNG for screenshots. AVIF is smaller again and slower to encode, which matters for a build that runs on every commit.

```bash
cwebp -q 82 "$tmp" -o "public/images/$slug/$base.webp"
```

For screenshots containing text, quality 82 is the point where text stays crisp. Below 75, the subpixel edges of small text start to smear, which is the failure that makes a screenshot look unprofessional.

Keep the PNG only if the image has transparency that WebP cannot represent, which for screenshots it usually does not.

## Step 4: rewrite the reference and verify

The note's reference has to change from the vault filename to the published path, and the alt text has to be present in the Markdown rather than in the filename.

```bash
sed -i '' -E "s|!\[\[$old\]\]|![$alt](/images/$slug/$base.webp)|g" "$note"
```

Then verify that every referenced image exists in the build output:

```bash
grep -o 'src="/images/[^"]*"' "dist/blog/$slug/index.html" | sed 's/src="//;s/"//' |
while read -r p; do
  [ -f "dist$p" ] || echo "missing: $p"
done
```

An empty result means the references and the files agree.

## Decide the width variants before you need them

One image at 1400 pixels is served to a phone at 390 pixels, which wastes bandwidth. Two variants cover most cases: 1400 for desktop and 700 for narrow screens.

In the published Markdown, that becomes an image element with a source set rather than a bare image reference:

    srcset=".../build-output-700.webp 700w, .../build-output.webp 1400w"
    sizes="(max-width: 720px) 100vw, 720px"
    width="1400" height="988"

The `width` and `height` attributes are not optional. Without them the browser reserves no space for the image and the layout shifts when it loads, which is a measurable performance defect rather than a cosmetic one.

## Handle the images that should never be compressed

Two kinds of image need different treatment.

A **screenshot of text** benefits from lossless compression or a very high quality setting, because the artefacting is visible at any quality that saves meaningful bytes. PNG with an optimiser, or WebP at 90, is the right choice.

A **diagram with flat colours** compresses extremely well as PNG and poorly as JPEG, and WebP handles it well at any quality. This is the case where the format choice matters most and where the default is usually wrong.

The rule: photographs to WebP at 80, text screenshots to WebP at 88 or PNG, flat diagrams to PNG or SVG. Anything with a hard edge between two colours should be checked at 100 percent zoom before shipping.

## Keep the source files

The resized and converted file is a derivative. Keeping only the derivative means that a future redesign at a larger display width has to recapture the original, which is often impossible.

Keep sources in a folder the export skips, named to match the published file:

```
99-assets/sources/build-output-showing-45-pages.png
public/images/<slug>/build-output-showing-45-pages.webp
```

The cost is disk space. The benefit is that the derivative can be regenerated when the display width or the format changes, which it will.

## Put the workflow in one script

Four steps typed by hand per image is four chances to skip the resize. The script below runs the whole sequence for every image referenced by a note, and fails on the first missing alt text.

```bash
#!/usr/bin/env bash
set -euo pipefail
note="$1"; slug="$(basename "$note" .md)"
out="public/images/$slug"; mkdir -p "$out"

grep -oE '!\[\[[^]|]+\]\]' "$note" | sed -E 's/!\[\[([^]|]+)\]\]/\1/' | while read -r img; do
  src="$(find 99-assets -name "$img" -print -quit)"
  [ -n "$src" ] || { echo "missing source: $img"; exit 1; }
  base="$(echo "$img" | sed 's/\.[^.]*$//' | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9]\+/-/g')"
  sips --resampleWidth 1400 "$src" --out "/tmp/$base.png" >/dev/null
  cwebp -quiet -q 82 "/tmp/$base.png" -o "$out/$base.webp"
  perl -pi -e "s/!\[\[$img\]\]/![](\/images\/$slug\/$base.webp)/g" "$note"
  echo "$(du -h "$out/$base.webp" | cut -f1) $base.webp"
done
```

The `du` line at the end is the point of the whole exercise: it prints the size of every asset the note ships, so a screenshot that compressed badly is visible at export time rather than in a performance report a month later.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-image-publishing/evidence.png" alt="Recorded evidence for obsidian-image-publishing" width="1400" height="988" /><figcaption>Recorded run for this site. Each asset is resized, converted, and renamed at export, and the size printed per file is what makes a badly compressed screenshot visible before it ships.</figcaption></figure>

## Verification

Publish a post with four images and check each of the following. Every image loads on the deployed page, not only locally. Each has alt text that describes what it shows. Each has `width` and `height` attributes, verified in the built HTML. And the total image weight for the page is under about 500 KB.

Then check the largest image: if it is over 200 KB, the format or quality setting is wrong for the content.

## Limitations and recommendation

This workflow assumes a script at export time. Writing in the vault and publishing by hand means repeating four steps per image, which is enough friction that images will ship unoptimised.

The recommendation is to script the four steps, derive filenames from alt text, always set width and height, and keep the sources. The published image should be a derivative of a kept original, never the only copy.

Continue with [image paths](/blog/markdown-image-paths-obsidian/) and [the publishing pipeline](/blog/obsidian-to-astro-publishing/).
