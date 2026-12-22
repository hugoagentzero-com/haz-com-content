---
title: Glossary
layout: single
---

Short definitions for terms used in the User Guide. Outside references stay linked from the term when they help.

**Accessibility** - TODO.
{#accessibility}

**Atomic Design** - A design methodology created by Brad Frost ([atomicdesign.bradfrost.com](https://atomicdesign.bradfrost.com/)). User Interfaces ([UI](#user-interface)) are built from small parts (atoms) that combine into larger parts (molecules, organisms) and, finally, pages. HAZ is inspired by Atomic Design, although HAZ does not claim to be an Atomic Design purist.
{#atomic-design}
- See also: [Atomics](#atomics)

**Atomics** - An HAZ-centric term, an abbreviated reference to [Atomic Design](#atomic-design). HAZ Atomics are reusable building blocks. Small, basic Atomics are used to build larger, more complex Atomics, all the way up to an entire page.
{#atomics}
- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)

**Build Process** - The step where Hugo combines [HAZ Core](#haz-core), [HAZ Child](#haz-child), and [HAZ Content](#haz-content) into the finished website. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/commands/hugo/).
{#build-process}
- See also: [Hugo Modules](#hugo-modules)

**Content Management System (CMS)** - TODO.
{#content-management-system}

**Don’t Repeat Yourself (DRY)** - In software development, the principle that identical sub-sections of code should be consolidated into a single [Source of Truth (SOT)](#source-of-truth) and be made available to any potential consumers of the service it provides. In layperson's terms, DRY is similar to a form letter. You use a form letter because you don't want to do the same thing in perhaps lightly different ways, and therefore also not getting consistent results. DRY reduces redundancy and increases consistency and maintainability. Read more on Wikipedia: [Don't repeat yourself](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).
{#dont-repeat-yourself}
- See also: [Atomics](#atomics), [Single Responsibility Principle (SRP)](#single-responsibility-principle)

**Front Matter** - A Hugo feature that lets each page have its own settings. The front matter sits in a block at the very top of the page's file, above the content. Front matter allows you to tell Hugo particular things about the page, such as the page `<title>`, the publish date, or the author. HAZ uses the file format [YAML](#yaml) for front matter. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/content-management/front-matter/).
{#front-matter}
- See also: [Preset](#preset)

**HAZ Child** - Often referred to as The Child or simply Child. An HAZ concept, similar to a WordPress [child theme](https://developer.wordpress.org/themes/advanced-topics/child-themes/). The Child is your site’s customized presentation layer ([hugo.yaml](#hugo-yaml), [sysManifest](#sysmanifest), unique CSS, custom [Atomics](#atomics), etc.) that - along with your [HAZ Content](#haz-content) - sits on top of a shared foundation (i.e., [HAZ Core](#haz-core)). These three silos - HAZ Child, HAZ Core and HAZ Content; each a [Hugo module](#hugo-modules) - are combined during the Hugo [build process](#build-process) to produce your website.
{#haz-child}

**HAZ Content** - The pages, posts, [presets](#presets), and [CMS](#content-management-system) data of a site, kept in their own [repo](#repo) and imported by the [HAZ Child](#haz-child) as a [Hugo Module](#hugo-modules) during the [build process](#build-process).
{#haz-content}
- See also: [HAZ Core](#haz-core)

**HAZ Core** - The foundation of HAZ: shared [Atomics](#atomics), [helpers](#helpers), [shortcodes](#shortcode), and base CSS, shipped as a [Hugo Module](#hugo-modules). The [HAZ Child](#haz-child) imports it.
{#haz-core}
- See also: [HAZ Content](#haz-content)

**Helpers** - A generic `fn_` partial reused to build or run an Atomic, such as `fn_tag_tag_open`.
{#helpers}

**Hugo** - TODO... [GoHugo.io](https://gohugo.io).
{#hugo}

**Hugo Agent Zero (HAZ)** - A forward-thinking [Hugo](#hugo) theme that identifies as a "theme-work" (i.e., part theme, part framework). HAZ is used to build modern [responsive](#responsive-web-design), [performance-focused](#web-performance-optimization), [accessible-minded](#accessibility), content-centric websites by client-focused freelancers and agencies.
{#hugo-agent-zero}


**Hugo Modules** - A Hugo feature that allows a primary project to be built from multiple sub-projects. HAZ exists as three Hugo Modules: [HAZ Core](#haz-core), the [HAZ Child](#haz-child), and [HAZ Content](#haz-content). Read more about modules in the Hugo docs: [Hugo Modules](https://gohugo.io/hugo-modules/).
{#hugo-modules}
- See also: [HAZ Core](#haz-core), [HAZ Child](#haz-child), [HAZ Content](#haz-content)

**hugo.yaml** - TODO
{#hugo-yaml}

**Page Method** - A Hugo value on the current page, such as `.Title` or `.Permalink`. In presets, authors write the method name as a quoted string, such as `".Title"`.
{#page-method}

**Partial** - A Hugo template fragment. HAZ uses partials, prefixed with `fn_`, where a traditional function would otherwise live.
{#partial}

**Preset** - A YAML file that supplies values for an Atomic. HAZ Child presets live under `content/presets/`.
{#preset}

**Repo (aka Repository) - TODO.
{#repo}

**Responsive Web Design (RWD)** - TODO.
{#responsive-web-design}

**Shortcode** - TODO
{#shortcode}

**Single Responsibility Principle (SRP)** - In software development, the idea that a function should do one duty and only one duty. Functions should not multi-task, so to speak. See [Wikipedia: Single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle).
{#single-responsibility-principle}
- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)

**Source of Truth (SOT)** - The single place a fact, snippet, or value lives. All other "consumers" read from that source instead of keeping their own copy - which add friction to updating if that value changes. Making a single update to the SOT ensures that every consumer remains consistent and in sync.
{#source-of-truth}

- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)


**Specialized Function** - A specific `fn_` partial for an HAZ behavior authors meet in presets, page params, or sysManifest props.
{#specialized-function}

**sysManifest** - The backbone of the Hugo Agent Zero architecture; found in the [HAZ Child](#haz-child), it's a tree of settings defining the Atomics used to build the page of the website. 
{#sysmanifest}
- See also: [Atomics](#atomics)

**User Interface (UI)** - The part of a website that people see and use: layout, text, images, buttons, and navigation. HAZ builds the UI from Atomics. See also: [Atomics](#atomics), [Atomic Design](#atomic-design).
{#user-interface}

**Web Performance Optimization (WPO)**  - TODO.
{#web-performance-optimization}

**YAML** - TODO 
{#yaml}