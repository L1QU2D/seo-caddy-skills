---
name: eeat-check
description: Score a web page against Google's E-E-A-T, people-first content and Search Essentials guidance, flag red flags, and list specific fixes. Use when the user wants a page audited for quality, asks why a page isn't ranking or lost rankings after a core update, asks whether a page is "helpful content" or AI-safe, or is refreshing a page. Works on any site and content type (articles, reviews, YMYL, affiliate, product, tool or game pages).
---

# E-E-A-T page check

Score one page against Google's quality guidance: Experience, Expertise, Authoritativeness, Trust and people-first content, plus a Search Essentials checklist. The result is a score, the evidence behind it, and a numbered list of fixes the owner can make.

Part of SEO Caddy, together with `serp-gap` (compare against the top 3 results) and `query-fanout` (AI Mode / AI Overviews coverage). For a full page tune-up, run all three.

## The rule set

The full scoring rules (score definitions, weights, red-flag system, content-type rules, spam policies, AI-features guidance and the Google sources behind each rule) are in `references/google-quality-rules.json` in this skill's folder. Read it before scoring. Every rule in it is taken from Google's own documentation or the Search Quality Rater Guidelines, never from SEO blogs. Use only those sources in this skill too.

### Check the rules are current

Read `lastReviewed` in the rules file.

- If it is less than 90 days old, use the file as it is.
- If it is older, or you have reason to think Google changed something, and you have web access, check what changed since that date before scoring:
  - Google Search Central's "Latest documentation updates" changelog (find it with a web search; re-read every page named in an entry dated after `lastReviewed`)
  - The Google Search Status Dashboard, for ranking updates
  - The Google Search Central blog
  - Whether a newer Search Quality Rater Guidelines PDF has been published
- Apply anything that changed to this audit and list it in the report. Don't edit the bundled file. If the user keeps their own copy of the rules (for example `docs/seo/google-quality-rules.json` in their repo), offer to update that copy, set its `lastReviewed` to today and add a changelog line (date, change, source URL).

When the page type calls for it, read the matching Google pages directly rather than relying on the summary alone (helpful content, spam policies, reviews system, structured data for the types used, JavaScript SEO, AI features, using generative AI content).

Start the report with: `Rules: reviewed <date>, <up to date | updated: short summary>`.

## Scores

All three SEO Caddy skills score from 0 to 100, higher is better, with the same bands:

| Score | Band | Meaning |
|---|---|---|
| 80–100 | Strong | On par with the best results; polish only |
| 60–79 | Good | Solid, with clear improvements available |
| 40–59 | Needs work | Real gaps that are likely holding the page back |
| 0–39 | Weak | Fix before anything else |

Always give the band next to the number, for example `72/100 (Good)`. These are audit scores based on Google's published guidance, not Google's own scores or a ranking prediction; say so if the user treats them that way.

How this skill gets to 0–100: the rules file scores each dimension 0–5 against fixed definitions (`scoreDefinitions`), because a short anchored scale is easier to judge consistently. Score on that scale, then multiply by 20 for the report: a 4 becomes 80. The overall score is the weighted formula × 20. The rules file's thresholds convert the same way (excellent ≥ 80, good ≥ 70, acceptable ≥ 60, needs improvement ≥ 40, poor ≥ 20). For YMYL pages the minimums are overall 70, Trust 80 and Expertise 60; below them the page fails whatever its overall score.

## Inputs

Ask for what's missing; the URL is the only requirement.

- **The page.** Its live URL. Fetch the page's HTML with your web-fetching tool, or open it in a browser if the page needs JavaScript to render its main text. If the user is working in the site's codebase, the built HTML for the page works too.
- **A source of truth, if one exists.** Whatever the page's claims can be checked against: the product's docs or spec, the tool's or game's code, the data behind a comparison, the author's credentials. Without one, check claims against reliable public sources and say which claims you couldn't verify.
- **Site context.** The About page, author pages, contact and privacy pages, and the pages this page links to. Fetch them; authority and trust are judged at site level as well as page level.

## Method

1. **Detect the content type** with `contentTypeDetection` in the rules file: standard informational content, review, YMYL (money, health, safety, legal, civic), affiliate, AI-generated, or an interactive page (tool, calculator, game). Each type adds requirements, and YMYL raises the thresholds. Say which type you picked and why.
2. **Score each dimension from 0 to 5**, using `scoringModel` (definitions and weights), then convert to 0–100 (× 20). Judge only what is on the page and the site, and quote the exact text you're judging.
   - **Experience:** does the text show first-hand use of the product, place, service or topic? Look for specifics only someone who did it would know: real results, photos or screenshots of their own, mistakes, how long things took, what surprised them.
   - **Expertise:** is the information accurate, complete and current? Correct terminology, no outdated facts, claims that match the source of truth. A wrong claim is a red flag.
   - **Authoritativeness:** is it clear who is behind the page and the site (author, About page, consistent brand)? Is the site a recognised source on this topic, and does the page link to its related content?
   - **Trust:** honest and accurate, with no inflated claims ("the best", "#1") without evidence, clear disclosures (affiliate links, sponsorship, AI involvement), a contact route and a privacy page, HTTPS. For YMYL, trust carries the most weight.
   - **People-first:** does it answer what the visitor came for, quickly? Would someone leave satisfied, or is it filler written around keywords? Is it written for a specific audience, and was it made primarily to help people rather than to rank?
3. **Check the red-flag system** (`redFlagSystem`) and list every red flag with its severity. A critical flag caps the overall score, as the rules file describes.
4. **Work out the overall score** with the formula in `overallScoreCalculation`, multiply by 20 and round to a whole number. Apply the YMYL minimums where they apply.

## Search Essentials checklist

Check the page against all three parts of Google Search Essentials, using the current rules. Mark each item Pass / Fail / N/A with one line of evidence.

- **Technical:** Googlebot isn't blocked (robots rules, noindex, login wall); the page returns HTTP 200; it has indexable text; the canonical is correct.
- **Spam policies:** no keyword stuffing, hidden text or links, doorway pages, scaled low-value content, sneaky redirects, cloaking, site reputation abuse or misleading functionality (`spamPolicies` in the rules file).
- **Helpful content:** written for the people who land on it first, not around keywords.
- **Title link:** unique, descriptive, and it matches a clear main heading.
- **Images:** every meaningful image has descriptive alt text and a sensible file name.
- **Links:** internal links are crawlable HTML anchor links with descriptive anchor text; outbound affiliate or sponsored links are qualified (`rel="sponsored"` / `nofollow`).
- **Video:** if the page has video, it's discoverable, with a thumbnail and title.
- **Structured data:** valid for the page type, matches the visible content, no errors. Don't recommend markup Google no longer shows (FAQ rich results are gone for most sites; check the current docs).
- **JavaScript:** the main text and links are in the rendered HTML Googlebot sees.
- **Search appearance:** meta description, snippet controls and visual elements are set on purpose.
- **AI features (AI Overviews / AI Mode):** the page is indexed and snippet-eligible (no `nosnippet` or restrictive `max-snippet`); the content is original rather than a rehash of common knowledge; it's organised with clear headings and supported by relevant images or video; no near-duplicate pages target small query variations. Don't recommend 'LLMs text' files, chunking content "for AI", or rewriting text specifically for AI systems: Google says it doesn't use or reward these (`aiFeatures` in the rules file).
- **Generative AI content:** if AI helped make the page, every factual claim was checked; titles, meta descriptions, structured data and alt text got the same review; the page adds real value and isn't one of many near-identical pages; AI-generated images carry AI metadata (IPTC `DigitalSourceType = TrainedAlgorithmicMedia`); and where automation materially shaped the content, the site says so (for example a short line on the About page on how pages are made).

## Output

Put this in the report:

```
Rules: reviewed <date>, <up to date | updated: …>
Content type: <type> (<why>)

E-E-A-T: <overall>/100 (<band>) · Trust <n> · Experience <n> · Expertise <n> · Authority <n> · People-first <n>
Red flags: <none | list with severity>
Evidence: <2–5 short quotes from the page and what each shows>

Search Essentials: <all pass | list of Fails>

Fixes:
1. <specific edit, tied to a dimension or a Search Essentials Fail, with suggested text where useful>
2. …
```

Order fixes by impact: critical red flags first, then Fails, then the lowest-scoring dimensions.

## Rules for the fixes

- **Never invent experience.** Don't suggest the page claim testing, results, credentials or history the owner doesn't have ("we tested 50 products"). Suggest what to add if it's true, and ask the user what they've actually done.
- Suggested text must be accurate and checkable against the source of truth. If you can't check a fact, say so in the fix.
- Be specific: name the section, quote what's there, give the replacement. "Add more expertise" is not a fix.
- Score what's there, not what the site probably has. If something is missing, it scores as missing.
