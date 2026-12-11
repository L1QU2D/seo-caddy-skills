# SEO Caddy

Three Claude skills that audit a page the way Google's own guidance does.

| Skill | What it does | Output |
|---|---|---|
| `eeat-check` | Scores a page on Experience, Expertise, Authoritativeness, Trust and people-first content, plus a Search Essentials checklist | E-E-A-T score /100, red flags, evidence, numbered fixes |
| `serp-gap` | Picks the page's target keyword, reads the top 3 comparable Google results and compares them with the page | SERP match /100, side-by-side table, content gaps, quick wins |
| `query-fanout` | Predicts the sub-queries AI Mode and AI Overviews fan the keyword out into and checks which ones the page answers | Coverage score /100, query table, follow-ups, fixes |

All three score 0–100, higher is better, with the same bands: 80–100 Strong, 60–79 Good, 40–59 Needs work, 0–39 Weak. They're audit scores based on Google's published guidance, not Google's own scores or ranking predictions.

For a full page tune-up, run them in this order: `serp-gap` → `query-fanout` → `eeat-check`.

Every rule comes from Google Search Central or the Search Quality Rater Guidelines, not from SEO blogs. The E-E-A-T rule set ships with the plugin (`plugins/seo-caddy/skills/eeat-check/references/google-quality-rules.json`) with the Google source for each rule. `docs/RULES-CHANGELOG.md` records every change to it. `docs/SOURCES.md` links each Google page the rules cite.

## Install

In Claude Code:

```
/plugin install seo-caddy --marketplace L1QU2D/seo-caddy-skills
```

On Claude Code versions before 2.1.275, add the marketplace first:

```
/plugin marketplace add L1QU2D/seo-caddy-skills
/plugin install seo-caddy@seo-caddy
```

Then ask something like "run an E-E-A-T check on https://example.com/page" or "why do the top 3 outrank this page?".

## Data sources

The skills work with nothing but web access. They get more accurate with data connected, and use whatever is available:

- **Google Search Console** (connector, API or export): real queries for keyword choice and fan-out
- **An SEO data tool** (DataForSEO, Ahrefs, Semrush, OpenSEO…): localised SERPs, People also ask, keyword volume and difficulty

Without them, the skills fall back to web search and tell you which parts are estimates.

## What the skills won't do

- Invent experience, credentials or test results for your page
- Copy or closely paraphrase competitor text
- Recommend `llms.txt`, "chunking for AI" or AI-only rewrites, which Google says it doesn't use

## Updating the rules

The rule set has a `lastReviewed` date. When it is more than 90 days old, `eeat-check` checks Google's documentation changelog, the Search Status Dashboard and the Search Central blog before scoring, and lists anything that changed in its report. The bundled file is updated in this repo; issues and PRs with a Google source are welcome.

## Privacy

SEO Caddy collects nothing. The skills run inside your own Claude session and keep no data. They fetch the public web pages you ask them to audit, and use Search Console or SEO data tools only if you have connected them yourself. Nothing is sent to SEO Caddy or to anyone else.

## Support

Questions and bug reports: [open an issue](https://github.com/L1QU2D/seo-caddy-skills/issues).

## License

MIT
