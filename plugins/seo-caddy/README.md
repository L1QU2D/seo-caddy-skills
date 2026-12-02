# SEO Caddy

Three skills that audit a web page the way Google's own guidance does.

- **eeat-check**: scores the page on Experience, Expertise, Authoritativeness, Trust and people-first content, runs a Search Essentials checklist, flags red flags and lists numbered fixes.
- **serp-gap**: picks the page's target keyword, reads the top 3 comparable Google results and shows the gap, content gaps and quick wins.
- **query-fanout**: predicts the sub-queries Google AI Mode and AI Overviews fan the keyword out into and checks which ones the page answers.

All three score 0–100, higher is better: 80–100 Strong, 60–79 Good, 40–59 Needs work, 0–39 Weak.

For a full tune-up, run `serp-gap`, then `query-fanout`, then `eeat-check`. Install in Claude Code:

```
/plugin install seo-caddy --marketplace L1QU2D/seo-caddy-skills
```

Then try: "Run an E-E-A-T check on https://example.com/page".

No setup needed: the skills work with web access alone. They get more accurate with Google Search Console or an SEO data tool (DataForSEO, Ahrefs, Semrush, OpenSEO) connected, and say which parts are estimates when those aren't available.

Every rule comes from Google Search Central or the Search Quality Rater Guidelines. The skills never invent experience for a page, never copy competitor text, and don't recommend llms.txt or AI-only rewrites.

MIT licensed.
