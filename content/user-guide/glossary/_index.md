---
title: Glossary
layout: single
---

Short definitions for terms used in the User Guide. Outside references stay linked from the term when they help.

**Accessibility** - A speciality within web development for making a website usable by as many people as possible. In practice this includes things such as non-fixed font sizes, sufficient color contrast, and pages that work with [assistive technology](#assistive-technology). Accessibility is often referred to as #a11y on social media. In many countries, accessibility is also a legal requirement. Read more at [W3C: Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/).
{#accessibility}
- See also: [Responsive Web Design (RWD)](#responsive-web-design)

**Assistive Technology (AT)** - Tools that help a person with disabilities use a computer or website. Examples include screen readers, screen magnifiers, voice control, and switch devices. A site that is built well works with these tools, so people can read, move around, and fill in forms. Read more at [W3C: Tools and Techniques](https://www.w3.org/WAI/people-use-web/tools-techniques/).
{#assistive-technology}
- See also: [Accessibility](#accessibility)

**Atomic Design** - A design methodology created by Brad Frost ([atomicdesign.bradfrost.com](https://atomicdesign.bradfrost.com/)). User Interfaces ([UI](#user-interface)) are built from small parts (atoms) that combine into larger parts (molecules, organisms) and, finally, pages. HAZ is inspired by Atomic Design, although HAZ does not claim to be an Atomic Design purist.
{#atomic-design}
- See also: [Atomics](#atomics)

**Atomics** - An HAZ-centric term, an abbreviated reference to [Atomic Design](#atomic-design). HAZ Atomics are reusable building blocks. Small, basic Atomics are used to build larger, more complex Atomics, all the way up to an entire page.
{#atomics}
- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)

**Build Process** - The step where Hugo combines [HAZ Core](#haz-core), [HAZ Child](#haz-child), and [HAZ Content](#haz-content) into the finished website. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/commands/hugo/).
{#build-process}
- See also: [Hugo Modules](#hugo-modules)

**Content Management System (CMS)** - Software used to create, edit, and organize a website’s content, typically maintained via a database instead of hand-written files. WordPress is a well-known CMS. HAZ uses “CMS” more narrowly: structured data such as FAQ entries, kept in [YAML](#yaml) files rather than a database. Read more on Wikipedia: [Content management system](https://en.wikipedia.org/wiki/Content_management_system).
{#content-management-system}
- See also: [HAZ Content](#haz-content)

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

**Helpers** - In software development, small reusable pieces of code that do one common - albeit routine - job in order to eliminate duplication, confusion, and sprawl. Helpers are sometimes called utilities. HAZ offers CSS helpers (utility classes) and HTML helpers ([partials](#partials)). The latter are prefixed with `fn_` which is shorthand for function.
{#helpers}
- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself), [Specialized Function](#specialized-function)

**Hugo** - A [static site generator](#static-site-generator) written in the programming language Go that debuted in 2013. [Hugo Agent Zero](#hugo-agent-zero) is a Hugo theme. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io).
{#hugo}
- See also: [Build Process](#build-process), [Hugo Modules](#hugo-modules)

**Hugo Agent Zero (HAZ)** - A forward-thinking [Hugo](#hugo) theme that identifies as a "theme-work" (i.e., part theme, part framework). HAZ is used to build modern [responsive](#responsive-web-design), [performance-focused](#web-performance-optimization), [accessible-minded](#accessibility), content-centric websites. HAZ's target market is client-focused freelancers and agencies.
{#hugo-agent-zero}

**Hugo Modules** - A Hugo feature that allows a primary project to be built from multiple sub-projects. HAZ exists as three Hugo Modules: [HAZ Core](#haz-core), the [HAZ Child](#haz-child), and [HAZ Content](#haz-content). Read more about modules in the Hugo docs: [Hugo Modules](https://gohugo.io/hugo-modules/).
{#hugo-modules}
- See also: [HAZ Core](#haz-core), [HAZ Child](#haz-child), [HAZ Content](#haz-content)

**hugo.yaml** - Hugo’s main settings file for a site. The `hugo.yaml` holds site-wide settings such as the site name, the public web address, menus, and taxonomies. HAZ uses the [YAML](#yaml) file format, while other Hugo themes might use .json or TOML. HAZ keeps `hugo.yaml` in the [HAZ Child](#haz-child). Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/configuration/).
{#hugo-yaml}

**Mobile-first** - As the majority of internet usage shifted from desktop to mobile, the idea of mobile-first - popularized by Luke Wroblewski ([https://www.lukew.com/ff/933/mobile-first](https://www.lukew.com/ff/933/mobile-first)) - was born. It prioritizes the design and development of the phone and tablet experience (over the desktop experience). Mobile-first acknowledges that building such experiences can be more challenging due to less screen space, often slower connection speeds, and users' context.
{#mobile-first}
- See also: [Responsive Web Design (RWD)](#responsive-web-design)

**Page Method** - A Hugo term for a piece of information about the current page, such as its title (`.Title`) or its web address (`.Permalink`). Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/methods/page/).
{#page-method}

**Partials** - A Hugo term for a reusable piece of a template, such as a header or a footer, kept in its own file and included where it is needed. A partial is usually of file type `.html`. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/templates/types/#partial).
{#partials}

**Preset** - A YAML file that supplies values for an Atomic. HAZ Child presets live under `content/presets/`.
{#preset}

**Repo (aka Repository) - TODO.
{#repo}

**Responsive Web Design (RWD)** - Designing a website so it works well on different screen sizes, from a phone to a desktop. The layout, images, and text adjust to the space available, so people do not have to pinch and zoom to read the page. Read more on Wikipedia: [Responsive web design](https://en.wikipedia.org/wiki/Responsive_web_design).
{#responsive-web-design}
- See also: [Accessibility](#accessibility), [Mobile-first](#mobile-first)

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

**Static Site Generator** - TODO.
{#static-site-generator}

**sysManifest** - The backbone of the Hugo Agent Zero architecture; found in the [HAZ Child](#haz-child), it's a tree of settings defining the Atomics used to build the page of the website. 
{#sysmanifest}
- See also: [Atomics](#atomics)

**User Interface (UI)** - The part of a website that people see and use: layout, text, images, buttons, and navigation. HAZ builds the UI from Atomics. See also: [Atomics](#atomics), [Atomic Design](#atomic-design).
{#user-interface}

**Web Performance Optimization (WPO)**  - TODO.
{#web-performance-optimization}

**YAML** - TODO 
{#yaml}