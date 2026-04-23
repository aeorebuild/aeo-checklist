# AEO Checklist

> 62 criteria to audit your site for citation by generative AI.

[![License: MIT](https://img.shields.io/badge/License-MIT-c8f135.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-aeorebuild.io-000?style=flat-square)](https://aeorebuild.io)
[![Twitter](https://img.shields.io/badge/twitter-%40aeorebuild-1DA1F2?style=flat-square&logo=x)](https://x.com/aeorebuild)

An open specification of the 62 criteria our platform uses to score a website's ability to be cited by ChatGPT, Claude, Gemini, Perplexity, Copilot, Grok, and Google AI Overviews.

## Why this exists

SEO practitioners measure rank. AEO practitioners measure citations.

The difference matters: a rank places a blue link; a citation places a sentence in a machine-generated answer. The signals that drive the two are overlapping but not identical.

This repo documents, publicly, what we look at when we audit a site. You can use it for:

- Self-auditing your own site
- Peer-reviewing our methodology
- Integrating checks into your own CI/CD pipeline
- Comparing our coverage with other AEO tools

## Contents

- [`checklist.json`](./checklist.json) — the 62 criteria as machine-readable JSON
- [`examples/`](./examples) — working JSON-LD templates you can copy
- [`docs/`](./docs) — category breakdown and scoring formula

## Quick start

Validate your site's JSON-LD:

```bash
curl -s https://yoursite.com | \
  grep -oE '<script type="application/ld\+json">[^<]+' | \
  sed 's/<script[^>]*>//' | \
  jq .
```

Check if AI bots are allowed in your `robots.txt`:

```bash
curl -s https://yoursite.com/robots.txt | \
  grep -iE 'GPTBot|Google-Extended|anthropic-ai|PerplexityBot|ClaudeBot|CCBot'
```

See [`checklist.json`](./checklist.json) for the 60 other checks.

## The 12 categories

| Weight | Category | What it measures |
|---|---|---|
| 18 % | `content` | Answer-first structure, depth, factual tone |
| 16 % | `entity` | Named entity recognition, disambiguation |
| 15 % | `structured_data` | JSON-LD coverage (Organization, FAQ, HowTo, Product…) |
| 14 % | `geo` | Locality signals, LocalBusiness, areaServed |
| 12 % | `semantic` | Topical clusters, internal linking, synonyms |
| 8 % | `trust` | E-E-A-T, author bios, sources cited |
| 6 % | `technical` | Core Web Vitals, indexability, sitemap |
| 4 % | `ux` | Navigation clarity, readability |
| 4 % | `freshness` | Last-modified, date visibility, update cadence |
| 3 % | `media` | Alt text, image captions, video transcripts |
| bonus | `citation_ia` | Question-based headings, comparison tables |
| bonus | `llm_discovery` | llms.txt, AI bot allowance, ai.txt |

Plus a **Brand Citability Bonus** (additive, max +20 points) when entity + content scores are strong.

See [`docs/scoring.md`](./docs/scoring.md) for the complete formula.

## Use the hosted platform

If you want the 62 checks run automatically + JSON-LD generation + citation tracking across all 7 AI engines, use the hosted version at [aeorebuild.io](https://aeorebuild.io). Free tier, no signup required to see your score.

## Contributing

Issues and pull requests welcome. See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

MIT — see [`LICENSE`](./LICENSE).

---

Maintained by [AEO Rebuild](https://aeorebuild.io) — built in Occitanie, France.
