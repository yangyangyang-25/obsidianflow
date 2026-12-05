---
title: "Markdown Frontmatter Basics for Writers"
description: "What frontmatter is, how YAML decides what your values mean, and the five mistakes that break a build without an error message."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Markdown Workflow"
articleType: "tutorial"
tags: ["Markdown Workflow", "ObsidianFlow"]
draft: false
seoTitle: "Markdown Frontmatter Basics for Writers"
seoDescription: "What frontmatter is, how YAML decides what your values mean, and the five mistakes that break a build without an error message."
---

Frontmatter is the block between two `---` lines at the top of a Markdown file. It is YAML, and YAML decides what a value means from how it is written. That is the source of nearly every problem writers hit with it: the text looks right, the file parses, and the value arrives at the other end as the wrong type.

The five failures below cover most of the damage. Each one has a visible symptom and a one-line fix.

## The structure, and what the delimiters must look like

```markdown
---
title: "A post title"
date: 2026-06-07
tags: [markdown, yaml]
---

Body text starts here.
```

Three rules about the delimiters, all of which cause silent failures.

The opening `---` must be on the first line of the file. A blank line before it means the block is a horizontal rule followed by text, and the frontmatter is not parsed at all.

The closing `---` must be on its own line with nothing after it. A trailing space is tolerated by most parsers and not by all.

The file must be saved as UTF-8. A byte order mark before the first `---` is invisible in most editors and breaks the delimiter check in several parsers.

## Failure 1: a value that parses as a number

```yaml
title: 10 ways to organise a vault
```

YAML reads `10 ways to organise a vault` as a string, because of the trailing words. But `title: 10` is the integer ten, and `version: 1.0` is a float that prints as `1`. Any value that could be read as a number is read as one.

The fix is to quote anything that might be ambiguous, and quoting every string is the simplest rule to follow:

```yaml
title: "10 ways to organise a vault"
version: "1.0"
```

Dates are the case that catches writers most often. `date: 2026-06-07` parses as a date object in YAML, which most static site generators accept and some templates fail to format. `date: "2026-06-07"` is a string, which is unambiguous but loses type checking in strict schemas. Pick one convention per project and apply it everywhere.

## Failure 2: a colon inside an unquoted value

```yaml
title: Obsidian: a guide
```

That line is not a title. YAML reads it as a mapping whose key is `Obsidian` and whose value is `a guide`, and the result is a parse error or, worse, a title that is empty.

The fix is quoting, again:

```yaml
title: "Obsidian: a guide"
```

The same applies to a value containing `#`, which starts a comment: `description: fixing #1` loses everything after the hash. And to a value starting with `[`, `{`, `*`, `&`, `!`, `|`, or `>`, all of which have meaning in YAML.

## Failure 3: a list written as a string

```yaml
tags: markdown, yaml, publishing
```

That is one string containing two commas, not three tags. Obsidian will show it as a single tag whose name includes commas, and a static site generator will either fail schema validation or produce one tag with a comma in the slug.

Two correct forms, and the choice matters:

```yaml
# Flow style: compact, good for short lists
tags: [markdown, yaml, publishing]

# Block style: easier to diff, better for long values
tags:
  - markdown
  - yaml
  - publishing
```

Flow style produces a one-line change when a tag is added, which is easier to review. Block style produces a readable diff. Either is fine; mixing them within one file is not.

## Failure 4: nested values written with indentation by hand

```yaml
seo:
  title: A post title
   description: A description
```

YAML requires consistent indentation within a block, and two spaces versus three produces a parse error that names a line number rather than the problem. The error message usually says something about a mapping value not being allowed here, which points at the wrong line.

The fix is to use the editor's YAML support rather than typing indentation. Obsidian's property panel does this automatically, which is one reason to edit properties in the panel rather than in source view.

Tabs are never valid YAML indentation. An editor that inserts a tab when you press Tab will produce files that look correct and fail to parse.

## Failure 5: an empty value that is not empty

```yaml
description:
```

That is null, not an empty string. A schema requiring a string with a minimum length will reject it, and a template that prints it will print nothing. A required field with no value should be absent rather than present and null, because an absent field triggers the schema's default while a null field does not.

```yaml
# If the field is optional, omit it
title: "A post title"

# If the field is required, give it a value
description: "What this post answers, in one sentence."
```

## Check a file before you trust it

Two commands cover the common cases without installing anything. This one lists every file whose frontmatter does not start on line one, which catches the blank-line and byte-order-mark problems:

```bash
for f in *.md; do
  head -1 "$f" | grep -q '^---$' || echo "no frontmatter at line 1: $f"
done
```

This one extracts a field and shows its length, which catches empty and null descriptions:

```bash
for f in *.md; do
  d=$(sed -n 's/^description: *//p' "$f" | head -1)
  echo "${#d} $f"
done | sort -n | head -5
```

A zero length means the field is present and null, or absent. Both need fixing before publishing.

## Decide what belongs in frontmatter at all

Frontmatter is for values a machine reads: title, description, date, tags, status. It is not a place for notes, outlines, or the author's reasoning, because those are read by humans and a human reads them better in the body.

The test is whether a query or a template would consume the value. If nothing reads it, it is a comment in a structured place, and it will be maintained as carefully as a comment — which is to say, not at all.

<figure class="evidence-figure"><img src="/images/evidence/markdown-frontmatter-basics/evidence.png" alt="Recorded evidence for markdown-frontmatter-basics" width="1400" height="988" /><figcaption>Recorded note for this site. The frontmatter block shows the quoting convention applied to every string value, which is the fix for the parse failures described above.</figcaption></figure>

## Verification

Take one file and confirm four things. The frontmatter starts on line one and closes on its own line. Every string value is quoted or provably unambiguous. Every list is a real YAML list, confirmed by the editor showing chips rather than one comma-separated value. And every required field has a non-null value, confirmed by the length check above.

Then build the site. A schema error names the file and the field, which is the fastest feedback available and the reason to keep the schema strict.

## Limitations and recommendation

YAML's flexibility is the problem. Two files can look identical to a reader and parse differently, and no linter catches every case.

The recommendation is to quote every string, use flow-style lists, edit properties in the editor's panel rather than by hand, and keep a strict schema so that mistakes fail the build rather than the page.

Continue with [the frontmatter template](/blog/obsidian-frontmatter-template/) and [properties in Obsidian](/blog/obsidian-properties-guide/).
