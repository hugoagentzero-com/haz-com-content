---
title: Functions
layout: single
---

Hugo templates do not have traditional functions. HAZ uses [partials](/user-guide/glossary/#partial), prefixed with fn_ - to accomplish the same ends. 


{{< haz_do add="list_toc" >}}
** HAZ, for the sake of discussion and organization, has two types of functions:**
- [Helpers](#helpers) - Universal snippets created to be reused in a "don't repeat yourself" ([DRY](/user-guide/glossary/#dont-repeat-yourself)) sorta way. 
- [Specialized](#specialized) - Snippets for specific use cases created to help simplify the code by following the [Single Responsibility Principle](/user-guide/glossary/#single-responsibility-principle).

{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="helpers" >}}
## Helpers
{{< /haz_do >}}

{{< haz_do add="wrapper" tag="section" id="specialized" >}}
## Specialized
- [fn_get_page_value_from_string](/user-guide/essential_functions/fn_get_page_value_from_string/)
- [fn_page_title_prefixed](/user-guide/essential_functions/fn_page_title_prefixed/)
{{< /haz_do >}}
