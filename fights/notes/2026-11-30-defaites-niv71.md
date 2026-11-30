# Défaites niv. 71 : 55122139, 55122142, 55122147

| Combat | Adversaire | Écart final | Verdict |
|---|---|---|---|
| 55122139 | BulbiwanKenobi niv. 72 (résistance 195, soins, 3 flammes/tour) | il lui reste ≈ 223 PV | **ÉVITABLE** (en partie) |
| 55122142 | HalfGodHalfDevil niv. 73 (résistance 250, épée large, 1 036 PV) | ≈ 227 PV | **ÉCART DE BUILD** |
| 55122147 | Casipery niv. 72 (revanche) | ≈ 142 PV | **MIXTE** |

## Erreurs IA
- **Boucliers lancés à 16 cases** (55122139 T2, 55122147 T3) puis en recharge pendant le vrai contact.
  Cause : déclencheur `enemyLikelyAttacks` calculé avec la portée max (étincelle / éclair 10) — et, depuis le
  correctif précédent, le saut adverse en plus. → Déclencheur sur les objets dangereux seulement, sans le saut.
- **Boucliers puis recul** (55122139 T2 → aller 144 → 54 puis retour 54 → 144 au T3, 13 PT inutilisés) :
  `canEscape` (portée max, étincelle comprise) disait « impossible de fuir » → boucliers ; puis `holdOutsideReach`
  (portée dangereuse) reculait quand même. → `canEscape` utilise la même définition que l'attente
  (`enemyThreatReaches` : PM + saut + objets dangereux) ; `holdOutsideReach` compte aussi le saut adverse.

## Écart de build
- Résistance : adversaires à 195–250 contre **0** chez nous → leurs boucliers valent 3 à 3,5 fois leur base,
  les nôtres seulement avec Solidification. Priorité équipement : **plaque de fer** (+40 résistance, +50 PV) ;
  Kirabo (niv. 72, +30 résistance) si une topaze tombe.
