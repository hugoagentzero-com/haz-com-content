---
title: Glossary
layout: single
---

Short definitions for terms used in the User Guide. Outside references stay linked from the term when they help.

**Atomic Design** - A design methodology created by Brad Frost. User Interfaces ([UI](#ui)) are built from small parts (atoms) that combine into larger parts (molecules, organisms) and, finally, pages. HAZ is influenced and inspired by Atomic Design, although HAZ does not claim to be an Atomic Design purist. Read more at [atomicdesign.bradfrost.com](https://atomicdesign.bradfrost.com/). See also: [Atomics](#atomic).
{#atomic-design}

**Atomics** - An HAZ-centric term, an abbreviated reference to Atomic Design. HAZ Atomics are reusable building blocks. Small, basic Atomics are used to build larger, more complex Atomics, all the way up to an entire page. See also: [Atomic Design](#atomic-design), [DRY](#dry).
{#atomic}

**Build Process** - The step where Hugo combines [HAZ Core](#haz-core), [HAZ Child](#haz-child), and [HAZ Content](#haz-content) into the finished website: it reads the content, runs the templates, and writes the site's files. You start it by running the `hugo` command. Read more in the Hugo docs: [hugo](https://gohugo.io/commands/hugo/). See also: [Hugo Modules](#hugo-modules), [HAZ Child](#haz-child).
{#build-process}

**DRY** - Don’t repeat yourself. Shared snippets exist so the same markup or behavior is written once and reused.
{#dry}

**Front matter** - The YAML or TOML block at the top of a content file. Page settings, including some head tag values, can live there.
{#front-matter}

**HAZ Child** - Often referred to as The Child or simply Child. An HAZ concept, similar to a WordPress [child theme](https://developer.wordpress.org/themes/advanced-topics/child-themes/). The Child is your site’s customized presentation layer (hugo.yaml, sysManifest, unique CSS, custom Atomics, etc) that - along with your HAZ Content - sits on top of a shared foundation (i.e., HAZ Core). These three silos - Child, Core and Content; each a Hugo module - are combined during the Hugo build process to produce your website. See also: [HAZ Core](#haz-core), [HAZ Content](#haz-content), [Hugo Modules](#hugo-modules), [Build Process](#build-process).
{#haz-child}

**HAZ Content** - The pages, posts, presets, and CMS data of a site, kept in their own repo and imported by the HAZ Child as a [Hugo Module](#hugo-modules). See also: [HAZ Child](#haz-child), [HAZ Core](#haz-core), [Hugo Modules](#hugo-modules).
{#haz-content}

**HAZ Core** - The HAZ foundation: shared Atomics, helpers, shortcodes, and base CSS, shipped as a [Hugo Module](#hugo-modules). An HAZ Child imports it. See also: [HAZ Child](#haz-child), [HAZ Content](#haz-content), [Atomics](#atomic).
{#haz-core}

**Helper** - A generic `fn_` partial reused to build or run an Atomic, such as `fn_tag_tag_open`.
{#helper}

**Hugo Modules** - A Hugo feature that lets one project import files from another, such as layouts, content, and assets. HAZ ships as Hugo Modules: [HAZ Core](#haz-core), the [HAZ Child](#haz-child), and [HAZ Content](#haz-content). Read more in the Hugo docs: [Hugo Modules](https://gohugo.io/hugo-modules/). See also: [HAZ Core](#haz-core), [HAZ Child](#haz-child), [HAZ Content](#haz-content).
{#hugo-modules}

**Page method** - A Hugo value on the current page, such as `.Title` or `.Permalink`. In presets, authors write the method name as a quoted string, such as `".Title"`.
{#page-method}

**Partial** - A Hugo template fragment. HAZ uses partials, prefixed with `fn_`, where a traditional function would otherwise live.
{#partial}

**Preset** - A YAML file that supplies values for an Atomic. HAZ Child presets live under `content/presets/`.
{#preset}

**Single responsibility principle** - Each function does one job. See [Single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle).
{#single-responsibility-principle}

**Specialized function** - A specific `fn_` partial for an HAZ behavior authors meet in presets, page params, or sysManifest props.
{#specialized-function}

**sysManifest** - The [HAZ Child](#haz-child)’s system manifest. It turns Atomics on, sets their order, and points at presets and props.
{#sysmanifest}

**UI** - Short for, User Interface. The part of a website that people see and use: layout, text, images, buttons, and navigation. HAZ builds the UI from Atomics. See also: [Atomics](#atomic), [Atomic Design](#atomic-design).
{#ui}
