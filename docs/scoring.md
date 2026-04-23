# Scoring formula

The overall score is computed in 5 steps. All weights are documented in `../checklist.json`.

## 1. Criterion scoring

Each of the 62 criteria is scored `0` to `10` by automated check (Cheerio parse + PageSpeed API + JSON-LD validator + live API calls to the 7 AI engines).

## 2. Category aggregation

For each of the 12 categories, the criteria scores are averaged weighted by their individual weights, then normalized to 0-100:

```
category_score[cat] = sum(criterion_score * criterion_weight for criterion in cat) / sum(criterion_weight for criterion in cat) * 10
```

## 3. Base score (weighted average)

10 of the 12 categories are weighted (`citation_ia` and `llm_discovery` feed into a bonus only):

| Weight | Category |
|---|---|
| 18 % | content |
| 16 % | entity |
| 15 % | structured_data |
| 14 % | geo |
| 12 % | semantic |
| 8 % | trust |
| 6 % | technical |
| 4 % | ux |
| 4 % | freshness |
| 3 % | media |

```
base_score = sum(category_score[cat] * category_weight[cat] for cat in 10_weighted_categories) / 100
```

## 4. Brand Citability Bonus (additive, max +20)

An additive bonus rewards sites with strong entity + content scores, modeling the empirical observation that brand-heavy sites get cited more even when other scores are perfectible.

```
citability_core = (category_score["entity"] + category_score["content"]) / 2

if citability_core >= 70:
  bonus = interpolate(citability_core, 70, 100, 12, 20)   # 12-20 pts
elif citability_core >= 55:
  bonus = interpolate(citability_core, 55, 70, 5, 12)     # 5-12 pts
elif citability_core >= 40:
  bonus = interpolate(citability_core, 40, 55, 0, 5)      # 0-5 pts
else:
  bonus = 0
```

### Schema penalty

A site with zero or weak structured data cannot benefit fully from the brand bonus — Schema.org is the primary ingestion channel for LLMs.

```
if category_score["structured_data"] == 0:
  bonus *= 0.25
elif category_score["structured_data"] < 30:
  bonus *= 0.5
```

### Breadth reward

Sites that are strong across many categories get a small extra reward (reflecting "complete" optimization vs lopsided).

```
strong_cats = count(cat for cat if category_score[cat] >= 60)
if strong_cats >= 6:
  bonus += 5
elif strong_cats >= 4:
  bonus += 3
```

## 5. Final clamp

```
overall_score = clamp(base_score + bonus, 0, 100)
```

## Why this formula?

The Brand Citability Bonus is the most discussion-worthy piece. Empirically, sites like established retailers or known media brands get cited more by AI assistants even when their raw on-page signals lag behind newer competitors. Modeling this as an additive bonus (with caps and penalties) captures the effect without distorting the raw score.

Critique the formula in the [`CONTRIBUTING.md`](../CONTRIBUTING.md) flow — especially the bonus coefficients if you have counter-data.

## Known limitations

1. **Dataset bias** — calibrated on a ~5,000-site French-language sample. Extrapolation to other languages/markets is tentative.
2. **Engine coverage drift** — the 7 AI engines evolve fast. Validation relies on public APIs that may change.
3. **No long-term data** — citation tracking is 6 months old max. Seasonality and re-crawl cycles need 18+ months to stabilize.
4. **Query selection bias** — we derive test queries from the site's own taxonomy. Weak taxonomy → weak queries → artificially low visibility score. Planning to normalize via competitor topic modeling.
5. **Brand Citability Bonus is a judgment call** — modeling entity-strong sites as getting extra credit is defensible but imperfect. Open to alternative models.
