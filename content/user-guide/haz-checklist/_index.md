---
title: HAZ Checklist
layout: single
---

Things to do for a live HAZ-based site, from the Starter [HAZ Child](/user-guide/glossary/#haz-child) and [HAZ Content](/user-guide/glossary/#haz-content). A structured lens into the docs — not a second guide. Order will settle later; items land as we cover each Atomic.

{{< haz_do add="list_toc" >}}
- [Review Getting Started](#getting-started)
- [Update favicon files](#favicon)
- [Set the document title suffix](#document-title)
- [Set taxonomy singular labels](#taxonomy-singular)
{{< /haz_do >}}

{{< haz_do add="details" summary="Review Getting Started" id="getting-started" >}}
Read Getting Started first. Pick Basic or Standard before the rest of this list.

- For more info: [Getting Started](/user-guide/getting-started/)
{{< /haz_do >}}

{{< haz_do add="details" summary="Update favicon files" id="favicon" >}}
Replace `favicon_000.ico` and `favicon_000.svg` in the Child’s `static/` folder.

- For more info: [favicon_000](/user-guide/head_tags/favicon_000/)
{{< /haz_do >}}

{{< haz_do add="details" summary="Set the document title suffix" id="document-title" >}}
In your Starter [HAZ Content](/user-guide/glossary/#haz-content), set `title_suffix` in `content/presets/atomic/atoms/head_tags/document_title_000_00.yaml`.

- For more info: [document_title_000](/user-guide/head_tags/document_title_000/)
{{< /haz_do >}}

{{< haz_do add="details" summary="Set taxonomy singular labels" id="taxonomy-singular" >}}
Set `singular` under `taxonomies` in the Child’s `layouts/_partials/child/data/system_manifest/settings.yaml`.

- For more info: [fn_page_title_prefixed](/user-guide/essential_functions/fn_page_title_prefixed/)
{{< /haz_do >}}
