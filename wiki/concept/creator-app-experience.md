---
type: concept
title: Creator App Experience
sources: [source/creator-app-ui-patterns]
confidence: high
last_updated: 2026-06-01
---

TLDR: L'app créateur couvre 8 écrans clés de Store à Publish, avec un flow CBP (Collect Before Publish) qui adapte chaque étape pour un envoi de fichier avant publication.

## What We Know

### Flow Standard (Social Post)
```
Store → Campaign Brief → Apply Modal → [acceptation marque]
→ Orders (Pending → To Do) → Order Detail
→ Review Instructions (Step 1) → Select Post (Step 2)
→ Quality Check → Publish Modal → Feedback
```

### Flow CBP (Collect Before Publish)
```
Store (badge CBP) → Brief (bloc CBP auto) → Apply (checkbox CBP)
→ [acceptation] → Orders (To Do + notice CBP) → Order Detail
→ Upload Instructions → Upload File
→ [waiting — notif unlock] → Select Post → Publish → Feedback
```

### Points de friction potentiels (non confirmés)
- Apply Modal : 5 étapes + 2 checkboxes avant de pouvoir Order — barrière à l'entrée
- Orders List : 7 tabs — complexité navigation
- CBP : double étape (upload fichier PUIS publication plus tard) — risque de perte en cours de route
- Review Instructions : règles ✓/✗ denses — risque de non-lecture

### Design System
- Primary blue `#0071E3`, Orange CBP `#FF6B35`, Warning amber `#FFB800`
- Cards : border radius 14–18px, SF Pro / system-ui
- Bottom nav : 5 tabs (Home · Discover · Orders · Chat · Profile)
- Step indicator : `STEP X OF Y` caps 11px + barre de progression

## Liens avec la stratégie produit
- Le flow créateur est le pendant côté creator du workflow [[im-feature-map]] côté marque
- La qualité du flow créateur impacte directement le taux de complétion et donc le [[campaign-impact-roi]]
- CBP résout un besoin de contrôle marque sur le contenu avant publication — feature différenciante vs concurrents

## Where Sources Conflict
Seule source UI à ce stade. Pas de données de complétion ou de friction mesurée disponibles.

## Open Questions
- Taux de complétion du flow Apply Modal → Order ? (abandon ?)
- Taux de complétion CBP Upload → Publication finale ?
- Quels écrans génèrent le plus de tickets support créateurs ?
- Le flow CBP est-il en prod ou proto au 2026-06-01 ?
