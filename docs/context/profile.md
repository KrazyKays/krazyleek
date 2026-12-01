# Profil joueur

> Source de vérité pour adapter les IA. Mettre à jour à chaque changement de build.
> Dernière mise à jour : 2026-12-01 (captures du jeu).

## Éleveur
- Talent éleveur : 100
- Habs : ≈ 1 500 000 (trophées, 2026-11-27)
- Potions de restat : **3**
- Combats : 50/jour partagés entre les poireaux (+50 achetables), équipe : 10 tickets/jour
- Mode joué : **solo** (prioritaire), quelques tournois sans enjeu
- Langage des IA : **LeekScript v4** (migration depuis Python le 2026-11-26)

## Poireaux

### krazyKlick — niveau 77

Stats au niveau 73 (capture du 2026-12-01) — 424 V / 2 N / 99 D, talent 622 :

| Vie | Force | Sagesse | Agilité | Résistance | Science | Magie | Fréquence | PT | PM | Cœurs | RAM |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **1 296** | 220 | 40 | 40 | **0** | 0 | 0 | 140 | **11** | **5** | 1 | 10 |

- Capital : restat au niv. 51 (force 100 → +200, PT 30, PM 60, vie), puis **tout le capital des niv. 52–73 en vie**
  → 1 296 PV : objectif ~1 300 PV atteint. **À partir du niv. 74 : capital en résistance** (D1 validée le 2026-12-01, ~100 cap → +200 rés.).
- Niveau 74 (2026-12-01) : 5 capital en résistance (→ 10 rés. *(à confirmer en jeu)*) ; **Armure** à la place de la motivation.
- Niveau 77 (2026-12-01) : **Éboulement** acheté, à la place du rocher ; capital 75–77 en résistance (≈ 40 rés. *(à confirmer)*).
- Historique des changements d'équipement : `docs/game/build-recommendation.md` (sections par niveau).
- Emplacements : **2 armes**, **10 puces** (RAM 10), jusqu'à 8 composants
- Armes : laser, fusil à pompe (mitraillette retirée au niv. 63)
- Puces (10/10) : éclair, flamme, Stalactite, **Éboulement** (niv. 77, à la place du rocher), protéines, **Armure** (niv. 74, à la place de la motivation), **Saut** (niv. 70, à la place de l'étincelle), bouclier, Solidification, Libération
- Composants (5/8) : ressort (+20 force, +40 agilité), pomme (+100 PV), RAM (+4 RAM), ventilateur (+40 fréquence),
  **CD** (+40 sagesse, crafté le 2026-11-28 → 4 % de vol de vie)
  Recettes possédées non craftées : noyau XN.a-56 (+4 cœurs),
  **Morus** (+60 PV, +20 sagesse, +40 magie ; 4 feuilles, 2 fleurs, 2 jus de poireau, 4 chairs d'aubergine)
  Recette obtenue, ressources manquantes : **plaque de fer** (30 rochers, 50 briques, 20 cailloux, 40 écrous)
  Pas encore obtenues : batterie, carte mère (recettes aléatoires en fin de combat)
- IA utilisée : [`ai/main.leek`](../../ai/main.leek) (planificateur générique)
  Ancienne IA Python : [`ai/legacy/krazyklick_v0.py`](../../ai/legacy/krazyklick_v0.py)
- Config cible : voir [`docs/game/build-recommendation.md`](../game/build-recommendation.md)

### KrazyKeel — niveau 14 (créé le 2026-11-27, 10 000 habs)
- Capture du 2026-12-01 : 68 V / 0 N / 2 D, talent 178.
- Stats : **539 PV**, force 30, **sagesse 70**, agilité 40, résistance 0, fréquence 100, PT 10, **PM 3**, **RAM 10**, 1 cœur.
- Rôle visé : **soutien / tank** (soins + boucliers), voir D5 dans `roadmap.md`.
- Armes (2/2) : pistolet, mitraillette.
- Puces (8/10) : choc, caillou, glace, rocher, bandage, casque, protéines, motivation (rocher + motivation achetés le 2026-12-01).
- Composants (3/8) : pomme, ressort, **RAM** (craftée le 2026-12-01).
- IA : même `ai/main.leek` (générique).

## Inventaire (2026-12-01, capture — 56 objets, valeur estimée 13,6 M habs)
Lecture des icônes (quantités sûres, attribution *(à vérifier)* quand l'icône est ambiguë) :
rochers 43, cailloux 36, **briques 32**, **écrous 23**, glaçons 32 *(à vérifier)*, branches 29, sable 12, carottes 8,
plaques de métal 8, clés de 12 mm 7, eau de mer 7 *(à vérifier)*, « tas blanc » 7 *(sel ? à vérifier)*, lierre 5, fleurs 5,
substance verte 5 *(à vérifier)*, feuilles 4, pommes de pin 4, cônes 3, flocons 3, noix de coco 3, crâne 2, cadeaux 2,
et à l'unité : champignon, rose des sables, pierre noire, gemme turquoise *(topaze ? aquamarine ? à vérifier)*,
statuette brune *(à vérifier)*, jus de poireau *(quantité non lisible, à vérifier)*.
Objets : bottes en cuir (puce), pistolet, ~17 recettes *(lesquelles ? à relever : batterie / carte mère ?)*.
**Potions de restat : 3** (fioles arc-en-ciel).
Manque : **plaque de fer (−18 briques, −17 écrous)**, Kirabo (topaze + recette), Limbani (statuettes, aragonite, 10 carottes).

### 3ᵉ poireau
- Impossible avant qu'un poireau atteigne le niveau 100.

## Objectifs
- Court terme : progresser en solo.
- Long terme : à définir.

## Adversaires problématiques
- **Coffres** : ont tué krazyKlick plusieurs fois en solo → l'IA ne les touche plus (voir `ai/lib/threat.leek`).
- **Kiteur étincelle derrière un mur** (Prunaux, combat 54965116) : bug d'approche corrigé ;
  le casque est la parade (bouclier par coup).
- **Tanks Solidification + Bouclier** (BigLittlePhi niv. 43, combat 54977259) : bouclier 63/coup pendant 3 tours ;
  fusil à pompe adverse qui annule nos boucliers. Parade future : Libération (niv. 60).
- **Kiteurs rapides niv. 50** (5–6 PM + bottes, propulseur, Stalactite) : Portemurmure 54979684, Fabistan 54979702.
  Ils frappent puis sortent de notre portée (4 PM) : 0 à 233 dégâts infligés.
- (à compléter avec des liens de combats)
