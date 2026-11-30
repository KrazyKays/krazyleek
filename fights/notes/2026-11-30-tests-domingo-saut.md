# Défis contre Domingo (niv. 70) — premier test du Saut

Combats : 55121627, 55121641 (défis, 0 XP). Verdict : **2 victoires**, rien d'évitable dans le résultat.

| Combat | Dégâts infligés / subis | Tours | Saut |
|---|---|---|---|
| 55121627 | 1 081 / 708 | 10 | **utilisé au T7** : 5 PM + saut → Stalactite 170 dès le tour d'approche |
| 55121641 | 1 128 / 450 | 11 | jamais utilisé |

Adversaire : 744 PV, force 161, résistance 80, PT 13, soins (bandage, soin, Connaissance), étincelle (portée 10),
double pistolet / fusil à pompe, Libération.

## Points relevés
1. **Le Saut fonctionne** (55121627) : premier coup porté un tour plus tôt qu'à pied.
2. **55121641, T6** : marché jusqu'à la case 80 à 8 cases, 11 PT inutilisés. Ma simulation hors jeu (ligne de vue
   approximative) trouve un saut 80 → 64 (5 cases, tir possible). À confirmer : Saut équipé dans ce combat ?
   Lignes `[jump]` / `[plan]` du T6 ?
3. **T4 des deux combats : Solidification + bouclier à ~15 cases** (8 PT), adversaire qui ne frappe pas.
   Cause : la menace est déclenchée par l'objet de plus longue portée (étincelle, 10), mais la valeur des
   boucliers était calculée avec la rafale de son meilleur objet (fusil à pompe, portée 5).
   → Corrigé : `enemyHitProfileAt(enemy, cell)` ne compte que les objets qui atteignent la case
   (PM + portée + zone), utilisé par `availableSelfBuffs` et `useLeftoverSupport`.
4. Opérations : ≈ 200–235 k par tour avec le saut (limite 1 M) : marge correcte.
