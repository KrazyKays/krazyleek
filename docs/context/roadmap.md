# Feuille de route — progression

> Tenue par le siège **Progression** du conseil. Horizon : krazyKlick → niv. 100 (et aperçu 110),
> KrazyKeel → niv. ~50. Sources : `profile.md`, `progression.md`, `build-recommendation.md`,
> `tools/unlocks.py`, `fights/notes/`. Prix = marché (API, relevé du 2026-11-26).
> Statuts : **à venir** / **prêt** (débloqué, à faire) / **fait**. *(à vérifier)* = donnée non confirmée.
>
> Mises à jour : 2026-12-01 (création) ; 2026-12-01 (krazyKlick niv. 73, KrazyKeel RAM/motivation/rocher faits, arbitrages armure/éboulement) ; 2026-12-01 (krazyKlick niv. 74 : armure achetée à la place de la motivation, D1 en cours, flamme conservée) ; 2026-12-01 (krazyKlick niv. 77 : Éboulement acheté, remplace le rocher ; D1 20/100 ; D7 fermée sous réserve).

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

### 1. État (2026-12-01, niv. 77)
- **Niveau 77**, rôle : **attaquant force** (solo prioritaire), **1 296 PV**, 424 V / 2 N / 99 D *(bilan relevé au niv. 73)*.
- Stats : force 220, sagesse 40, agilité 40, **résistance ≈ 40** (20 cap des niv. 74–77 supposés en résistance, *à confirmer en jeu*), fréquence 140, 11 PT, 5 PM, RAM 10.
- Capital : niv. 74–77 → 20 cap en résistance (+40). Suite : 5 cap/niv en résistance jusqu'à +200 (≈ niv. 93).
- Armes : laser, fusil à pompe. Puces (10/10) : éclair, flamme, Stalactite, **Éboulement** (remplace le rocher, niv. 77), protéines, **Armure** (remplace la
  motivation), Saut, bouclier, Solidification, Libération. Composants 5/8 : ressort, pomme, RAM, ventilateur, CD.
- **Usage mesuré** (16 combats solo niv. 73, *avant Armure/Éboulement — à refaire après ~15 combats niv. 77+*, utilisations / dégâts) : flamme 29 / 2 975, Stalactite 25 / 4 455,
  rocher 24 / 2 436, éclair 23 / 2 260, protéines 18, bouclier 16, laser 16 / 1 248, motivation 15, Solidification 11,
  Saut 10, Libération 6, fusil à pompe 4 / 92. → la **flamme est la 2ᵉ source de dégâts : elle reste**.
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
| ≤ 73 | Stalactite (50), restat (51), 5ᵉ PM, Libération (60), fusil à pompe (63), Saut (70), vie → 1 296 PV (72–73) | — | — | debuff.leek, jump.leek | fait |
| maintenant | **Plaque de fer** (+50 PV, +40 rés.) — recette possédée | 30 rochers, 50 briques, 20 cailloux, 40 écrous | farmer **+18 briques, +17 écrous** (inventaire 32/50, 23/40 au 2026-12-01) | aucun | prêt (ressources) |
| 72 | **Kirabo** (composant : +100 PV, +20 force, +30 rés.) | 2 pommes de pin, 1 **topaze**, 1 jus, 10 sable | recette *(parmi les ~17 non identifiées ? à vérifier)*, topaze : 1 gemme turquoise *(topaze ? à vérifier)*, sable 12/10 ✔, jus *(à vérifier)* | aucun | à venir (recette + topaze à confirmer) |
| 74–93 | **Capital → résistance** (100 cap = +200 rés.) — D1 validée le 2026-12-01 ; niv. 74–77 : 20 cap → rés. ≈ 40 *(à confirmer en jeu)* | 5 cap/niv | — | aucun | **en cours** (20/100 cap) |
| 74 | **Armure** (bouclier absolu 25, 4 tours, 6 PT) — achetée le 2026-12-01, remplace la **motivation** (buff d'approche, 0 dégât direct). La flamme reste (2ᵉ source de dégâts : 2 975 en 16 combats) | 85 500 | — | déjà dans `planner.leek` / `survival.leek` (SHIELD_CHIPS, DEFENSE_CHIPS) | fait |
| 77 | **Éboulement** (173 dégâts, 34,6/PT, 5 PT, portée 5–7, recharge 1) — acheté le 2026-12-01, remplace le **rocher** (24,6/PT ; la portée 2–4 reste couverte par Stalactite, flamme, éclair, fusil à pompe). Bouclier et flamme conservés. Rocher → KrazyKeel (il a déjà le sien) | 97 770 | — | aucun (générique) | fait |
| **80–81** | **2ᵉ séance du conseil** (vers le niv. 81) : relire les stats d'usage niv. 77–80 (Éboulement vs rocher, bouclier vs Armure → confirmer D7), point D1 (≈ 35/100 cap, rés. ≈ 70) | — | ~15 combats solo niv. 77+ analysés (`tools/analyze_fight.py`) | selon séance | à venir |
| 82 | Poire (+2 PT, **−400 PV**) | topaze, aragonite, 20 sable | — | aucun | **non** (−30 % de PV) — revoir après 100 |
| **85** | **Destructeur** (arme : 160, 26,7/PT, portée 1–6 cercle, −17 force adverse) | 45 320 | remplace le **fusil à pompe** — **confirmé** (4 tirs / 92 dégâts en 16 combats) ; rien à faire avant → passer le fusil à KrazyKeel | aucun (l'entrave est ignorée par le planificateur, sans gêne) | à venir |
| 86–94 | Destructeur instable (226 600), lance-flammes (90), Prisme (92, 166 660) | — | — | poison : `planner.leek` | non |
| **95** | **Laser B** (arme : 176, 35,2/PT, 5 PT, + soin allié) | 77 490 | remplace le **laser** (27/PT) → laser à KrazyKeel | **à vérifier** : `team.leek` (`wouldHitAlly` bloque un tir qui soignerait l'allié) | à venir |
| 97 | Refroidisseur liquide (+40 agi., +100 fréq.) remplace le ventilateur | 1 ventilateur, 1 ressort, **2 aquamarines**, 1 flocon, **35 eau de mer**, 5 clés 12 mm | aquamarine 0, eau de mer 7/35 | aucun | à venir (optionnel) |
| 98 | Ralentissement (entrave PM) | 76 980 | sans magie : 0,3 PM → inutile | entraves non gérées | non |
| **100** | **+50 capital** (195 cap libres entre 72 et 100 au total), **Iceberg** (275, 39,3/PT, 7 PT, 3–5 ligne), **12ᵉ PT** (35 cap), **3ᵉ poireau** | 87 330 + 35 cap + création *(coût à vérifier)* | iceberg : puce sortante **à décider** (le rocher est déjà parti au 77 ; candidats : éclair ou bouclier selon les stats d'usage) ; 12 PT = iceberg + éboulement ≈ 448 | 3ᵉ poireau : voir D3 | à venir |
| 103–110 | Plaque d'amazonite (103, plaque de fer + 3 amazonites + aragonite), carte mère avancée (106, carte mère requise), Hache (110, 35,2/PT corps à corps) | 108 100 (hache) | garder la **plaque de fer** (ingrédient) | aucun | à venir |
| aléatoire | **Batterie** (+1 PT) / **Carte mère** (+2 RAM, +2 cœurs) dès que la recette tombe | batterie : 8 jus, 10 briques, 10 écrous, 1 sel, 1 feuille de poireau ; carte mère : boîte de 10 000 habs, crâne, statuette, 2 plaques de métal… | **réserver 8 jus de poireau** ; si batterie : le 12ᵉ PT en capital devient inutile | aucun | recette non obtenue |
| — | Limbani (62 : +30 PV, **+40 force** = +12,5 % de dégâts) | 18 carottes, 9 statuettes, 1 aragonite, 2 feuilles, 2 cocos, 1 pomme | carottes 7/18, statuettes 0/9, aragonite 0 | aucun | bloqué (ressources rares) |

Emplacements de composants (3 libres) — ordre : **plaque de fer** → Kirabo / batterie / Limbani selon ce qui tombe.
Le noyau XN (+4 cœurs) reste inutile (~300 k opérations / 1 M), sauf si l'IA ajoute de la simulation.

### 4. Budget habs (jusqu'au niv. 100)
| Poste | Habs |
|---|---|
| Armure 85 500 (niv. 74) + Éboulement 97 770 (niv. 77) | **payés** |
| Destructeur 45 320 (85) + laser B 77 490 (95) + iceberg 87 330 (100) | **≈ 210 140** *(à vérifier)* |
| Batterie / carte mère (100 + boîte de 10 000) | ≈ 10 100 |
| Disponible | ≈ 1 317 000 *(≈ 1,5 M − armure − éboulement, à vérifier)* |
→ Aucune vente nécessaire. Garder une **réserve ≥ 500 k** pour 100–110 (hache 108 100, Prisme 166 660,
bulbe rocheux 159 370) et le 3ᵉ poireau.

### 5. Ressources à farmer (écart à l'inventaire du 2026-12-01)
| Craft | Manque | Où *(d'après build-recommendation.md)* |
|---|---|---|
| Plaque de fer | **18 briques, 17 écrous** (rochers 43/30, cailloux 36/20 ✔) | briques : temple, tournois ; écrous : usine |
| Kirabo | sable OK (12/10) ; topaze : identifier la gemme turquoise ; recette et jus *(à vérifier)* ; pommes de pin 4/2 ✔ | topaze *(source à vérifier)* |
| Batterie (si recette — relever les ~17 recettes non identifiées) | jus (8 requis, stock illisible *(à vérifier)*), sel (« tas blanc » ×7 ? *(à vérifier)*), feuilles 4 ✔ | jus : 1 chance par poireau tué → BR/éleveur |
| Limbani | 10 carottes (8/18), 9 statuettes (1 brune ? *(à vérifier)*), 1 aragonite | *(sources à vérifier)* |
| Refroidisseur | 2 aquamarines, 28 eau de mer | eau de mer : plage |
Conflits : **jus de poireau** (Kirabo 1, batterie 8, CD de KrazyKeel 3) ; **sable** (Kirabo 10, CD 4, noyau XN 6) →
ne crafter ni le noyau XN ni le Morus.

### 6. Décisions ouvertes
- **D1 — VALIDÉE (2026-12-01), en cours (5/100 cap au niv. 74) — Capital dès le niv. 74 (1 296 PV atteints) : résistance plutôt que force.** Recommandation :
  **100 cap en résistance** (niv. 74–93, +200 rés.), puis force. **Conditionne l'armure (74).** Pourquoi : la résistance est à 2 pts/cap
  (la force à 1), multiplie bouclier + armure + Solidification (sous Solidification : × 3,9 au lieu de × 2,9),
  et c'est l'écart constaté contre les niv. 72–73. Pas de restat : on investit le nouveau capital.
- **D7 — FERMÉE sous réserve (2026-12-01, niv. 77) : l'Éboulement remplace le rocher.** Raisons : la portée 2–4 reste
  couverte (Stalactite, flamme, éclair, fusil à pompe) ; l'Éboulement (34,6/PT) surclasse le rocher (24,6/PT) au même coût
  (5 PT, recharge 1) ; le bouclier s'empile avec Armure + Solidification et grandit avec la résistance (D1), contre des
  tanks archétype n° 1. **À revoir** après ~15 combats niv. 77+ (séance 80–81) : si l'IA manque de dégâts à 2–4 cases
  ou si le bouclier est peu lancé à côté de l'Armure, rééchanger.
- **D2 — 12ᵉ PT** : au niveau 100 (avec les +50), sauf si la **batterie** tombe avant (alors non).
- **D3 — 3ᵉ poireau (niv. 100)** : le créer (débloque les combats éleveur à 3, mais dilue les 50 combats/jour).
  Recommandation : **magie / poison** (ignore boucliers et résistance, méta des niv. 50) plutôt qu'un 2ᵉ force.
  **Code à écrire** : valeur du poison sur la durée dans `planner.leek` (aujourd'hui seuls les dégâts directs comptent)
  et `debuff.leek` (déjà `pendingPoison`). Alternative sans code : 2ᵉ attaquant force (clone de l'IA actuelle).
- **D4 — Poire (82)** : non, sauf si la vie dépasse ~2 000 PV.

---

## KrazyKeel

### 1. État (2026-12-01)
- **Niveau 14**, rôle : **soutien / tank** (soins + boucliers) ; 68 V / 0 N / 2 D.
- 539 PV, force 30, sagesse 70 (soins × 1,7), agilité 40, rés. 0, fréquence 100, 10 PT, **3 PM**, **RAM 10**, 1 cœur.
- Armes : pistolet, mitraillette. Puces **8/10** : choc, caillou, glace, rocher, bandage, casque, protéines, motivation.
  Composants 3/8 : pomme, ressort, RAM. Capital libre *(à vérifier)* — conditionne le 4ᵉ PM.
- **2 emplacements de puce libres : restent vides jusqu'au niv. 16+** (tout le marché ≤ 14 est déjà possédé).

### 2. Jalons
| Niv | Quoi | Coût | Prérequis | Code IA | Statut |
|---|---|---|---|---|---|
| ≤ 14 | choc, bandage, caillou, glace, pomme, protéines, mitraillette, ressort, casque, **RAM, motivation, rocher** (2026-12-01) | — | — | — | fait |
| **15–16** | **4ᵉ PM** (20 cap) — en éleveur il n'arrive jamais à portée (3 PM) | 20 cap | vérifier le capital libre à 14 (si ≥ 10, 20 cap atteints au 16) | aucun | à venir |
| **16** | **Fusil à pompe** (arme, remplace le **pistolet**) — achat (krazyKlick garde le sien jusqu'au 85) | prix *(à vérifier, `docs/data`)* | — | aucun | à venir |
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

### 4. Ressources : RAM faite (2026-12-01) ; CD au niv. 33 (3 jus, 4 sable : réserver après Kirabo/batterie de krazyKlick).

### 5. Décisions ouvertes
- **D5 — Rôle réel** : il gagne en solo (XP), pas en éleveur (n'arrive pas au contact). Recommandation : **tank-soigneur
  qui frappe** — vie + 4ᵉ PM d'abord, sagesse gardée à 70, **résistance dès le bouclier (35)**. Pas de restat.
- **D6 — Combats** : ~25 solos/jour pour KrazyKeel (montée rapide), le reste à krazyKlick jusqu'au niv. 100.
  Éleveur seulement quand KrazyKeel a 4 PM et ≥ niv. 35 (boucliers alliés codés).
