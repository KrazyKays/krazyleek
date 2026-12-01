# Série solo niv. 73, n° 2 (2026-12-01) — 5 V / 2 D

IA : avec l'étape 2 du conseil (salve adverse unique `enemySalvoAt`, bottes adverses, pas d'attente face à un soigneur
blessé). Distances : `analyze_fight.py` corrigé.

| Combat | Adversaire (niv.) | Résultat | Remarque |
|---|---|---|---|
| 55161422 | Domingo (73) | V | — |
| 55161423 | Domingo (73) | V | T7–T8 : 11 PT perdus deux fois (6 puis 13 cases) |
| 55161424 | Domingo (73) | V | — |
| 55161482 | **d2d25 (82, +9)** | **D** | écart de niveau ; T7 : 11 PT à 2 cases |
| 55161487 | **ThePoireauKiller (68, soins, bulbe)** | **D** | **T4 et T6 : 11 PT perdus à 4–5 cases** |
| 55161490 | Rakambda (69) | V | — |
| 55161492 | Lolomiche (74, rés. 200) | V | tank battu |

## 55161487 — ThePoireauKiller : **ÉVITABLE (cause à confirmer par le log)**
- Niv. 68 (5 de moins), 689 PV, rés. 90, soins (bandage + soin : +256 PV au T3), bulbe.
- T2 : Saut + éclair + Stalactite (317). T3 : laser tue le bulbe. **T4 : déplacement de 5, aucune attaque, 11 PT.**
  T5 : Saut + Stalactite (171). **T6 : déplacement de 5, aucune attaque, 11 PT.** T7 : boucliers. T8 : mort.
- Il lui restait ≈ 328 PV : un seul des deux tours perdus suffisait.
- Point commun des tours vides (ici T4, T6 ; d2d25 T7) : **ils suivent un tour avec Stalactite + Saut**
  (tous deux en recharge). Piste : `attackPositions` (movement.leek) inclut les objets en recharge → l'approche vise
  la position de tir la plus proche… pour la Stalactite, inutilisable ce tour. À confirmer avec les lignes `[plan]`/`[move]`.

## 55161482 — d2d25 : **ÉCART DE NIVEAU** (+9), avec un tour vide (T7)
- 1 439 PV, Solidification + armure + bouclier + casque, venin (poison qui ignore nos boucliers), épée.
- Notre laser à 0 dégât au T5 (boucliers). Il lui restait ≈ 542 PV : pas rattrapable par un seul tour.
- T7 (11 PT à 2 cases, juste après Stalactite + Saut au T6) : même piste que ci-dessus.
