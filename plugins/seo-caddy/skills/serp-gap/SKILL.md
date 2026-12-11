---
name: serp-gap
description: Pick a page's target keyword, fetch the top 3 comparable Google results, compare them with the page and list what to change to match or beat them. Use when the user asks why competitors outrank a page, wants a competitor or SERP comparison, a content gap analysis, or is refreshing a page.
---

# Top-3 SERP gap

Find the best keyword for a page, read the three best-ranking comparable pages on Google, compare them with the page, and list what to change so it matches or beats them. The result is a gap score, a side-by-side table and a list of content gaps and quick wins.

Part of SEO Caddy, together with `eeat-check` (quality scoring) and `query-fanout` (AI Mode / AI Overviews coverage). Run this one first in a full tune-up: `query-fanout` reuses the People-also-ask questions and related searches it collects.

## Scores

All three SEO Caddy skills score from 0 to 100, higher is better, with the same bands:

| Score | Band | Meaning |
|---|---|---|
| 80–100 | Strong | On par with the best results; polish only |
| 60–79 | Good | Solid, with clear improvements available |
| 40–59 | Needs work | Real gaps that are likely holding the page back |
| 0–39 | Weak | Fix before anything else |

Always give the band next to the number, for example `72/100 (Good)`. These are audit scores based on Google's published guidance, not Google's own scores or a ranking prediction; say so if the user treats them that way.

## 1. Pick the target keyword

Use the keyword the user gives. Otherwise, in order of preference:

1. **Search Console:** the query that brought the page the most impressions over the last 90 days, if it fits the page's intent. Use this when a Search Console connector, API access or an export is available.
2. **Keyword tool:** if an SEO data tool is connected (DataForSEO, Ahrefs, Semrush, OpenSEO and the like), check 3–5 candidates built from the page's title and H1 (the head term, "best …", "how to …", "… for <audience>") and pick the best mix of search volume and achievable difficulty.
3. **No data:** take the main topic of the title and H1, tell the user it's an assumption and ask whether they'd rather target something else.

If the user keeps a keyword register for the site (for example `docs/seo/pages.json` in their repo), read it first and record the choice there. On a refresh, keep the existing keyword unless Search Console shows a clearly better one.

## 2. Get the top 3

- With a SERP tool connected, fetch the organic results for the keyword in the user's target market and language, with final URLs. Some tools (for example OpenSEO's `get_serp_results`) start the job on the first call and return results on a second call a few minutes later.
- Without one, use web search. Tell the user these results are not localised and may differ from what their market sees.
- Skip results that aren't comparable pages: video carousels, app store listings, forum threads, the user's own site, and anything that clearly answers a different intent. Take the first 3 that remain.
- Note the People-also-ask questions and related searches too. `query-fanout` uses them.

## 3. Fetch and measure each page (the user's + 3)

Fetch each page with your web-fetching tool, identifying honestly as a bot where the tool allows it. If a fetch fails or a site blocks bots, take the next result instead. Don't work around bot blocks.

Record for each:

- title, meta description, H1, the H2/H3 outline
- main-content word count (leave out nav, sidebars and footer)
- the keyword (or a close variant) in the title, H1 and meta description
- JSON-LD types; whether there's an FAQ and how many questions
- internal and external link counts; image count and how many have alt text
- topics covered (definitions, how-to steps, pricing, comparisons, pros and cons, specs, examples, history, FAQs…)
- what the searcher can do on the page right away (buy, use a tool, play, book, read the answer) without extra clicks, sign-ups or downloads

## 4. Compare and recommend

```
Top 3 for "<keyword>": 1. <domain> <url>  2. …  3. …
SERP match: <score>/100 (<band>)

| element | ours | top-3 benchmark | action |
|---|---|---|---|

Content gaps: <topic — how many of the 3 cover it — importance — how to add it in our own words>
Quick wins: …
```

### SERP match score

Score how well the page matches what the top 3 have in common:

1. List the **benchmark items**: every element or topic that at least 2 of the 3 results have (from the table and the content gaps), plus anything only one has that clearly serves the searcher.
2. Weight each item by how much it matters to the searcher: **high = 3, medium = 2, low = 1**.
3. Mark the page **has it (1)**, **partly (0.5)** or **missing (0)** for each item. Doing it better than the top 3 counts as has it.
4. `SERP match = Σ(weight × mark) / Σ(weight) × 100`, rounded to a whole number.

100 means the page covers everything the top 3 share; the gap is whatever is left. Say in one line which missing items cost the most points.

## Rules

- **Never copy or closely paraphrase competitor text.** Use the comparison only to decide what to cover. Write new text from the owner's own knowledge, checked against their product, data or code.
- **Match the searcher's intent, not the competitors' padding.** If the top 3 are long articles but the searcher wants to act (buy, use, play, book), keep that action first and add the missing answers briefly. Word count is a symptom, not a target.
- Keep title and meta lengths sensible: titles about 60 characters, meta descriptions about 140–155 characters.
- Rankings come from many signals beyond the page (links, brand, site history). Say so when the gap is mostly off-page, rather than recommending content changes that won't close it.
