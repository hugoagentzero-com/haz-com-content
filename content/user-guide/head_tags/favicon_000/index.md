---
title: favicon_000
layout: single
---

## Description

Renders `<link>` tags from `props.links` in order to add the site’s favicon.

## References

- HAZ Core: [layouts/_partials/haz/atomic/atoms/head_tags/favicon_000](https://github.com/hugo-agent-zero/hugo-agent-zero-core/tree/main/layouts/_partials/haz/atomic/atoms/head_tags/favicon_000)
- MDN: [The Link element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link)

## Using favicon_000


- You need two files: `favicon_000.ico` and `favicon_000.svg`
- Put them in the child’s `static/` folder, replacing the HAZ files that are included by defaults

If you want to use different filenames you have two options: 
- Update the sysManifest
- In your Child, create a custom preset, using Core's _preset_example.yaml in the favicon_000 folder as starter boilerplate.

## Preset: Defaults.yaml

```yaml
defaults:
  links:
    shortcut icon:
      - href: /favicon_000.ico
    icon:
      - href: /favicon_000.svg
        type: image/svg+xml
merge_paths:
  - - links
```

```
defaults:
  links:
    shortcut icon:
      - href: /favicon_000.ico
    icon:
      - href: /favicon_000.svg
        type: image/svg+xml
merge_paths:
  - - links
```

## sysManifest.yaml

```yaml
favicon_000:
  enabled: true
  part:
    folder: haz/atomic/atoms/head_tags/favicon_000
    # Unpark → preset: to layer child content over core's Atomic defaults. 
    # To be clear, the preset path would be to a .yaml in the child.  
    _preset: content/presets/atomic/atoms/head_tags/favicon_000_00.yaml
  children:
    enabled_false:
      enabled: false
      child: favicon_false
      level: atoms
      inst: todo
```
