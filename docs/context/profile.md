# Profil joueur

> Source de vérité pour adapter les IA. Mettre à jour à chaque changement de build.
> Dernière mise à jour : 2026-11-26.

## Éleveur
- Talent éleveur : 100
- Habs : ≈ 1 500 000 (trophées, 2026-11-27)
- Potions de restat : **3**
- Combats : 50/jour partagés entre les poireaux (+50 achetables), équipe : 10 tickets/jour
- Mode joué : **solo** (prioritaire), quelques tournois sans enjeu
- Langage des IA : **LeekScript v4** (migration depuis Python le 2026-11-26)

## Poireaux

### krazyKlick — niveau 68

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

### KrazyKeel — niveau 1 (créé le 2026-11-27, 10 000 habs)
- Rôle visé : **soutien / tank** (soins + boucliers). Seulement 3 potions de restat → capital placé dès le départ
  dans ce qui sert au build final (vie, sagesse, résistance), pas de build dégâts provisoire.
- Capital : 50 (niv. 1) — voir `docs/game/build-recommendation.md` (« KrazyKeel »).
- IA : même `ai/main.leek` (générique).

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
