# Défaites niv. 71 : d2d25 (55122110) et Casipery (55122115)

## 55122115 — Casipery niv. 72 (1 093 PV, 13 PT, Saut, Solidification/bouclier/casque/armure) — **ÉVITABLE**
- Dégâts 776 / 1 281. Il frappe à 571 au T4 (flamme + rocher + Stalactite) ; nos boucliers ne partent jamais.
- **T6, régression de ma correction du 2026-11-30** : à 212 PV, au contact, le planificateur choisit les boucliers ;
  la règle « plan sans dégâts → se placer d'abord » l'écarte, le Saut dépense les PT en attaque, puis recul inutile
  (il nous atteint à 11 cases). Mort au tour suivant. Avec Solidification + bouclier (≈ 58 par coup × 3 coups),
  on survivait à 243 dégâts.
- Correctifs :
  1. le plan défensif n'est différé que si `canEscape(target)` (sinon boucliers tout de suite) ;
  2. `enemyHitProfileAt` estime sa salve multi-objets (glouton dégâts/PT) au lieu du seul meilleur objet ;
  3. `jumpReach` : Saut / Téléportation adverses comptés dans sa portée (`enemyCanReach`, `enemyLikelyAttacks`).

## 55122110 — d2d25 niv. 74 (build miroir + résistance 80) — **MIXTE**
- Défaite à ≈ 105 PV près, 1 163 / 1 294. Sa résistance 80 rend ses boucliers ≈ 30 % plus forts que les nôtres
  (écart de build : nous avons 0 résistance — plaque de fer +40, Kirabo +30 quand les ressources seront là).
- Part IA : T4–T5 et T8 en attente de la fin de son bouclier (22 + 9 PT inutilisés) ; au T8 le repli a dépensé les PM,
  plus de case de tir ensuite. Le correctif 2 (salve mieux estimée) change aussi l'évaluation ; à revoir avec les
  lignes `[plan]` si ça se reproduit.
