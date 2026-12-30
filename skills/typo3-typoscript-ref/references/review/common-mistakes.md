<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Common TypoScript/TSconfig/Fluid Mistakes

## TypoScript Mistakes

### stdWrap Nesting Error

Wrong: property.stdWrap.wrap = |
Right: property.wrap = | (stdWrap properties apply directly)

### optionSplit Syntax

Wrong: wrap = <li>|</li> (same for all items)
Right: wrap = <li class="first">|</li> |*| <li>|</li> |*| <li class="last">|</li>

### Condition Syntax (v12+)

Wrong: [globalVar = GP:L=1]
Right: [siteLanguage("languageId") == 1]

### getTSFE() in Conditions (removed in v14)

Wrong: [getTSFE() && getTSFE().id == 42]
Right: [page["uid"] == 42] or [request?.getPageArguments()?.getPageId() == 42]
(getTSFE() was removed in v14 (#107473) — use page, request, site, siteLanguage)

### File Includes (v14)

Wrong: <INCLUDE_TYPOSCRIPT: source="FILE:EXT:my_ext/Configuration/TypoScript/setup.typoscript">
Right: @import 'EXT:my_ext/Configuration/TypoScript/setup.typoscript'
(INCLUDE_TYPOSCRIPT was removed in v14; deprecated since v13.4)

### Setup of an Extension Imported Without Its Constants

Wrong: `@import 'EXT:news/Configuration/TypoScript/setup.typoscript'` in the setup of a sitepackage, while nothing loads the constants of EXT:news
Symptom: the placeholder itself is in the page. EXT:news 12.3.3 on TYPO3 13.4.42 rendered `<link href="{$plugin.tx_news.settings.cssFile}" rel="stylesheet">`, a request that ends in a 404, and on article pages the same in `og:site_name` and `twitter:card`, which nobody sees in the browser
Why: TYPO3 leaves `{$name}` in the text when no constant of that name exists. The page renders without an error
Right: load both files of the extension. With site sets, name the set of the extension (`georgringer/news`) under `dependencies` in the set of the sitepackage, which brings both. Without site sets, import the constants in the constants of the sitepackage:

```typoscript
@import 'EXT:news/Configuration/TypoScript/constants.typoscript'

# The default of this constant loads the style sheet of EXT:news.
# Empty keeps a site that styles the news itself as it is.
plugin.tx_news.settings.cssFile =
```

On a running site, read the defaults first in both ways: a constant that was missing gets a value now, and a feature can switch on. With a set, the line for `cssFile` goes into `constants.typoscript` of the sitepackage's own set, which TYPO3 loads after its dependencies
Check one page of each kind (start page, list, article). The first command must succeed, the second one must print nothing:

```bash
curl -sSfL URL -o page.html && grep -c '</html>' page.html
grep -oE '\{\$[^}]+\}' page.html
```

The files alone do not prove the mistake, because a static template in a `sys_template` record can load the constants too

### userFunc Without Opt-In Registration (v14)

Problem: TypoScript/TSconfig callables (userFunc, postUserFunc, ...) are no longer executed unless explicitly registered (#108054)
Solution: Register the callable for TypoScript usage in the extension (opt-in allow-list); silent non-execution is the typical symptom

### Copy vs Reference

Wrong: lib.footer < lib.header (independent copy — changes to lib.header won't reflect)
When you want: lib.footer =< lib.header (reference — follows changes)
When to use copy: When you want to modify the copy without affecting original

### Reference Into a Path That No Longer Exists

Wrong: `10 =< tt_content.list.20.myext_pi1` after the plugin moved to a CType
Symptom: no error, no log entry — something entirely different renders
Why: `ContentObjectRenderer::mergeTSRef()` walks the path segment by segment and keeps the value of the **deepest segment that exists**, with the configuration of the full path (empty here). `tt_content.list` is `=< lib.contentElement`, so the reference silently becomes a FLUIDTEMPLATE and renders the site's default template
Solution: verify the **full** path resolves, not just its prefix — in the TypoScript Object Browser, or by grepping the registration that creates it

### RECORDS or CONTENT to Read a Field of Another Page

Wrong: `RECORDS` with `tables = pages` to print the title of another page
Symptom: an edit of the other page moves the `lastmod` of the printing page in `sitemap.xml`, although the printing page did not change
Why: `RECORDS` and `CONTENT` pass the `tstamp` of each record they render to `ContentObjectRenderer::lastChanged()`. TYPO3 stores the highest value as `pages.SYS_LASTCHANGED` of the page it renders, and EXT:seo names that value as `lastmod` (checked against 14.3.14). For the content elements of the page itself this is right
Right: a menu with this one page. It makes no such call, and it prints nothing for a hidden page. For a page without a translation it prints a title or nothing, as every menu does: the fallback of the site language, `l18n_cfg` of the page and `hidePagesIfNotTranslatedByDefault` decide

```typoscript
lib.pageTitle = HMENU
lib.pageTitle {
    special = list
    special.value.current = 1
    includeNotInMenu = 1
    1 = TMENU
    1.NO {
        stdWrap.field = title
        stdWrap.htmlSpecialChars = 1
        doNotLinkIt = 1
    }
}
```

Call it in Fluid with `{f:cObject(typoscriptObjectPath: 'lib.pageTitle', data: pageUid)}`. Leave out `htmlSpecialChars` only where the consumer encodes the value itself, for example an argument of an EXT:schema ViewHelper. Check that `pageUid` is set: with an empty value, `special = list` takes the page at `entryLevel`, by default the root page of the site

### Override Order Pitfall

Problem: TypoScript from Site Set may be overridden by sys_template records
Solution: Check sys_template include order; Site Set TypoScript loads first

### Missing stdWrap Level

Wrong: 10.wrap = <div>|</div> (may not work if 10 is a cObject)
Right: 10.stdWrap.wrap = <div>|</div>

### insertData and dataWrap on JSON

Wrong: `wrap = {"query":"{register:q}","results":[|]}` with `insertData = 1`, or the same string as `dataWrap`
Symptom: the output still sits in a `<script>` tag or a JSON response, but it is shredded — on TYPO3 14.3.7 `{"status":"ok","query":"{register:q}","results":[…]}` came out as `","results":[]}`
Why: `insertData` hands everything between `{` and `}` to `getData()`, and JSON is nothing but braces. `insertData` also runs after `wrap`, so braces added by `wrap` are affected too, and `dataWrap` runs `insertData()` on its wrap string
Right: a `###PLACEHOLDER###` in the value or wrap plus `replacement` with `replace.data = register:q`. `replacement` runs before `wrap`, so for a placeholder inside `wrap` put it under `orderedStdWrap.10.replacement` (see `recipes/ajax-endpoint.md`). The replaced value is inserted as it is: `htmlSpecialChars` keeps quotes and `<` out of it, not backslashes or line breaks, so free text belongs in a `json_encode()` call in PHP

### Meta Tag Sub-Properties in page.meta

Wrong: `page.meta.og:image:width = 1200` (also `og:image:height`, `og:image:alt`) with EXT:seo installed
Symptom: every page on which no `og:image` was added before that line renders the TYPO3 exception page instead of content
Why: `RequestHandler::generateMetaTagHtml()` passes no sub-properties, so the full key reaches `AbstractMetaTagManager::addProperty()`. EXT:seo's OpenGraph manager claims the key and accepts it only when it already holds an `og:image`; otherwise it throws `UnexpectedValueException` 1524209729 (checked against 14.3.7; observed uncaught during page generation on 14.3.5). Without EXT:seo the generic manager takes any key and nothing throws
Right: let EXT:seo emit `og:image` with its sub-properties from the page's own `og_image` field; set only top-level properties in `page.meta`

### robots From the Page Record

Problem: removing `page.meta.robots` does not remove the robots tag
Why: EXT:seo's `MetaTagGenerator` adds `robots` from the page record whenever `no_index` or `no_follow` is set
Solution: check both fields on the pages in question as well as the TypoScript

### Smoke Check That Accepts the Exception Page

Wrong: `curl -s https://example.com/ | grep -qi typo3`
Why: the debug exception handler titles its page `TYPO3 Exception`, so the grep passes a site that throws on every request
Right: require HTTP 200 and a marker from the site's own template, and fail on `TYPO3 Exception` and on the production handler's `Oops, an error occurred!`

## TSconfig Mistakes

### TCEFORM Wrong Path

Wrong: TCEFORM.tt_content.header_layout =
Right: TCEFORM.tt_content.header_layout.removeItems = 1,2
(empty assignment doesn't remove items)

### Wrong Scope

Wrong: User TSconfig for page-level settings
Right: Page TSconfig for TCEFORM, mod.*, TCEMAIN

## Fluid Mistakes

### XSS via f:format.raw

Wrong: {userInput -> f:format.raw()} in HTML output — XSS vulnerability (right in plain text output, see security.md)
Right: {userInput} (auto-escaped) or use f:sanitize.html

### f:translate Key Format

Wrong: <f:translate key="myLabel" />
Right: <f:translate key="LLL:EXT:myext/Resources/Private/Language/locallang.xlf:myLabel" />
Or: <f:translate key="myLabel" extensionName="myext" />

### Missing Required Arguments

Wrong: <f:link.typolink parameter="{data.uid}">Link</f:link.typolink>
Right: <f:link.typolink parameter="{data.header_link}">Link</f:link.typolink>

### Logic in Templates

Wrong: Complex conditions and loops in Fluid templates
Right: Move logic to DataProcessors; template only renders data

## Inheritance Pitfalls

- Site Set settings override constants but not setup
- Extension TypoScript loads before page-specific TypoScript
- TSconfig: User TSconfig can override Page TSconfig for some settings
