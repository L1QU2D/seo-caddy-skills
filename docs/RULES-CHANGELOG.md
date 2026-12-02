# Google quality rules: changelog

This file records the changes to `plugins/seo-caddy/skills/eeat-check/references/google-quality-rules.json` from version **2.0.0** (2025-10-01, from SEO Caddy) to version **2.1.0** (2026-11-27).

Every official Google source below was fetched on 2026-11-27. Each change is backed by one of those sources, and the quotes are taken from the fetched pages. Nothing here relies on memory or third-party SEO blogs. Where a source says nothing new, the JSON was left as it was.

## Sources checked

| Source | URL | Date shown on source | Fetch |
|---|---|---|---|
| Creating helpful, reliable, people-first content | https://developers.google.com/search/docs/fundamentals/creating-helpful-content | Last updated 2026-10-05 | OK |
| Write high quality reviews | https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews | Last updated 2025-12-10 | OK |
| Search Quality Rater Guidelines (PDF) | https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf | "General Guidelines, September 11, 2025" (182 pages; HTTP Last-Modified 11 Sep 2025) | OK |
| Developer style guide: Voice and tone | https://developers.google.com/style/tone | Last updated 2026-05-27 | OK |
| Qualify your outbound links | https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links | Last updated 2025-12-10 | OK |
| Understanding page experience | https://developers.google.com/search/docs/appearance/page-experience | Last updated 2026-09-22 | OK |
| Using generative AI content | https://developers.google.com/search/docs/fundamentals/using-gen-ai-content | Last updated 2026-10-01 | OK |
| Spam policies | https://developers.google.com/search/docs/essentials/spam-policies | Last updated 2026-11-23 | OK |
| AI features and your website | https://developers.google.com/search/docs/appearance/ai-features | Last updated 2025-12-10 | OK |
| Optimizing for generative AI features | https://developers.google.com/search/docs/fundamentals/ai-optimization-guide | Last updated 2026-07-10 | OK |
| Attribution and factuality in Search gen-AI features | https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality | Last updated 2026-11-24 | OK |
| Control how your content is used for gen AI | https://developers.google.com/search/docs/fundamentals/gen-ai-controls | Last updated 2026-11-24 | OK |
| General structured data guidelines | https://developers.google.com/search/docs/appearance/structured-data/sd-policies | Last updated 2026-07-10 | OK |
| FAQPage structured data | https://developers.google.com/search/docs/appearance/structured-data/faqpage | Doc removed. It redirects to `/search/updates#removing-faq-rich-result` | OK (redirect) |
| Video SEO best practices | https://developers.google.com/search/docs/appearance/video | Last updated 2025-12-18 | OK |
| Video structured data | https://developers.google.com/search/docs/appearance/structured-data/video | Last updated 2026-09-24 | OK |
| Review snippet structured data | https://developers.google.com/search/docs/appearance/structured-data/review-snippet | Last updated 2026-09-08 | OK |
| Core Web Vitals | https://developers.google.com/search/docs/appearance/core-web-vitals | Last updated 2025-12-10 | OK |
| Mobile-first indexing best practices | https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing | Last updated 2025-12-10 | OK |
| Reviews system | https://developers.google.com/search/docs/appearance/reviews-system | Last updated 2025-12-10 | OK |
| Ranking systems guide | https://developers.google.com/search/docs/appearance/ranking-systems-guide | Last updated 2025-12-10 | OK |
| Core updates | https://developers.google.com/search/docs/appearance/core-updates | Last updated 2025-12-10 | OK |
| Spam updates | https://developers.google.com/search/docs/appearance/spam-updates | Last updated 2025-12-10 | OK |
| Our principles for ranking results | https://developers.google.com/search/docs/ranking/principles-for-ranking-results | Last updated 2026-11-24 | OK |
| Third-party SEO tools, services and advice | https://developers.google.com/search/docs/fundamentals/third-party-seo | Last updated 2026-06-05 | OK |
| Search Central documentation updates | https://developers.google.com/search/updates | Last updated 2026-11-24 | OK |
| Search Central blog (index) | https://developers.google.com/search/blog | Last updated 2026-07-16 | OK |
| Blog: Google Search's guidance about AI-generated content | https://developers.google.com/search/blog/2023/02/google-search-and-ai-content | Posted 2023-02-08 | OK |
| Blog: E-E-A-T in rater guidelines (used in the example) | https://developers.google.com/search/blog/2022/12/google-raters-guidelines-e-e-a-t | Posted 2022-12-15 | OK |
| Blog: Update on efforts to simplify the results page | https://developers.google.com/search/blog/2025/11/update-on-our-efforts | Posted 2025-11-05 | OK |
| Blog: Back button hijacking | https://developers.google.com/search/blog/2026/04/back-button-hijacking | Posted 2026-04-13 | OK |
| Blog: New resource for optimising for gen AI | https://developers.google.com/search/blog/2026/05/a-new-resource-for-optimizing | Posted 2026-05-15 | OK |
| Blog: Gen AI performance reports | https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports | Posted 2026-06-03 | OK |
| Blog: Update to the site reputation policy | https://developers.google.com/search/blog/2026/08/update-site-reputation-policy | Posted 2026-08-28 | OK |
| Blog: Shared AI training control | https://developers.google.com/search/blog/2026/10/ai-training-control | Posted 2026-10-30 | OK |
| Search Status Dashboard: ranking history | https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history | No page date. Latest entry: December 2026 core update, 24 Nov 2026 | OK |
| guidelines.raterhub.com (overview) | https://guidelines.raterhub.com/ | n/a | **Failed (HTTP 404)** |
| Search Central blog RSS feed | https://developers.google.com/search/blog/feeds/posts/default | n/a | **Failed (HTTP 404)**. The HTML blog index was used instead. |

### Notes on the sources

- **Rater guidelines.** The PDF at the official URL is still the **September 11, 2025** version. Its own "Guideline Change Log" (Appendix 2) lists these changes: September 2025, "Updated YMYL definitions" and more examples; January 2025, "Updated Page Quality Lowest and Low sections to better align with Google Search Web Spam Policies". No newer version has been published. Rule set 2.0.0 cited this PDF but did not include its YMYL categories or sections 4.6.3–4.6.6, so 2.1.0 adds them (entries 12, 17, 18 and 22).
- **AI answers in the rater guidelines.** The September 2025 PDF has **no** section on Needs Met for AI answers or AI Overviews. A text search found no "AI Overview" or "AI Mode" mentions. Nothing about this was added.
- **Rater guideline overview.** The guidelines.raterhub.com overview could not be fetched (404). The Search Central blog has no post about rater guideline updates after November 2023.
- **Unchanged sources.** The style guide tone page and the outbound-links page still work and were not moved. The old `.../write-high-quality-product-reviews` URL redirects to `.../write-high-quality-reviews`, and the old helpful-content FAQ URL redirects to the ranking systems guide.

## Changes

### 1. Version metadata and a note on weighting
- **What changed:** `metadata.version` 2.0.0 → 2.1.0. `metadata.lastUpdated` 2025-10-01 → 2026-11-27. `metadata.purpose` now says "current guidance (verified … 2026-11-27)". New keys: `metadata.changelog`, `metadata.weightingNote` and `metadata.weightingNoteSources`.
- **Why:** The weights and thresholds are SEO Caddy's own convention. Google says "E-E-A-T itself isn't a specific ranking factor" and "content doesn't necessarily have to demonstrate all of them". Google also says "Third-party tools don't have access to our internal ranking data". The note stops the scores being presented as Google scores.
- **Source:** creating-helpful-content (2026-10-05); third-party-seo (2026-06-05).

### 2. Dates on every source
- **What changed:** Every `canonicalSources.primarySources[]` entry now has `sourceLastUpdated` (the date shown on the source) and `lastVerified: "2026-11-27"`. `canonicalSources.usage` now asks for sources to be re-checked when they are older than the page being checked.
- **Why:** The task requires these dates, and they make stale sources easy to spot.
- **Source:** All the URLs in the table above, with the dates listed there.

### 3. People-first content source renamed and its coverage updated
- **What changed:** In `primarySources[0]`, `name` "People-First Content (formerly Helpful Content)" → "Creating helpful, reliable, people-first content". `covers` now lists: the self-assessment questions; main content attributes (effort, originality, talent or skill, accuracy); "Who, How, and Why"; deceptive authorship; and AI disclosure "where reasonably expected".
- **Why:** This is the page's current title. The page now has a "Main content" section listing "Effort", "Originality", "Talent or skill" and "Accuracy", and a warning against "Fabricating creator profiles".
- **Source:** https://developers.google.com/search/docs/fundamentals/creating-helpful-content (2026-10-05).

### 4. Reviews source renamed
- **What changed:** `primarySources[1].name` "High-Quality Reviews" → "Write high quality reviews". `covers` was rewritten. A `note` was added saying the old product-reviews URL redirects here.
- **Why:** This is the page's current title. The page now covers reviews of "products, services, destinations, games, movies or other topics".
- **Source:** write-high-quality-reviews (2025-12-10).

### 5. Rater guidelines source: version and coverage
- **What changed:** `primarySources[2]` gets `sourceVersion: "General Guidelines, September 11, 2025 (182 pages)"`. Its `covers` was expanded to the four YMYL categories, section 3.2 (MC quality), 3.4/3.4.1 and sections 4.6.3–4.6.7.
- **Why:** The PDF's cover date is "September 11, 2025", and these are its current section headings.
- **Source:** Rater guidelines PDF (September 11, 2025).

### 6. Gen-AI source refocused from disclosure to quality and spam
- **What changed:** In `primarySources[6]`, `name` "Using AI-Generated Content" → "Google Search's guidance on using generative AI content on your website". `covers` ["AI content disclosure", "Automation transparency", …] → ["Scaled content abuse risk…", "Manual fact-checking of all AI output, including titles, meta descriptions, structured data and alt text", "Optional context on how content was created", "Links to rater guidelines 4.6.5 and 4.6.6"].
- **Why:** The page (updated 1 Oct 2026 "with information from the Search Quality Raters guidelines") warns that generating "many pages without adding value for users may violate Google's spam policy on scaled content abuse". It also says it is "critical to manually factcheck and review all AI-generated content", including metadata. Disclosure appears only as an option: "consider adding information on how your content was created".
- **Source:** using-gen-ai-content (2026-10-01); search/updates, entry of October 1, 2026.

### 7. Page experience and outbound-link sources: coverage corrected
- **What changed:** `primarySources[5].covers` now says that Core Web Vitals are used by ranking systems, that other aspects don't directly help ranking, and that there is no single signal. `primarySources[4].covers` now says "sponsored (preferred…)" and "nofollow (still acceptable…)".
- **Why:** Page experience FAQ: "Core Web Vitals are used by our ranking systems" and "Beyond Core Web Vitals, other page experience aspects don't directly help your website rank higher". Outbound links: nofollow "is still an acceptable way to flag them, though sponsored is preferred".
- **Source:** page-experience (2026-09-22); qualify-outbound-links (2025-12-10).

### 8. Sixteen new primary sources
- **What changed:** These sources were added to `primarySources[]`: spam policies, AI features, the gen-AI optimisation guide, attribution and factuality, the general structured data guidelines, the docs changelog, Core Web Vitals, video SEO, video structured data, the reviews system, core updates, ranking principles, third-party SEO guidance, mobile-first indexing, the Search Status Dashboard, and the 2023 AI-content blog post.
- **Why:** The task requires these sources, and the new rules below cite them.
- **Source:** Each URL and date is in the table above.

### 9. Trust: factual errors, honest authorship and conflicts of interest
- **What changed:** `scoringModel.dimensions.trust.description` now says Google calls trust the most important aspect and the others contribute to it. `mustScore` gains "No easily-verified factual errors" and "Accurate, non-deceptive authorship information". `redFlags` gains "Fabricated or deceptive authorship…" and "Conflict of interest presented as an independent review".
- **Why:** Helpful content: "trust is most important. The others contribute to trust". Its self-check asks, "Does the content have any easily-verified factual errors?". It also says "Fabricating creator profiles (such as by using AI-generated headshots, made-up names, or false credentials…) is a form of deception". Rater guidelines 3.4: "The website or content creator may not be a trustworthy source if there is a clear conflict of interest".
- **Source:** creating-helpful-content (2026-10-05); Rater guidelines (Sept 11, 2025), section 3.4.

### 10. Expertise: enthusiasts, and lived experience on YMYL topics
- **What changed:** `scoringModel.dimensions.expertise.evaluateBy` gains "Not every topic needs specialised expertise: an enthusiast who demonstrably knows the topic can be enough". `ymylElevated` now has an exception, from section 3.4.1, for pages that share first-hand life experience.
- **Why:** Helpful content: "Is this content written or reviewed by an expert or enthusiast…" and "not all content requires specialized expertise". Rater guidelines 3.4.1: "Pages that share first-hand life experience on clear YMYL topics may be considered to have high E-E-A-T as long as the content is trustworthy, safe, and consistent with well-established expert consensus."
- **Source:** creating-helpful-content (2026-10-05); Rater guidelines, section 3.4.1.

### 11. People-first: Who, How and Why use Google's current questions
- **What changed:** In `scoringModel.dimensions.peoplefirstContent`, the `description` now names "Who, How, and Why" and says Why is "perhaps the most important". `evaluateWHO`, `evaluateHOW` and `evaluateWHY` were rewritten to match Google's questions. The changes: bylines "where one might be expected"; bylines that lead to more author information; no fabricated profiles; disclosure of automation "where reasonably expected"; and "useful to visitors if they come to your site directly". "Number of products tested stated" was folded into the reviews methodology item.
- **Why:** Google's Who questions are: "Is it self-evident to your visitors who authored your content?", "Do pages carry a byline, where one might be expected?" and "Do bylines lead to further information…?". On How: "AI or automation disclosures are useful for content where someone might think 'How was this created?' Consider adding these when it would be reasonably expected." On Why: "'Why' is perhaps the most important question".
- **Source:** creating-helpful-content (2026-10-05); blog 2023-02-08 (FAQ on bylines and disclosures).

### 12. People-first: full list of search engine-first warning signs
- **What changed:** `peoplefirstContent.searchEngineFirstFlags` grew from 7 items to 13. New items: content made mainly to attract search visits; readers left needing to search again; entering a niche without expertise; promising an answer that doesn't exist; adding or removing content to seem "fresh"; and separate pages for every query or fan-out variation. "Mass-produced content…" became "Lots of content on many different topics…".
- **Why:** These match Google's own "Avoid creating search engine-first content" questions, for example "Does your content promise to answer a question that actually has no answer…?". The fan-out item comes from the gen-AI optimisation guide: creating "separate content for every possible variation… (for example… fan-out queries)… primarily to manipulate rankings or generative AI responses… violates Google's scaled content abuse spam policy."
- **Source:** creating-helpful-content (2026-10-05); ai-optimization-guide (2026-07-10).

### 13. New block: main content quality
- **What changed:** New `scoringModel.mainContentQuality` block, with the four attributes (effort, originality, talent or skill, accuracy), what counts as main content (including "games"), and a `testTheFunctionality` rule.
- **Why:** Helpful content lists "Interactive features: Built-in functionality such as calculators, online tools, games" as main content. It describes effort as including "building a custom interactive map for a game", and mass AI text "without manual oversight" as "little to no effort". Rater guidelines 3.2 says: "If the page is an online game, try to play the game yourself."
- **Source:** creating-helpful-content (2026-10-05); Rater guidelines, section 3.2.

### 14. Critical red flag: "AI without disclosure" replaced by "AI without fact-checking"
- **What changed:** In `redFlagSystem.severity.critical.flags`, "AI-generated content without disclosure or human oversight" → "AI-generated or automated content published without human fact-checking and review (including titles, meta descriptions, structured data and alt text)". A missing disclosure is now a **medium** flag, and only where readers would reasonably expect one (see entry 20).
- **Why:** Google's gen-AI page does not require disclosure. It says to "consider adding information on how your content was created", and it calls fact-checking "critical": "It is critical to manually factcheck and review all AI-generated content… This review also applies to metadata like <title> elements, meta description elements, structured data, and alternate texts for images". The rater guidelines say "the use of Generative AI tools alone does not determine the level of effort or Page Quality rating."
- **Source:** using-gen-ai-content (2026-10-01); creating-helpful-content (2026-10-05); Rater guidelines, section 4.6.6.

### 15. Critical red flags: spam policies added
- **What changed:** `critical.flags` gains six spam flags: scaled content abuse; site reputation abuse; expired domain abuse; misleading functionality; malicious practices including back button hijacking; and cloaking, sneaky redirects or hidden text and links.
- **Why:** Each of these is a named Google spam policy, and "Sites that violate our policies may rank lower in results or not appear in results at all." Scaled content abuse applies "no matter how it's created". Back button hijacking became "an explicit violation of the 'malicious practices'" policy on April 13, 2026. Misleading functionality covers sites that claim "certain functionality… but intentionally leads users to deceptive ads", which matters for a games site.
- **Source:** spam-policies (2026-11-23); blog 2026-04-13 (back button hijacking); search/updates, entries of April 13 and November 23, 2026.

### 16. Critical red flag: fabricated authorship
- **What changed:** `critical.flags` gains "Fabricated or deceptive authorship (made-up names, AI-generated headshots, false credentials)".
- **Why:** "Any form of deception makes a page untrustworthy to both users and our automated quality systems, and is a signal of a low-quality page."
- **Source:** creating-helpful-content (2026-10-05).

### 17. Critical red flag: plagiarism now covers scraping
- **What changed:** "Plagiarized content" → "Plagiarized or scraped content (copied, lightly reworded, synonymized or auto-translated) without added value".
- **Why:** The scraping policy covers copying content and modifying it "only slightly (for example, by substituting synonyms or using automated techniques)". Rater guidelines 4.6.6 rates as Lowest content that is "copied, paraphrased, embedded, auto or AI generated… even if the page assigns credit".
- **Source:** spam-policies (2026-11-23); Rater guidelines, section 4.6.6.

### 18. Critical red flag: rel attribute wording
- **What changed:** "Missing affiliate rel attributes (sponsored/nofollow)" → "Missing rel attributes on paid or affiliate links (rel=\"sponsored\" preferred; rel=\"nofollow\" still acceptable)".
- **Why:** Outbound links: nofollow "is still an acceptable way to flag them, though sponsored is preferred." Link spam policy: paid links are fine "as long as they are qualified with a rel="nofollow" or rel="sponsored" attribute".
- **Source:** qualify-outbound-links (2025-12-10); spam-policies (2026-11-23).

### 19. New high-severity red flags
- **What changed:** `redFlagSystem.severity.high.flags` gains four flags: near-duplicate pages for query or fan-out variations; structured data that doesn't match visible content or is misleading; fake or undisclosed incentivized reviews; and main content mostly copied, paraphrased or auto-generated with little value (rater guidelines 4.6.6).
- **Why:** The fan-out warning comes from the gen-AI optimisation guide, and doorway abuse covers "substantially similar pages". Structured data guidelines: "Don't mark up content that is not visible to readers" and "a structured data manual action means that a page loses eligibility for appearance as a rich result". Review snippet guidelines, added July 24, 2026: "Don't include fake or undisclosed incentivized reviews". Rater guidelines 4.6.6 defines Lowest for low-effort main content.
- **Source:** ai-optimization-guide (2026-07-10); spam-policies (2026-11-23); sd-policies (2026-07-10); review-snippet (2026-09-08); search/updates, entry of July 24, 2026; Rater guidelines, section 4.6.6.

### 20. Medium red flags: Core Web Vitals thresholds, AI context and page dates
- **What changed:** In `medium.flags`, "Slow page load (CWV issues)" → "Poor Core Web Vitals (LCP over 2.5 s, INP over 200 ms, CLS over 0.1)". Two flags were added: "No context on how automated or AI content was made, where readers would reasonably ask…" and "Page date changed without a substantial content change". A new `redFlagSystem.sources` list cites these pages.
- **Why:** The thresholds come from the Core Web Vitals page. The disclosure wording comes from the helpful content and gen-AI pages. On dates, the attribution page says "Avoid changing a page's date unless the content has substantially changed", and helpful content asks "Are you changing the date of pages to make them seem fresh…?".
- **Source:** core-web-vitals (2025-12-10); creating-helpful-content (2026-10-05); gen-ai-attribution-factuality (2026-11-24).

### 21. Reviews: SHOULD instead of MUST, and what isn't a review
- **What changed:** In `contentTypeDetection.reviewContent.additionalRequirements`, the 7 "MUST" items became "SHOULD" items. The one exception: "For 'best' claims, MUST give first-hand supporting evidence". New keys: `requirementsNote`, `notAReview` and `reviewsSystemSource`. The "Media reviews (book, movie, game)" trigger now says the review must be "standalone recommendation, opinion or analysis".
- **Why:** Google presents these as best practices, "following as many of the above best practices as you are able", and says to "focus on the quality and originality of your reviews, not the length". The reviews system "is designed to evaluate… first-party standalone content written with the purpose of providing a recommendation, giving an opinion, or providing analysis. It does not evaluate third-party reviews". A page that hosts the game itself is therefore not a review.
- **Source:** write-high-quality-reviews (2025-12-10); reviews-system (2025-12-10).

### 22. YMYL: definition and categories match the rater guidelines
- **What changed:** New `contentTypeDetection.ymylContent.definition`, `categories` (Health or Safety; Financial Security; Government, Civics & Society; Other) and `source`. The `triggers` list now includes online safety, public institutions and topics that are harmful in themselves. The requirement "MUST demonstrate professional expertise (not enthusiast)" → information or advice must come from a high level of expertise, while life-experience pages can qualify. Added "Accuracy MUST be consistent with well-established expert consensus".
- **Why:** Rater guidelines 2.3 (YMYL definitions updated September 2025) lists the four harm types and says "for a specific topic to be YMYL, the topic itself must potentially impact people's health, financial stability, or safety…". Section 3.4.1 allows first-hand experience. Section 3.2 says YMYL accuracy must be "consistent with well-established expert consensus".
- **Source:** Rater guidelines (Sept 11, 2025), sections 2.3, 3.2 and 3.4.1, plus Appendix 2 change log.

### 23. AI-generated content: requirements match Google's page
- **What changed:** `contentTypeDetection.aiGeneratedContent.additionalRequirements` was replaced. Old: "SHOULD disclose AI assistance if substantial", "MUST have human oversight…" and similar. New: MUST fact-check, including metadata; MUST meet Search Essentials and the spam policies; MUST add value (scaled content abuse); MUST NOT invent authorship; CONSIDER adding context, which is recommended but not mandatory; don't list AI as the author. One trigger was added (the "As an AI language model" phrasing), plus a `note` that AI use alone doesn't set the quality rating.
- **Why:** Gen-AI page: "make sure your work meets the standards of the Search Essentials and our spam policies", along with the fact-check rule. 2023 blog FAQ: "Giving AI an author byline is probably not the best way to follow our recommendation". Rater guidelines 4.6.6: "Generative AI tools may be used for high quality and low quality content creation". Section 4.6.7 lists words like "As an AI language model" as a sign of paraphrased content.
- **Source:** using-gen-ai-content (2026-10-01); blog 2023-02-08; Rater guidelines, sections 4.6.6 and 4.6.7.

### 24. New content type: interactive game page
- **What changed:** New `contentTypeDetection.interactiveGamePage` entry, with triggers, requirements and sources. The game must work as the text describes, the text must not claim missing features, effort can show in the game and in game-specific tips, titles must not exaggerate, and the page is not treated as a review or as YMYL by default.
- **Why:** Helpful content counts games as main content and asks whether the title avoids "exaggerating". The rater guidelines tell raters to play the game. The spam policies define misleading functionality.
- **Source:** creating-helpful-content (2026-10-05); Rater guidelines, section 3.2; spam-policies (2026-11-23).

### 25. Outbound links: what sponsored and nofollow are for
- **What changed:** `technicalSEOChecks.outboundLinkQualification.relAttributes.sponsored.use` and `.nofollow.use` were reworded to Google's current definitions (sponsored is preferred; nofollow is for when other values don't apply).
- **Why:** "Mark links that are advertisements or paid placements… with the sponsored value." Nofollow is for when "other values don't apply, and you'd rather Google not associate your site with, or crawl the linked page from, your site."
- **Source:** qualify-outbound-links (2025-12-10).

### 26. Core Web Vitals: FID replaced by INP
- **What changed:** In `technicalSEOChecks.pageExperience.coreWebVitals.metrics`, "First Input Delay (FID) / Interaction to Next Paint (INP)" → "Interaction to Next Paint (INP)… under 200 ms". The LCP (2.5 s) and CLS (0.1) thresholds were added. `weight` "NOT a heavy ranking factor…" → Google's wording (used by ranking systems, no guarantee of top rankings, a perfect score isn't the best use of time). `source` now points to the Core Web Vitals page, and `relatedSource` was added.
- **Why:** The Core Web Vitals page lists only LCP, INP and CLS: "strive to have an INP of less than 200 milliseconds". FID is not mentioned. The page experience FAQ says getting good results "doesn't guarantee that your pages will rank at the top" and "trying to get a perfect score just for SEO reasons may not be the best use of your time".
- **Source:** core-web-vitals (2025-12-10); page-experience (2026-09-22).

### 27. Mobile usability source, and telling main content apart
- **What changed:** `pageExperience.mobileUsability.severity` now cites mobile-first indexing directly, and a `source` was added. New `pageExperience.mainContentDistinguishable` check (MEDIUM).
- **Why:** "Google uses the mobile version of a site's content… for indexing and ranking." The page experience self-check asks: "Is your page designed so visitors can easily distinguish the main content from other content on your page?"
- **Source:** mobile-sites-mobile-first-indexing (2025-12-10); page-experience (2026-09-22).

### 28. AI transparency is a recommendation, not a rule
- **What changed:** `technicalSEOChecks.aiAutomationTransparency.requirement` "Be transparent about AI/automation…" → "Give readers context… where they would reasonably ask… Google recommends this; it is not a mandatory disclosure rule." `discloseWhen`, `notRequired`, `bestPractice` and `sources` were updated. "Add structure to original content" was added as a use that doesn't need disclosure.
- **Why:** Gen-AI page: "Generative AI can be particularly useful when researching a topic, and to add structure to original content" and "consider adding information on how your content was created". Helpful content: disclosures are for when "it would be reasonably expected".
- **Source:** using-gen-ai-content (2026-10-01); creating-helpful-content (2026-10-05); blog 2023-02-08.

### 29. New block: general structured data rules
- **What changed:** New `technicalSEOChecks.structuredData.general` list and `.source`.
- **Why:** The rules are: markup must match visible content; no misleading markup or impersonation; required properties; JSON-LD recommended; "Google does not guarantee that your structured data will show up"; and a manual action affects rich result eligibility but "doesn't affect how the page ranks".
- **Source:** sd-policies (2026-07-10).

### 30. FAQ rich results no longer shown
- **What changed:** New `technicalSEOChecks.structuredData.faqPage` (status, auditGuidance, source). A new agent directive says not to recommend FAQPage markup for rich results.
- **Why:** Docs changelog, May 8, 2026: "This feature will no longer appear in Google Search starting May 7, 2026." June 2026: "Removed documentation for the FAQ rich result feature… The FAQ rich result feature is no longer shown in Google Search results". The FAQPage doc URL now redirects to that changelog entry. No site type is eligible any more. On-page FAQs are still judged as content for users.
- **Source:** https://developers.google.com/search/updates (2026-11-24), entries of May 8 and June 2026; faqpage URL (redirect).

### 31. Video rules
- **What changed:** New `technicalSEOChecks.structuredData.video` covering watch pages, the required VideoObject properties (name, thumbnailUrl, uploadDate), the creator and interactionStatistic notes, and stable thumbnails.
- **Why:** "These pages aren't watch pages because the video is complementary to the rest of the content", but "a non-watch page can still be eligible to appear as a text result". The changelog of September 24, 2026 says "Added the creator property… and updated interactionStatistic". Video SEO: "use a single unique and stable thumbnail URL for each video".
- **Source:** video (2025-12-18); structured-data/video (2026-09-24); search/updates, entry of September 24, 2026.

### 32. New top-level block: spam policies
- **What changed:** New top-level `spamPolicies` block with a summary of each relevant policy. It includes the site reputation change for the EEA from August 30, 2026, back button hijacking, and the point that spam also covers attempts to manipulate generative AI responses.
- **Why:** The spam policies page now defines spam as including "attempting to manipulate generative AI responses in Google Search" (changelog, May 2026: "Clarified that our spam policies also apply to generative AI responses"). The site reputation blog post says manual actions "will have a different effect for those searching in the EEA" from August 30, 2026. Rule set 2.0.0 had no spam-policy coverage beyond keyword stuffing and affiliate links.
- **Source:** spam-policies (2026-11-23); blog 2026-08-28; search/updates, entries of May 2026 and August 28, 2026.

### 33. New top-level block: AI features
- **What changed:** New top-level `aiFeatures` block. It covers: no special optimisation; eligibility (indexed, snippet-eligible, and the Search Console gen-AI setting); what helps; what can be ignored (llms.txt, chunking, rewriting for AI, inauthentic mentions, special schema); query fan-out; sensitive topics; measurement; and controls. A new agent directive says not to recommend these AEO/GEO tactics.
- **Why:** AI features page: "There are no additional requirements to appear in AI Overviews or AI Mode, nor other special optimizations necessary" and "There's also no special schema.org structured data that you need to add." Gen-AI optimisation guide: "optimizing for generative AI search is optimizing for the search experience, and thus still SEO". It also says llms.txt files "will neither harm nor help your site's visibility… as Google Search ignores them" and that "a site must be included in Search generative AI features in Search Console". The attribution page says Google has "an even higher bar for quality for sensitive topics". The Gen AI performance reports were "rolled out… to all websites worldwide" by August 31, 2026.
- **Source:** ai-features (2025-12-10); ai-optimization-guide (2026-07-10); gen-ai-attribution-factuality (2026-11-24); gen-ai-controls (2026-11-24); blog 2026-06-03.

### 34. New block: ranking updates since 2025-10
- **What changed:** New top-level `searchUpdatesSinceLastVersion` block, with 10 ranking updates and Google's core update guidance.
- **Why:** The Status Dashboard lists these updates: the December 2025 core update; the February 2026 Discover update; the March, May and November 2026 core updates; the March, June, August and September 2026 spam updates; and the December 2026 core update, preannounced on 24 Nov 2026 ("scheduled to be released in December 2026"). The core updates page (changelog of December 9, 2025) adds that smaller core updates mean improvements can show "without having to wait for the next major core update". It also says to avoid drastic changes after small drops.
- **Source:** status.search.google.com ranking history (fetched 2026-11-27); core-updates (2025-12-10); search/updates, entry of December 9, 2025.

### 35. Agent instructions
- **What changed:** In `agentInstructions.coreDirectives`, the WEIGHT directive now notes that the weights are not Google's. Four directives were added: check the spam policies; don't recommend AEO/GEO tactics Google says to ignore; don't recommend FAQPage markup for rich results; and fact-check all AI-written text and metadata.
- **Why:** These follow from entries 1, 14, 30 and 33.
- **Source:** third-party-seo (2026-06-05); ai-optimization-guide (2026-07-10); search/updates (2026-11-24); using-gen-ai-content (2026-10-01).

### 36. Example audit: link-building advice fixed
- **What changed:** In `exampleAuditOutputs.examplePass`, the recommendation "Seek guest post opportunities on established gambling industry sites…" became "Earn recognition through genuinely useful original research… Don't buy links or place optimised-anchor guest posts". The opportunity "Build industry relationships for backlinks/recognition" became "…for genuine recognition and citations", and the matching top priority was reworded. A note was added to `aiTransparency`, and `exampleAuditOutputs.note` now says the example's subject is only an illustration of the format.
- **Why:** The link spam policy lists "links with optimized anchor text in articles, guest posts, or press releases distributed on other sites" as link spam. Pursuing guest posts "for backlinks" contradicted it. The disclosure note follows from entry 14.
- **Source:** spam-policies (2026-11-23).

### 37. Version history
- **What changed:** Added `versionHistory["2.1.0"]` with a short change list and `details: "docs/seo/RULES-CHANGELOG.md"`.
- **Why:** Required for traceability.
- **Source:** This file.

## Left unchanged

These parts of the JSON were checked and kept as they were:

- **Kept as they were:** the scoring weights and thresholds, `evidenceCapture`, `outputContract`, `auditProcess`, `usageGuidelines`, `contentTypeDetection.affiliateContent`, `technicalSEOChecks.affiliateDisclosure` and the `https` and `intrusiveInterstitials` checks. None of the fetched sources contradicts them, and the weights are SEO Caddy's own convention (see entry 1).
- **Style guide tone:** checked (2026-05-27). Its guidance (conversational, friendly, respectful, clear for a global audience) is unchanged in substance, so only its dates were added.
- **Rater guidelines on AI answers:** the September 11, 2025 PDF has no section on rating AI answers, so nothing was added.
