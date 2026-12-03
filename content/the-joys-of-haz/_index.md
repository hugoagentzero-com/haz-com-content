---
title: The Joys of HAZ
layout: single
---

HAZ is packed with deliberate joys — architecture, shortcodes, settings, search, and more. This page is the taste test. Each item below earns its own How To later; for now, skim the list and pick what makes you grin.

{{< haz_do add="list_toc" >}}
- [Intentional Architecture](#architecture)
- [Fueled By Atomic Design](#atomic-design)
- ["Let Hugo be Hugo"](#let-hugo-be-hugo)
- [Router-driven](#router)
- [The One & Only sysManifest](#sysmanifest)
- [It's CM-eSque](#cms)
- [SEO and Head Tags At Your Service](#head-tags)
- [Shortcode: haz_img](#haz_img)
- [Shortcode: haz_tbd](#haz_tbd)
- [Accessibility Matters](#accessibility)
- [Empowering Settings](#settings)
- [Simple Site Search via Pagefind](#site-search)
- [Also Available Out of the Box](#site-out-of-the-box)
- [But wait! There's more... To come...](#but-wait-theres-more)
{{< /haz_do >}}

## Features 

{{< haz_do add="wrapper" tag="section" id="architecture" >}}
### Intentional Architecture

**HAZ is a model citizen of "A place for everything and everything has its place."**

Logical & forward-thinking. From the silo'ed Hugo modules of Core, Child, and Content, to the methodical sysManifest, HAZ was thoroughly designed. HAZ is pattern-tastic, which both humans and agents love. 

Benefit: Productivity and maintainability. Less thinking, more doing.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="atomic-design" >}}
### Fueled By Atomic Design

**Call them objects. Or call them components. We simply refer to them as Atomics.**

Speaking of architecture, a foundational mental model of HAZ is [Brad Frost's Atomic Design (https://bradfrost.com/blog/post/atomic-web-design/)](https://bradfrost.com/blog/post/atomic-web-design/). HAZ operates on the idea that large pieces (e.g., pages) are actually made up of medium-sized pieces, and medium pieces are made up of still smaller pieces. It's a concept that hits full stride in the sysManifest (which we'll get to shortly). The crown on top is Presets. Once you discover Presets you'll wonder how you even Hugo'ed without them. 
  
Benefits: Reusability and predictability.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="let-hugo-be-hugo" >}}
### "Let Hugo be Hugo"

**If you like Hugo, you'll love Hugo Agent Zero.**

We kept the good bits (e.g., modules, hugo.yaml, etc.) but then we layered what we affectionately think of as Hugo 3000 on top. If you're a Hugo veteran, nearly all of that experience will carry forward. If you're a Hugo virgin, you'll be spoiled by HAZ, and lucky you, won't even realize it. 

Benefits: An industry standard... now on steroids.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}


{{< haz_do add="wrapper" tag="section" id="router" >}}
### Router-driven

**"Game changer" would be too cliche. This is an engineering masterpiece.**

A Hugo first! Gone are the days of Hugo page templates bloated with business logic - always awkward and a struggle to maintain. The page doesn't interpret the request, the request drives which "page" the sysManifest should provide. Honestly, this is something you're going to have to see to believe. For now, we promise you a delightful Ah-Ha moment is in your near future. 

Benefit: Flexibility, reusability, creative freedom, and sanity.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="sysmanifest" >}}
### The One & Only sysManifest

**The yang to the Router's yin.**

What is the DOM ([Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)) but a series of nested objects? HAZ's sysManifest is the same concept but implemented using Atomics (see Atomic Design above). Put another way, Atomics are a collection of building blocks and the sysManifest is how you stitch them together. Page layouts aren't coded, they're configured. Naturally paired with the Router, the sysManifest is a paradigm your agent will thank you for. 

Benefit: Flexibility, reusability, creative freedom, and sanity.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="cms" >}}
### It's CM-eSque

**All content does not have to live in a .md.**

With HAZ, collections of structured data (e.g., team, FAQ, etc.) can be kept in .yaml files in a database-lite sort of way. That is, static Atomics can be generated dynamically (aka hydrated) using static "CMS" content. Plus, HAZ includes a handful of helper functions for getting this done. No problem for you; or your agent. 

Benefit: Uniform data types can be used dynamically. 

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}


{{< haz_do add="wrapper" tag="section" id="head-tags" >}}
### SEO and Head Tags At Your Service

**Says HAZ, "I never met an SEO who didn't love me."**

If you're an SEO asking, "But HAZ-y baby, what about MY needs?" HAZ has the tags for you. From the obvious - favicon, title, description, og:*, twitter:*, etc. - to the less so - preload, prefetch, preconnect - HAZ shows up fully prepared (read: no additional Hugo module required). Plus, the settings.yaml often allows you to define global defaults (e.g., for og:image) that page front matter can override. 


Benefit: SEO and performance tags are native 

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}


{{< haz_do add="wrapper" tag="section" id="haz_img" >}}
### Shortcode: haz_img 

**The haz_img shortcode is definitive proof that HAZ walks the mobile-first talk.** 

Speaking of performance, the speed freaks are going to freak for this shortcode. Why? Because, HAZ can take a basic img tag with a single src file and auto-magically turn that into a full-blown responsive web design power tool with sizes and srcset, and using WebP compression; all based on breakpoints that you custom configure. 

Benefit: Performance! No more serving desktop-sized assets to a mobile device

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}


{{< haz_do add="wrapper" tag="section" id="haz_tbd" >}}
### Shortcode: haz_tbd

**Boilerplate content meets the flexibility of the sysManifest.**
  
If you can configure it in the sysManifest, you can insert it in an .md with the haz_tbd shortcode. Honestly, this is another feature you'll appreciate more once you dig into it. 

Benefit: Boilerplate content remains flexible and consistent.  

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="accessibility" >}}
### Accessibility Matters

**HAZ always tries to be a11y mindful, because everyone deserves a first-class experience.**

As HAZ was built out, asking, "What about accessibility?" was a common discussion with the agent. To that point, accessibility is a process. It's not set it once and forget it. For example, the default font, Atkinson Hyperlegible, is considered a very good choice. Things like "Skip to main" as well as the blog's meta box using <dl><dt><dd> are (small) examples of HAZ trying its best.

*Disclaimer: It would be disingenuous of us to make broad hyperbolic claims about HAZ and accessibility. We're always thinking about it. We hope that once the tool is in your hands you do the same. It would mean a lot to HAZ if you did.*

Benefit: Accessibility isn't only a legal, ethical a/o moral issue, it increases the potential size of the market visiting the site.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}


{{< haz_do add="wrapper" tag="section" id="settings" >}}
### Empowering Settings

**Another fine example of HAZ's mindset of configuring over coding.** 

HAZ is no different than any other tool; "Opinions are like agents, we all have them." That said, as often as possible HAZ allows its sensible defaults to be overridden, or provides some other configuration "hook".  We've already mentioned how many of the head tags have configurable defaults, which you're obviously going to appreciate. Another example is the shortcodes whitelist. It allows the dev / agency to limit the client's ability to (putting it bluntly) muck it up. 

Benefit: Sensible defaults for moving fast. Custom overrides for polish.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="site-search" >}}
### Simple Site Search via Pagefind

**A site without search is like a day without sunshine.**

Search is one of those things that keeps people away from static sites. "Nice work, but how do you find anything?" Pagefind is a [Hugo search solution recommended by gohugo.io (https://gohugo.io/tools/search/)](https://gohugo.io/tools/search/). HAZ followed that lead and built a set of Atomics in Core that make adding it absurdly easy: local assets, a HAZ modal, index after the Hugo build. No third-party account. No "please install a search module" homework.

*Full disclosure: Pagefind itself is robust. We've been so focused on HAZ that we haven't pushed past basic site search — yet. For example, what do PF filters look like in the context of HAZ? Such exploration is on the HAZ TODO.*

Benefit: UX - Even if they never use it, search is something most visitors expect to see.

[Learn More: TODO - Blog Title](https://TODO.com)
{{< /haz_do >}}


{{< haz_do add="wrapper" tag="section" id="site-out-of-the-box" >}}
### Also Available Out of the Box

**A well-rounded, robust set of features that are ready when you are.**

- Shortcode: haz_do
  - Link to blog post
- Blog paging / pager
  - Link to blog post
- Light mode / Dark mode
  - Link to blog post
- Fluid type sizing
  - Link to blog post
- Back to Top
  - Link to blog post
- Zero required dev tooling
  - Link to blog post
- Socials added and maintained via the Hugo CMS
  - Link to blog post
- Reliable industry standard dependencies: Simple.css and Font Awesome (free)
  - Link to blog posts
- Dedicated taxonomy term pages, with descriptions, etc
  - Link to blog post

Benefit: Use 'em or remove 'em, HAZ leaves that choice up to you. 
{{< /haz_do >}}


{{< haz_do add="wrapper" tag="section" id="but-wait-theres-more" >}}
### But wait! There's more... To come...

The beauty of HAZ's architecture (Atomics + Router + sysManifest) is that new features can be added to Core, while those silos are optional to any Child projects downstream. In other words, Core's depth and breadth can grow without undermining your Child projects.  

In an ideal future, other developers and agencies will also contribute. They'll submit PRs - following HAZ's patterns and best practices - to Core. These PRs will be things that were initially implemented via a Child. 

Benefit: One theme-work, and endless possiblities. 
{{< /haz_do >}}






