# Défis contre Domingo (niv. 70), série 2

Combats : 55121734, 55121737, 55121739 (défis, 0 XP). Verdict : **3 victoires**.

| Combat | Dégâts infligés / subis | Tours | Remarque |
|---|---|---|---|
| 55121734 | 789 / 554 | 8 | **Saut au T5** → Stalactite 197 ; T6 à 5 cases sans tir (couvert, saut en recharge) |
| 55121737 | 1 125 / 533 | 13 | **T5–T9 : allers-retours 270 ↔ 355 à 14–16 cases, ≈ 50 PT perdus** |
| 55121739 | 826 / 528 | 9 | propre (Libération utilisée, fin au fusil à pompe) |

## 55121737 : attente à 15 cases
Domingo (étincelle portée 10, épée large, laser) tourne à 14–17 cases. krazyKlick avance puis recule à
chaque tour. Cause probable : `holdOutsideReach` calculait sa portée avec l'**étincelle** (10 + 4 PM = 14) :
on « attend hors de sa portée » contre une puce qui fait ≈ 35 dégâts par coup.
Hypothèse non confirmée par le log (lignes `[move]` des T5–T9 à vérifier).

Correction : `threatRange(entity, 0.5)` (lib/threat.leek) ne garde que les objets dont les dégâts/PT valent
≥ 50 % du meilleur objet de l'adversaire ; `holdOutsideReach` l'utilise à la place de `attackRange`.

## Série 3 (après les corrections bouclier / attente) : 55121893, 55121894, 55121897 — 3 victoires
| Combat | Dégâts infligés / subis | Tours | Remarque |
|---|---|---|---|
| 55121893 | 844 / 90 | 7 | saut T5 → Stalactite 190 ; adversaire jamais au contact |
| 55121894 | 879 / 721 | 10 | T6 à 5 cases sans tir (pas de ligne de vue réelle a priori), saut T7 |
| 55121897 | 783 / 507 | 8 | saut T5 + bouclier + éclair dès le tour d'approche |
Plus d'allers-retours à longue distance. Le Saut sert dans les 3 combats, toujours au 1er tour de contact.
