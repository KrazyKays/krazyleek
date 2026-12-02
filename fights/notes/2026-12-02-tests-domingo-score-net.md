# Tests du score net (lib/danger.leek) contre Domingo niv. 80 — 55197332, 55197336, 55197338

Verdict : **3 victoires**, une erreur IA (part **évitable**) corrigée.
Domingo = poireau d'entraînement (820 PV, 3 builds différents) : test de non-régression, pas une preuve de niveau.

| Combat | Domingo | Dégâts infligés / subis | Tours |
|---|---|---|---|
| 55197332 | laser + pistolet, soins | 1 193 / 873 | 12 |
| 55197336 | mitraillette + épée, flammes | 874 / 705 | 12 |
| 55197338 | épée + fusil, Éboulement, soins | 1 104 / 691 | 12 |

## Opérations
≈ 290 000 par tour contre ≈ 278 000 avant (55122044) : la carte de danger ne coûte presque rien.

## Erreur : 55197338 T9 (7 PT perdus)
Bouclier lancé sur place à 10 cases, puis 5 PM d'avance jusqu'à 7 cases, sans attaque.
Deux causes possibles (pas de log du tour) :
1. Le score net comptait aussi le danger pour un plan purement défensif, en supposant un repli sûr ; or main.leek
   fait suivre un plan défensif d'une **approche**. → Le danger ne départage plus que les plans offensifs ;
   offensif contre défensif = comparaison brute, comme avant.
2. Après « plan défensif + approche », l'IA ne réévaluait jamais d'attaque avec les PT restants (trou plus
   ancien). → main.leek retente `chooseAttackCell` après l'approche.

## Autres observations
- 55197336 T4–T6 : les deux poireaux tournent à 18–20 cases (approche par le vrai chemin autour des murs) ;
  pas lié au score net, à surveiller.
