---
title: "Obsidian Template Variables Explained"
description: "The variables the Templates plugin supports, the date formats that work, and the two failures that produce literal braces in published pages."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Templates"
articleType: "tutorial"
tags: ["Templates", "ObsidianFlow"]
draft: false
seoTitle: "Obsidian Template Variables Explained"
seoDescription: "The variables the Templates plugin supports, the date formats that work, and the two failures that produce literal braces in published pages."
---

A template variable is text that the Templates plugin replaces when the template is inserted. The set is small — a dozen variables and a date formatter — and the failures come from two places: a variable that the plugin does not recognise, which stays as literal braces, and a date format that produces a value the publishing schema rejects.

Both are silent. The note looks almost right, and the problem appears at build time or in the published page.

## The variables that exist

```markdown
{{title}}      the note's filename, without extension
{{date}}       today, in the default format
{{time}}       now, in the default format
{{date:FORMAT}}  today, in a Moment.js format
{{time:FORMAT}}  now, in a Moment.js format
```

That is the complete core set. Everything else in a template is static text.

The variables that do not exist are worth naming, because they are the ones people assume: there is no `{{slug}}`, no `{{folder}}`, no `{{file}}`, and no access to other notes' properties. A template cannot compute a slug from a title, which is why slug derivation belongs in the export script.

## Use the date format the schema expects

A publishing schema that requires `YYYY-MM-DD` rejects `06/07/2026`, and the rejection appears as a build error naming the field. The format string is the fix.

```markdown
created: {{date:YYYY-MM-DD}}
updated: {{date:YYYY-MM-DD}}
time: {{time:HH:mm}}
month: {{date:YYYY-MM}}
```

Three formats cover most templates. `YYYY-MM-DD` for dates that will be compared or sorted. `YYYY-MM` for a month-level grouping. `HH:mm` for a timestamp, always in 24-hour form, because `hh:mm` produces `02:30` for both two in the morning and two in the afternoon.

## Avoid the formats that produce unquoted YAML

`{{date}}` without a format uses the vault's default, which is often something like `DD/MM/YYYY`. In YAML, `07/06/2026` is a string and `2026-06-07` is a date, so the default format silently changes the type of every date property.

There is a worse case: a format that begins with a number and contains no quotes produces a value YAML may read as a number or an expression. Quoting the whole thing is the reliable answer:

```yaml
created: "{{date:YYYY-MM-DD}}"
```

Quoting makes it a string everywhere, which is fine if the schema coerces it back to a date — Astro's `z.coerce.date()` does. If the schema requires a real date type, leave it unquoted and use the ISO format, which YAML reads correctly.

## Handle the title variable correctly

`{{title}}` is the filename, which means the title in the frontmatter and the filename are the same string until you rename one of them. That coupling is convenient at creation and a source of drift later.

Two options. Accept the coupling and name files as titles, which produces filenames with spaces and capitals that then need slugging at export. Or decouple them: leave `{{title}}` in the template but rename the file to a slug immediately, which makes the frontmatter title the authority.

The second is better for publishing, because a slug-based filename survives a title change without breaking links. The cost is one rename per note at creation time.

## Handle the variable inside code and links

The plugin replaces every occurrence, including inside code blocks and URLs. A template that documents its own variables will have them replaced in the documentation.

```markdown
# Broken: the variable in the example is replaced
The template uses {{date:YYYY-MM-DD}} for the created field.

# Works: escape it, or write it without double braces
The template uses a date variable for the created field.
```

There is no escape sequence in the core plugin. The workaround is to avoid writing double braces in template prose, or to build the documentation in a file that is not a template.

## Check that a template actually applied

A template inserted into a note that already has frontmatter produces two frontmatter blocks, and the parser reads only the first. The symptom is a note whose properties look right in the panel and whose date is missing in the build.

```bash
# Count frontmatter delimiters; more than two means a duplicate block
for f in 03-drafts/*.md; do
  n=$(grep -c '^---$' "$f")
  [ "$n" -gt 2 ] && echo "$n $f"
done
```

A count of four is two blocks. A count of six is three, which happens when a template is inserted twice.

## Decide what belongs in the template and what belongs in the export

The boundary is whether the value is knowable at creation. A date is, so it belongs in the template. A slug, a canonical URL, a reading time, and a word count are not, so they belong in the export.

Putting a derivable value in the template means maintaining it by hand, and it goes stale the moment the title changes. The template should contain only what the author decides.

## Keep one template, not one per type

Three article types with three templates is the intuitive arrangement, and it produces three frontmatter schemas that drift apart. The first time a field is added, it is added to one template and forgotten in two.

One template with the type-specific sections commented out works better:

```markdown
---
title: ""
description: ""
created: {{date:YYYY-MM-DD}}
updated: {{date:YYYY-MM-DD}}
articleType: ""
tags: []
status: seedling
---

<!-- TUTORIAL: what you need before starting -->
<!-- TROUBLESHOOTING: the symptom, precisely -->

## The steps

<figure class="evidence-figure"><img src="/images/evidence/obsidian-template-variables/evidence.png" alt="Recorded evidence for obsidian-template-variables" width="1400" height="988" /><figcaption>Recorded template for this site. Date variables use an explicit ISO format, which is what keeps the frontmatter type stable across notes.</figcaption></figure>

## Verification
```

The commented prompts for the sections that do not apply are deleted when the note is written. What remains is a single source of truth for the frontmatter and a reminder of the sections each type needs.

The trade-off is that a tutorial note starts with prompts for a troubleshooting article. That is a small annoyance and a smaller cost than three schemas in three places.

## Verification

Insert the template into an empty note and check four things. Every variable was replaced, verified by searching the note for `{{`. The date property has the format the schema expects. The note has exactly one frontmatter block. And the title in the frontmatter matches the filename or the file was renamed to a slug.

Then build the site and confirm the frontmatter parsed, which shows as a correct publication date on the page rather than a missing one.

## Limitations and recommendation

The core Templates plugin has no conditionals, no computed values, and no access to other files. Templater adds all three and a dependency that is worth it only if the templates need logic.

The recommendation is to keep templates declarative, use ISO date formats, quote values that YAML might misread, and derive everything computable in the export. A template should contain only decisions.

Continue with [the article template](/blog/obsidian-article-template/) and [frontmatter basics](/blog/markdown-frontmatter-basics/).
