# Feuille de route — progression

> Tenue par le siège **Progression** du conseil. Horizon : krazyKlick → niv. 100 (et aperçu 110),
> KrazyKeel → niv. ~50. Sources : `profile.md`, `progression.md`, `build-recommendation.md`,
> `tools/unlocks.py`, `fights/notes/`. Prix = marché (API, relevé du 2026-11-26).
> Statuts : **à venir** / **prêt** (débloqué, à faire) / **fait**. *(à vérifier)* = donnée non confirmée.
>
> Mises à jour : 2026-12-01 (création).

---

## Contraintes communes

- **Habs : pas la contrainte** (≈ 1,5 M). La contrainte, ce sont les **recettes** (tirage aléatoire en fin de
  combat) et les **ressources rares** (jus de poireau, topaze, aragonite, statuettes, aquamarine).
- **Combats** : 50/jour partagés + 50 achetables (une fois par jour) ; équipe : 10 tickets (pas d'XP utile).
  L'XP ne dépend que du résultat → le **solo** est le mode rentable pour les deux poireaux.
- **Un objet = un poireau à la fois** *(à vérifier en jeu)* : racheter les objets bon marché pour KrazyKeel ;
  **transmettre** à KrazyKeel ce que krazyKlick remplace (laser, fusil à pompe, flamme, rocher) plutôt que revendre
  (valeur de revente *(à vérifier)*).
- **Potions de restat : 3.** Règle : n'en utiliser qu'aux grandes bascules (niv. 100, changement de rôle).

---

## krazyKlick

### 1. État (2026-12-01)
- **Niveau 71**, rôle : **attaquant force** (solo prioritaire), 1 250 PV.
- Capital : 400 dépensés / 400 (force 100 → +200, PT 30 → 11 PT, PM 60 → 5 PM, vie 210 → +840 PV).
  Vie encore à 4 PV/capital pendant 40 capital (jusqu'à +1 000 PV investis), puis 3 PV.
- Armes : laser, fusil à pompe. Puces (10/10) : éclair, flamme, Stalactite, rocher, protéines, motivation,
  Saut, bouclier, Solidification, Libération. Composants 5/8 : ressort, pomme, RAM, ventilateur, CD.
- Faiblesse relevée (`fights/notes/2026-11-30-defaites-niv71.md`) : **résistance 0** contre 195–250 chez les niv. 72–73.

### 2. Gain par point de capital (niv. 71, 1 250 PV, force 220)
| Investissement | Coût | Effet | Gain / capital |
|---|---|---|---|
| Vie | 1 cap = 4 PV (3 PV après 40 cap) | +4 / 1 250 PV | **0,32 %** de survie (0,22 % après) |
| Force | 1 cap = 1 force (jusqu'à force 420) | +1 / 320 | **0,31 %** de dégâts (0,19 % à force 420) |
| **Résistance** | 1 cap = **2 rés.** (jusqu'à +200) | boucliers × (1 + rés/100) | ≈ **8 PV absorbés / cap / combat** *(estimation)* ≈ 2× la vie |
| 12ᵉ PT | 35 cap | +9 % de PT ; combos 12 PT (Stalactite + laser 373 ; dès 100 iceberg + éboulement ≈ 448) | 0,26 à 0,5 % selon combo |
| 6ᵉ PM | 60 cap | mobilité | non chiffré, trop cher |
| RAM capital (11ᵉ puce) | 20 cap | +1 puce | utile seulement si une puce attend sa place |

Estimation résistance : par combat (~6 tours), bouclier (20 × 3 tours) + casque/armure, ≈ 3 coups adverses par tour,
1,5 cycle de boucliers ≈ 400 « points de bouclier × coups » ; +2 rés. = +2 % → ≈ +8 PV absorbés.
Hypothèses : l'IA lance les boucliers au bon moment (corrigé le 2026-11-30) ; poison, nova et Libération adverse
réduisent ce gain. À valider sur ~20 combats après le changement.

### 3. Jalons
| Niv | Quoi | Coût | Prérequis à préparer avant | Code IA | Statut |
|---|---|---|---|---|---|
| ≤ 71 | Stalactite (50), restat (51), 5ᵉ PM, Libération (60), fusil à pompe (63), Saut (70), vie → 1 250 PV | — | — | debuff.leek, jump.leek | fait |
| maintenant | **Plaque de fer** (+50 PV, +40 rés.) — recette possédée | 30 rochers, 50 briques, 20 cailloux, 40 écrous | farmer **+19 briques, +14 écrous** (+4/+4 si la RAM de KrazyKeel passe avant) | aucun | prêt (ressources) |
| 72–73 | Capital : vie jusqu'à ~1 300 PV (≈ 12 cap) | 12 cap | — | — | à venir |
| 72 | **Kirabo** (composant : +100 PV, +20 force, +30 rés.) | 2 pommes de pin, 1 **topaze**, 1 jus, 10 sable | recette *(non obtenue ?)*, topaze 0, sable 6/10 | aucun | à venir (recette + topaze) |
| 74–91 | **Capital → résistance** (100 cap = +200 rés.) — voir décision D1 | 5 cap/niv | — | aucun | décision |
| **74** | **Armure** (bouclier absolu 25, 4 tours, 6 PT) | 85 500 | choisir la puce sortante (motivation ou bouclier, à arbitrer avec `leek-strategist`) | déjà dans `planner.leek` / `survival.leek` (SHIELD_CHIPS, DEFENSE_CHIPS) | à venir |
| **77** | **Éboulement** (rockfall : 173 dégâts, 34,6/PT, 5 PT, portée 5–7, recharge 1) | 97 770 | remplace la **flamme** (24/PT) ; 11 PT = Stalactite + éboulement ≈ 383 | aucun (générique) | à venir |
| 82 | Poire (+2 PT, **−400 PV**) | topaze, aragonite, 20 sable | — | aucun | **non** (−30 % de PV) — revoir après 100 |
| **85** | **Destructeur** (arme : 160, 26,7/PT, portée 1–6 cercle, −17 force adverse) | 45 320 | remplace le **fusil à pompe** (ligne 1–5, 24,3/PT) → passer le fusil à KrazyKeel | aucun (l'entrave est ignorée par le planificateur, sans gêne) | à venir |
| 86–94 | Destructeur instable (226 600), lance-flammes (90), Prisme (92, 166 660) | — | — | poison : `planner.leek` | non |
| **95** | **Laser B** (arme : 176, 35,2/PT, 5 PT, + soin allié) | 77 490 | remplace le **laser** (27/PT) → laser à KrazyKeel | **à vérifier** : `team.leek` (`wouldHitAlly` bloque un tir qui soignerait l'allié) | à venir |
| 97 | Refroidisseur liquide (+40 agi., +100 fréq.) remplace le ventilateur | 1 ventilateur, 1 ressort, **2 aquamarines**, 1 flocon, **35 eau de mer**, 5 clés 12 mm | aquamarine 0, eau de mer 7/35 | aucun | à venir (optionnel) |
| 98 | Ralentissement (entrave PM) | 76 980 | sans magie : 0,3 PM → inutile | entraves non gérées | non |
| **100** | **+50 capital** (195 cap libres entre 72 et 100 au total), **Iceberg** (275, 39,3/PT, 7 PT, 3–5 ligne), **12ᵉ PT** (35 cap), **3ᵉ poireau** | 87 330 + 35 cap + création *(coût à vérifier)* | iceberg remplace le **rocher** ; 12 PT = iceberg + éboulement ≈ 448 | 3ᵉ poireau : voir D3 | à venir |
| 103–110 | Plaque d'amazonite (103, plaque de fer + 3 amazonites + aragonite), carte mère avancée (106, carte mère requise), Hache (110, 35,2/PT corps à corps) | 108 100 (hache) | garder la **plaque de fer** (ingrédient) | aucun | à venir |
| aléatoire | **Batterie** (+1 PT) / **Carte mère** (+2 RAM, +2 cœurs) dès que la recette tombe | batterie : 8 jus, 10 briques, 10 écrous, 1 sel, 1 feuille de poireau ; carte mère : boîte de 10 000 habs, crâne, statuette, 2 plaques de métal… | **réserver 8 jus de poireau** ; si batterie : le 12ᵉ PT en capital devient inutile | aucun | recette non obtenue |
| — | Limbani (62 : +30 PV, **+40 force** = +12,5 % de dégâts) | 18 carottes, 9 statuettes, 1 aragonite, 2 feuilles, 2 cocos, 1 pomme | carottes 7/18, statuettes 0/9, aragonite 0 | aucun | bloqué (ressources rares) |

Emplacements de composants (3 libres) — ordre : **plaque de fer** → Kirabo / batterie / Limbani selon ce qui tombe.
Le noyau XN (+4 cœurs) reste inutile (~300 k opérations / 1 M), sauf si l'IA ajoute de la simulation.

### 4. Budget habs (jusqu'au niv. 100)
| Poste | Habs |
|---|---|
| Armure 85 500 + éboulement 97 770 + destructeur 45 320 + laser B 77 490 + iceberg 87 330 | **393 410** |
| Batterie / carte mère (100 + boîte de 10 000) | ≈ 10 100 |
| Disponible | ≈ 1 500 000 |
→ Aucune vente nécessaire. Garder une **réserve ≥ 500 k** pour 100–110 (hache 108 100, Prisme 166 660,
bulbe rocheux 159 370) et le 3ᵉ poireau.

### 5. Ressources à farmer (écart à l'inventaire du 2026-11-30)
| Craft | Manque | Où *(d'après build-recommendation.md)* |
|---|---|---|
| Plaque de fer | **19 briques, 14 écrous** (+4/+4 si RAM de KrazyKeel) | briques : temple, tournois ; écrous : usine |
| Kirabo | 1 topaze, 4 sable (+ recette) | sable : désert ; topaze *(source à vérifier)* |
| Batterie (si recette) | 3 jus (8 requis, 5 en stock), sel, feuille de poireau | jus : 1 chance par poireau tué → BR/éleveur |
| Limbani | 11 carottes, 9 statuettes, 1 aragonite | *(sources à vérifier)* |
| Refroidisseur | 2 aquamarines, 28 eau de mer | eau de mer : plage |
Conflits : **jus de poireau** (Kirabo 1, batterie 8, CD de KrazyKeel 3) ; **sable** (Kirabo 10, CD 4, noyau XN 6) →
ne crafter ni le noyau XN ni le Morus.

### 6. Décisions ouvertes
- **D1 — Capital après 1 300 PV : résistance plutôt que force.** Recommandation : ~12 cap en vie (→ 1 300 PV),
  puis **100 cap en résistance** (niv. 74–91, +200 rés.), puis force. Pourquoi : la résistance est à 2 pts/cap
  (la force à 1), multiplie bouclier + armure + Solidification (sous Solidification : × 3,9 au lieu de × 2,9),
  et c'est l'écart constaté contre les niv. 72–73. Pas de restat : on investit le nouveau capital.
- **D2 — 12ᵉ PT** : au niveau 100 (avec les +50), sauf si la **batterie** tombe avant (alors non).
- **D3 — 3ᵉ poireau (niv. 100)** : le créer (débloque les combats éleveur à 3, mais dilue les 50 combats/jour).
  Recommandation : **magie / poison** (ignore boucliers et résistance, méta des niv. 50) plutôt qu'un 2ᵉ force.
  **Code à écrire** : valeur du poison sur la durée dans `planner.leek` (aujourd'hui seuls les dégâts directs comptent)
  et `debuff.leek` (déjà `pendingPoison`). Alternative sans code : 2ᵉ attaquant force (clone de l'IA actuelle).
- **D4 — Poire (82)** : non, sauf si la vie dépasse ~2 000 PV.

---

## KrazyKeel

### 1. État (2026-12-01)
- **Niveau 14**, rôle : **soutien / tank** (soins + boucliers) ; 47 V / 2 D en solo.
- 447 PV, force 10, sagesse 70 (soins × 1,7), fréquence 100, 10 PT, **3 PM**, RAM 6, 1 cœur.
- Arme : pistolet (+ mitraillette ?) ; puces 5/6 : shock, caillou, bandage, casque, protéines (+ glace ?) ;
  composants : pomme (+ ressort ?). *(équipement du 2026-11-30 à vérifier)* Capital libre *(à vérifier)*.

### 2. Jalons
| Niv | Quoi | Coût | Prérequis | Code IA | Statut |
|---|---|---|---|---|---|
| ≤ 14 | shock, bandage, caillou, pomme, protéines, mitraillette, ressort, casque | — | — | — | fait |
| **14** | **RAM** (composant, +4 RAM → 10 puces) | 1 lierre, 4 écrous, 4 briques | lierre 4 ✔ (concurrence avec la plaque de fer) | aucun | prêt |
| 14 | Motivation 3 560, rocher 7 400 | 10 960 | RAM avant (place) | aucun | prêt |
| **15–16** | **4ᵉ PM** (20 cap) — en éleveur il n'arrive jamais à portée (3 PM) | 20 cap | — | aucun | à venir |
| 20 | Soin (cure : 71 PV à sagesse 70) | 3 710 | — | aucun | à venir |
| 24 / 29 | Éclair 4 890 / flamme 5 560 | 10 450 | — | aucun | à venir |
| 32 | Connaissance (+250 sagesse 2 tours) | 14 890 | — | **à écrire** : lancer le buff avant les soins (`survival.leek`, BUFF_CHIPS ne contient que la motivation) | à venir |
| 33 | CD (+40 sagesse) | 3 jus, 16 glaçons, 4 sable, 2 eau de mer | jus/sable en concurrence avec krazyKlick | aucun | à venir |
| 35 | Bouclier 13 850 ; **capital → résistance** | — | — | **à écrire** : boucliers sur l'allié en éleveur (`team.leek`) | à venir |
| 38 | Laser (celui de krazyKlick quand il prend le laser B au 95, sinon 12 120) | 0–12 120 | — | aucun | à venir |
| 40 | Solidification | 24 400 | — | aucun | à venir |
| 50 | Stalactite | 54 500 | — | aucun | à venir |
| 56 | Goutte (soin 72, **portée 2–6 : pas sur soi**) | 28 080 | — | à vérifier : `healIfNeeded` tente `tryChipSelf` (échouera) ; `healAllies` OK | à venir |
| 60 | Libération | 90 000 | — | déjà `debuff.leek` | au-delà de l'horizon |

### 3. Budget habs (niv. 14 → 50) : ≈ **150 k** (motivation, rocher, soin, éclair, flamme, Connaissance, bouclier,
laser, Solidification, Stalactite). Récupérer fusil à pompe / laser / flamme de krazyKlick quand il les remplace.

### 4. Ressources : RAM (prête) ; CD au niv. 33 (3 jus, 4 sable : réserver après Kirabo/batterie de krazyKlick).

### 5. Décisions ouvertes
- **D5 — Rôle réel** : il gagne en solo (XP), pas en éleveur (n'arrive pas au contact). Recommandation : **tank-soigneur
  qui frappe** — vie + 4ᵉ PM d'abord, sagesse gardée à 70, **résistance dès le bouclier (35)**. Pas de restat.
- **D6 — Combats** : ~25 solos/jour pour KrazyKeel (montée rapide), le reste à krazyKlick jusqu'au niv. 100.
  Éleveur seulement quand KrazyKeel a 4 PM et ≥ niv. 35 (boucliers alliés codés).
