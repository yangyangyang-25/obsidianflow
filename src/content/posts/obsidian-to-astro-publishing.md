---
title: "Obsidian to Astro Publishing Workflow"
description: "The export that turns vault notes into Astro content collection entries, and the four checks that stop a bad page reaching the build."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Publishing Workflow"
articleType: "tutorial"
tags: ["Publishing Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian to Astro Publishing Workflow"
seoDescription: "The export that turns vault notes into Astro content collection entries, and the four checks that stop a bad page reaching the build."
---

Astro reads Markdown from a content collection and validates the frontmatter against a schema. That is the whole contract: a file with valid frontmatter and a body becomes a page. Everything between the vault and that contract is a transformation the export has to perform correctly.

Four things differ between a vault note and a collection entry: the field names, the link syntax, the image paths, and the slug. Each has a specific failure mode, and each is cheap to fix in a script and expensive to fix by hand.

## The schema is the specification

Start from `src/content/config.ts` and treat it as the requirement rather than a validation step.

```ts
import { defineCollection, z } from "astro:content";

const posts = defineCollection({
  type: "content",
  schema: z.object({
    title: z.string(),
    description: z.string().min(50).max(160),
    pubDate: z.coerce.date(),
    modDate: z.coerce.date().optional(),
    author: z.string(),
    category: z.string(),
    tags: z.array(z.string()).default([]),
    draft: z.boolean().default(false),
  }),
});

export const collections = { posts };
```

Two details matter for the export. `z.coerce.date()` accepts a string and converts it, which means the vault can keep `2026-06-07` unquoted and the schema will parse it either way. And `.min(50)` on the description turns a short description into a build failure, which is the only way a length rule survives.

## Map the field names in one place

The vault uses `created` and `updated`; Astro uses `pubDate` and `modDate`. That mapping belongs in one function so that a rename happens in one place.

```js
// scripts/export.mjs
import matter from "gray-matter";
import { readFileSync, writeFileSync, mkdirSync } from "node:fs";

const map = (data) => ({
  title: data.title,
  description: data.description,
  pubDate: data.created,
  modDate: data.updated,
  author: data.author ?? "Jun Yang",
  category: data.category,
  tags: data.tags ?? [],
  draft: data.status !== "ready",
});
```

The `?? "Jun Yang"` default is a decision: an author field that is the same on every note does not need to be in the vault at all. Defaulting it in the export removes a field from every note and a maintenance task from every review.

## Convert the links before the frontmatter

Order matters, because the frontmatter mapping rewrites the whole file and a later link pass would be operating on a file whose structure changed. Links first, then frontmatter.

```js
const body = content
  .replace(/\[\[([^\]|#]+)\|([^\]]+)\]\]/g, "[$2](/blog/$1/)")
  .replace(/\[\[([^\]|#]+)#([^\]|]+)\]\]/g, "[$1](/blog/$1/#$2)")
  .replace(/\[\[([^\]]+)\]\]/g, "[$1](/blog/$1/)");
```

The order is most-specific first. Running the general pattern first consumes the alias form and produces `[note|display](/blog/note|display/)`, which is a broken link that looks almost correct.

## Fail the export on the checks that matter

Four checks, each corresponding to a failure that reaches production.

```js
const checks = [
  [/\n\s*\[\[/, "unconverted wikilink"],
  [/src="(?!\/|http)/, "relative image path"],
  [/\{\{/, "unreplaced template variable"],
  [/^#{1} /m, "h1 in body"],
];
for (const [re, msg] of checks) {
  if (re.test(body)) throw new Error(`${slug}: ${msg}`);
}
```

The h1 check is the one that is easy to miss. A note that starts with a Markdown h1 produces a page with two h1 elements, because the layout already renders the title. The symptom is a subtle hierarchy problem rather than a visible break, which is why a check is worth more than a habit.

## Handle the slug deliberately

The slug determines the URL, and a changed slug breaks inbound links. Two approaches, and the choice has consequences.

Derive it from the filename, which is stable because the file was named once. Or derive it from the title, which follows the content and changes when the title is edited.

Deriving from the filename is the safer default, because a title edit does not break URLs. The filename then needs to be a slug at creation time, which is a one-rename habit.

```js
const slug = basename(file, ".md");
const out = `src/content/posts/${slug}.md`;
```

If a slug must change, the old URL needs a redirect. Astro's static output does not do redirects itself, so the redirect belongs in `public/_redirects` for a host that reads it, or in the host's configuration.

## Run the build as part of the export

The export is not finished when the files are written. It is finished when the build succeeds, because the schema validation is the check that catches everything the four regexes miss.

```bash
node scripts/export.mjs && npx astro build
```

Chaining them with `&&` means a failed export never reaches the build and a failed build is attributed to the export that caused it. Running them separately produces the situation where the export reports success and the build fails an hour later in CI.

## Verify the page, not the file

A file that passes the schema can still render wrong. Three checks on the built output catch the common cases.

```bash
# The page exists at the expected URL
test -f "dist/blog/$slug/index.html" && echo ok

# No literal brackets survived
! grep -q '\[\[' "dist/blog/$slug/index.html"

# Every image resolves
grep -o 'src="/images/[^"]*"' "dist/blog/$slug/index.html" |
  sed 's/src="//;s/"//' | while read -r p; do
    [ -f "dist$p" ] || echo "missing image: $p"
  done
```

Those three run in under a second per page and cover the failures that the schema cannot see.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-to-astro-publishing/evidence.png" alt="Recorded evidence for obsidian-to-astro-publishing" width="1400" height="988" /><figcaption>Recorded export run for this site. The build validates the exported frontmatter against the collection schema, which is the check that catches anything the export's own checks miss.</figcaption></figure>

## Decide what the export does not touch

The export writes into `src/content/posts`, which means anything already there that the export did not produce is at risk of being overwritten. Two arrangements prevent that.

If the repository is a mirror, the export owns the folder and every file in it came from the vault. A file added by hand will be overwritten on the next export, which is the correct behaviour and worth stating in the repository's README.

If the repository holds both exported and hand-written posts, the export needs a prefix or a manifest to know which files it owns. A `generated: true` field in the frontmatter is the cheapest marker, because it survives the export and can be read by the build.

The mixed arrangement is worth the complexity only when some posts are generated rather than written. For a vault-to-site pipeline, the mirror is simpler and the constraint is easy to follow: never edit a post in the repository.

## Verification

Export one note and confirm five things. The frontmatter has only the fields in the schema. Every wikilink is a Markdown link with an absolute path. Every image resolves in the build output. The page has exactly one h1. And the URL matches the slug you expect.

Then run the export over the whole ready folder and confirm the build succeeds with no schema errors.

## Limitations and recommendation

This export handles Markdown and standard images. It does not handle MDX components in notes, footnotes that differ between renderers, or a vault whose notes use Obsidian-specific callout syntax, which Astro renders as plain blockquotes unless a plugin is added.

The recommendation is to treat the schema as the specification, map fields in one function, convert links before frontmatter, fail on the four checks, and chain the build. The export should be able to stop a bad page rather than publish it.

Continue with [syncing Markdown](/blog/obsidian-markdown-sync/) and [the publishing pipeline](/blog/obsidian-content-pipeline/).
