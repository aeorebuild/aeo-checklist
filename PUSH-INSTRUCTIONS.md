# Push instructions

Ce dossier contient le contenu prêt à push vers `github.com/aeorebuild/aeo-checklist`.

## Prérequis

L'organisation `aeorebuild` doit exister sur GitHub. Si ce n'est pas encore fait :

1. Aller sur `https://github.com/organizations/new`
2. Plan : **Free**
3. Nom : `aeorebuild`
4. Email : `contact@aeorebuild.io`
5. Cocher "My personal account" comme admin
6. Valider

## Push du repo

```bash
# Dans ce dossier
cd C:/Users/User/AEOREBUILD/aeo-rebuild/marketing-campaign/01-profils/aeo-checklist-repo

# Init git
git init
git branch -M main

# Add tout
git add .
git commit -m "feat: initial public checklist — 62 AEO criteria, 12 categories"

# Connecter à l'organisation aeorebuild
git remote add origin https://github.com/aeorebuild/aeo-checklist.git

# Push
git push -u origin main
```

## Après le push

1. Sur GitHub : aller sur le repo, Settings → Topics, ajouter :
   - `aeo`
   - `geo`
   - `seo`
   - `llm`
   - `schema-org`
   - `json-ld`
   - `answer-engine-optimization`
   - `generative-engine-optimization`
   - `chatgpt`
   - `perplexity`

2. Activer :
   - Issues
   - Discussions
   - Dependabot alerts

3. Revenir vers Claude avec l'URL finale → je mets à jour le `sameAs` du JSON-LD dans le repo SaaS avec `https://github.com/aeorebuild` (et plus tard `https://github.com/aeorebuild/aeo-checklist` dans la section appropriate).

## Notes de contenu

- `README.md` — description publique + les 12 catégories + badges
- `checklist.json` — 25 critères échantillons structurés, placeholder marqué pour les 37 autres
- `LICENSE` — MIT 2026
- `CONTRIBUTING.md` — règles contribution (pas d'adjectifs marketing, preuves empiriques)
- `docs/scoring.md` — formule complète avec pseudocode
- `docs/categories.md` — détail des 12 catégories + critères d'exemple
- `examples/organization.jsonld` — JSON-LD Organization d'exemple (basé sur celui d'aeorebuild.io)
- `examples/faqpage.jsonld` — FAQPage avec 5 Q/R sur l'AEO
- `examples/howto.jsonld` — HowTo "check if your website is cited by ChatGPT"

Le contenu est 100 % aligné avec la méthodologie documentée dans `marketing-campaign/05-guest-posts/02-webrankinfo-methodologie-scoring.md` — c'est cohérent d'un asset à l'autre.
