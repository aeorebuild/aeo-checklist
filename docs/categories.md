# The 12 categories

## content (18%)

The most-weighted category. Measures how the text is structured for LLM extraction.

- **Answer-first paragraphs** — first 50 words directly answer the page's query intent.
- **Question-based H2/H3** — 30 %+ of sub-headings are phrased as questions.
- **Factual tone** — claims backed, hedged, or marked as opinion.
- **Comparison tables** — semantic tables for multi-option queries.
- **Definitions** — terms defined clearly early in content.

## entity (16%)

Can the LLM identify who the site is about?

- **Brand name in title** on homepage + top-level pages.
- **About page depth** with founder, founding date, location, mission, sameAs ≥3.
- **Person JSON-LD** for the founder/CEO.
- **Name consistency** — no ambiguous "About Us" that could refer to multiple entities.
- **Disambiguation cues** — localization (FR branch vs US branch, etc.).

## structured_data (15%)

JSON-LD coverage. If this is 0, the whole site is capped at 45/100 overall.

- Organization (homepage)
- FAQPage (≥2 content pages)
- HowTo (procedural content)
- Product (e-commerce pages)
- LocalBusiness (if applicable)
- BreadcrumbList (deep pages)
- Article (blog / editorial)

## geo (14%)

For sites with a geographic dimension.

- **LocalBusiness schema** — address, geo, openingHours.
- **areaServed** in Organization schema.
- **Language-geo mapping** — hreflang, country code in URLs.
- **Location-specific content** — city, region, postal code visible.

## semantic (12%)

Topic authority, signaled via clusters not backlinks.

- **Internal linking** — pillar pages, sibling links, ≥3 internal links per article.
- **Synonym coverage** — 5+ related terms on topic pages.
- **Entity connections** — linking to concepts, people, places, products.

## trust (8%)

E-E-A-T signals.

- **Author byline** on articles (name, link, date).
- **Sources cited** (≥2 per 1000 words).
- **Credentials** — author pages with bio, expertise, publications.
- **Editorial policy** / corrections policy visible.
- **Privacy, terms** pages present and well-structured.

## technical (6%)

Baseline crawlability.

- **Core Web Vitals** pass on mobile.
- **Sitemap XML** present.
- **Canonical** tags correct.
- **SSL / HTTPS** mandatory.
- **Indexability** (no accidental `noindex`).

## ux (4%)

User-facing quality — has marginal but real impact on LLM dwell / ingestion.

- **Navigation clarity** — max 3 clicks to any page.
- **Readability** (FKGL ≤ 12).
- **Mobile-friendly** layout.

## freshness (4%)

Recency signals.

- **Visible dates** — publication + last-modified.
- **Update cadence** — cornerstones refreshed yearly+.
- **datePublished / dateModified** in schema.

## media (3%)

- **Alt text** on meaningful images.
- **Video transcripts** (for pages with video).
- **Image captions** structured.

## citation_ia (bonus)

Emerging category that feeds the Brand Citability Bonus.

- **Question-based headings** (overlap with content category).
- **Comparison tables** (overlap).
- **Direct quotable statements** in prose.

## llm_discovery (bonus)

LLM-specific opt-ins.

- **llms.txt** at root.
- **AI bots allowed in robots.txt** (GPTBot, Google-Extended, anthropic-ai, ClaudeBot, PerplexityBot, CCBot).
- **ai.txt** at root (optional, emerging).
- **humans.txt** at root (optional, weak signal but shows care).
