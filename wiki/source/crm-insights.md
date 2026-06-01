---
type: source
title: CRM Insights — Influence Marketing V2
source_type: INTERNAL
date_added: 2026-06-01
original_url: Export PowerBI DataBox — 2026-05-25
confidence: high
---

TLDR: Snapshot CRM de 549 comptes IM actifs ($18M ARR) avec segmentation par taille, industry, territory et license — churn risk 49% de la base, US nettement plus sain que l'Europe.

## Key Extractions

### Vue d'ensemble
- 549 comptes actifs, $18.1M ARR, Health score moyen 6.6/10, NPS 8.1 (44 répondants seulement)
- Churn risk (Planhat >3) : 271 comptes — soit **49% de la base**
- 39 dormants >90j, 59 jamais eu d'UGC
- Licenses : Social Posts only 62%, GR only 16%, Both 18%

### Par taille (ARR)
- **XL (≥100k)** : 32 comptes, 30% ARR, churn 34%, usage très fort (1 936 UGC avg), GR 66%
- **L (50-100k)** : 60 comptes, 23% ARR, churn 32%, GR 60%
- **M (10-50k)** : 351 comptes, 43% ARR, churn 46%, GR 34% — segment le plus critique
- **S (<10k)** : 105 comptes, 4% ARR, churn 73% — hyper-instable

### Par industry
- **Beauty & Personal Care = 60% de l'ARR** (248 comptes), churn 42%, GR 50%
- **Home Appliances : churn 11%** — meilleur taux de rétention, GR 56%, pattern à documenter
- Fashion (56%), Food (64%), Specialist Retail (68%) : churn élevé, GR adoption <25%
- Home & Living : GR adoption 0%

### Par territory
- **US = 42% ARR, churn 34%** — marché de référence, usage le plus fort (580 UGC avg)
- **France 55%, Spain 64%, Italy 57%** : risque structurel européen
- Écart US/Europe : signal majeur (CSM ? produit ? pricing local ?)

### Par license
- Social Posts only : churn 56% — core product mais très instable
- GR only : churn 37%, avg ARR $51k — niche plus saine
- Both (cross-sell) : churn 46%, avg ARR $46k — potentiel de rétention

## Connections
- Alimente [[customer-segmentation]] (nouvelle page — données quantitatives clés)
- Enrichit [[gifted-reviews]] : GR adoption stark par tier (66% XL → 12% S) et industry (50% Beauty, 0% Home & Living)
- Enrichit [[campaign-impact-roi]] : churn malgré fort usage XL → le problème est workflow/reporting/scalabilité, pas la feature
- Enrichit [[im-product-strategy]] : US vs Europe = signal géographique majeur non adressé dans la vision
- Crée [[churn-risk-signals]] (nouvelle page)
- Crée [[home-appliances-success-pattern]] (nouvelle page)

## Open Questions
- Pourquoi le churn France/Spain est-il 55-64% vs 34% US ? CSM, produit, pricing local, maturité marché ?
- XL : usage très fort + churn 34% — pain point exact ? (reporting ? workflow multi-brand ? scalabilité ?)
- M-tier : GR adoption 34% — awareness gap ou ROI pas clair ? Barrière prix ou complexité ?
- NPS : seulement 44 répondants sur 549 — représentativité très limitée
- Manquant : ARR by CSM, dernière date contact CSM, raisons churn qualitatives
