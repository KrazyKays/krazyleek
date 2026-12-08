# Config recommandée — krazyKlick (force 220, 10 PT, 3 PM)

> Calculs : dégâts moyens de base × (1 + force/100) = × 3,2 (formule confirmée par l'encyclopédie),
> d'après `docs/data/` (API officielle). 2 emplacements d'armes, 6 de puces (RAM 6).

## Tout ce qui est accessible au niveau ≤ 30 (dégâts par PT)

| Objet | Niv | Prix (habs) | PT | Portée | Lancer | Dégâts moy. | **Dégâts/PT** | Note |
|---|---|---|---|---|---|---|---|---|
| Éclair (`CHIP_FLASH`) | 24 | 4 890 | 3 | 1–10 | ligne | 107 | **35,7** | recharge 1, zone |
| Mitraillette (`WEAPON_MACHINE_GUN`) | 8 | 3 080 | 4 | 1–6 | ligne | 120 | **30,0** | 3 tirs/tour max |
| Caillou (`CHIP_PEBBLE`) ✔ | 4 | possédé | 2 | 0–5 | cercle | 58 | **28,8** | recharge 1, très aléatoire |
| Épée large (`WEAPON_BROADSWORD`) | 30 | 9 950 | 5 | 1 | cercle | 128 | 25,6 | corps à corps, +40 force |
| Rocher (`CHIP_ROCK`) | 13 | 7 400 | 5 | 2–6 | cercle | 123 | 24,6 | recharge 1 |
| Fusil à pompe (`WEAPON_SHOTGUN`) | 16 | 6 800 | 5 | 1–5 | ligne | 122 | 24,3 | |
| Flamme (`CHIP_FLAME`) | 29 | 5 560 | 4 | 2–7 | cercle | 96 | 24,0 | pas de recharge, 3/tour |
| Neutrino (`WEAPON_NEUTRINO`) | 12 | 8 250 | 4 | 2–6 | diagonale | 88 | 22,0 | + vulnérabilité |
| Magnum (`WEAPON_MAGNUM`) | 27 | 7 510 | 5 | 1–8 | cercle | 104 | 20,8 | |
| Pistolet ✔ | 1 | possédé | 3 | 1–7 | cercle | 56 | 18,7 | |
| Glace (`CHIP_ICE`) | 9 | 1 830 | 4 | 0–8 | cercle | 58 | 14,4 | |
| Étincelle ✔ | 19 | possédé | 3 | 0–10 | cercle, **sans LdV** | 38 | 12,8 | |
| Choc (`CHIP_SHOCK`) | 2 | 1 780 | 2 | 0–6 | cercle | 26 | 12,8 | |

Les puces piquant, capsaïcine, sucre, pop-corn, apocalypse… ne sont pas en vente (hors marché).

## Recommandation

**Armes**
1. **Mitraillette** (3 080) : meilleure arme accessible par PT. Limite : tir en ligne uniquement.
2. **Pistolet** (déjà possédé) en 2ᵉ arme si tu as 2 emplacements : tir en cercle quand on n'est pas aligné.

**Puces (6)**
| Garder / acheter | Pourquoi |
|---|---|
| **Éclair** (achat 4 890) | Meilleurs dégâts/PT, portée 10 |
| **Flamme** (achat 5 560) | Attaque en cercle sans recharge : couvre les tours où on n'est pas aligné |
| Caillou ✔ | Très rentable pour 2 PT |
| Protéines ✔ | +28 % de dégâts pendant 2 tours |
| Motivation ✔ | +2 PT pendant 3 tours, idéale pendant l'approche |
| Bandage ✔ | Utilise les 2 PT qui restent souvent en fin de tour |

**À retirer** : casque (bouclier 15 = ~10 PV sauvés par PT, faible) et étincelle (12,8 dégâts/PT).
Budget total : **13 530 habs** (moins la revente du casque et de l'étincelle).
Ordre d'achat si budget limité : mitraillette → éclair → flamme.

**Capital** : voir la section « Répartition du capital » plus bas.

## Gain attendu sur un tour à 10 PT

| Situation | Actuel | Recommandé |
|---|---|---|
| Aligné, à ≤ 6 cases | caillou + 2 pistolets ≈ 170 | éclair + caillou + mitraillette ≈ **285** |
| Tour où éclair/caillou rechargent | 3 pistolets ≈ 168 | 2 mitraillettes + bandage ≈ **240** |
| Pas aligné, 2–7 cases | caillou + 2 pistolets ≈ 170 | 2 flammes + caillou ≈ **250** |

Soit environ **+45 à +70 % de dégâts par tour**.

## Mise à jour niveau 33 : 10 emplacements de puces (composant RAM)

Les 4 nouveaux emplacements, par ordre de priorité :

| Puce | Prix | Rôle |
|---|---|---|
| **Casque** (déjà acheté) | 2 200 | Bouclier absolu 15 **par coup** pendant 2 tours. Contre 4 étincelles/tour : −60 dégâts/tour, soit ~120 dégâts évités pour 3 PT (40/PT, mieux que n'importe quelle attaque). L'IA le lance quand l'adversaire frappe souvent. |
| **Rocher** | 7 400 | 24,6 dégâts/PT en cercle (portée 2–6) : combo 10 PT éclair + rocher + caillou ≈ 288 dégâts sans besoin d'alignement pour le rocher. |
| **Étincelle** (déjà achetée) | 2 910 | Seule attaque sans ligne de vue : touche un adversaire caché derrière un mur. |
| **Bottes en cuir** | 3 800 | +2 PM pendant 2 tours : l'IA les lance quand aucune attaque n'est possible, pour atteindre une position de tir. |

Alternative au 4ᵉ : **Soin** (3 710, soin 38–46, mieux avec de la sagesse).

**Composant à crafter : CD** (niveau 33, +40 sagesse) : soins × 1,4 et vol de vie = 4 % des
dégâts infligés (~10 PV/tour). Il reste 4 emplacements de composants.

**Fréquence 140** (ventilateur) : contre un adversaire à 100, ~72 % de chances de jouer en premier.

## Répartition du capital

Situation (déduite) : 195 capital au niveau 30, 5 non dépensés. Force 220 = 200 investis
(100 capital, au ratio 2:1) + 20 du ressort ; vie 647 = 187 de base + 100 de la pomme + 360 investis
(90 capital). La force est donc au bout du ratio avantageux : **chaque point coûte maintenant 1 capital**.

Gain par point de capital (objectif : dégâts × survie) :

| Investissement | Effet | Gain / capital |
|---|---|---|
| Vie | +4 PV sur 647 | **+0,62 %** de survie |
| Force | +1 sur 320 (100 + force) | +0,31 % de dégâts |
| 11ᵉ PT (30 capital) | permet mitraillette ×2 + éclair (11 PT) | ≈ +21 % de dégâts → **+0,7 %** |
| 4ᵉ PM (20 capital) | plus d'options pour s'aligner / se cacher / jouer avant | non chiffré, fort au bas niveau |
| 2ᵉ cœur | inutile : l'IA consomme ~40 000 opérations sur 1 000 000 | 0 |
| 7ᵉ RAM (20 capital) | 1 puce de plus (ex. garder le casque) | faible pour l'instant |

**Plan conseillé** (210 capital au niveau 33)
1. ~~**11ᵉ PT** (30 capital)~~ : fait au niveau 35.
2. Ensuite **4ᵉ PM** (20 capital) : au niveau 39.
3. Ensuite **vie** en continu : 2× plus rentable que la force jusqu'à environ 1 300 PV
   (point où +4 PV et +1 force rapportent autant).
4. Force à nouveau quand la vie dépasse ~1 300, ou si la config change.

Pas besoin de restat : la répartition actuelle est déjà équilibrée (simuler 30 capital de vie
convertis en 1 PT donne ≈ −18 % de PV pour +21 % de dégâts, quasi neutre).

## Niveau 35 : 11 PT

Meilleures combinaisons à 11 PT (calculées automatiquement par l'IA) :

| Situation | Combo | Dégâts moy. |
|---|---|---|
| Aligné ≤ 6, éclair dispo | 2 mitraillettes + éclair | ≈ 347 |
| Pas aligné, rocher + caillou dispo | rocher + caillou + flamme | ≈ 277 |
| Aligné, avec protéines | protéines + 2 mitraillettes | ≈ 307 ce tour + bonus au tour suivant |

Nouvelle puce débloquée : **Bouclier** (`CHIP_SHIELD`, 13 850 habs) : bouclier absolu 20 pendant 3 tours,
4 PT, recharge 4. Contre 4 coups/tour : ≈ 240 dégâts évités sur 3 tours (déjà géré par l'IA).
À prendre à la place des bottes ou de l'étincelle si le budget le permet.

## Niveau 40 : nouvelles puces à envisager

| Priorité | Objet | Prix | Pourquoi |
|---|---|---|---|
| 1 | **Solidification** (`CHIP_SOLIDIFICATION`) | 24 400 | +180–200 résistance 3 tours (6 PT, recharge 5). Résistance 0 → ~190 : **boucliers × 2,9**. Solidification + Bouclier (10 PT) = **58 par coup pendant 3 tours** ; le casque lancé au tour suivant = 43 par coup. Contre 3–4 coups/tour : ~400–600 dégâts évités. C'est exactement ce qui nous a battus (combat 54977259). |
| 2 | **Laser** (`WEAPON_LASER`, arme) | 12 120 | 6 PT, portée 2–9 en ligne, ≈ 163 dégâts (27/PT), 2 tirs. Remplace le pistolet (18,7/PT) ; portée 9 utile contre les kiteurs. |
| option | **+1 RAM en capital** | 20 capital | 11ᵉ emplacement de puce : garder tout le kit actuel en ajoutant Solidification. |

**Que retirer pour Solidification** (si pas de RAM en plus) : l'**étincelle** (12,8 dégâts/PT ; depuis la correction
des déplacements, l'IA va chercher la ligne de vue au lieu de rester derrière un mur).

L'IA gère déjà tout : elle évalue Solidification + boucliers ensemble (ordre : résistance puis boucliers),
tient compte de la vulnérabilité adverse et ne lance rien si l'adversaire ne va pas frapper.
Limite : la vulnérabilité du fusil à pompe (25) se soustrait toujours, mais 58 − 25 = 33 par coup reste utile.

## Niveau 42 : setup et anticipation jusqu'au niveau 52

Actuel : laser + mitraillette ; éclair, flamme, caillou, rocher, protéines, motivation, bandage, casque,
bouclier, Solidification ; composants ressort, pomme, RAM, ventilateur (**4/8**).

**Tout de suite : 4 emplacements de composants libres**
| Composant | Niv | Apport | Pourquoi |
|---|---|---|---|
| **Plaque de fer** | 37 | +50 PV, **+40 résistance** | boucliers × 1,4 en permanence ; avec Solidification : bouclier 66/coup au lieu de 58 |
| **CD** | 33 | +40 sagesse | soins × 1,4 ; vol de vie = 4 % des dégâts infligés (~10–15 PV/tour) |
| Noyau XN.a-56 | 41 | +4 cœurs | inutile pour l'instant (~250 k opérations / 1 M) |

**À anticiper**
| Niv | Quoi | Action |
|---|---|---|
| 47 | **Batterie** (composant) : +1 PT, +10 rés., +10 fréquence | préparer la recette (sel, jus de poireau ×8, briques ×10, écrous ×10, feuille de poireau) |
| 49 | **Carte mère** (composant) : +2 RAM, +2 cœurs, +40 PV | 2 emplacements de puces en plus (recette chère : boîte de 10 000 habs, crâne, statuette) |
| 50 | **Stalactite** : 210 dégâts, 35/PT, portée 2–7 en cercle | **économiser 54 500 habs** ; remplacera la flamme ou le caillou |
| 45 | Double pistolet (17/PT) | ne pas acheter |

Capital : continuer la vie (743 PV, 4 PV/capital) jusqu'à ~1 000 PV, puis réévaluer force / 12ᵉ PT (35 capital).

### Composants : comment les obtenir (encyclopédie « Components » / « Resources »)
- Les **recettes (schémas) tombent au hasard en fin de combat** (tous types de combats) : on ne peut pas
  choisir quand on « débloque » la plaque de fer. Les composants ne sont pas vendus au marché.
- **Jus de poireau** : ressource rare, **une chance par poireau tué** (tous combats sauf boss).
  → Gagner des combats en tuant l'adversaire ; les combats à plusieurs poireaux adverses (éleveur, BR)
  donnent plusieurs chances.
- Goulot d'étranglement : le jus de poireau sert au CD (3), au noyau XN (3) et à la **batterie (8, niv. 47)**.
  Priorité : CD dès 3 jus (gain immédiat), puis garder 8 jus pour la batterie (+1 PT).
- Ressources « communes » par type de carte : rocher/sable (désert), branche/feuille (forêt),
  glaçon (glacier), caillou/eau de mer (plage), écrou/plaque de métal (usine), brique (temple, tournois).

## Niveau 45 : le problème, c'est la mobilité

Défaites récentes contre des niveaux 50 à **5–6 PM** (+ bottes) qui frappent puis sortent de notre portée
(Portemurmure 54979684, Fabistan 54979702). Les deux portent le **Propulseur** (composant niv. 44).

| Priorité | Quoi | Pourquoi |
|---|---|---|
| 1 | **Propulseur / Thruster** (composant niv. 44) : **+1 PM**, +20 agilité, −30 résistance | recette cheap (10 écrous, 1 feuille de poireau, 1 plaque de métal, 1 clé de 12 mm) ; la recette tombe au hasard. −30 rés. : boucliers × 2,6 au lieu de × 2,9 sous Solidification, acceptable |
| 2 | **Étincelle à la place du bandage** | seule attaque sans ligne de vue (portée 10) : touche un kiteur caché. Le bandage (25 PV / 2 PT) pèse peu face à 800+ dégâts subis |
| 3 | **5ᵉ PM en capital** (40 capital) | = 160 PV. Option : potion de restat (20 gratuites) pour basculer 160 PV → 1 PM tout de suite |
| — | Double pistolet (niv. 45) | non (17 dégâts/PT) |

Tous ces changements sont gérés par l'IA sans modification (étincelle, PM supplémentaires).

## Niveau 47

- **Batterie** (composant, débloquée) : +1 PT, +10 rés., +10 fréquence — dès que la recette tombe
  (8 jus de poireau, 10 briques, 1 sel, 1 feuille de poireau, 10 écrous, 100 habs).
- Morus (niv. 46, magie) : non (build force).
- **Capital : passer au 5ᵉ PM maintenant** (40 capital) plutôt que de la vie. Les 8 dernières défaites
  sont contre des niveaux 50 à 5–6 PM qui frappent puis sortent de portée ; à 858 PV, +160 PV changent
  peu face à 800+ de poison, alors que +1 PM ouvre des positions de tir chaque tour.
  Option immédiate : potion de restat (gratuite) pour convertir 40 capital de vie → 5ᵉ PM.

## Niveau 48 : tout pour la Stalactite

| Niv | Objet | Verdict |
|---|---|---|
| 48 | Bulbe chétif (42 420 habs, 6 PT, invocation) | **pas maintenant** : 6 PT sur 11, retarde la Stalactite, et l'IA ne sait pas encore invoquer (code à écrire : `summon` + IA du bulbe) |
| 49 | **Carte mère** (composant) : +2 RAM, +2 cœurs, +40 PV, +10 fréquence | à crafter si la recette tombe : 2 puces de plus (ex. remettre le bandage) |
| **50** | **Stalactite** (54 500 habs) : ≈ 210 dégâts, 35/PT, portée 2–7 cercle, recharge 3 | **priorité absolue** : remplace le caillou (le plus faible en dégâts fiables) ; l'IA l'utilisera sans modification |
| 55 | Kiwi (composant) : +1 PM, +50 sagesse, −1 PT | intéressant contre les kiteurs, mais −1 PT et 20 jus de poireau |
| 56 | Goutte (soin 40–45) | non prioritaire |

Capital : 5ᵉ PM (40) recommandé (cf. niveau 47) ; sinon vie.

## Niveau 50 : la Stalactite

- **Acheter la Stalactite** (`CHIP_STALACTITE`, 54 500 habs) : 6 PT, portée 2–7 en cercle, ligne de vue,
  recharge 3, ≈ 210 dégâts (35/PT). Contre les boucliers de 60 par coup des niveaux 50 : ≈ 150 restent.
- **Elle remplace le caillou** (dégâts très aléatoires 6–109, fortement réduits par les boucliers).
- Aucune modification de l'IA : le planificateur l'intègre automatiquement (ex. 11 PT = Stalactite + éclair
  + 2 PT restants, ou Stalactite + flamme).
- Prochain cap : **Libération (niv. 60, 90 000 habs)** contre Solidification / boucliers ; recettes à guetter :
  Batterie, Carte mère, Propulseur.

## Niveau 51 : restat effectué (2026-11-28)
Force 100 (+200 → 220), PT 30 (11 PT), PM 60 (5 PM), vie 110 (+440 → ≈ 790 PV). Ensuite : capital en vie
jusqu'à ~1 300 PV (meilleur gain par point), puis 12ᵉ PT (35, Stalactite + laser = 373 en un tour).

## Niveau 51 : création d'un 2ᵉ poireau (2026-11-27)
- **krazyKlick** : setup inchangé (restat déjà fait au niv. 51). Rien de neuf avant le niv. 53 (Altération,
  peu utile pour nous), 56 (Goutte) et surtout **60 (Libération, 90 000 habs)** → garder des habs.
- **Budget** : 1 500 000 habs (trophées, 2026-11-27) → l'argent n'est plus une contrainte :
  Libération au niv. 60 et équipement complet du 2ᵉ poireau à chaque palier. La limite devient le
  niveau (déblocages) et les ressources de craft des composants.
- **Équipement** : un objet de l'inventaire ne s'équipe que sur un poireau à la fois *(à vérifier en jeu)* :
  racheter des exemplaires bon marché (mitraillette 3 080, caillou 3 290, protéines 3 520, casque 2 200,
  bandage 2 000) plutôt que déséquiper krazyKlick.
- **Build du 2ᵉ** : ne pas cloner krazyKlick. Option recommandée : **soutien / tank** (sagesse + soins,
  résistance + boucliers) pour les combats éleveur, où l'IA alliée (`lib/team.leek`) sait déjà éviter
  de toucher un coéquipier. Option alternative : 2ᵉ attaquant force pour doubler les combats solo.
- **IA** : `ai/main.leek` est générique (lit l'équipement porté) → on peut l'assigner aux deux poireaux.
  `healAllies()` (lib/team.leek) soigne déjà le coéquipier le plus blessé ; à prévoir si soutien : boucliers sur l'allié.

### KrazyKeel (créé niv. 1)
- **3 potions de restat seulement** → pas de build dégâts provisoire : chaque point va dans le build final.
- **Révision 2026-11-28 (combats 55028458, 55028589)** : en duel, la force gagne les combats (un adversaire
  niv. 5 force 50 tire à ≈ 27 contre ≈ 18 pour nous). Prochains points en **force** jusqu'au niv. ~20 ; une
  potion de restat vers sagesse / résistance quand soin (20), bouclier (35) et Solidification (40) seront là.
- Capital : **vie** d'abord (utile dans tous les rôles, vie de base ≈ 100 au niv. 1 → +4 PV/point = +4 %),
  puis **sagesse** dès le bandage (niv. 3) pour les soins, **résistance** quand les boucliers arrivent
  (casque 10, bouclier 35, Solidification 40). 4ᵉ PM (20) vers le niv. 10–15.
- Si 15 points ont déjà été mis en force : les garder (ne pas gâcher une potion pour ça).
- Achats aux paliers : `shock` (2), bandage (3), caillou (4), protéines (6), mitraillette (8), casque (10),
  rocher (13), motivation (14), soin (20), éclair (24), flamme (29), Connaissance (32), bouclier (35),
  Solidification (40). Composants : pomme (5), ressort (7), RAM (11).
- Combats : 50/jour partagés + 50 achetables une fois par jour (à faire chaque jour, habs abondants). Mettre l'essentiel des combats
  solo sur KrazyKeel (montée rapide aux bas niveaux) ; tester les combats éleveur (les 2 poireaux gagnent
  de l'XP en un seul combat) — avec 2 poireaux contre 4, et un écart de 50 niveaux, à évaluer sur quelques combats.

## Niveau 52 (krazyKlick, 2026-11-28)
- Rien de nouveau au marché. Capital +5 → **vie** (+20 PV).
- À venir : Altération (53, 75 710 habs) : dégâts nova 18–20, portée 6–12. Les dégâts nova dépendent de la
  science (0 chez nous) → **ne pas acheter**. Goutte (56) : non prioritaire. **Libération (60)** : l'objectif.
- Composants : Kiwi (55 : +1 PM, −1 PT) toujours déconseillé ; Orange (58 : +25 sagesse, +25 résistance,
  +20 fréquence) à envisager si une place se libère.

## Plan de combats quotidien (2026-11-28, 96 combats restants)
Base : XP par combat (`tools/xp_stats.py`) — krazyKlick solo ≈ 690 (victoire) / 148 (défaite), ≈ 4 800 XP
par niveau ; KrazyKeel ≈ 16 par victoire au niv. 1, 74 XP pour le niv. 2 (≈ 5 victoires par niveau au début).
1. **KrazyKeel, ≈ 25 solos** d'abord : niv. 5–6 visés. Entre deux combats, à chaque niveau : capital (vie, puis
   sagesse dès le niv. 3) et achats (`shock` 2, bandage 3, caillou 4, pomme 5, protéines 6).
2. **krazyKlick, ≈ 70 solos** ensuite, par blocs de 20 ; m'envoyer les défaites (et 1–2 victoires) de chaque
   bloc pour vérifier les derniers changements d'IA (couverture face aux boucliers, enchaînement, attente).
3. Pas d'éleveur tant que KrazyKeel n'arrive pas au contact (≈ 180 XP par combat contre ≈ 690 en solo).
4. Hors quota : 10 tickets d'équipe ; tournois (inscription quotidienne, *à vérifier* : sans coût de combat).

## Niveau 59 → 60 (krazyKlick, 2026-11-29)
- Niveaux 54–59 passés, capital en vie (974 PV). Achats possibles ignorés à raison : Kiwi (55, −1 PT),
  Goutte (56, soin : pas de place), Orange (58, composant : +25 sagesse, +25 résistance, +20 fréquence —
  **à crafter si les ressources sont là**, 3 emplacements de composants libres).
- **Niveau 60 : Libération (90 000 habs)**. Elle réduit de 40 % les effets de la cible (pas une suppression).
  Remplace les **bottes** ou l'**étincelle** ; je recommande les bottes si le test bottes n'a pas montré de gain,
  sinon l'étincelle (dégâts faibles, mais seule attaque sans ligne de vue : à garder si possible).
- IA prête : `ai/lib/debuff.leek` — sur l'adversaire en début de tour si ≥ 80 dégâts rendus sur 2 tours ;
  sur nous en fin de tour si ≥ 100 PV de poison évités.

## Niveau 60 → 70 (krazyKlick, 2026-11-29)
- Libération équipée (bottes retirées). Capital : vie toujours (997 PV ; gain par point encore > force jusqu'à ~1 300).
- À venir : **Limbani (62, composant : +30 PV, +40 force, +10 sagesse) → à crafter** (18 carottes, 2 feuilles,
  9 statuettes, 2 noix de coco, 1 aragonite, 1 pomme) ; Tranquillisant (65, entrave −50 % PT 1 tour : code
  d'entrave à écrire) ; Blindage (68, +25–30 PV max) ; Saut (70, téléportation : code à écrire).
  Maïs (63) : 2,28 M habs, invocation : non.

## Niveau 68 (krazyKlick, 2026-11-29)
- Capital : vie jusqu'à ~1 300 PV (1 181 aujourd'hui), **ensuite force** (1 point = +1 force : +0,3 % de dégâts ;
  la vie redevient moins rentable au-delà).
- Blindage (68, 89 740 habs, +25–30 PV max, 5 PT) : non prioritaire (pas de place, faible).
- Composant Switch (66) : −100 PV, inutile pour nous. Limbani (62) : toujours à crafter si possible.
- Les armes (laser, fusil) sont peu choisies : le planificateur préfère nos puces, meilleures en dégâts/PT
  (Stalactite 35/PT, éclair 36/PT contre laser 27/PT, fusil 24/PT). Normal, pas un bug ; elles servent quand
  les puces sont en recharge.

## Niveau 10 (KrazyKeel, 2026-11-30)
- Capital déjà en sagesse (70) : on garde (soins du bandage, puis soin niv. 20) ; prochains points en **vie**.
  Pas de restat.
- **Mitraillette (niv. 8, 3 080 habs)** pas encore achetée : à prendre tout de suite (≈ 41 dégâts / 4 PT,
  2ᵉ emplacement d'arme vide). Le pistolet peut rester en 2ᵉ arme.
- 6ᵉ puce : **glace** (niv. 9, 1 830 habs, portée 8) en attendant le rocher (13) et la motivation (14).
- **Ressort à crafter maintenant** (+20 force, +40 agilité : force 10 → 30 = +18 % de dégâts) :
  1 caillou, 1 plaque de métal, 4 écrous, 1 rocher — tout est en stock.
- Niv. 11 : composant **RAM** (+4 RAM) craftable (lierre, 4 écrous, 4 briques), mais à faire seulement quand
  les 6 emplacements de puces seront pleins et qu'une puce utile attend (rocher 13, motivation 14).
- Ressources partagées avec krazyKlick : garder **écrous et briques** pour la plaque de fer (+50 PV,
  +40 résistance → boucliers renforcés), il manque 19 briques et 14 écrous.
- Noyau XN.a-56 : craftable, mais inutile (l'IA consomme < 30 % d'un cœur) → ne pas brûler le sable.

## Plan de combats (révision 2026-11-30, KrazyKeel niv. 10 équipé mitraillette + ressort + glace)
- Objectif principal : **krazyKlick niv. 100** (débloque le 3ᵉ poireau).
- Répartition quotidienne (100 combats) : **≈ 20 solos KrazyKeel** (niveaux encore très bon marché ; viser
  le niv. 20 pour la puce soin, puis 30–35 pour le bouclier), **≈ 80 solos krazyKlick**.
- Quand KrazyKeel passe 25–30 : descendre à ≈ 10 combats/jour pour lui.
- Éleveur : pas encore. Test de 5 combats quand KrazyKeel aura ≈ 30 (soin + plus de PV) ; garder le mode
  seulement si l'XP de krazyKlick par combat dépasse ≈ 60 % de son XP en solo.

## Niveau 70 (krazyKlick, 2026-11-30)
- Capital : vie jusqu'à ~1 300 PV, puis force.
- **Saut (70, 50 770 habs)** : téléportation 1–3 cases sans ligne de vue, +100 agilité 2 tours, 4 PT, recharge 3.
  Réponse aux kiteurs (5 PM + 3 cases = 8 de portée de rapprochement). À la place de l'**étincelle**
  (≈ 13 dégâts / 3 PT). Code prêt (2026-11-30) : `ai/lib/jump.leek` (`tryJumpAttack`), appelé dans `main.leek` quand aucune
  attaque n'est possible à pied ; saute seulement si l'attaque qui suit vaut ≥ 30 % de notre potentiel.
- À venir : Armure (74, bouclier 25 sur 4 tours, 6 PT : non) ; Épée (75, corps à corps : non) ;
  **Éboulement (77, 97 770 habs, ≈ 173 dégâts, 34,6/PT, portée 5–7) → remplace le rocher** ;
  Kirabo (72, composant +100 PV +20 force +30 résistance : topaze manquante) ; Vaccin (80) : non.

## Niveau 100 (krazyKlick, 2026-12-08)
Stats : 1 497 PV, force 220, résistance 200, PT 11, PM 5, RAM 10, **50 capital**, **3ᵉ emplacement d'arme**.
Dégâts/PT à force 220 (`tools/unlocks.py`) : Iceberg 39,3 · laser B 35,2 · Stalactite 34,9 · Éboulement 34,6 ·
laser 27,2 · rocher 24,6 · fusil 24,3 · flamme 24,0.

Achats, par priorité :
1. **Laser B** (95, 77 490 habs) dans le **3ᵉ emplacement d'arme** : 35/PT (meilleure arme, ≈ +30 % sur le
   laser), portée 2–8 en ligne, sans recharge, soigne les alliés touchés. Ne coûte pas de RAM.
2. **Iceberg** (100, 87 330 habs) à la place de la **flamme** : 275 dégâts / 7 PT (39/PT), portée 3–5 en ligne,
   recharge 3. La flamme est notre pire puce de dégâts (24/PT).
3. **Éboulement** (77, 97 770 habs) à la place du **rocher** : 34,6/PT contre 24,6, portée 5–7 (complète
   l'Iceberg 3–5). Recommandé depuis le niv. 70, toujours pas fait.
   Si une seule place doit rester pour le fusil à pompe (vulnérabilité, 1–5), garder fusil + laser B et
   retirer le laser simple ; sinon 3 armes : fusil, laser, laser B.

Capital (50) : **12ᵉ PT (35 capital) + 15 force**.
- 12 PT = Iceberg 7 + Éboulement 5 au même tour (≈ 448 dégâts), ou Stalactite 6 + laser B 5 + 1 PT de
  changement d'arme : aucun PT perdu, alors qu'à 11 PT il en reste souvent 1–2 inutilisés.
- Alternative : 50 force (+15,6 % de dégâts). Plus simple, mais n'aide pas à placer les puces chères (7 PT).
- Vie : 1 497 PV, au-delà du seuil de ~1 300 PV : plus prioritaire.
- Capital : +5 par niveau ; prochain bonus de +50 au niveau 200.

Composants (3 emplacements libres) : toujours la **plaque de fer** (résistance 200 → les boucliers profitent
de chaque point), Kirabo (72 : +100 PV, +20 force, +30 résistance, topaze manquante), Orange (58).
À venir : **Pear** (82 : +2 PT, −400 PV ; 1 topaze, 1 aragonite) et **Advanced Motherboard** (106 : +1 PT,
+3 RAM, +3 cœurs, demande une carte mère). Batterie (47, +1 PT) si le sel tombe.

IA : rien à écrire. Le planificateur compte le changement d'arme (1 PT, `planner.leek:106`) et
`items.leek` connaît déjà `WEAPON_B_LASER`, `CHIP_ICEBERG`, `CHIP_ROCKFALL` (le soin du laser B n'est pas
compté dans le choix, seulement ses dégâts). À ignorer : Armure (74), Vaccin (80), Mutation (83),
Prisme (92, 166 660 habs : à reconsidérer plus tard), Ralentissement (98, entrave PM : code à écrire).
Prochain palier : Férocité (107), hache (110, corps à corps : non).

3ᵉ poireau : désormais possible. À décider : coût (habs) contre le partage des 50 combats/jour.

## Niveau 47 (KrazyKeel, 2026-12-08)
1 058 PV, force 120, sagesse 100, PT 10, PM 3, RAM 10, 0 capital.
- **Stalactite au niveau 50** (54 500 habs, 144 dégâts à force 120, 24/PT, meilleure puce à ce niveau) :
  mettre les habs de côté, elle remplacera la glace ou le caillou (≈ 14/PT).
- **Batterie** (47, +1 PT) : à crafter dès qu'on a le sel et la feuille de poireau (10 écrous, 10 briques,
  8 jus de poireau).
- Soutien : **Goutte** (56, soin 85 à sagesse 100) en plus du soin ; Solidification (40) si une place se libère.
- Capital des prochains niveaux : **vie** jusqu'à ~1 300 PV, puis force (force 120 : 2 points/capital jusqu'à +200).
- Arme : le **laser** (38, 12 120 habs, 18,7/PT à force 120, portée 2–9) peut remplacer le pistolet.

## Puces des deux poireaux (2026-12-08, avec l'inventaire)
Iceberg et Éboulement déjà achetés (en réserve). Un exemplaire de puce ne s'équipe que sur un poireau.
- **krazyKlick** : Iceberg, Éboulement, Stalactite, éclair, protéines, bouclier, Armure, Solidification,
  Libération, Saut. Sortent : **rocher, flamme** (24/PT). Armure gardée : résistance 200 → ≈ 75 de bouclier
  par coup pendant 4 tours. Motivation non : +2 PT pendant 3 tours pour 4 PT et une recharge de 6.
- **KrazyKeel** : la **flamme** de krazyKlick remplace la **glace** (16,5 contre 10 dégâts/PT à force 120).
  Achats bon marché : **soin** (3 710 habs, ≈ 84 PV à sagesse 100) à la place du **choc** ;
  **bouclier** (13 850 habs) à la place de l'**étincelle** quand les habs le permettent.
- Réserve à revendre ou garder : rocher en trop, glace, Tranquillisant (sans magie : vol de PT faible),
  Blindage (+25–30 PV max pour 5 PT), bulbe chétif.

## Crafts (inventaire du 2026-12-08)
- **Plaque de fer → krazyKlick** (+50 PV, +40 résistance : 200 → 240, boucliers renforcés).
- **Batterie → krazyKlick** (+1 PT : 12 PT sans dépenser de capital) → les **50 capital vont en force**.
  Une seule feuille de poireau : une seule batterie pour l'instant.
- Les deux utilisent exactement les 50 écrous : la carte mère (+2 RAM, 10 écrous) attendra d'autres écrous.
- Orange : 1 feuille manquante. Kirabo / Pear : pas de topaze.
