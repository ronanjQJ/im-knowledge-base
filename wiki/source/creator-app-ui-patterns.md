---
type: source
title: Creator App — UI Patterns Reference
source_type: INTERNAL
date_added: 2026-06-01
original_url: C:\Users\RonanJONCOUR\OneDrive - Skeepers\R&D_Product Team - product-studio\context\IM\creator-app-ui\ui-patterns.md
confidence: high
---

TLDR: Référence des 8 écrans clés de l'app créateur avec spécifications UI détaillées et adaptations CBP (Collect Before Publish) — à charger en début de session proto pour éviter de renvoyer les screenshots.

## Key Extractions

### Écrans du flow standard
1. **Store/Discover** — grille 2 col mobile, badges statut, filtre pertinence, compteur campagnes
2. **Campaign Brief** — hero image, infos produit, bloc CBP auto en orange si CBP, CTA Apply fixe
3. **Application Modal** — message libre, règles légales par plateforme, delivery type, 2 checkboxes avant Order
4. **Orders List** — tabs All/Applied/Pending/To do/Published/Expired/Archived, cards avec progress compte connecté
5. **Order Detail Modal** — code produit copyable, Guidelines collapsible, Rules collapsible
6. **Review Instructions (Step 1)** — règles ✓/✗, hashtags copyables, checkbox "I have read"
7. **Select Your Post (Step 2)** — grille 4 col thumbnails depuis feed, Refresh feed
8. **Publish Reviews Modal** — un bouton Publish par deliverable

### Adaptations CBP (Collect Before Publish)
- Store : badge `📤 UPLOADABLE CONTENT`
- Brief : bloc orange auto AVANT la description
- Apply Modal : checkbox adaptée (send within 14 days, don't post before date)
- Orders : bouton `Send my content` + notice amber
- Review Instructions : règles d'envoi fichier remplacent règles publication
- Select Post : remplacé par upload file picker

### Design tokens
| Token | Valeur |
|---|---|
| Primary blue | `#0071E3` |
| Orange CBP | `#FF6B35` |
| Success green | `#30D158` |
| Warning amber | `#FFB800` |
| Error red | `#FF3B30` |
| Border radius cards | 14–18px |
| Font | SF Pro / system-ui |
| Bottom nav | 5 tabs : Home · Discover · Orders · Chat · Profile |

### Flows
- **Standard** : Store → Brief → Apply → Pending → To Do → Instructions → Select Post → Quality Check → Publish → Feedback
- **CBP** : Store → Brief → Apply → Pending → To Do → Upload Instructions → Upload File → [waiting] → [notif unlock] → Select Post → Publish → Feedback

## Connections
- Enrichit [[creator-app-experience]] (nouvelle page)
- Enrichit [[entity/user-segment-nano-micro-creator]] : détaille le parcours concret du créateur dans l'app
- Alimente [[confluence-navigation]] `3620929549` (UGC Reuse) et `3696459787` (iOS Hybrid app) — mêmes écrans concernés
- CBP est une feature en delivery — voir [[roadmap-2026]] et confluence `3620929549`

## Open Questions
- Les images source (`store-grid.png`, etc.) sont-elles dans le même dossier OneDrive ?
- Quelles sont les frictions les plus reportées sur ce flow par les créateurs ?
- Le flow CBP est-il déjà en prod ou encore en proto ?
