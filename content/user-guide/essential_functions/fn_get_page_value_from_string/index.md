---
title: fn_get_page_value_from_string
layout: single
---

## Description

Based on a string argument passed in, the function maps that string to a supported Hugo page method, and returns the value for that method. Else it returns the string that was passed in.

Used by Atomics such as [document_title_000](/user-guide/head_tags/document_title_000/) when a default is `".Title"`.

## Function 

This function accepts two arguments:
- `context` — The page the method runs against. Callers pass the current page.
- `value` — The string to resolve. A supported page method name returns that method’s value from `context`. Any other string is returned as-is.


## References

- HAZ Core: [layouts/_partials/haz/helpers/fn/fn_get_page_value_from_string.html](https://github.com/hugo-agent-zero/hugo-agent-zero-core/blob/main/layouts/_partials/haz/helpers/fn/fn_get_page_value_from_string.html)
- Hugo: [Page methods](https://gohugo.io/methods/page/)

## Using This Function

With the exception of building your own custom Atomics, you do not call this helper yourself.

Instead you need to be aware of the supported page methods (listed below) when you set a preset, page param, or sysManifest prop.

## Values and page methods

Type one of the allowed values, or an alias, as the string. The page method column is what Hugo returns.

| Page Method | Description | Values Allowed | Aliases |
| --- | --- | --- | --- |
| `Page.Title` | The current page title | `".Title"` | — |
| `Page.Permalink` | The current page absolute URL | `".Permalink"` | — |
| `Page.RelPermalink` | The current page relative URL | `".RelPermalink"` | — |
| `Page.Content` | The current page content | `".Content"` | — |
| `Page.Site.Home.RelPermalink` | The home page relative URL | `".Site.Home.RelPermalink"`, `".Home.RelPermalink"` | `"home"` |
| `Page.Site.Home.Permalink` | The home page absolute URL | `".Site.Home.Permalink"`, `".Home.Permalink"` | — |
| `Page.Date` | The page date | `".Date"` | `"date"` |
| `Page.Lastmod` | The page last modified date | `".Lastmod"` | `"lastmod"` |
| `Page.PublishDate` | The page publish date | `".PublishDate"` | `"publishdate"` |
| `Page.ExpiryDate` | The page expiry date | `".ExpiryDate"` | `"expirydate"` |

Dotted values must match exactly. Aliases match regardless of case.

## FAQ

{{< haz_do add="details" summary="What if I type a name that is not on this list?" >}}
The string is used as a literal value. For example, `title: "My Page"` stays `My Page`.
{{< /haz_do >}}

{{< haz_do add="details" summary="What if there's a Page Method I want to use but is currently not supported?" >}}
You have two options: 
- Open a GitHub Issue here: [HAZ HQ Issues - https://github.com/hugo-agent-zero/hugo-agent-zero/issues](https://github.com/hugo-agent-zero/hugo-agent-zero/issues)
- Make the update to the function yourself and submit a pull request here: [HAZ Core - https://github.com/hugo-agent-zero/hugo-agent-zero-core](https://github.com/hugo-agent-zero/hugo-agent-zero-core)
{{< /haz_do >}}
