---
title: Glossary
layout: single
---

Short definitions for terms used in the User Guide. Outside references stay linked from the term when they help.

**Atomic** - A reusable HAZ building block. Atomics render one piece of the page, such as a head tag or a wrapper. {#atomic}

**Child** - The site’s customized presentation layer: `hugo.yaml`, settings, brand CSS, and custom Atomics. The Child is the build root. {#child}

**DRY** - Don’t repeat yourself. Shared snippets exist so the same markup or behavior is written once and reused. {#dry}

**Front matter** - The YAML or TOML block at the top of a content file. Page settings, including some head tag values, can live there. {#front-matter}

**Helper** - A generic `fn_` partial reused to build or run an Atomic, such as `fn_tag_tag_open`. {#helper}

**Page method** - A Hugo value on the current page, such as `.Title` or `.Permalink`. In presets, authors write the method name as a quoted string, such as `".Title"`. {#page-method}

**Partial** - A Hugo template fragment. HAZ uses partials, prefixed with `fn_`, where a traditional function would otherwise live. {#partial}

**Preset** - A YAML file that supplies values for an Atomic. Child presets live under `content/presets/`. {#preset}

**Single responsibility principle** - Each function does one job. See [Single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle). {#single-responsibility-principle}

**Specialized function** - A specific `fn_` partial for a HAZ behavior authors meet in presets, page params, or sysManifest props. {#specialized-function}

**sysManifest** - The Child’s system manifest. It turns Atomics on, sets their order, and points at presets and props. {#sysmanifest}
