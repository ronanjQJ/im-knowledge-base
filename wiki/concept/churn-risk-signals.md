---
type: concept
title: Churn Risk Signals
sources: [source/crm-insights]
confidence: high
last_updated: 2026-06-01
---

TLDR: 49% de la base IM est en churn risk — les signaux varient fortement par tier, industry et territory, mais le pattern commun est : GR non adopté + usage faible + marché européen = risque maximal.

## What We Know

### Pattern XL/L : usage fort ≠ satisfaction
- XL churne à 34% malgré 1 936 UGC avg et GR adoption 66%
- L churne à 32% malgré GR adoption 60%
- **Hypothèse** : pain point = reporting, workflow, scalabilité multi-brand — pas la feature manquante [Source: source/crm-insights]

### Pattern M : adoption gap
- Churn 46%, GR adoption 34% seulement
- 64% Social Posts only = cross-sell non déclenché
- **Hypothèse** : ROI GR pas clair pour mid-market, ou barrière prix/complexité [Source: source/crm-insights]

### Pattern S : structurellement instable
- Churn 73%, usage très faible (51 UGC avg)
- Ne pas over-invest en product prioritization sur ce segment [Source: source/crm-insights]

### Pattern géographique
- US churn 34% vs France 55%, Spain 64%, Italy 57%
- Usage US = 580 UGC avg vs France 189, Italy 81
- **Hypothèse** : CSM/support, localisation produit, ou maturité marché différente [Source: source/crm-insights]

### Cas particulier : Home Appliances
- Churn 11% — 5x moins que la moyenne
- GR adoption 56%, usage stable
- À investiguer : [[home-appliances-success-pattern]]

## Signaux d'alarme immédiats
- 39 comptes dormants >90j sans UGC → churn imminent
- 59 comptes jamais eu d'UGC → onboarding raté
- S-tier Spain : probablement le pire croisement risque/coût

## Open Questions
- Raisons qualitatives de churn : non disponibles dans cette source (manquant)
- ARR by CSM : non disponible — impossible de savoir si churn EU = problème CSM
- Les 11 comptes XL à risque représentent ~$1.85M ARR exposé — quels comptes exactement ?
