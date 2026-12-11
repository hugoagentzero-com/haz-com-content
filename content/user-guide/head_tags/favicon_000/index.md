---
title: favicon_000
layout: single
---

## Description

Renders two `<link>` tags for the site’s icon and shortcut icon. It is included and enabled in the HAZ Child's sysManifest. 

{{< haz_do add="callout" type="code" >}}
<link href="/favicon_000.svg" rel="icon" type="image/svg+xml">
<link href="/favicon_000.ico" rel="shortcut icon">
{{< /haz_do >}}


## References

- HAZ Core: [layouts/_partials/haz/atomic/atoms/head_tags/favicon_000](https://github.com/hugo-agent-zero/hugo-agent-zero-core/tree/main/layouts/_partials/haz/atomic/atoms/head_tags/favicon_000)
- MDN: [The Link element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link)

## Using This Atomic

- You need two files: `favicon_000.ico` and `favicon_000.svg`
- Put them in the child’s `static/` folder, replacing the HAZ files of the same names that are included as defaults / placeholders.

## Preset: Defaults.yaml

{{< haz_do add="callout" type="code" >}}
defaults:
  links:
    shortcut icon:
      - href: /favicon_000.ico
    icon:
      - href: /favicon_000.svg
        type: image/svg+xml
merge_paths:
  - - links
{{< /haz_do >}}


## sysManifest.yaml

{{< haz_do add="callout" type="code" >}}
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
{{< /haz_do >}}

## FAQ

{{< haz_do add="details" summary="Can I use different file names other than favicon_000.ico and favicon_000.svg?" >}}
Yes, if you want to use different filenames you have two options: 
- Update your Child's sysManifest to use your custom filenames.
- In your Child, create a custom preset, using Core's `_preset_example.yaml` in the `favicon_000` folder as starter boilerplate. Be sure to update the `sysManifest.yaml` with your preset's path + filename.
{{< /haz_do >}}

