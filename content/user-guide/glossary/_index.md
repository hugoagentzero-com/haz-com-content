---
title: Glossary
layout: single
---

Short definitions for terms used in the User Guide. Outside references stay linked from the term when they help.

{{< haz_do add="details" summary="Accessibility" id="accessibility" >}}
A speciality within web development for making a website usable by as many people as possible. In practice this includes things such as non-fixed font sizes, sufficient color contrast, and pages that work with [assistive technology](#assistive-technology). Accessibility is often referred to as #a11y on social media. In many countries, accessibility is also a legal requirement. Read more at [W3C: Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/).

- See also: [Responsive Web Design (RWD)](#responsive-web-design)
{{< /haz_do >}}

{{< haz_do add="details" summary="Answer Engine Optimization (AEO)" id="answer-engine-optimization" >}}
Making a page the direct answer to a question, such as a featured snippet, a People Also Ask box, or a voice reply. While AEO's birth predates AI, AI's emphasis on summaries has pulled AEO from the shadows into the spotlight. Many AEO concepts and practices build on those established by [Search Engine Optimization (SEO)](#search-engine-optimization).

- See also: [Generative Engine Optimization (GEO)](#generative-engine-optimization)
{{< /haz_do >}}

{{< haz_do add="details" summary="Assistive Technology (AT)" id="assistive-technology" >}}
Tools that help a person with disabilities use a computer or website. Examples include screen readers, screen magnifiers, voice control, and switch devices. A site that is built well works with these tools, so people can read, move around, and fill in forms. Read more at [W3C: Tools and Techniques](https://www.w3.org/WAI/people-use-web/tools-techniques/).

- See also: [Accessibility](#accessibility)
{{< /haz_do >}}

{{< haz_do add="details" summary="Atomic Design" id="atomic-design" >}}
A design methodology created by Brad Frost ([https://atomicdesign.bradfrost.com](https://atomicdesign.bradfrost.com/)). User Interfaces ([UI](#user-interface)) are built from small parts (atoms) that combine into larger parts (molecules, organisms) and, finally, pages. HAZ is inspired by Atomic Design, although HAZ does not claim to be an Atomic Design purist.

- See also: [Atomics](#atomics)
{{< /haz_do >}}

{{< haz_do add="details" summary="Atomics" id="atomics" >}}
An HAZ-centric term, an abbreviated reference to [Atomic Design](#atomic-design). HAZ Atomics are reusable building blocks. Small, basic Atomics are used to build larger, more complex Atomics, all the way up to an entire page.

- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)
{{< /haz_do >}}

{{< haz_do add="details" summary="Build Process" id="build-process" >}}
The step where Hugo combines [HAZ Core](#haz-core), [HAZ Child](#haz-child), and [HAZ Content](#haz-content) into the finished website. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/commands/hugo/).

- See also: [Hugo Modules](#hugo-modules)
{{< /haz_do >}}

{{< haz_do add="details" summary="Content Management System (CMS)" id="content-management-system" >}}
Software used to create, edit, and organize a website’s content, typically maintained via a database instead of hand-written files. WordPress is a well-known CMS. HAZ uses “CMS” more narrowly: structured data such as FAQ entries, kept in [YAML](#yaml) files rather than a database. Read more on Wikipedia: [Content management system](https://en.wikipedia.org/wiki/Content_management_system).

- See also: [HAZ Content](#haz-content)
{{< /haz_do >}}

{{< haz_do add="details" summary="Don’t Repeat Yourself (DRY)" id="dont-repeat-yourself" >}}
In software development, the principle that identical sub-sections of code should be consolidated into a single [Source of Truth (SOT)](#source-of-truth) and be made available to any potential consumers of the service it provides. In layperson's terms, DRY is similar to a form letter. You use a form letter because you don't want to do the same thing in perhaps lightly different ways, and therefore also not getting consistent results. DRY reduces redundancy and increases consistency and maintainability. Read more on Wikipedia: [Don't repeat yourself](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

- See also: [Atomics](#atomics), [Single Responsibility Principle (SRP)](#single-responsibility-principle)
{{< /haz_do >}}

{{< haz_do add="details" summary="Folder Atomics" id="folder-atomics" >}}
An HAZ-centric term for a special type of [Atomic](#atomics). A good analogy - as mentioned in [Don't Repeat Yourself (DRY)](#dont-repeat-yourself) - is that a Folder Atomic is like a form letter. The `index.html` in the folder is the letter, and [presets](#presets) are the settings that are injected into the `index.html` to complete the letter. With this architecture, HAZ allows a Folder Atomic `index.html` to have different versions, while HAZ stays DRY. The presets can live in [HAZ Core](#haz-core) in the same folder as the `index.html`, or in the [HAZ Child](#haz-child). In either case, the [sysManifest](#sysmanifest) tells the [build process](#build-process) which preset to use.
{{< /haz_do >}}

{{< haz_do add="details" summary="Front Matter" id="front-matter" >}}
A Hugo feature that lets each page have its own settings. The front matter sits in a block at the very top of the page's file, above the content. Front matter allows you to tell Hugo particular things about the page, such as the page `<title>`, the publish date, or the author. HAZ uses the file format [YAML](#yaml) for front matter. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/content-management/front-matter/).

- See also: [Presets](#presets)
{{< /haz_do >}}

{{< haz_do add="details" summary="Generative Engine Optimization (GEO)" id="generative-engine-optimization" >}}
Getting a brand or page mentioned or cited when AI tools such as ChatGPT, Perplexity, or Google AI Overviews generate an answer to a query. Many GEO concepts and practices build on those established by [Search Engine Optimization (SEO)](#search-engine-optimization).

- See also: [Answer Engine Optimization (AEO)](#answer-engine-optimization)
{{< /haz_do >}}

{{< haz_do add="details" summary="HAZ Child" id="haz-child" >}}
Often referred to as The Child or simply Child. An HAZ concept, similar to a WordPress [child theme](https://developer.wordpress.org/themes/advanced-topics/child-themes/). The Child is your site’s customized presentation layer ([hugo.yaml](#hugo-yaml), [sysManifest](#sysmanifest), unique CSS, custom [Atomics](#atomics), etc.) that - along with your [HAZ Content](#haz-content) - sits on top of a shared foundation (i.e., [HAZ Core](#haz-core)). These three silos - HAZ Child, HAZ Core and HAZ Content; each a [Hugo module](#hugo-modules) - are combined during the Hugo [build process](#build-process) to produce your website.
{{< /haz_do >}}

{{< haz_do add="details" summary="HAZ Content" id="haz-content" >}}
The pages, posts, [presets](#presets), and [CMS](#content-management-system) data of a site, kept in their own [repo](#repo) and imported by the [HAZ Child](#haz-child) as a [Hugo Module](#hugo-modules) during the [build process](#build-process).

- See also: [HAZ Core](#haz-core)
{{< /haz_do >}}

{{< haz_do add="details" summary="HAZ Core" id="haz-core" >}}
The foundation of HAZ: shared [Atomics](#atomics), [helpers](#helpers), [shortcodes](#shortcode), and base CSS, shipped as a [Hugo Module](#hugo-modules). The [HAZ Child](#haz-child) imports it.

- See also: [HAZ Content](#haz-content)
{{< /haz_do >}}

{{< haz_do add="details" summary="Helpers" id="helpers" >}}
In software development, small reusable pieces of code that do one common - albeit routine - job in order to eliminate duplication, confusion, and sprawl. Helpers are sometimes called utilities. HAZ offers CSS helpers (utility classes) and HTML helpers ([partials](#partials)). The latter are prefixed with `fn_` which is shorthand for function.

- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself), [Specialized Functions](#specialized-functions)
{{< /haz_do >}}

{{< haz_do add="details" summary="Hugo" id="hugo" >}}
A [static site generator](#static-site-generator) written in the programming language Go that debuted in 2013. [Hugo Agent Zero](#hugo-agent-zero) is a Hugo theme. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io).

- See also: [Build Process](#build-process), [Hugo Modules](#hugo-modules)
{{< /haz_do >}}

{{< haz_do add="details" summary="Hugo Agent Zero (HAZ)" id="hugo-agent-zero" >}}
A forward-thinking [Hugo](#hugo) theme that identifies as a "theme-work" (i.e., part theme, part framework). HAZ is used to build modern [responsive](#responsive-web-design), [performance-focused](#web-performance-optimization), [accessible-minded](#accessibility), content-centric websites. HAZ's target market is client-focused freelancers and agencies.
{{< /haz_do >}}

{{< haz_do add="details" summary="Hugo Modules" id="hugo-modules" >}}
A Hugo feature that allows a primary project to be built from multiple sub-projects. HAZ exists as three Hugo Modules: [HAZ Core](#haz-core), the [HAZ Child](#haz-child), and [HAZ Content](#haz-content). Read more about modules in the Hugo docs: [Hugo Modules](https://gohugo.io/hugo-modules/).

- See also: [HAZ Core](#haz-core), [HAZ Child](#haz-child), [HAZ Content](#haz-content)
{{< /haz_do >}}

{{< haz_do add="details" summary="hugo.yaml" id="hugo-yaml" >}}
Hugo’s main settings file for a site. The `hugo.yaml` holds site-wide settings such as the site name, the public web address, menus, and taxonomies. HAZ uses the [YAML](#yaml) file format, while other Hugo themes might use .json or TOML. HAZ keeps `hugo.yaml` in the [HAZ Child](#haz-child). Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/configuration/).
{{< /haz_do >}}

{{< haz_do add="details" summary="Mobile-first" id="mobile-first" >}}
As the majority of internet usage shifted from desktop to mobile, the idea of mobile-first - popularized by Luke Wroblewski ([https://www.lukew.com/ff/933/mobile-first](https://www.lukew.com/ff/933/mobile-first)) - was born. It prioritizes the design and development of the phone and tablet experience (over the desktop experience). Mobile-first acknowledges that building such experiences can be more challenging due to less screen space, often slower connection speeds, and users' context.

- See also: [Responsive Web Design (RWD)](#responsive-web-design)
{{< /haz_do >}}

{{< haz_do add="details" summary="Page Method" id="page-method" >}}
A Hugo term for a piece of information about the current page, such as its title (`.Title`) or its web address (`.Permalink`). Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/methods/page/).
{{< /haz_do >}}

{{< haz_do add="details" summary="Partials" id="partials" >}}
A Hugo term for a reusable piece of a template, such as a header or a footer, kept in its own file and included where it is needed. A partial is usually of file type `.html`. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/templates/types/#partial).
{{< /haz_do >}}

{{< haz_do add="details" summary="Presets" id="presets" >}}
An HAZ-centric term. A [YAML](#yaml) file of settings that configures a [Folder Atomic](#folder-atomics) in a particular way. Presets allow a Folder Atomic to be reused in different ways without repeating the code (in the folder's `index.html`). One Folder Atomic + many Presets = [DRY (Don't Repeat Yourself)](#dont-repeat-yourself).
{{< /haz_do >}}

{{< haz_do add="details" summary="Repository (Repo)" id="repo" >}}
A stored copy of a project’s files, plus the history of changes, maintained by a [version control system](#version-control-system). People usually just say repo, not repository. The HAZ architecture maintains [HAZ Core](#haz-core), [HAZ Child](#haz-child), and [HAZ Content](#haz-content) in separate repos. Read more on Wikipedia: [Repository (version control)](https://en.wikipedia.org/wiki/Repository_(version_control)).

- See also: [Hugo Modules](#hugo-modules)
{{< /haz_do >}}

{{< haz_do add="details" summary="Responsive Web Design (RWD)" id="responsive-web-design" >}}
Designing a website so it works well on different screen sizes, from a phone to a desktop. The layout, images, and text adjust to the space available, so people do not have to pinch and zoom to read the page. Read more on Wikipedia: [Responsive web design](https://en.wikipedia.org/wiki/Responsive_web_design).

- See also: [Accessibility](#accessibility), [Mobile-first](#mobile-first)
{{< /haz_do >}}

{{< haz_do add="details" summary="Search Engine Optimization (SEO)" id="search-engine-optimization" >}}
A speciality within web development for making a website easier for search engines such as DuckDuckGo and Google to find, understand, and rank. With the advent of AI, SEO has spawned related offshoots including [Answer Engine Optimization (AEO)](#answer-engine-optimization) and [Generative Engine Optimization (GEO)](#generative-engine-optimization). HAZ ships the usual head tags (title, description, Open Graph, and the like). Read more on Wikipedia: [Search Engine Optimization](https://en.wikipedia.org/wiki/Search_engine_optimization).

- See also: [Web Performance Optimization (WPO)](#web-performance-optimization)
{{< /haz_do >}}

{{< haz_do add="details" summary="Shortcode" id="shortcode" >}}
A Hugo term for a short "code" typed in a page’s content, and that code is replaced with something more elaborate during the [build process](#build-process). For example, HAZ ships with the `haz_img` shortcode; `{{</* haz_img name="full_widescreen" */>}}<img src="photo.jpg" alt="…">{{</* /haz_img */>}}` would yield a proper [Responsive Web Design (RWD)](#responsive-web-design) `<img>` tag. Read more in the Hugo docs: [GoHugo.io](https://gohugo.io/content-management/shortcodes/).
{{< /haz_do >}}

{{< haz_do add="details" summary="Single Responsibility Principle (SRP)" id="single-responsibility-principle" >}}
In software development, the idea that a function should do one duty and only one duty. Functions should not multi-task, so to speak. See [Wikipedia: Single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle).

- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)
{{< /haz_do >}}

{{< haz_do add="details" summary="Source of Truth (SOT)" id="source-of-truth" >}}
The single place a fact, snippet, or value lives. All other "consumers" read from that source instead of keeping their own copy - which add friction to updating if that value changes. Making a single update to the SOT ensures that every consumer remains consistent and in sync.

- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)
{{< /haz_do >}}

{{< haz_do add="details" summary="Specialized Functions" id="specialized-functions" >}}
An HAZ-centric term. They are similar to `.html` [helpers](#helpers) in that both are [partials](#partials) prefixed with `fn_` (i.e., for function). In the context of HAZ, helpers denote functions used across the project; while Specialized Functions are crafted for silos within HAZ, so to speak. In either case, the goal is to follow the [Single Responsibility Principle (SRP)](#single-responsibility-principle).

- See also: [Don't Repeat Yourself (DRY)](#dont-repeat-yourself)
{{< /haz_do >}}

{{< haz_do add="details" summary="Static Site Generator (SSG)" id="static-site-generator" >}}
A back-to-basics movement in web development toward building websites without a database. Instead of managing pages in a [Content Management System (CMS)](#content-management-system) such as WordPress, a static site generator keeps content in files (Markdown `.md`, HTML, and sometimes JSON or [YAML](#yaml)), and then uses a [build process](#build-process) to turn those files into a finished site. Since the pages aren't created / recreated on the fly, they are said to be static. The idea is that you do not need a CMS to have a website. [Hugo](#hugo) is a static site generator. Read more on Wikipedia: [Static site generator](https://en.wikipedia.org/wiki/Static_site_generator).
{{< /haz_do >}}

{{< haz_do add="details" summary="sysManifest" id="sysmanifest" >}}
The backbone of the Hugo Agent Zero architecture; found in the [HAZ Child](#haz-child), it's a tree of settings defining the [Atomics](#atomics), and other settings used to build a HAZ-based website.

- See also: [Atomics](#atomics)
{{< /haz_do >}}

{{< haz_do add="details" summary="User Interface (UI)" id="user-interface" >}}
The part of a website that people see and use: layout, text, images, buttons, and navigation. HAZ builds the UI from Atomics. See also: [Atomics](#atomics), [Atomic Design](#atomic-design).
{{< /haz_do >}}

{{< haz_do add="details" summary="Version Control System" id="version-control-system" >}}
Software used to manage the creation and maintenance of software, mainly focused on keeping an organized history of changes to a project’s files. [Git (on Wikipedia)](https://en.wikipedia.org/wiki/Git) is the version control system most teams use today; [GitHub](https://github.com/hugo-agent-zero/hugo-agent-zero) is a common place to host Git [repos](#repo). Currently, HAZ requires using GitHub for repos, modules, and Pages. Read more on Wikipedia: [Version control](https://en.wikipedia.org/wiki/Version_control).
{{< /haz_do >}}

{{< haz_do add="details" summary="Web Performance Optimization (WPO)" id="web-performance-optimization" >}}
A speciality within web development for making a website load and respond as quickly as possible. In practice this includes things such as smaller files, fewer network requests, optimized images, and `<img>` tags crafted to best match the visitor's screen. Faster pages are easier to use, especially on phones and slower connections. Read more on Wikipedia: [Web Performance](https://en.wikipedia.org/wiki/Web_performance).

- See also: [Responsive Web Design (RWD)](#responsive-web-design)
{{< /haz_do >}}

{{< haz_do add="details" summary="YAML" id="yaml" >}}
An industry standard for storing structured data, similar to JSON and others. HAZ prefers `.yaml` simply because it naturally supports commenting without compromising the data. Read more on Wikipedia: [YAML](https://en.wikipedia.org/wiki/YAML).

- See also: [Content Management System (CMS)](#content-management-system), [Front Matter](#front-matter), [hugo.yaml](#hugo-yaml), [Presets](#presets)
{{< /haz_do >}}
