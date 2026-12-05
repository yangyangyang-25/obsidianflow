---
title: "Obsidian Frontmatter Template for Publishing"
description: "The properties a note needs to become a published article, and the ones that only create maintenance work."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Templates"
articleType: "pillar"
tags: ["Templates", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Frontmatter Template for Publishing"
seoDescription: "The properties a note needs to become a published article, and the ones that only create maintenance work."
---

Frontmatter is the contract between a note and whatever consumes it. Every field you add is a field that must be filled, kept accurate, and mapped into the publishing tool. Every field you omit is a field the publishing tool will default, often silently.

The useful template is small and slightly uncomfortable: small because each field costs maintenance, uncomfortable because it forces decisions at capture time that are easier to defer.

## Start with the fields the destination requires

Work backwards from the publishing schema. For a static site generator, that is usually title, description, date, author, category, tags, and a draft flag.

```yaml
---
title: Obsidian Frontmatter Template for Publishing
description: The properties a note needs to become a published article.
created: 2026-06-07
updated: 2026-12-04
author: Jun Yang
category: Templates
tags: [obsidian, publishing]
status: ready
---
```

Nine fields. Each has a job, and the job determines whether it is worth keeping.

`title` and `description` are read by the destination and by search results. A description shorter than about fifty characters is not a description; it is a label.

`created` and `updated` are dates. `updated` is the field that makes a revalidation query possible, and it is only honest if it changes when the content does.

`status` is the pipeline marker. `ready` means it can be exported; anything else means it cannot.

## Distinguish the two date fields

A single `date` field cannot answer both "when was this written" and "when was this last checked". Articles that get updated need both, and conflating them produces a publishing date that changes every time you fix a typo.

```yaml
created: 2026-06-07
updated: 2026-12-04
```

`created` should never change after the first publication. `updated` should change whenever the content does. If a site displays a modification date, it reads `updated`; if it displays a publication date, it reads `created`.

The failure this prevents: an article that appears to be from 2026-12 every time it is touched, which is a claim about freshness that is not true.

## Do not add fields you will not query

Every property looks reasonable when added. Three in particular tend to accumulate without earning their place.

`mood`, `energy`, and other personal metadata are never queried and never published. They exist because a template had them.

`wordcount` is derivable from the file and goes stale the moment it is stored.

`related` duplicates what links already express. A note with a link to another note is related to it; a list in frontmatter is a second, weaker graph.

The test for a field: name the query or the destination that reads it. If neither exists, remove it.

## Use lists for things that have more than one

`tags` is a list because an article usually has more than one. `category` is a scalar because it has exactly one.

```yaml
tags: [obsidian, markdown, publishing]
category: Templates
```

Mixing them — a comma-separated string for tags, a list for category — produces YAML that parses differently in different tools. Obsidian treats a comma string as one tag; most static site generators treat it as one string too, which then fails schema validation.

## Quote what YAML would misread

YAML has implicit types, and a title beginning with a number or containing a colon will be parsed as something other than a string.

```yaml
# Parsed as a number
title: 10 ways to organise a vault

# Parsed correctly
title: "10 ways to organise a vault"
```

The same applies to a title with a colon: `title: Obsidian: a guide` parses as a mapping. Quoting every string field is the simplest rule and costs nothing.

## Handle the fields the destination adds

A publishing tool often needs a field the note does not have: a slug, a canonical URL, a cover image. Those belong in the export mapping, not in the note.

Adding them to the vault means maintaining values that only matter at publication, and they go stale the moment the URL structure changes. Deriving them at export is cheaper and cannot drift.

```js
const slug = title.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");
```

The exception is a field the author must decide, such as a cover image. That belongs in the note, because no script can choose it.

## Decide what a status value means

A `status` field with undefined values is worse than no field, because it looks like a workflow and behaves like a comment.

Three values cover a publishing pipeline: `seedling` for a note still being formed, `draft` for one being written, and `ready` for one that passes the review gate. A fourth, `published`, is optional and useful for the revalidation query.

The definitions matter more than the names. `ready` should mean "passes the checklist", not "I think it is done". If it means the latter, the export script publishes things that fail review.

## Handle tags without a taxonomy argument

Tags in frontmatter and tags in Obsidian's tag pane are the same data, which means a published article inherits whatever organisational scheme the vault uses.

That is usually fine and occasionally a problem: a vault with forty tags produces forty archive pages on the site, most with one article. The fix belongs in the export step, not in the note.

```bash
# Map vault tags to a published set
awk '/^tags:/{print}' 04-ready/*.md | tr -d '[]' | tr ',' '\n' | sort | uniq -c | sort -rn
```

That command shows the tag frequency across ready files. Anything appearing once is a candidate for removal before publishing, because a single-use tag becomes a thin archive page.

## Decide how the note behaves when the schema changes

Schemas change. A category gets renamed, a field is added, a date format is corrected. The question worth deciding in advance is whether a schema change is a migration or an edit.

If the destination schema is strict, adding a required field turns every existing note into an invalid one, and the build fails on files you did not touch. That is the correct behaviour and it is still a decision you should make deliberately: either the field is optional in the schema with a default, or the change is a migration that touches every note in one commit.

The migration is usually the better answer for a field the author must supply, because a default quietly publishes the same placeholder value across forty articles. The default is the better answer for a field a script can derive.

Write the decision down next to the template. A note saying "adding a required field means migrating every file, plan for it" is the difference between a deliberate schema and an accidental one.

## Check that the properties survive the round trip

Obsidian stores frontmatter in the file, but it also has its own view of property types, and the two can disagree. A date written as an unquoted `2026-06-07` is a date in the file and a date in the property panel. The same value quoted as `"2026-06-07"` is a string in the file, and depending on the version it may display as text rather than as a date.

The check is simple: open the note in the property panel, look at the type indicator, and compare it to what the export script reads. If the panel shows a text field where you expect a date, the script will also read a string, and a query comparing dates will silently return nothing rather than failing.

Lists have the same problem in the other direction. `tags: obsidian, publishing` is a single string in YAML, and Obsidian will display it as one tag containing a comma. The property panel is the quickest place to see the mistake, because a list field renders as chips and a string field renders as one chip.

## Keep the note's frontmatter and the site's schema in one place

The failure that costs the most time is a field that exists in the note and not in the destination schema, or the reverse. The first produces a note that publishes without the value; the second produces a build error on a field the author never knew about.

A single shared definition prevents both. In an Astro site that means the zod schema in `src/content/config.ts` is the authority, and the vault template mirrors it exactly — same field names, same types, same enum values.

```ts
const posts = defineCollection({
  type: "content",
  schema: z.object({
    title: z.string().max(70),
    description: z.string().min(50).max(160),
    pubDate: z.coerce.date(),
    modDate: z.coerce.date().optional(),
    author: z.string(),
    category: z.enum(categories),
    tags: z.array(z.string()).max(4),
    draft: z.boolean().default(false),
  }),
});
```

The `max(4)` on tags and `max(70)` on title are the useful part: they turn a style preference into a build failure, which is the only kind of rule that survives a busy week. Mirroring them in the vault template means the author sees the constraint at the moment of writing rather than at the moment of deployment.

## Handle the note that must publish with different metadata

Sometimes the note's title works in the vault and fails on the site: too long for a search result, or written for an audience that already knows the context. Adding `seoTitle` and `seoDescription` to the template is the usual response, and it doubles the maintenance.

The cheaper pattern is to let the export derive a fallback and only override when the derivation is wrong. A script that truncates the title at a word boundary near 60 characters and takes the first sentence of the body as the description handles most notes without any extra fields.

Reserve the override fields for the minority that need them, and treat their presence as a signal that the note's own title has a problem worth fixing. Two fields that exist on every note and are identical to the source fields on ninety percent of them are two fields doing nothing.

## Keep the template in one place

A template that exists in three variants produces three slightly different frontmatter schemas, and the publishing script handles two of them.

```markdown
---
title: 
description: 
created: {{date:YYYY-MM-DD}}
updated: {{date:YYYY-MM-DD}}
author: Jun Yang
category: 
tags: []
status: seedling
---
```

The `status: seedling` default is deliberate: a new note is not ready, and marking it ready is a decision rather than an accident.

## Validate before publishing, not after

A missing description produces an article with an empty meta tag, which is invisible until someone looks at search results.

```bash
for f in 04-ready/*.md; do
  desc=$(sed -n 's/^description: *//p' "$f" | head -1)
  [ ${#desc} -ge 30 ] || echo "short description: $f"
done
```

That check is three lines and it catches the failure that a schema would catch at build time if the schema were stricter.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-frontmatter-template/evidence.png" alt="Obsidian note showing publishing frontmatter properties"><figcaption>Recorded note for this site. The properties visible in the note panel are the ones the export script reads; anything not consumed by a query or the destination is maintenance without a purpose.</figcaption></figure>

## Verification

Confirm the template by publishing one article end to end. Every field in the note maps to a field in the destination schema. No field is empty that the schema requires. The `updated` date changes when the content does, and `created` does not.

Then check the note in Obsidian's property panel: a list field should render as a list, and a date field should render as a date rather than a string.

## Limitations and recommendation

Frontmatter is not a database. It handles a dozen fields well and becomes unmanageable at forty, because every field must be maintained by hand and mapped by a script.

The recommendation is to keep nine fields, quote every string, and add a field only when a query needs it. A template that fits on one screen is one that gets used.

Continue with [frontmatter basics for writers](/blog/markdown-frontmatter-basics/) and [template variables](/blog/obsidian-template-variables/).
