---
type: concept
title: Human Bureau Integration (Authenticité IA)
sources: [source/projects-scan-2026]
confidence: high
last_updated: 2026-06-01
---

TLDR: Vérification identité créateur + détection contenu IA via Human Bureau — répondre à l'AI Act (milestone août 2026), différenciateur brand safety, innovation posture (aucun concurrent benchmark).

## What We Know

### Problem
- AI Act : milestone légal août 2026 sur labeling contenu IA
- Risque brand safety : contenu deepfake/IA non détecté chez les créateurs
- Aucun concurrent ne l'a encore → fenêtre d'innovation

### Solution V1
- **Creator verification** : vérification identité dans Settings créateur → badge ✓ Verified côté marque
- **Content certification** : post-publication, Skeepers envoie URL à Human Bureau API → webhook `contentCertified true/false`
- **Campaign toggle** : `verified_only` (buildé V1, activation TBD)
- SLA : quelques minutes, global coverage

### Hors scope V1
- Détection contenu IA (V2)
- Ciblage strict verified-only targeting (V2)
- Trust score exposé UI (V2)
- Gifted Reviews flow (consommateurs uniquement)
- Conformité AI Act au sens légal strict

### Terminologie importante
- Utiliser **"vérification"** (pas "certification") jusqu'à accréditation COFRAC officielle
- Human Bureau = vérification privée, pas accréditation officielle

### Hypothèses à valider (H1-H4)
Non détaillées dans la source — à retrouver dans HB_Discovery_Brief_V1.md

## Liens avec autres pages wiki
- Enrichit [[competitive-landscape]] : différenciateur brand safety unique
- Lié à [[im-product-strategy]] orientation "compliance-by-design" et "authenticité"
- Lié à [[confluence-navigation]] `3483238462` (Human Bureau integration)
- Connecté à [[project-ai-creator-evaluation]] : deux projets IA complémentaires (vérification identité vs scoring contenu)

## Open Questions
- H1-H4 : hypothèses validées ou non ?
- Timeline delivery V1 (MVP 3 sem mentionné) : planning confirmé ?
- Webhook Human Bureau : stable en prod ?
- Accréditation COFRAC : dans quel délai ?
