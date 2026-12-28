<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Trailing slashes and duplicate content

## TYPO3 accepts both forms, deliberately

`PageTypeSuffix` with `default: /` decides how TYPO3 **generates** URLs — every
link then ends in a slash. It does not decide what TYPO3 **accepts**. The core
answers both `/contact` and `/contact/` with 200, on purpose:

```php
// PageRouter::matchRequest(), both branches present in v12/v13/v14
$result = $matcher->match(rtrim($prefixedUrlPath, '/'));  // asked with /, slug without
$result = $matcher->match($prefixedUrlPath . '/');        // asked without /, slug with
```

`PageSlugCandidateProvider::getCandidateSlugsFromRoutePath()` likewise emits
`$prefix . '/'` **and** `$prefix` for every path segment. So the same page is
reachable under two URLs, and the core ships no inbound normalisation to collapse
them. Do not read a missing redirect as a misconfiguration.

```yaml
routeEnhancers:
  PageTypeSuffix:
    type: PageType
    default: /        # generation only
    index: ''
    map:
      /: 0
```

## Does the duplicate matter?

The canonical tag from EXT:seo already names one form, and Google treats the
canonical as a strong signal. But its own documentation ranks the methods by
influence and puts redirects **above** the canonical, so a site that cares about
the signal wants both. Google names 301 for this, not 307.

## Normalising inbound URLs

There is no core feature for it. `b13/slash-force` (`^11.5 || ^12.4 || ^13.4 ||
^14.3`) is the maintained option, and its ordering is the part worth copying:

```php
'after'  => ['typo3/cms-frontend/page-resolver', 'typo3/cms-frontend/page-argument-validator'],
'before' => ['typo3/cms-frontend/tsfe'],
```

Running **after** the page resolver means a path that does not resolve never
reaches the middleware and gets its 404 directly — no redirect to a URL that then
404s. Running **before** `tsfe` means the redirect short-circuits ahead of
rendering, so no page is built and a static file cache stores nothing under the
non-canonical URL (it can still *answer* it, see the next section). It reads `routeEnhancers.PageTypeSuffix.map` from the site
configuration instead of restating the rule, sends 301, and handles only GET and
HEAD.

Beware the opposite design. A middleware registered *before* the page resolver
cannot know whether the target exists, so it redirects typos, `/api/*` and the
whole `/.well-known/` namespace onto URLs that answer 404. That is survivable at
307 because clients do not cache it, and it is exactly why such a setup cannot
simply have its status raised to 301: a permanent redirect to a 404 is cached per
client and cannot be recalled. `studiomitte/redirect2trailingslash` is that
design and is capped at TYPO3 12.4.

## A full-page cache can answer before the redirect

slash-force runs inside TYPO3, so a cache that answers earlier skips it.
EXT:staticfilecache builds the name of a stored page with `trim($path, '/')`
(`IdentifierBuilder::getFilepath()`, read in 16.4.0): `/contact` and
`/contact/` share one file. Once `/contact/` is stored, `/contact` answers 200
instead of 301, on two ways:

- the web server rule that delivers the stored file without starting TYPO3,
- the fallback middleware of the extension, which is registered ahead of the
  page resolver.

The sign: a plain request gets 200, and the same request with a cookie that every
way checks gets 301. Send a GET that accepts compression, because the fallback
answers only GET and the extension stores the compressed file by default:

```bash
url=https://www.example.org/contact
curl -s --compressed -o /dev/null -w '%{http_code}\n' "$url"
curl -s --compressed -o /dev/null -w '%{http_code}\n' -H 'Cookie: staticfilecache=typo_user_logged_in' "$url"
```

These corrections are only for a site whose addresses all end with a slash
(`default: /` as shown before). A site that generates `/contact` must not get them.
Close every way that the project uses:

- **Generated PHP file** (`enableGeneratorPhp`), where the web server runs it:
  point `phpTemplateName` to an own copy of the template. `{requestUri}` holds the
  address the page was stored for. When its path ends with a slash and the path of
  the current request does not, send the 301 to it ahead of the stored headers and
  stop. Compare the paths without the query. Write the target with the host and
  the scheme of the visitor's request, also behind a TLS proxy, where the scheme is
  in the forwarded header. Then flush the static file cache, because files that are
  stored already keep the old code.
- **Stored HTML files** (`index`, `.gz`, `.br`), where a web server rule delivers
  them, on Apache also next to the PHP file: deliver them only for a URI that ends
  with a slash or whose last segment has a dot (`/sitemap.xml`). TYPO3 removes dots
  from page slugs. If a route enhancer puts a dot into the last segment of a page
  address, exempt only the file names that the project serves. Put such a rule
  into the project and never into a web server image that several projects share:
  TYPO3 generates URLs without the slash by default, and those projects would lose
  the cache.
- **Fallback middleware** (`useFallbackMiddleware`): an event listener on
  `CacheRuleFallbackEvent` calls `setSkipProcessing(true)` for a path that has
  neither the trailing slash nor a dot in its last segment, with the same exemption
  as for the stored HTML files.

Test it against a **stored** page with the request above: `/contact/` twice, then
`/contact`. On an empty cache the redirect works, and the defect stays hidden.
