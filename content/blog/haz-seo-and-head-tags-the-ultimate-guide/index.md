---
title: "HAZ, SEO & Head Tags - The Ultimate Guide"
date: 2026-12-07T08:45:00-05:00
# weight: 0 = normal list order (by date among peers). Use -1 or less to sticky/pin above the pack.
weight: 0
slug: haz-seo-and-head-tags-the-ultimate-guide
categories:
  - How To Guides
draft: true
---

<!-- Outline / WIP — refine in place -->

- Industry-standard head tags (not HAZ-invented) — guide may help beyond HAZ; HAZ ships them natively
- What’s covered OOTB (favicon, title, description, og/twitter, preload family)
- Global defaults in settings.yaml vs page FM overrides
- No extra Hugo SEO module required
- Do: set a default og:image; override on one page
- What HAZ does *not* claim (ranking magic)


{{< haz_do add="list_toc" >}}
- Foundation
  - favicon_000
  - document_title_000
  - meta_html_basic_000
  - meta_html_critical_000
  - meta_html_global_000
- Social
  - meta_og_basic_000
  - meta_og_global_000
  - meta_og_video_000
  - meta_og_audio_000
  - meta_twitter_000
- Performance
  - links_performance_000
- Apple / PWA
  - meta_apple_basic_000
  - links_apple_000
  - meta_web_app_global_000
- Security & verification
  - meta_security_global_000
  - verification_000
- Parked
  - _ignored
{{< /haz_do >}}



## Foundation

### favicon_000

**Overview.** Puts your brand in the browser tab. The Atomic emits one or more `<link rel="…">` tags from a `links` map (`shortcut icon`, `icon`, and friends) so you can ship ico, svg, png, sizes, etc. without hand-wiring head HTML.

**Defaults.** settings.yaml? **No.** Values live on the Atomic in `defaults.yaml` (shipped: `/favicon_000.ico` + `/favicon_000.svg`). Child layers via a preset (`part.preset` / unpark `_preset`) or `props` in the sysManifest — not site `settings.yaml`. Page front matter is not the primary override path (favicons are site/brand assets).

**Examples.**

sysManifest (child) — parked preset hook ready to unpark:

```yaml
favicon_000:
  enabled: true
  part:
    folder: haz/atomic/atoms/head_tags/favicon_000
    # Unpark → preset: to layer child content over Atomic defaults
    _preset: content/presets/atomic/atoms/head_tags/favicon_000_00.yaml
```

Preset shape (from `_preset_example.yaml` — copy/adapt to a live preset; remove leading `_` on keys to activate). Same `rel` key **replaces** that defaults list (no append):

```yaml
preset:
  links:
    shortcut icon:
      - href: /favicon.ico
    icon:
      - href: /favicon.svg
        type: image/svg+xml
      - href: /favicon.png
        type: image/png
        sizes: 32x32
```

Emits (conceptually): `<link rel="shortcut icon" href="…">`, `<link rel="icon" href="…" type="…">`, …

### document_title_000

**Overview.** Builds the document `<title>` — the string search tabs and browser chrome show. Supports a base title (often `.Title`), optional prefix/suffix, delimiter, and taxonomy singular prefix on term pages.

**Defaults.** settings.yaml? **No.** Atomic `defaults.yaml` sets `title: ".Title"`, empty prefix/suffix, `delimiter: " | "`, `prefix_singular: true`. Child can point `part.preset` at a content preset and/or set `props`. **Page FM:** yes — `cms.provider: page` reads `params.head_tags.document.title` (see `get_page.yaml`).

**Examples.**

sysManifest (child) — preset path + a props nudge:

```yaml
document_title_000:
  enabled: true
  part:
    folder: haz/atomic/atoms/head_tags/document_title_000
    preset: content/presets/atomic/atoms/head_tags/document_title_000_00.yaml
    cms:
      provider: page
  props:
    _prefix_singular: false
```

Preset shape (from `_preset_example.yaml`):

```yaml
preset:
  title: ".Title"
  title_prefix: ""
  title_suffix: "HAZ"
  delimiter: " | "
  prefix_singular: false
```

Page front matter (override for one page):

```yaml
params:
  head_tags:
    document:
      title:
        title: "My custom tab title"
```

### meta_html_basic_000

**Overview.** Classic HTML meta for everyday SEO hygiene: description, author, robots, and canonical. Industry-standard tags; HAZ ships them as an Atomic so defaults and per-page overrides stay configured, not copy-pasted into layouts.

**Defaults.** settings.yaml? **No.** Atomic `defaults.yaml` ships description/author/robots (`noindex,nofollow` until you opt into indexing) and `canonical: ".Permalink"`. Child preset unparks over that. **Page FM:** yes — `params.head_tags.meta.html_basic` via `get_page.yaml`.

**Examples.**

sysManifest (child):

```yaml
meta_html_basic_000:
  enabled: true
  part:
    folder: haz/atomic/atoms/head_tags/meta_html_basic_000
    _preset: content/presets/atomic/atoms/head_tags/meta_html_basic_000_00.yaml
    cms:
      provider: page
```

Preset shape (from `_preset_example.yaml`):

```yaml
preset:
  description: "Your site-wide default description."
  author: Your Name
  robots: index,follow
  canonical: ".Permalink"
```

Page front matter:

```yaml
params:
  head_tags:
    meta:
      html_basic:
        description: "Page-specific description for SERPs and previews."
        author: "Author Meta (local)"
        robots: index,follow
```
