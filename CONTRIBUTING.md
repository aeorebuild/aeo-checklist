# Contributing

Thanks for considering a contribution to `aeo-checklist`.

## Adding a criterion

1. Open an issue describing the criterion, its category, and its rationale.
2. Wait for a maintainer tag `approved-spec`.
3. Submit a PR updating `checklist.json` with the new entry following the existing schema:

```json
{
  "id": "category.kebab-case-id",
  "category": "content | entity | structured_data | geo | semantic | trust | technical | ux | freshness | media | citation_ia | llm_discovery",
  "name": "Human-readable name",
  "weight": 1-10,
  "description": "What the criterion checks (1-2 sentences).",
  "how_to_validate": "A reproducible check — shell command, API call, or manual step.",
  "passes_when": "A clear threshold.",
  "why_it_matters": "Why it affects citation probability (evidence-based if possible)."
}
```

4. Include a realistic validation example in your PR description.

## Proposing a weight change

Weights shape the overall scoring. Changes require:

- Empirical justification (e.g., "our dataset shows criterion X has a 0.7 correlation with citation rate vs 0.3 in the current weight spec")
- Updated docs/scoring.md
- Backward compatibility considerations (users relying on old scores)

## Reporting an issue

- Broken validation? File an issue with the site URL + expected vs observed.
- Wrong weight? File a proposal with supporting data (AI platform citation benchmark).
- Methodology disagreement? Open a Discussion (not an Issue) first.

## Code of conduct

Be technical, be specific, skip the adjectives.

No "this is awesome / game-changing / revolutionary" — we measure things, we don't sell them.
