---
title: fn_page_title_prefixed
layout: single
---

## Description

On a taxonomy term page, prefixes the title with that taxonomy’s singular label. Else it returns the title unchanged.

Used by [document_title_000](/user-guide/head_tags/document_title_000/) and by meta title values such as `og:title`.

For example, if your blog has category term Maximum Joy, and we were rendering that term archive page, when called, this function would return `Category: Maximum Joy`.

## Function

This function accepts these arguments:
- `context` — The page the title belongs to. Callers pass the current page.
- `sysManifest` — The site manifest. The singular label is read from `settings.taxonomies`.
- `title` — The title to prefix. Defaults to the current page title.
- `separator` — Text placed between the prefix and the title. Defaults to `": "`.
- `prefix_singular` — When true, apply the prefix. Defaults to true.
- `prefix` — Optional prefix text. When omitted, the taxonomy singular label is used.

## References

- HAZ Core: [layouts/_partials/haz/helpers/fn/page/fn_page_title_prefixed.html](https://github.com/hugo-agent-zero/hugo-agent-zero-core/blob/main/layouts/_partials/haz/helpers/fn/page/fn_page_title_prefixed.html)

## Uses

- `fn_taxonomy_singular` — reads `settings.taxonomies.<plural>.singular` for the current term page

## Using This Function

With the exception of building your own custom Atomics, you do not call this helper yourself.

Set `prefix_singular` in the preset, sysManifest props, or page params. Set the label in the child’s `settings.taxonomies` entry, for example `singular: Author` under `authors`.

On a term page for `authors`, a title of `Jane Doe` becomes `Author: Jane Doe` when `prefix_singular` is on.

## FAQ

{{< haz_do add="details" summary="How do I skip the taxonomy prefix?" >}}
Set `prefix_singular: false` in the preset, sysManifest props, or page params.
{{< /haz_do >}}

{{< haz_do add="details" summary="Does this change titles outside taxonomy term pages?" >}}
No. The singular label is used only when the page kind is a taxonomy term and that taxonomy has a `singular` value.
{{< /haz_do >}}

{{< haz_do add="details" summary="Wait! Authors is a taxonomy?" >}}
Yes. HAZ ships an `authors` taxonomy, alongside categories and tags.

We do this so posts can be grouped and listed by author the same way they are by category or tag. Using a taxonomy also makes it easier to support multiple authors per page, post, or article. Each author gets a term page, and `content/authors/<term>/_index.md` can supply that page’s title, body, and params. On that term page, the prefix labels the title, for example `Author: Jane Doe`.
{{< /haz_do >}}
