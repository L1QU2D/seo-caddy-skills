---
name: query-fanout
description: Predict the sub-queries Google AI Mode and AI Overviews fan a page's target keyword out into, score how well the page answers each one, and list the gaps to fill. Use when the user wants a page to show up or get cited in AI Overviews or AI Mode, asks what questions a page should answer, wants a query fan-out or topical coverage check, or is refreshing a page.
---

# Query fan-out check

Google's AI Mode and AI Overviews split one search into several smaller searches ("query fan-out") and build the answer from the pages that cover them. This check predicts those sub-queries for a page's target keyword and tests whether the page answers each one, so you can see which parts of the topic it misses.

Part of SEO Caddy, together with `eeat-check` (quality scoring) and `serp-gap` (compare against the top 3 results). If you run `serp-gap` first, reuse its People-also-ask questions and related searches here.

## Scores

All three SEO Caddy skills score from 0 to 100, higher is better, with the same bands:

| Score | Band | Meaning |
|---|---|---|
| 80–100 | Strong | On par with the best results; polish only |
| 60–79 | Good | Solid, with clear improvements available |
| 40–59 | Needs work | Real gaps that are likely holding the page back |
| 0–39 | Weak | Fix before anything else |

Always give the band next to the number, for example `72/100 (Good)`. These are audit scores based on Google's published guidance, not Google's own scores or a ranking prediction; say so if the user treats them that way.

## Inputs

- **The page:** its live URL (or the built HTML if the user is working in the site's codebase).
- **The target keyword.** Use the one the user gives. Otherwise take it from a `serp-gap` run, or pick it the way `serp-gap` does (the page's top Search Console query, or the main topic of its title and H1), and say which you chose.

## Method

### 1. Chunk the page the way an AI reader does

From the HTML, collect:

- the primary topic (`<title>` + H1)
- each H2/H3 section with up to about 500 characters of its text
- lists with more than 2 items (up to 5 lists)
- FAQ questions and answers
- the JSON-LD `@type` values

Name the **primary topic**: the main entity of the page in relation to the keyword, in one line (for example "Standing desks for small apartments, compared by width and price").

### 2. Predict 8–12 fan-out queries

Cover each type:

- **Related:** wider context (what it is, history, other names)
- **Implicit:** needs the searcher doesn't state ("is it worth it", "how much does it cost", "do I need an account", "does it work on mobile")
- **Comparative:** alternatives and variants ("X vs Y", "best X for Z")
- **Procedural:** how-to ("how to set up X", "how to choose X", "X mistakes to avoid")
- **Refinements:** audience, budget, size, level, location, time ("X for beginners", "X under $500")

Base them on real search behaviour wherever you can, and mark each query as **observed** (seen in data) or **predicted**. Sources, in order of preference:

1. Search Console queries that already lead to this page, if a Search Console connector or export is available
2. Questions and keywords from an SEO data tool if one is connected (DataForSEO, Ahrefs, Semrush, OpenSEO and the like): People also ask, related searches, question keywords
3. A web search for the keyword: the related searches and the questions the results answer
4. Your own prediction, when none of the above is available

### 3. Score coverage

For each query: **Yes** (a chunk answers it clearly), **Partial** (it's mentioned but not answered) or **No**. Note which section answers it.

### 4. Follow-up questions

List 3–5 things a visitor would ask after reading the page. These are the next fan-out step and often the best FAQ material.

### 5. Coverage score

`(Yes + 0.5 × Partial) / total × 100`, rounded to a whole number. Count only queries that matter to the page's audience; drop any you wouldn't recommend answering.

## Output

```
Fan-out: <score>/100 (<band>) for "<keyword>" (primary topic: …)

| query | type | observed/predicted | coverage | where (section) |
|---|---|---|---|---|

Follow-ups: …

Fixes:
1. <specific edit that turns a No or Partial into a Yes: usually a new FAQ, a short section, a table, or one sentence in the summary>
2. …
```

## Rules

- Only fill gaps that matter to the people the page is for. Don't stuff the page with every query: one clear sentence or FAQ that answers a real question beats five keyword variants.
- Answers you suggest must be true and checkable. Don't make up facts to close a gap; say what information the owner needs to add.
- Don't recommend 'LLMs text' files, chunking content "for AI" or writing separate AI-only text. Google says AI features use the same signals as Search; well-organised, genuinely useful pages are what get cited.
