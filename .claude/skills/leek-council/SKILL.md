---
name: leek-council
description: Réunir le conseil KrazyLeek (4 agents : tactique, ingénierie, progression, intendance) pour optimiser l'IA, la propreté du projet et l'évolution des poireaux, puis produire un plan d'action priorisé. À utiliser quand on demande un bilan, un audit global, « le conseil », une revue périodique, ou après une série de combats / un gros palier.
---

# Conseil KrazyLeek

## Les 4 sièges
| Siège | Agent | Question à laquelle il répond |
|---|---|---|
| Tactique | `leek-strategist` | Pourquoi perd-on encore, et que doit faire l'IA autrement ? |
| Ingénierie | `leek-engineer` | Le code est-il correct, économe, évolutif ? Quel outillage manque ? |
| Progression | `leek-progression` | Quels sont les prochains jalons de chaque poireau et que préparer dès maintenant ? |
| Intendance | `leek-curator` | Le dépôt est-il propre et les docs cohérentes ? |

## Déroulé
1. **Ordre du jour** : partir de l'argument de l'utilisateur (ex. `/leek-council progression`,
   `/leek-council après niv. 80`). Sans argument : séance complète, les 4 sièges.
   Pour un seul sujet, ne convoquer que le(s) siège(s) concerné(s).
2. **Convocation en parallèle** (un seul message, un appel Agent par siège), chacun avec :
   le contexte du jour (niveau des poireaux, derniers combats/notes, demande de l'utilisateur),
   la consigne de rester dans son périmètre et de répondre au format de sa fiche.
   `leek-progression` met à jour `docs/context/roadmap.md` lui-même.
3. **Arbitrage** (par toi, pas par un agent) :
   - croiser les avis : un changement tactique qui coûte trop d'opérations, un jalon de
     progression qui exige du code (→ à planifier avant le niveau concerné), un doc contradictoire ;
   - trancher les désaccords en donnant la raison ;
   - écarter ce qui sur-adapte l'IA à un écart de niveau.
4. **Compte rendu** dans `docs/council/AAAA-MM-JJ.md` :
   - Synthèse (5 lignes max) ;
   - **Plan d'action** : tableau priorité | action | siège | effort (S/M/L) | gain attendu | quand
     (maintenant / avant niv. N / plus tard) ;
   - Jalons à venir (extrait de `roadmap.md`, 30 prochains niveaux) ;
   - Décisions à prendre par le joueur ;
   - Suivi : actions du conseil précédent faites / pas faites.
5. **Restitution** : annoncer la synthèse et le top 3 des actions, proposer d'appliquer
   immédiatement celles d'effort S (via `/leek-write` pour le code, puis `/leek-review` et
   `python3 tools/check_api.py`). Ne rien supprimer ni modifier l'équipement sans accord.

## Cadence conseillée
- Séance complète : tous les ~10 niveaux de krazyKlick, ou chaque semaine.
- Siège Progression seul : à chaque montée de niveau (en complément de `leek-levelup`).
- Sièges Tactique + Ingénierie : après une série de défaites évitables.
