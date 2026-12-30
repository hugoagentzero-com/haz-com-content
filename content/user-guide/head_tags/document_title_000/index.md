---
title: document_title_000
layout: single
---

## Description

Renders the `<title>...</title>` tag; with optional prefix, suffix, and delimiter. It is included and enabled in the HAZ Child's sysManifest.

{{< haz_do add="callout" type="code" >}}
<title>document_title_000 | Hugo Agent Zero</title>
{{< /haz_do >}}


## References

- HAZ Core: [layouts/_partials/haz/atomic/atoms/head_tags/document_title_000](https://github.com/hugo-agent-zero/hugo-agent-zero-core/tree/main/layouts/_partials/haz/atomic/atoms/head_tags/document_title_000)
- MDN: [The Title element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/title)

## Uses

- [fn_get_page_value_from_string](/user-guide/essential_functions/fn_get_page_value_from_string/) — resolves `".Title"` and the other page-method strings
- [fn_page_title_prefixed](/user-guide/essential_functions/fn_page_title_prefixed/) — applies `prefix_singular` on taxonomy term pages

## Using This Atomic

- Defaults use the current page title (`.Title`). That page method is resolved by [fn_get_page_value_from_string](/user-guide/essential_functions/fn_get_page_value_from_string/).
- Set `title_suffix` in the child’s `content/presets/atomic/atoms/head_tags/document_title_000_00.yaml` to your site name. The Starter ships `Hugo Agent Zero Child`.

## Preset: Defaults.yaml

{{< haz_do add="callout" type="code" >}}
defaults:
  title: ".Title"
  title_prefix: ""
  title_suffix: ""
  delimiter: " | "
  # Term pages: prefix the title with settings.taxonomies.*.singular. false skips it.
  prefix_singular: true
merge_paths: []
{{< /haz_do >}}


## sysManifest.yaml

{{< haz_do add="callout" type="code" >}}
document_title_000:
  enabled: true
  part:
    folder: haz/atomic/atoms/head_tags/document_title_000
    preset: content/presets/atomic/atoms/head_tags/document_title_000_00.yaml
    cms:
      provider: page
  props:
    _prefix_singular: false
  children:
    enabled_false:
      enabled: false
      child: document_title_false
      level: atoms
      inst: todo
{{< /haz_do >}}

## FAQ

{{< haz_do add="details" summary="Can I change the suffix, prefix, or delimiter?" >}}
Yes. Edit the child preset at `content/presets/atomic/atoms/head_tags/document_title_000_00.yaml`. Unpark a key (drop the leading `_`) when you want that override. Core's `_preset_example.yaml` in the `document_title_000` folder is the starter boilerplate.
{{< /haz_do >}}

{{< haz_do add="details" summary="Can I set a different title on one page?" >}}
Yes. On that page, set front matter under `params.head_tags.document.title` (for example `title`, `title_suffix`, `title_prefix`, or `delimiter`).
{{< /haz_do >}}

{{< haz_do add="details" summary="What is prefix_singular?" >}}
On taxonomy term pages, [fn_page_title_prefixed](/user-guide/essential_functions/fn_page_title_prefixed/) can prefix the title with that taxonomy’s singular label from settings (for example `Author: …`). Default is on. Set `prefix_singular: false` in the preset, sysManifest props, or page params to skip it.
{{< /haz_do >}}
