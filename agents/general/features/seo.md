# SEO

Search engine optimization: public web pages that people shall find through search engines, AI search and shared links. For applications behind a login, only *What must not be found* applies.

## Principles

1. **Useful for people first.** Search engines change their rules constantly; pages that answer a question better than others survive these changes.
2. **Technology opens the door, content decides.** Without correct technology nothing is found; technology alone brings no good place.
3. **Nobody can promise a place in the results.** The agent never does this, and never invents numbers about search volume or success.
4. The official guides are the source: [Google Search Central](https://developers.google.com/search/docs), [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a), and for other countries Yandex, Baidu, Naver. Blogs are only hints. Rules in this area age quickly (state: December 2026): check them before a larger task.

## Clarify first

- Which people search for what, in which languages and countries, and with which search engines (China: Baidu; Russia: Yandex; South Korea: Naver beside Google)?
- Which pages shall be found, which not? What shall visitors do there?
- For existing sites: which addresses bring visitors today? They must not be lost.

## Can be found and read

- **Content stands in the HTML of the first answer,** not only after scripts have run (`main/performance`, *Loading*). Many robots, above all those of AI services, do not run scripts.
- Links are real links (`<a href>`). Every important page can be reached from the start page in about three clicks and is linked from at least one other page.
- **Status codes are honest** (`main/api`, *REST*): `200` only for existing content, `404` or `410` for missing, `301` or `308` for moved for ever, `503` with `Retry-After` during maintenance. No page "not found" with `200`.
- **`robots.txt`** controls which addresses are fetched, not what is found: a forbidden page can still appear in the results. Styles and scripts are not forbidden.
- **`sitemap.xml`** contains only final addresses with `200` that shall be found, with a true `lastmod`; at most 50,000 addresses per file. It is created automatically and registered in the consoles of the search engines.
- IndexNow informs Bing, Yandex and others about changes at once; Google does not use it.
- Long lists have pages with addresses of their own. Endless scrolling alone hides the content.

## Addresses

- Short, readable, in lower case with hyphens, without session identifiers: `/garden/fruit-trees`. An address stays for ever.
- **One content, one address.** Variants (`www`, `http`, slash at the end, parameters for sorting and tracking) are redirected or name the main one by `rel="canonical"`, absolute, and also on the main page itself.
- **Moving:** a table from old to new, each with a permanent redirect directly to the matching page, never all to the start page, never in chains. Keep it for at least a year, better for ever. Compare visits and errors before and after.

## Every page

- **`<title>`:** unique, about 50 to 60 characters, the most important first, then the name of the site.
- **Description** (tag with the name `description` in the head of the page): one or two true sentences that invite to click. It influences the click, not the place. Search engines may show another text.
- One `h1` that says what the page is about, then headings as an outline (`main/accessibility`).
- Images with a describing file name and replacing text; important content never only in an image.
- **Preview when sharing:** `og:title`, `og:description`, `og:image` (1200 × 630), `og:url`, `twitter:card`.
- `lang` on `<html>`, icon, `viewport`. Content for phones is the same as for computers, because Google evaluates the version for phones.

## Content

- One page answers one question or intention completely. Several thin pages on the same subject are joined.
- **The answer comes first,** then details. Paragraphs understandable on their own, lists and tables where they fit: this also helps AI search to quote.
- Show who stands behind it: author with experience, sources, date of the last real change, contact, information about the provider. Above all for health, money and law.
- Own experience, own data, own pictures instead of repeating others.
- **Texts created by AI** are permitted if a person has checked them and they are useful. Many pages produced only for search engines are regarded as spam and can exclude the whole site.
- The words of the people, not those of the company. No repeating of keywords.
- Outdated pages are renewed, joined or removed. A new date without a real change is deception.

## Structured data

- JSON-LD with the vocabulary of [schema.org](https://schema.org/), created from the same data as the page. **Only what is visible on the page.**
- Useful kinds: `Organization`, `BreadcrumbList`, `Article`, `Product` with `Offer`, `Event`, `Recipe`, `LocalBusiness`, `VideoObject`, `JobPosting`.
- Search engines remove special displays again and again. According to several reports, Google has shown none for frequent questions (`FAQPage`) since May 2026. Check the present list before the work.
- **NEVER** invent ratings, prices, availability or authors. This is deception, and forbidden in many countries.
- Test with the *Rich Results Test* and the validator of schema.org.

## Languages and countries

- **Each language has its own address** (`/de/…`, `/fr/…`). No automatic redirect by address of the visitor or language of the browser: a proposal is sufficient, otherwise robots see only one version.
- `hreflang` in every version for all versions, including itself and `x-default`, with correct tags (`pt-BR`). They must refer to each other.
- Titles, addresses and descriptions are translated for the search habits of the country, not word by word (`main/i18n-l10n`). Unchecked machine translations are not offered to search engines.

## AI search

- The same foundations apply: content in the HTML, clear answers, honest sources. According to reports on Google's guide of 2026, no special markup is needed for its AI answers.
- **`llms.txt`** is a proposal that Google does not use according to reports. It does no harm but brings no proven benefit: only at the user's wish.
- **The user decides** which robots may use the content, separately for *search* and *training* (for example `Googlebot`, `Google-Extended`, `GPTBot`, `OAI-SearchBot`, `PerplexityBot`). Blocking for search costs visitors. Names and effects are checked in the documentation of each provider and written into the project file with the reason.
- `robots.txt` is a request that not everybody follows. Real protection: login, limits, rules at the public entry (`environment/infrastructure`).

## What must not be found

- Test and development systems stand behind a login. `noindex` or `robots.txt` alone are not sufficient.
- **To keep a page out of the results:** `noindex` as a tag or as header `X-Robots-Tag`. The page must **not** be forbidden in `robots.txt` at the same time, because the robot then never sees the `noindex`.
- `noindex` for: internal search, shopping cart, account, thank-you pages, combinations of filters without value of their own.
- Personal pages, files and shared links need rights, not only `noindex` (`security/security`). Secret addresses are **never** written into `robots.txt`, because everybody can read it.
- **Before every release, check that the `noindex` of the test system has not come along.** This is a frequent and expensive mistake.

## Speed and trust

- Core Web Vitals: `main/performance`, *Goals for the web*. They decide between equally good pages and do not replace content.
- HTTPS everywhere, no intrusive windows over the content, no hidden costs.

## Forbidden

- **NEVER:** bought links without marking (`rel="sponsored"`), hidden text, other content for robots than for people, doorway pages, copied content, invented reviews, automatic queries of search results against their terms. Links in contents by users: `rel="ugc"`.
- Advertising, links for payment and cooperation are marked as such for people too.

## Measuring

- Google Search Console, Bing Webmaster Tools and those of the other search engines belong to the owner's account. The agent gets at most the right to read.
- Watch: found and excluded pages with reasons, errors, clicks, impressions by page and question, Core Web Vitals. Statistics on visitors only by the rules of `security/privacy`.
- Effects appear after weeks or months. Change little at once and record what was changed when.

## Tests

- [ ] An automatic check for all public pages: status, one title and one `h1`, description, canonical address, `hreflang` in both directions, no unwanted `noindex`, no broken link or chain of redirects
- [ ] The page without scripts shows the main content
- [ ] Structured data is valid and corresponds to the visible content
- [ ] `robots.txt` and `sitemap.xml` are correct in production, and test systems cannot be reached
- [ ] Preview when sharing in the usual services
