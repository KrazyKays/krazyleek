# Défaites 55599692, 55599697 (KrazyKeel niv. 54) et 55599706 (krazyKlick niv. 103)

| Combat | Adversaire | Fin | Verdict |
|---|---|---|---|
| 55599692 | LancelotduLac niv. 53 (456 PV, rés. 110, force 220, étincelle ×4, épée large, soins) | il lui reste ≈ 359 PV | **ÉVITABLE** (en partie) |
| 55599697 | Ryüku niv. 50 (647 PV, force 220, flash + Stalactite + mitraillette ≈ 450/tour) | ≈ 334 PV | **ÉVITABLE** (cause à confirmer par le log) |
| 55599706 | Glavio niv. 105 (rés. 235, sagesse 265, armure + blindage, vaccin ≈ +87 PV/tour, épée) | ≈ 417 PV, mort au T27 | **MIXTE** |

## 55599692 — attente sous les étincelles
- T3–T5 : KrazyKeel s'arrête à 11 cases « hors de portée » et se soigne ; Lancelot avance de 3 et lance
  4 étincelles par tour (≈ 150) → ≈ 600 PV perdus sans riposter, puis aucun bouclier avant le T6.
- Cause : `threatRange(…, 0.5)` écarte l'étincelle (4 dégâts/PT contre 9 pour la mitraillette), mais à 220 de force
  ses 4 lancers par tour pèsent autant qu'une arme. Mêmes conséquences pour le déclencheur des boucliers.
- Correction : `enemySalvoAt` / `significantSalvo` (planner) — une case où sa salve totale ≥ 8 % de nos PV max
  n'est pas un abri (`enemyThreatReaches`, donc `holdOutsideReach` et `canEscape`), et déclenche les boucliers
  (`enemyLikelyAttacks`, marge de 2 cases conservée).
- Écart de build aussi : sa force 220 contre 120, résistance 110 contre 0 ; il se soigne ≈ 90/tour (bandage + vol de vie).

## 55599697 — aucun bouclier
- T4 : fin de tour à 8 cases de Ryüku (4 PM, flash portée 10), 6 PT restants après bandage + soin, ni casque ni
  bouclier ; T5 il inflige ≈ 480. T1 : 10 PT gardés à 16 cases, motivation seulement au T2.
- D'après le code du dépôt, les deux auraient dû partir (menace : 8 ≤ 4 + 11 − 2). **Cause non visible dans les
  actions** : lignes `[plan]` / `[exec]` du log demandées (IA en jeu = dépôt ? erreur d'exécution ?).

## 55599706 — sustain adverse + éclair sur soi
- Part IA : éclair lancé au contact (cercle 1) → il nous touche aussi : T21 95 dégâts sur nous, et 7 lancers à
  0–10 dégâts sur Glavio (3 PT gâchés chaque fois). `canUseChip` ne l'interdit pas ; corrigé dans `reachesTarget`.
- Part build : Glavio absorbe ≈ 85 par coup (armure 25 × 3,35 de résistance) et se soigne ≈ 90–180/tour.
  Nos coups unitaires (fusil à pompe 40–90) passent mal ; 3 189 dégâts infligés mais il en a soigné ≈ 2 500.
  Ce n'est pas l'IA : il faut des coups unitaires plus lourds (force, armes à gros coup) ou une réduction de soins.
- Libération bien synchronisée (T3, 8, 13, 18, 23 : juste après bouclier + vaccin, armure encore active).
