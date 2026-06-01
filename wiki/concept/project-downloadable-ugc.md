---
type: concept
title: Downloadable UGC / Send Before Posting (CBP)
sources: [source/projects-scan-2026, source/creator-app-ui-patterns]
confidence: high
last_updated: 2026-06-01
---

TLDR: Les marques reçoivent l'UGC brut avant publication sociale (embargo 21j) pour coordonner leur media mix dès le jour J — pilot GSEB fin mai 2026, 5 epics en delivery.

## What We Know

### Problem
- Marques ne peuvent pas coordonner contenu créateur avec paid/PDP/CRM au moment du lancement
- Workaround actuel : WeTransfer hors plateforme, emails manuels — non traçable
- Use case clé : embargo campagnes stratégiques (lancements, collections saisonnières)

### Solution V1 (in delivery)
- Créateur upload vidéo/photo AVANT de publier sur les réseaux
- Marque télécharge depuis Reports tab
- Embargo date lockée (21j) → après embargo, créateur publie → crédits libérés comme d'habitude
- Reminders automatiques (D-3, D-1, unlock)
- **Pas** d'approval/revision loop marque en V1

### User journey créateur
Badge 📤 "Send Before Posting" visible avant candidature → checkbox acknowledgement → réception produit trigger deadline upload → 7j grace period si deadline manquée → notification unlock → publication → crédits

### 5 epics
1. Brand SBP (interface marque)
2. Creator SBP (flow upload créateur)
3. Automation (reminders, unlocks)
4. Pilot (GSEB onboarding)
5. Analytics

### Open items V1
- Max file size et formats acceptés
- Storage provider
- Email provider/templates
- Multi-uploads V1 ou V2

## Liens avec autres pages wiki
- Flow créateur documenté dans [[creator-app-experience]] (écrans adaptations CBP)
- Connecté à [[content-hub]] : les UGC téléchargés alimenteront le hub de reporting
- Lié à [[confluence-navigation]] `3620929549` (UGC Reuse & Pre-Publication)
- Pilot GSEB → Groupe SEB = lien [[home-appliances-success-pattern]]

## Open Questions
- Résultats pilot GSEB : taux d'adoption, feedback créateurs ?
- Multi-uploads : V1 ou V2 ?
- Approbation marque : V2 scope confirmé ?
