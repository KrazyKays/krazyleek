# Profil joueur

> Source de vérité pour adapter les IA. Mettre à jour à chaque changement de build.
> Dernière mise à jour : 2026-12-08.

## Éleveur
- Talent éleveur : 100
- Habs : ≈ 1 500 000 (trophées, 2026-11-27)
- Potions de restat : **3**
- Combats : 50/jour partagés entre les poireaux (+50 achetables), équipe : 10 tickets/jour
- Mode joué : **solo** (prioritaire), quelques tournois sans enjeu
- Langage des IA : **LeekScript v4** (migration depuis Python le 2026-11-26)

## Poireaux

### krazyKlick — niveau 100

**Au niveau 100 (capture du 2026-12-08)** : 1 497 PV, force 220, sagesse 40, agilité 40, **résistance 200**,
fréquence 140, PT 11, PM 5, RAM 10, 1 cœur, **50 capital libre**. Bilan : 549 V / 7 N / 192 D.
Talent 495 (+182), en baisse depuis le 5 déc. (≈ 655 → 495).
- Armes **2/3** (3ᵉ emplacement débloqué) : fusil à pompe, laser.
- Puces 10/10 (2026-12-08) : rocher, éclair, flamme, Stalactite, bouclier, **Armure**, protéines,
  Solidification, Libération, Saut (la motivation a été retirée au profit de l'Armure).
- Composants 5/8 : ressort, pomme, RAM, ventilateur, CD.
- 3ᵉ poireau : **débloqué** (un poireau a atteint le niveau 100).

Historique :

Stats au niveau 51 (après restat, 2026-11-28) :

| Vie | Force | Sagesse | Agilité | Résistance | Science | Magie | Fréquence | PT | PM | Cœurs | RAM |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ≈790 | 220 | 0 | 40 | 0 | 0 | 0 | **140** | **11** | **5** | 1 | **10** |

- Capital (300, niveau 51, restat le 2026-11-28) : force 100 (+200), PT 30 (11ᵉ), PM 60 (4ᵉ + 5ᵉ), vie 110 (+440)
- Niveau 52 (2026-11-28) : +5 capital en vie (fait, 813 PV)
- Niveau 53 (2026-11-28) : +5 capital en vie
- Niveaux 54–59 (2026-11-29) : capital en vie → **974 PV**. 
- **Niveau 60 (2026-11-29)** : Libération achetée et équipée à la place des bottes ; 997 PV
- Niveau 63 (2026-11-29) : fusil à pompe à la place de la mitraillette (fait)
- Niveau 68 (2026-11-29) : 1 181 PV
- Niveau 70 (2026-11-30) : capital en vie (objectif ~1 300 PV puis force) ; **Saut** équipé à la place de l'étincelle
- Niveau 71 (2026-11-30) : 1 250 PV
- Bottes en cuir à la place du bulbe chétif depuis le 2026-11-28 (test contre les kiteurs)
- Emplacements : **2 armes**, **10 puces** (RAM 10), jusqu'à 8 composants
- Armes : laser, fusil à pompe (mitraillette retirée au niv. 63)
- Puces (10/10) : éclair, flamme, **Stalactite** (à la place du caillou, niv. 50), rocher, protéines, motivation, étincelle, bouclier, Solidification, **Libération** (niv. 60, à la place des bottes ; bulbe retiré le 2026-11-28 ; casque retiré au niv. 48 ; bandage au niv. 46)
- Composants (5/8) : ressort (+20 force, +40 agilité), pomme (+100 PV), RAM (+4 RAM), ventilateur (+40 fréquence),
  **CD** (+40 sagesse, crafté le 2026-11-28 → 4 % de vol de vie)
  Recettes possédées non craftées : noyau XN.a-56 (+4 cœurs),
  **Morus** (+60 PV, +20 sagesse, +40 magie ; 4 feuilles, 2 fleurs, 2 jus de poireau, 4 chairs d'aubergine)
  Recette obtenue, ressources manquantes : **plaque de fer** (30 rochers, 50 briques, 20 cailloux, 40 écrous)
  Pas encore obtenues : batterie, carte mère (recettes aléatoires en fin de combat)
- IA utilisée : [`ai/main.leek`](../../ai/main.leek) (planificateur générique)
  Ancienne IA Python : [`ai/legacy/krazyklick_v0.py`](../../ai/legacy/krazyklick_v0.py)
- Config cible : voir [`docs/game/build-recommendation.md`](../game/build-recommendation.md)

### KrazyKeel — niveau 47 (créé le 2026-11-27, 10 000 habs)
- **Au niveau 47 (capture du 2026-12-08)** : 1 058 PV, force 120, sagesse 100, agilité 40, résistance 0,
  fréquence 100, PT 10, PM 3, RAM 10, 1 cœur, 0 capital libre. Bilan : 233 V / 1 N / 37 D. Talent 447 (+324).
- Armes 2/2 : pistolet, mitraillette (à confirmer). Puces 10/10 (2026-12-08) : choc, caillou, glace, rocher,
  étincelle, **bandage** (pas la puce soin, non achetée), casque, protéines, motivation, bottes.
  Composants 3/8 : pomme, ressort, RAM.

Historique :
- Bilan au 2026-11-30 : 47 victoires, 2 défaites.
- Stats : 447 PV, force 10, **sagesse 70**, agilité 0, résistance 0, fréquence 100, PT 10, PM 3, RAM 6, 1 cœur.
- Rôle visé : **soutien / tank** (soins + boucliers). Capital mis en sagesse (et vie) : cohérent avec le build final.
- Arme (1/2) : pistolet. Puces (5/6) : shock, caillou, bandage, casque, protéines. Composants (1/8) : pomme.
- 2026-11-30 : mitraillette, ressort, glace ; niv. 14 après 20 victoires. Conseil : crafter la RAM, acheter
  sa propre motivation (3 560 habs) et le rocher (7 400 habs), ne pas déséquiper krazyKlick.
- IA : même `ai/main.leek` (générique).

## Puces en réserve (2026-12-08, après rééquipement)
Dans l'inventaire : étincelle, rocher, une puce éclair/choc, glace, motivation, Blindage, Tranquillisant,
bulbe chétif. Exemplaires en double : rocher, protéines, motivation (un exemplaire = un seul poireau).

## Inventaire (2026-12-08, capture ; icônes identifiées grâce aux recettes)
Ressources : glaçons 99, briques 96, rochers 92, cailloux 74, branches 63, gâteaux 62, écrous 50,
lierre 13, houx 24, eau de mer 18, carottes 16, plaques de métal 12, sable 22, jus de poireau 11, sel 11,
clés de 12 mm 11, fleurs 11, feuilles 9, crânes 7, flocons 6, pommes de pin 6, noix de coco 5, statuettes 5,
aragonite 5, champignons 4, cônes 4, amazonite 2, rose des sables 2, feuille de poireau 1.
Absents : topaze, aquamarine (→ pas de Kirabo, Pear, Switch). Potions de restat : 3.
Craftable tout de suite : **plaque de fer** (30 rochers, 50 briques, 20 cailloux, 40 écrous) et
**Batterie** (1 sel, 100 habs, 10 écrous, 1 feuille de poireau, 8 jus, 10 briques) : les deux ensemble
utilisent exactement les 50 écrous. Orange : il manque 1 feuille (8 + 1 par pomme × 2).
Limbani : il manque 4 statuettes et 2 carottes.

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
